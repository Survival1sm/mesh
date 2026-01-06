# Requirements Document

## Introduction

Mesh is an orchestrated, non-custodial crypto checkout and settlement platform for USDC payments on Solana. The system coordinates payment execution on behalf of users using delegated, non-custodial signing while enforcing deterministic settlement for vendors. Users experience a seamless checkout without exposure to blockchain complexity, while vendors receive authoritative payment confirmations.

## Glossary

- **Mesh_System**: The orchestration platform that coordinates payment execution, manages intents, and provides settlement authority
- **Payment_Intent**: An immutable record representing a user's intention to pay a specific amount to a specific vendor
- **MPC_Wallet**: A multi-party computation wallet where the user controls a key share, enabling delegated signing without custody transfer
- **SPL_Token**: Solana Program Library token standard used for USDC on Solana
- **Finalized_Commitment**: Solana's highest confirmation level indicating irreversible transaction finality
- **Memo**: A unique hash attached to transactions for deterministic intent matching (format: mesh:v1:{32 hex chars})
- **Session_Key**: A scoped, time-limited signing authority delegated by a user's external wallet (deferred to post-MVP)
- **Observer**: The component that monitors Solana for transaction confirmations and matches them to intents
- **Vendor**: A lawful research-use-only (RUO) peptide ecommerce merchant integrated with Mesh who accepts USDC payments; vendors must complete identity verification (KYB) before production access
- **USDC_MINT**: The canonical USDC token mint address on Solana (mainnet: EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v, devnet: 4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU)
- **Grace_Window**: The 5-minute observation period after EXPIRED/FAILED during which late confirmations can still be detected
- **createdSlot**: The Solana slot number recorded at intent creation, used for slot-based matching windows
- **authorizationDeadline**: createdAt + 300 seconds; the deadline for user authorization (CREATED phase only)
- **maxFinalDeadline**: createdAt + 645 seconds; the absolute outer bound for observation window calculations (300s auth + 30s pickup + 15s broadcast + 300s confirming)
- **KnownSignature**: A transaction signature returned from Mesh broadcast attempts for a given intent (may be null if broadcast never returned)
- **Provisional_Terminal**: An intent state (EXPIRED/FAILED) that may still be superseded until graceEndsAt
- **EvidencePending**: Finalized success known, but evidence retrieval temporarily unavailable
- **Observer_Source_Invariant**: The architectural rule that RPC discovery methods (getSignaturesForAddress) MUST NOT be invoked when any healthy indexed ObserverSource is active; this prevents accidental reversion to polling at scale
- **Prefund_Mode**: Mesh v1.0's core product mode where users must have USDC on Solana before paying; checkout never implies instant funding or in-checkout funding flows

## Network Configuration

- **Chain**: Solana
- **Cluster**: mainnet-beta (production), devnet (testing)
- **USDC Mint (mainnet)**: EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v
- **USDC Mint (devnet)**: 4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU
- **Confirmation Target**: finalized
- **Decimals**: 6

## Requirements

### Requirement 1: Payment Intent Creation

**User Story:** As a vendor system, I want to create payment intents for customer orders, so that Mesh can orchestrate exact payments with deterministic matching.

#### Acceptance Criteria

1. WHEN a vendor requests a payment intent, THE Mesh_System SHALL create a Payment_Intent with immutable core fields (vendorId, vendorOrderId, amountUsdc (6 decimals), destinationSplTokenAccount, memo, createdAt, createdSlot) and mutable status field
2. WHEN creating a Payment_Intent, THE Mesh_System SHALL generate memo per Requirement 15
3. WHEN a Payment_Intent is created, THE Mesh_System SHALL set the confirmationTarget to "finalized"
4. WHEN a Payment_Intent is created, THE Mesh_System SHALL record createdSlot from getLatestBlockhash response and set authorizationDeadline = createdAt + 300 seconds (CREATED phase only); maxFinalDeadline = createdAt + 645 seconds (absolute outer bound: 300s auth + 30s pickup + 15s broadcast + 300s confirming)
5. IF a Payment_Intent creation request contains invalid data, THEN THE Mesh_System SHALL reject the request with a descriptive error
6. THE Mesh_System SHALL persist state transitions as append-only audit log entries with timestamps
7. THE Mesh_System SHALL enforce minimum amountUsdc ≥ 5_000_000 (≥$5 USDC) to prevent fee-drain abuse; this minimum MAY be adjusted per-vendor via configuration

### Requirement 2: User Authorization Flow

**User Story:** As a user, I want to authorize payments without understanding blockchain mechanics, so that I can complete purchases with confidence and clarity.

#### Acceptance Criteria

1. WHEN a user initiates checkout, THE Mesh_System SHALL display amount, vendor name, and order details without raw addresses or gas information
2. Checkout requires an existing Mesh account (MPC wallet created via bootstrap); if the user authenticates and no wallet exists, Mesh SHALL return error "account_required" with link to /v1/account/bootstrap
3. WHEN displaying authorization, THE Mesh_System SHALL show a single-use, amount-locked, destination-locked authorization with expiration
4. WHEN a user confirms authorization, THE Mesh_System SHALL validate the signing request server-side against the intent (amount, destination, memo) before requesting MPC signature
5. THE Mesh_System SHALL enforce a signing policy: only one transaction per authorization, matching the exact intent parameters
6. THE Mesh_System SHALL create an Authorization_Artifact (authorizationId, intentId, userId, expiresAt, usedAt, state) to track single-use enforcement
7. Authorization_Artifact MUST transition to USED only when intent enters BROADCASTING (signature sent to RPC); re-broadcasts and blockhash rebuilds for the same intent MUST reuse the same Authorization_Artifact and MUST NOT require re-authorization
8. IF authorization expires before BROADCASTING begins, THEN THE Mesh_System SHALL invalidate the authorization and require re-authorization

### Requirement 3: Transaction Execution

**User Story:** As the Mesh system, I want to execute authorized payments reliably, so that users and vendors experience consistent settlement.

#### Acceptance Criteria

1. WHEN a user authorizes payment, THE Mesh_System SHALL build an SPL token transfer transaction using the exact amount, destination, memo, and senderSplTokenAccount (already persisted to intent during checkout/start per Requirement 25.4)
2. Transaction fee payer SHALL be Mesh's fee wallet and Mesh SHALL co-sign only as fee payer; the SPL token transfer authority MUST be the user MPC wallet signature; Mesh fee wallet MUST NOT be token authority for any user token account
3. WHEN execution begins, THE Mesh_System SHALL transition AUTHORIZED → BROADCASTING and set broadcastingAt; then attempt sendTransaction with retries per Requirement 16
4. WHEN broadcast succeeds (RPC returns signature without error), THE Mesh_System SHALL transition BROADCASTING → CONFIRMING, set confirmingAt, and let Observer confirm finalized commitment
5. IF broadcast fails, THEN THE Mesh_System SHALL retry the broadcast per Requirement 16; Mesh absorbs SOL fees for broadcasting the transfer transaction only
6. IF the Payment_Intent state timeout is exceeded, THEN THE Mesh_System SHALL mark the intent as EXPIRED and halt further broadcast attempts; observation continues per Requirement 26

### Requirement 4: Transaction Observation and Matching

**User Story:** As the Mesh system, I want to observe and match confirmed transactions to intents, so that I can provide authoritative settlement signals.

#### Acceptance Criteria

1. WHEN observing Solana, THE Observer SHALL monitor for transactions matching: source token account (senderSplTokenAccount from intent), destination token account, exact amount, memo, and block time window per Requirement 37
2. WHEN a matching transaction reaches finalized commitment AND transaction meta indicates success (meta.err == null), THE Observer SHALL update the Payment_Intent status to CONFIRMED
3. IF a transaction reaches finalized commitment but meta.err is not null, THE Observer SHALL NOT match it and SHALL log it as "onchain_error" for debugging
4. Intent MUST NOT transition to CONFIRMED unless BOTH finalized commitment is reported AND confirmation evidence is retrievable per Requirement 34
5. WHEN a Payment_Intent is CONFIRMED, THE Mesh_System SHALL notify the vendor via webhook
6. IF no matching transaction is observed before the intent reaches a terminal state (EXPIRED/FAILED), THE Observer SHALL continue monitoring per Requirement 26 grace window rules
7. Transitions to EXPIRED/FAILED are idempotent; if intent is already in that state, the system SHALL treat the transition as no-op and MUST NOT log it as a violation

### Requirement 5: Vendor Settlement Enforcement

**User Story:** As a vendor, I want authoritative payment confirmations, so that I can fulfill orders without manual reconciliation or dispute risk.

#### Acceptance Criteria

1. WHEN a Payment_Intent status is CONFIRMED, THE Mesh_System SHALL provide the vendor with transaction signature, block, and timestamp as proof
2. THE Mesh_System SHALL treat CONFIRMED status as final and irreversible
3. WHEN a vendor queries payment status, THE Mesh_System SHALL return the current intent status and confirmation details if available
4. THE Mesh_System SHALL NOT provide reversal, refund, or override capabilities to vendors

### Requirement 6: Non-Custodial Invariant

**User Story:** As a user, I want my funds to remain under my control, so that I can trust Mesh with payment orchestration without custody risk.

#### Acceptance Criteria

1. THE Mesh_System SHALL NOT hold user USDC balances in Mesh-owned wallets
2. WHEN creating MPC_Wallets, THE Mesh_System SHALL ensure users control their key share
3. THE Mesh_System SHALL only execute transactions using user-delegated signing authority
4. THE Mesh_System SHALL NOT have unilateral ability to move user funds without explicit per-transaction authorization

### Requirement 7: Intent Serialization and Persistence

**User Story:** As a developer, I want to serialize and deserialize payment intents, so that they can be stored, transmitted, and recovered reliably.

#### Acceptance Criteria

1. WHEN persisting a Payment_Intent, THE Mesh_System SHALL serialize it to JSON format
2. WHEN loading a Payment_Intent, THE Mesh_System SHALL deserialize from JSON and reconstruct the complete intent object
3. FOR ALL valid Payment_Intent objects, serializing then deserializing SHALL produce an equivalent object (round-trip property)

### Requirement 8: Error Handling and Recovery

**User Story:** As a user, I want clear feedback when payments fail, so that I understand what happened and what to do next.

#### Acceptance Criteria

1. IF Solana RPC is unavailable, THEN THE Mesh_System SHALL display a user-friendly error and suggest retry
2. IF transaction broadcast fails after retries, THEN THE Mesh_System SHALL mark the intent as FAILED with reason
3. IF authorization is invalid or expired, THEN THE Mesh_System SHALL prompt re-authorization
4. WHEN an error occurs, THE Mesh_System SHALL log the full error context for debugging

### Requirement 9: Security Controls

**User Story:** As a security engineer, I want robust controls against common attack vectors, so that the system resists compromise and abuse.

#### Acceptance Criteria

1. THE Mesh_System SHALL enforce single-use authorizations (no replay)
2. THE Mesh_System SHALL lock amount and destination at authorization time (no tampering)
3. THE Mesh_System SHALL require email/passkey confirmation for wallet creation
4. THE Mesh_System SHALL maintain audit logs for all authorization and execution events
5. THE Mesh_System SHALL enforce rate limits on authorization attempts
6. THE Mesh_System SHALL isolate the signing service from other system components
7. THE Mesh_System SHALL NOT support transfers to Mesh-controlled addresses, pooled wallets, internal mixing, or any obfuscation features; all transfers are direct user-to-vendor

### Requirement 10: Vendor Authentication and Address Verification

**User Story:** As a platform operator, I want vendors to be authenticated and their destination addresses verified, so that payments cannot be misdirected or hijacked.

#### Acceptance Criteria

1. WHEN a vendor onboards, THE Mesh_System SHALL issue API credentials (API key) scoped to that vendor
2. WHEN a vendor makes an API request, THE Mesh_System SHALL authenticate using Authorization: Bearer {api_key} header
3. THE Mesh_System SHALL enforce that vendors can only query or create intents for their own vendorId
4. Destination address verification MUST follow Requirement 47 (Destination Address Validation)
5. WHEN API credentials are rotated, THE Mesh_System SHALL invalidate old credentials within a grace period (default 24 hours)
6. THE Mesh_System SHALL support credential revocation for compromised or offboarded vendors
7. Mesh SHALL collect and verify minimum vendor identity (KYB) before enabling production webhooks and intent creation; KYB includes: business name, contact email, website URL, and payout destination ownership verification per Req 22
8. Vendors in sandbox/test mode MAY operate without full KYB; production access requires completed verification

### Requirement 11: Webhook Delivery Guarantees

**User Story:** As a vendor, I want reliable webhook notifications with delivery guarantees, so that I can trust settlement signals without polling.

#### Acceptance Criteria

1. WHEN sending a webhook, THE Mesh_System SHALL sign the payload per Requirement 46 (Webhook Signing Headers)
2. WHEN a webhook delivery fails, THE Mesh_System SHALL retry with exponential backoff: max_attempts=6 (including initial), delays=[1s, 2s, 4s, 8s, 16s], total max elapsed ~31 seconds
3. WHEN sending webhooks, THE Mesh_System SHALL include Mesh-Idempotency-Key header as (intentId + eventType), stable across retries and replays
4. Mesh-Event-Id SHALL be unique per delivery attempt (for logging/debugging), while Mesh-Idempotency-Key is stable for deduplication
5. IF all webhook attempts fail, THEN THE Mesh_System SHALL move the event to a dead-letter queue and alert operations
6. THE Mesh_System SHALL provide a webhook replay endpoint for vendors to request redelivery of missed events
7. WHEN a vendor endpoint returns 2xx, THE Mesh_System SHALL consider delivery successful and not retry
8. THE Mesh_System SHALL NOT guarantee ordering of webhooks across different intents
9. Vendors SHALL deduplicate using Mesh-Idempotency-Key, not Mesh-Event-Id

### Requirement 12: Payment Intent State Machine

**User Story:** As a developer, I want a well-defined state machine for payment intents, so that transitions are deterministic and edge cases are handled consistently.

#### Acceptance Criteria

1. THE Mesh_System SHALL support the following intent states: CREATED, AUTHORIZED, BROADCASTING, CONFIRMING, CONFIRMED, CONFIRMED_PENDING_EVIDENCE, CONFIRMED_LATE, EXPIRED, FAILED
2. THE Mesh_System SHALL enforce these valid transitions:
   - CREATED → AUTHORIZED (user authorizes)
   - CREATED → EXPIRED (timeout before authorization)
   - AUTHORIZED → BROADCASTING (transaction submitted)
   - AUTHORIZED → EXPIRED (timeout before broadcast)
   - BROADCASTING → CONFIRMING (broadcast successful, awaiting finality)
   - BROADCASTING → FAILED (broadcast failed after retries)
   - CONFIRMING → CONFIRMED (finalized on-chain, meta.err == null, evidence retrieved)
   - CONFIRMING → CONFIRMED_PENDING_EVIDENCE (finalized on-chain, meta.err == null, evidence temporarily unavailable per Req 34)
   - CONFIRMING → FAILED (finalized on-chain but meta.err != null, failedReason="onchain_error")
   - CONFIRMING → EXPIRED (timeout before confirmation)
   - CONFIRMED_PENDING_EVIDENCE → CONFIRMED (evidence retrieved, internal transition)
   - EXPIRED → CONFIRMED_LATE (late confirmation during grace window)
   - FAILED → CONFIRMED_LATE (late confirmation during grace window, only for broadcast-related failures)
3. THE Mesh_System SHALL treat CONFIRMED, CONFIRMED_PENDING_EVIDENCE, CONFIRMED_LATE, EXPIRED (after grace window), and FAILED (after grace window) as terminal states; EXPIRED and FAILED are provisional terminal states until graceEndsAt—Mesh may emit expired/failed webhooks immediately, but those states are not permanently terminal until graceEndsAt has passed and Observer MUST continue monitoring until then
4. IF an invalid state transition is attempted, THEN THE Mesh_System SHALL reject it and log the violation
5. WHEN an intent enters a terminal state, THE Mesh_System SHALL emit a webhook event to the vendor
6. THE Mesh_System SHALL persist state transition timestamps for audit purposes
7. FAILED intents MUST carry failedReason; only reasons in the late-confirm-eligible allow-list (broadcast_exhausted, rpc_unavailable, blockhash_expired_during_retry) can transition to CONFIRMED_LATE; failures with reasons like invalid_signature, insufficient_funds, insufficient_funds_at_execution, onchain_error, or policy_violation MUST NOT late-confirm
8. All state transitions MUST be applied via compare-and-swap on the prior state; if the stored state differs from expected, the transition MUST be rejected as stale and the worker must re-load and re-evaluate allowed transitions

### Requirement 13: User Identity and Wallet Recovery

**User Story:** As a returning user, I want to access my existing wallet, so that I don't need to create a new one for each purchase.

#### Acceptance Criteria

1. WHEN a user authenticates with a previously used email or passkey, THE Mesh_System SHALL recognize them and restore access to their existing MPC_Wallet
2. THE Mesh_System SHALL associate one MPC_Wallet per unique user identity (email or passkey credential)
3. IF a user loses access to their email, THEN THE Mesh_System SHALL provide a recovery flow via backup passkey or recovery code (if configured)
4. WHEN a user has no recovery options configured, THE Mesh_System SHALL inform them that wallet recovery is not possible and funds remain in their control on-chain
5. THE Mesh_System SHALL allow users to view their past payment history (intent status, amounts, vendors)
6. THE Mesh_System SHALL retain user identity mappings for at least the minimum period required by applicable law and operational requirements; default target is 7 years
7. THE Mesh_System SHALL NOT allow wallet transfer between user identities

### Requirement 14: Explicit Refusal and Escalation Handling

**User Story:** As a support operator, I want clear refusal paths for out-of-scope requests, so that we maintain system invariants and set correct expectations.

#### Acceptance Criteria

1. WHEN a user requests a refund, THE Mesh_System SHALL respond that refunds are handled directly by the vendor and Mesh cannot reverse blockchain transactions
2. WHEN a vendor requests payment reversal, THE Mesh_System SHALL refuse and direct them to handle refunds through their own processes
3. WHEN a fraud claim is received, THE Mesh_System SHALL provide transaction evidence (signature, block, timestamp) but SHALL NOT reverse or modify intent status
4. THE Mesh_System SHALL maintain templated responses for: refund requests, reversal requests, fraud claims, and account access issues
5. Customer-facing messaging SHALL route users to contact the vendor first for order/fulfillment issues; Mesh support handles only technical payment issues
6. THE Mesh_System SHALL log all refusal events with request details for compliance review

### Requirement 15: Memo Uniqueness and Collision Prevention

**User Story:** As a system architect, I want memos to be globally unique and collision-resistant, so that transaction matching is deterministic at scale.

#### Acceptance Criteria

1. THE Mesh_System SHALL generate memoBase = (intentId + vendorId + amountUsdc + createdAt) where createdAt is RFC3339 UTC with millisecond precision
2. THE Mesh_System SHALL compute memoHash = first 32 hex characters of SHA-256 output of memoBase (32 hex chars = 16 bytes = 128 bits)
3. Memo format SHALL be: "mesh:v1:" + memoHash (e.g., "mesh:v1:9f2c3a4b5c6d7e8f..."); THE Mesh_System SHALL store memoVersion="v1" for forward compatibility
4. THE Mesh_System SHALL enforce global uniqueness of memos across all intents
5. IF a memo collision is detected during intent creation, THEN THE Mesh_System SHALL compute memoHash = first 32 characters of SHA-256 hex output of (memoBase + random_nonce) and retry
6. THE Observer SHALL match transactions using the tuple (senderSplTokenAccount, destinationSplTokenAccount, amount, memo extracted from getTransaction per Req 37.9)

### Requirement 16: Retry Semantics for Transaction Broadcast

**User Story:** As a reliability engineer, I want well-defined retry behavior for transaction broadcasts, so that we don't double-spend or stall intents.

#### Acceptance Criteria

1. Broadcast success = RPC returns a transaction signature AND does not return an error at submission time; THE Mesh_System SHALL use sendTransaction with preflight enabled at "processed" commitment
2. WHEN a broadcast fails (RPC returns error or timeout), THE Mesh_System SHALL retry: max_attempts=4 (including initial), delay=2s between attempts, max_elapsed=10s
3. WHEN retrying, THE Mesh_System SHALL reuse the same signed transaction if blockhash is still valid
4. IF the intent expires during retry attempts, THEN THE Mesh_System SHALL halt retries and mark intent as EXPIRED
5. IF a retry succeeds after a previous attempt also succeeded (race condition), THE Observer SHALL deduplicate by memo and only confirm once
6. THE Mesh_System SHALL log each broadcast attempt with RPC response for debugging
7. WHEN all attempts are exhausted, THE Mesh_System SHALL mark the intent as FAILED with reason "broadcast_exhausted"


### Requirement 17: API Surface Definition

**User Story:** As a vendor developer, I want a well-defined API surface, so that I can integrate reliably without guessing at interfaces.

#### Acceptance Criteria

1. THE Mesh_System SHALL expose the following endpoints:
   - POST /v1/payment_intents (create intent)
   - GET /v1/payment_intents/{id} (query single intent)
   - GET /v1/payment_intents (bulk query with filters: vendorOrderId, createdAfter, createdBefore, status, limit, cursor)
   - POST /v1/webhooks/replay (request webhook redelivery)
2. WHEN creating an intent, THE Mesh_System SHALL accept an Idempotency-Key header and return the same response for duplicate requests within 24 hours
3. THE Mesh_System SHALL version all endpoints with /v1/ prefix and maintain backward compatibility within major versions
4. WHEN a request is missing required fields, THE Mesh_System SHALL return 400 with a structured error response containing field-level details
5. THE Mesh_System SHALL require Authorization header with format "Bearer {api_key}" on all vendor endpoints

### Requirement 18: Execution Trigger and Autonomy

**User Story:** As a system architect, I want execution to be system-driven, so that user-side failures don't stall payments.

#### Acceptance Criteria

1. WHEN an intent enters AUTHORIZED state, THE Mesh_System SHALL autonomously enqueue execution within 500ms
2. THE Mesh_System SHALL NOT require frontend action to trigger execution after authorization
3. WHEN processing the execution queue, THE Mesh_System SHALL process intents in FIFO order with at-least-once delivery
4. IF the execution worker crashes, THEN THE Mesh_System SHALL recover pending AUTHORIZED intents on restart

### Requirement 19: Per-State Timeout Invariants

**User Story:** As a reliability engineer, I want per-state timeouts, so that each phase has appropriate time bounds.

#### Acceptance Criteria

1. THE Mesh_System SHALL enforce maximum duration per state:
   - CREATED: 300 seconds (5 minutes, waiting for authorization; users must be pre-funded), tracked from createdAt
   - AUTHORIZED: 30 seconds (waiting for execution pickup), tracked from authorizedAt
   - BROADCASTING: 15 seconds (must accommodate max_attempts=4 with 2s delays = 10s + buffer), tracked from broadcastingAt
   - CONFIRMING: 300 seconds (5 minutes, waiting for finalized; accounts for indexer lag and RPC degradation), tracked from confirmingAt
2. State timeouts SHALL be evaluated relative to the timestamp when the intent entered that state
3. Per-state timeouts control transitions within each phase; maxFinalDeadline (Req 1.4) is the absolute outer bound for observation window calculations; per-state timeouts are enforced independently and may cause EXPIRED before maxFinalDeadline if a phase stalls
4. WHEN a state timeout is exceeded, THE Mesh_System SHALL transition to EXPIRED
5. THE Mesh_System SHALL log state timeout events with the exceeded state and duration
6. IF an intent expires due to per-state timeout before maxFinalDeadline, the matching window SHALL still use the actual expiredAt timestamp (not maxFinalDeadline) for graceEndsAt calculation

### Requirement 20: Intent Uniqueness and Idempotency

**User Story:** As a vendor, I want to safely retry intent creation, so that network failures don't create duplicate payments.

#### Acceptance Criteria

1. By default, THE Mesh_System SHALL enforce uniqueness on (vendorId, vendorOrderId) tuple; a vendorOrderId is permanently bound to its first intent and CANNOT be reused even after terminal state
2. IF a vendor attempts to create an intent with a duplicate (vendorId, vendorOrderId), THEN THE Mesh_System SHALL return the existing intent regardless of its state (idempotent lookup, not creation)
3. Vendors MUST generate a new vendorOrderId for payment retries (e.g., append attempt suffix: "order-123-retry-1"); Mesh does not track retry relationships
4. Idempotency-Key header is secondary and MUST be bound to request body hash (SHA-256 of canonical JSON: UTF-8, sorted keys, no insignificant whitespace); IF the same Idempotency-Key is used with a different body hash, THEN THE Mesh_System SHALL return 409 with error "idempotency_key_conflict"; Idempotency-Key is only evaluated when vendorOrderId is new
5. WHEN using Idempotency-Key header with matching body hash, THE Mesh_System SHALL return cached response for matching key within 24 hours
6. Mesh SHALL support per-vendor configuration vendorCapabilities.allowOrderIdReuseAfterTerminal (default: false); if true, vendorOrderId MAY be reused after the previous intent reaches a permanent terminal state (CONFIRMED, CONFIRMED_LATE, EXPIRED after grace, FAILED after grace)
7. WHEN allowOrderIdReuseAfterTerminal=true and a duplicate vendorOrderId is submitted for a permanently terminal intent, THE Mesh_System SHALL create a new intent (not return the old one); this supports vendors who want retry-on-same-order semantics
8. allowOrderIdReuseAfterTerminal=false (strict mode) is recommended for most vendors; reuse mode is provided for vendors with legacy order ID constraints

### Requirement 21: Wallet Recovery Warning

**User Story:** As a user, I want to understand recovery limitations upfront, so that I can make informed decisions about backup options.

#### Acceptance Criteria

1. WHEN creating an MPC_Wallet, THE Mesh_System SHALL display a warning: "If you lose access to your email/passkey and have no recovery options, your wallet cannot be recovered. Funds remain yours on-chain but Mesh cannot help you access them."
2. THE Mesh_System SHALL prompt users to configure a backup recovery method (secondary email, recovery code) during wallet creation
3. THE Mesh_System SHALL allow users to skip backup configuration but SHALL log acknowledgment of the warning

### Requirement 22: Vendor Address Verification Protocol

**User Story:** As a security engineer, I want a concrete address verification protocol, so that destination ownership is cryptographically proven.

#### Acceptance Criteria

1. WHEN verifying a destination address, THE Mesh_System SHALL require a signed message with format: "Mesh vendor verification: {vendorId}:{timestamp}"
2. THE Mesh_System SHALL verify the signature against the vendor's claimed wallet owner pubkey
3. THE Mesh_System SHALL verify the destinationSplTokenAccount equals the derived USDC ATA of that pubkey + USDC_MINT
4. THE Mesh_System SHALL reject signatures older than 1 hour
5. THE Mesh_System SHALL require re-verification of destination addresses every 90 days
6. THE Mesh_System SHALL store verification proofs (signature, timestamp, public key) for audit purposes

### Requirement 23: Session Key Scope (Deferred)

**User Story:** As a product manager, I want Session_Key explicitly scoped out of MVP, so that implementation focus is clear.

#### Acceptance Criteria

1. THE Mesh_System SHALL NOT support Session_Key authorization in v1.0
2. THE Mesh_System SHALL use MPC_Wallet as the sole authorization mechanism for MVP
3. WHEN Session_Key support is added in future versions, THE Mesh_System SHALL treat it as an alternative to MPC_Wallet, not a replacement

### Requirement 24: Data Retention and Minimization

**User Story:** As a compliance officer, I want explicit data retention rules, so that we balance legal requirements with privacy.

#### Acceptance Criteria

1. THE Mesh_System SHALL retain transaction logs (intent ID, amount, destination, timestamps, status) for at least the minimum period required by applicable law and operational requirements; default target is 7 years
2. THE Mesh_System SHALL retain user identity mappings (email hash, wallet address) for at least the minimum period required by applicable law; default target is 7 years
3. THE Mesh_System SHALL NOT retain raw email addresses after wallet creation; only salted hashes
4. THE Mesh_System SHALL separate identity data from transaction data in storage
5. WHEN a user requests data deletion, THE Mesh_System SHALL anonymize identity mappings but retain transaction logs with anonymized references
6. Retention policies are designed for lawful ecommerce and standard SaaS compliance; Mesh does not provide anonymity guarantees and is not designed for privacy-maximizing use cases


### Requirement 25: User Authorization API and Session Model

**User Story:** As a frontend developer, I want well-defined authorization endpoints and session tokens, so that checkout flows are consistent and secure.

#### Acceptance Criteria

1. THE Mesh_System SHALL expose the following user-facing endpoints:
   - POST /v1/checkout/start (exchanges checkoutSessionId for intent details, establishes HttpOnly cookie session)
   - POST /v1/checkout/auth (authenticate user via email OTP or passkey if not already authenticated)
   - POST /v1/checkout/refresh (MANDATORY: re-checks balance for current intent; critical for users who fund after hitting the gate)
   - POST /v1/checkout/authorize (confirm payment authorization)
   - GET /v1/checkout/receipt/{intentId} (retrieve payment receipt)
2. /v1/checkout/start MAY be called unauthenticated to present the sign-in step; after authentication, if user has no MPC wallet, return error "account_required" with link to /v1/account/bootstrap
3. WHEN starting checkout for an authenticated user with wallet, THE Mesh_System SHALL establish an HttpOnly cookie session with expiry = min(10 minutes, intent.authorizationDeadline - now); v1.0 uses cookie-only sessions (no bearer JWT for hosted checkout)
4. ON /v1/checkout/start (after authentication), THE Mesh_System MUST: derive user USDC ATA from MPC wallet pubkey, read token account, verify mint == USDC_MINT, verify tokenAmount ≥ amountUsdc; if any fail, return "insufficient_funds_prefund_required" or "sender_mint_mismatch"; on success, persist senderSplTokenAccount to intent as immutable evidence
5. THE Mesh_System SHALL require valid cookie session for all checkout endpoints after /v1/checkout/start
6. WHEN authorization is confirmed, THE Mesh_System SHALL transition intent to AUTHORIZED and invalidate the session
7. THE Mesh_System SHALL NOT allow sessions to be reused across different intents
8. IF balance is insufficient at /v1/checkout/start after authentication, Mesh SHALL return: error="insufficient_funds_prefund_required", requiredAmount, currentBalance, depositInfo (per Req 43.7 including cluster, tokenDecimals, expectedTokenSymbol), fundingChecklist (per Req 43.8), warnings (per Req 43.9), failureModeWarnings (per Req 43.10), nextAction="fund externally, then click Refresh"
9. POST /v1/checkout/refresh SHALL:
   - Be callable without re-auth as long as the cookie session is valid
   - NOT extend session TTL
   - Return {sufficient: boolean, currentBalance: string, requiredAmount: string, depositInfo: object, recommendedWaitSeconds: number}
   - recommendedWaitSeconds SHALL be 30 to discourage spam refreshing
   - Be rate-limited: max 1 refresh per 3 seconds per session; violations return 429 with retryAfter header
10. Mesh SHALL NOT auto-refresh or poll; refresh is explicitly user-driven via button click
11. IF /v1/checkout/refresh returns sufficient=true, THE Mesh_System SHALL persist senderSplTokenAccount to intent and allow the user to proceed to authorization

### Requirement 26: Late Confirmation Reconciliation

**User Story:** As a system operator, I want to handle transactions that finalize after timeout, so that users don't lose funds due to timing edge cases.

#### Acceptance Criteria

1. WHEN an intent transitions to EXPIRED or FAILED, THE Mesh_System SHALL record expiredAt or failedAt timestamp
2. THE Mesh_System SHALL compute graceEndsAt = expiredAt/failedAt + 5 minutes
3. THE Observer SHALL continue monitoring for matching transactions until graceEndsAt
4. IF a matching transaction is confirmed before graceEndsAt, THEN THE Mesh_System SHALL transition the intent to CONFIRMED_LATE
5. WHEN an intent transitions to CONFIRMED_LATE, THE Mesh_System SHALL emit a webhook event (payment.confirmed_late) to the vendor with supersedesEventTypes=["payment.expired","payment.failed"] in payload
6. THE Mesh_System SHALL treat CONFIRMED_LATE as a terminal state equivalent to CONFIRMED for fulfillment purposes
7. After graceEndsAt, intents in EXPIRED/FAILED are permanently terminal and MUST NOT transition
8. THE Mesh_System SHALL log all late confirmations with timing details for operational review
9. Mesh SHALL require vendors (during onboarding) to acknowledge: "EXPIRED/FAILED webhooks are provisional until graceEndsAt; fulfillment logic must handle confirmed_late superseding." Vendor config SHALL include vendorCapabilities.handlesConfirmedLate=true flag
10. Mesh SHALL support vendor config delayProvisionalTerminalWebhooks (default false); if enabled, Mesh SHALL delay payment.expired/payment.failed webhooks until graceEndsAt unless a final status is reached earlier

### Requirement 27: Broadcast Blockhash Expiry Handling

**User Story:** As a transaction executor, I want to handle blockhash expiry gracefully, so that broadcasts don't fail due to Solana timing constraints.

#### Acceptance Criteria

1. WHEN broadcasting a transaction, THE Mesh_System SHALL use a recent blockhash with sufficient validity window (150 blocks, ~1 minute)
2. IF a broadcast retry is needed and the original blockhash has expired, THEN THE Mesh_System SHALL rebuild the transaction with a fresh blockhash
3. WHEN rebuilding a transaction, THE Mesh_System SHALL re-sign using the same delegated authority (this counts as the same logical transaction)
4. THE Mesh_System SHALL NOT rebuild transactions if the intent has transitioned to a terminal state
5. THE Mesh_System SHALL log blockhash expiry events with original and new blockhash for debugging

### Requirement 28: Payment Amount Policy

**User Story:** As a vendor, I want deterministic handling of amount mismatches, so that reconciliation is unambiguous.

#### Acceptance Criteria

1. THE Mesh_System SHALL require exact amount matching for transaction confirmation (no tolerance)
2. IF a transaction is observed with amount less than intent amount, THEN THE Observer SHALL NOT match it and the intent remains unconfirmed
3. IF a transaction is observed with amount greater than intent amount, THEN THE Observer SHALL NOT match it and the intent remains unconfirmed
4. THE Mesh_System SHALL document to vendors that partial payments and overpayments are not supported
5. WHEN an unmatched transaction is detected to the correct destination with wrong amount, THE Mesh_System SHALL log it for manual review but take no automatic action

### Requirement 29: RPC Provider and Observer Consistency

**User Story:** As a reliability engineer, I want RPC failover and confirmation consistency rules, so that settlement authority is trustworthy.

#### Acceptance Criteria

1. THE Mesh_System SHALL configure at least 2 RPC providers for Solana connectivity
2. WHEN the primary RPC provider fails, THE Mesh_System SHALL failover to secondary provider within 5 seconds
3. Finality confirmation MUST come from the ChainEvent source (webhook/stream provider reports finalized); THE Observer SHALL NOT call getSignatureStatuses for confirmation gating when indexed sources are healthy
4. RPC calls are ONLY permitted in: (a) fallback polling mode per Req 37C (getSignaturesForAddress for discovery), (b) evidence retrieval per Req 34 (getTransaction), (c) known-signature safety net per Req 49 (getSignatureStatuses or getTransaction for a specific signature Mesh already broadcast)
5. THE Mesh_System SHALL NOT mark an intent as CONFIRMED until the ChainEvent indicates success (meta.err == null) AND evidence is retrievable per Req 34
6. THE Mesh_System SHALL expose RPC health status via internal metrics for operational monitoring
7. THE Observer SHALL NOT invoke any RPC discovery methods (getSignaturesForAddress) when any healthy indexed ObserverSource is active; this is the Observer Source Invariant and violations MUST be logged as critical errors

### Requirement 30: Destination Address Constraints (POC)

**User Story:** As a security engineer, I want destination addresses constrained to ATAs, so that verification is deterministic for POC.

#### Acceptance Criteria

1. THE Mesh_System SHALL require destination addresses to be Associated Token Accounts (ATA) for USDC mint
2. WHEN a vendor registers a destination, THE Mesh_System SHALL derive the expected ATA from vendor's verified owner pubkey and USDC mint
3. IF the provided destination does not match the derived ATA, THEN THE Mesh_System SHALL reject the registration
4. THE Mesh_System SHALL NOT support multisig or program-owned token accounts in v1.0
5. WHEN ATA support is extended in future versions, THE Mesh_System SHALL maintain backward compatibility with existing verified destinations

### Requirement 31: Webhook Event Schema

**User Story:** As a vendor developer, I want a canonical webhook event schema, so that I can parse events reliably.

#### Acceptance Criteria

1. THE Mesh_System SHALL emit the following webhook event types:
   - payment.authorized (intent authorized, execution starting)
   - payment.confirmed (payment finalized on-chain; vendors see binary "confirmed" regardless of internal evidence state)
   - payment.confirmed_late (payment finalized after timeout; includes supersedesEventTypes)
   - payment.expired (intent expired without confirmation; provisional until graceEndsAt)
   - payment.failed (intent failed after retries; provisional until graceEndsAt)
   - payment.evidence_available (evidence retrieved for previously pending intent; optional, vendors may ignore)
2. ALL webhook payloads SHALL include: intentId, vendorOrderId, status, timestamp, isProvisionalTerminal (true only for EXPIRED/FAILED before graceEndsAt), graceEndsAt (for EXPIRED/FAILED), finality field for confirmed states ("finalized")
3. WHEN emitting payment.confirmed or payment.confirmed_late, THE Mesh_System SHALL include signature and evidencePending field; vendors SHOULD treat evidencePending=true the same as evidencePending=false for fulfillment purposes (binary signal: confirmed means confirmed)
4. CONFIRMED_PENDING_EVIDENCE is an internal state; externally, vendors always see payment.confirmed with evidencePending=true; vendors want binary signals and should not block fulfillment on evidence availability
5. THE Mesh_System SHALL use "at least once" delivery semantics; vendors MUST handle duplicate events using Mesh-Idempotency-Key header
6. WHEN a vendor requests replay via POST /v1/webhooks/replay, THE Mesh_System SHALL re-emit events for the specified intentId (max 7 days old); after 7 days, vendors MUST use bulk reconciliation or status endpoint
7. THE Mesh_System SHALL authenticate replay requests using vendor API credentials
8. Vendors MUST treat payment.confirmed_late as final and MUST override any prior provisional terminal state for the same intentId
9. Vendors MUST NOT "lock" an order outcome solely on payment.expired/payment.failed until graceEndsAt OR until they query final status via GET /v1/payment_intents/{id}
10. Vendors SHOULD persist webhook events on their side; replay is operationally limited and status endpoint is the source of truth
11. GET /v1/payment_intents/{id} is the source of truth for final status; webhook events are notifications and may be delayed, duplicated, or superseded
12. THE Mesh_System SHALL expose GET /v1/payment_intents for bulk reconciliation with query parameters: vendorOrderId (exact match), createdAfter (ISO8601), createdBefore (ISO8601), status (filter), limit (max 100), cursor (pagination)


### Requirement 32: Secret Redaction in Logs

**User Story:** As a security engineer, I want sensitive data redacted from logs, so that credential leaks don't occur through logging infrastructure.

#### Acceptance Criteria

1. THE Mesh_System SHALL treat the following as secrets and redact from all logs: session tokens, OTPs, recovery codes, API keys, webhook secrets
2. THE Mesh_System SHALL NOT log raw email addresses; only hashed identifiers
3. WHEN logging authentication events, THE Mesh_System SHALL log success/failure status and user identifier hash, not credentials
4. THE Mesh_System SHALL configure log aggregation to reject payloads containing known secret patterns

### Requirement 33: Unmatched Transfer Support Policy

**User Story:** As a support operator, I want a defined process for unmatched transfers, so that users with wrong-amount payments have a clear path.

#### Acceptance Criteria

1. THE Mesh_System SHALL NOT automatically mark intents as paid when transfer amounts don't match
2. THE Mesh_System SHALL provide a support-only reconciliation report showing unmatched transfers by vendor and time window
3. Support-only reconciliation report MUST include: vendorId, destination ATA, signature, amount, memo (if present), blockTime/slot, firstObservedAt, matching status (matched/unmatched/rejected_reason), and associated intentId if matched
4. Report retention window: at least 7 days searchable (even if full logs retained longer)
5. WHEN a user contacts support about an unmatched payment, THE Mesh_System SHALL provide transaction evidence (signature, amount, destination, timestamp)
6. THE Mesh_System SHALL direct users to contact the vendor for resolution of amount mismatches
7. THE Mesh_System SHALL maintain templated support responses for unmatched transfer scenarios
8. Customer-facing error messages and support pages SHALL route users to: (1) contact vendor first for order/fulfillment issues, (2) Mesh support only for technical payment failures; this boundary reduces support load and sets correct expectations
9. Operational acknowledgment: unmatched transfers will require manual intervention regardless of tooling quality; expect customer complaints, vendor blame-shifting, and case-by-case resolution; this is unavoidable in a non-custodial system where Mesh cannot move funds

### Requirement 34: Confirmation Evidence Completeness

**User Story:** As a settlement authority, I want confirmation to require retrievable transaction details, so that evidence is always available.

#### Acceptance Criteria

1. WHEN a matching ChainEvent indicates finalized success, THE Mesh_System SHALL attempt to retrieve evidence via getTransaction(signature, {encoding: "jsonParsed", commitment: "finalized", maxSupportedTransactionVersion: 0})
2. IF evidence is retrieved successfully (non-null response with slot, blockTime, meta.fee, meta.err, parsed transfer), THE Mesh_System SHALL transition to CONFIRMED and store evidence
3. IF finalized success is reported but evidence retrieval fails after 30 seconds of retries, THE Mesh_System SHALL transition to CONFIRMED_PENDING_EVIDENCE (not EXPIRED); this state indicates payment is final but evidence is temporarily unavailable
4. CONFIRMED_PENDING_EVIDENCE SHALL emit webhook "payment.confirmed" with evidencePending=true; vendors SHOULD treat as confirmed for fulfillment
5. THE Mesh_System SHALL continue attempting evidence retrieval for CONFIRMED_PENDING_EVIDENCE intents in background (up to 1 hour); upon success, update stored evidence and emit "payment.evidence_available" webhook
6. IF evidence remains unavailable after 1 hour, THE Mesh_System SHALL log for manual review but intent remains CONFIRMED_PENDING_EVIDENCE (payment is still final)
7. THE Mesh_System SHALL store transaction signature, slot, block time, and fee as confirmation evidence when available
8. WHEN a vendor queries a CONFIRMED or CONFIRMED_PENDING_EVIDENCE intent, THE Mesh_System SHALL return stored evidence if available, or evidencePending=true if not
9. For any candidate match, Mesh SHALL treat memo + transfer details as authoritative ONLY if confirmed via getTransaction(jsonParsed, finalized); provider-parsed memo from ChainEvent may be used only as a hint to shortlist candidates, not for final matching


### Requirement 35: Vendor Integration Pattern (POC)

**User Story:** As a vendor developer, I want a clear integration pattern, so that I can embed Mesh checkout consistently.

#### Acceptance Criteria

1. THE Mesh_System SHALL support a "redirect to hosted checkout" pattern for POC
2. WHEN a vendor creates an intent, THE Mesh_System SHALL return a checkout_url containing an opaque checkoutSessionId (random, one-time use)
3. checkoutSessionId TTL MUST be <= 10 minutes AND MUST be <= intent.authorizationDeadline - now
4. THE checkoutSessionId SHALL NOT be a JWT; it is an opaque identifier exchanged server-side for session establishment
5. WHEN the hosted checkout page loads, THE Mesh_System SHALL exchange checkoutSessionId for intent details and establish an HttpOnly session cookie
6. WHEN checkout completes (success or failure), THE Mesh_System SHALL redirect the user to the vendor's configured return_url with status and intentId
7. THE Mesh_System SHALL NOT support embedded iframe or SDK patterns in v1.0
8. Hosted checkout UI MUST NOT include medical claims, dosing guidance, health outcomes, or therapeutic language; vendor product pages are out of scope but Mesh-hosted surfaces must remain neutral payment UI only

### Requirement 35A: Hosted Checkout UI States (Funding Lag Tolerance)

**User Story:** As a user who needs to fund my wallet mid-checkout, I want clear UI guidance without false hope, so that I understand exactly what to do and when to retry.

#### Acceptance Criteria

1. THE hosted checkout UI SHALL support a "waiting for funds" display state (UI-only, not a backend state machine state)
2. WHEN insufficient_funds_prefund_required is returned, THE hosted checkout UI SHALL display:
   - Clear message: "Waiting for funds — click Refresh after you've completed your transfer"
   - The user's deposit address (derivedUsdcAta) with copy button
   - The funding checklist from Req 43.8
   - The warnings from Req 43.9
   - The failure mode warnings from Req 43.10
   - A "Refresh Balance" button (calls /v1/checkout/refresh)
   - Current balance and required amount
3. THE hosted checkout UI SHALL NOT auto-refresh, poll, or watch for deposits per the No Monitoring Invariant (see Non-Custodial Funding Disclaimer); refresh is explicitly user-driven
4. WHEN the user clicks "Refresh Balance", THE UI SHALL:
   - Call POST /v1/checkout/refresh
   - Display a loading state during the request (brief, not implying background work)
   - If sufficient=true: transition to the authorization step
   - If sufficient=false: update currentBalance display and show "Still waiting for funds" with recommendedWaitSeconds hint
5. THE UI SHALL respect the rate limit (1 refresh per 3 seconds) and disable the refresh button during cooldown
6. THE UI SHALL display a countdown or "Try again in X seconds" message if the user attempts to refresh too quickly
7. THE UI SHALL NOT display progress bars, spinners, or language implying background monitoring (see No Monitoring Invariant)
8. THE UI copy SHALL explicitly state: "Mesh does not monitor your wallet. You must click Refresh after your transfer confirms on Solana."
9. THE UI SHALL display session expiry countdown and warn users if time is running low (< 2 minutes remaining)
10. IF session expires while waiting for funds, THE UI SHALL display: "Session expired. Please start a new checkout." with link back to vendor
11. This requirement defines the canonical UI behavior for insufficient funds; Requirement 43 defines the backend behavior; the No Monitoring Invariant in the Non-Custodial Funding Disclaimer is the authoritative statement

### Requirement 36: MPC Provider Assumptions

**User Story:** As a security architect, I want explicit MPC custody assumptions, so that we don't accidentally become custodial.

#### Acceptance Criteria

1. THE Mesh_System SHALL use a third-party MPC provider (e.g., Privy, Web3Auth, Turnkey) for wallet creation and signing
2. THE MPC provider SHALL ensure Mesh cannot sign transactions without user authentication (email OTP or passkey)
3. THE Mesh_System SHALL require the MPC provider to provide attestation of their custody model during integration
4. MPC provider integration MUST support policy-bound signing or equivalent server-side gating
5. WHEN a user authenticates, THE MPC provider SHALL release signing capability for the authorized transaction only
6. IF the MPC provider is compromised, THE Mesh_System assumes attacker cannot sign without user authentication factor
7. THE Mesh_System SHALL document that device loss without recovery options results in inaccessible wallet (funds remain on-chain)

### Requirement 37: Transaction Matching Rules (Provider-Agnostic)

**User Story:** As an observer developer, I want precise matching rules independent of discovery mechanism, so that transaction matching is deterministic regardless of how transactions are discovered.

#### Acceptance Criteria

1. THE Observer SHALL define the matching window using time as primary (slot as advisory):
   - match_window_start_time = intent.createdAt - 60 seconds
   - match_window_end_time = intent.maxFinalDeadline + grace_window (5 minutes) + 60 seconds
   - For EXPIRED/FAILED intents: match_window_end uses graceEndsAt + 60 seconds
   - Slot-based window (advisory, for logging/debugging): createdSlot - 150 to createdSlot + 1612
2. WHEN a ChainEvent's blockTime falls within the time-based matching window AND matches (source token account, destination token account, exact amount), THE Observer SHALL consider it a candidate match; source token account must equal intent.senderSplTokenAccount
3. Slot is advisory for v1.0: if blockTime is within window but slot is outside advisory range, log "slot_outside_advisory_range" but still consider as candidate; this allows tightening later without breaking v1.0
4. IF blockTime is unavailable, THE Observer MAY use firstObservedAt ONLY IF: (a) the indexed source is healthy, AND (b) firstObservedAt is within 2 minutes of now; otherwise treat as "unverifiable_timing" and flag for manual reconciliation
5. THE Observer SHALL NOT match transactions outside the time-based window
6. For v1.0, THE Observer SHALL require exactly one SPL Token Program Transfer or TransferChecked instruction in the transaction that matches (source, destination, amount); if zero or multiple matching transfers exist, treat as non-match and log "ambiguous_transfer" or "no_matching_transfer"
7. IF getTransaction is unavailable for a candidate signature, THE Observer SHALL retry for up to 10 seconds; if still unavailable, treat as "candidate_unverifiable" and continue to next candidate
8. Matching rules operate on normalized ChainEvent objects (Req 37B) and are independent of the ObserverSource (Req 37A) that produced them
9. A transaction SHALL NOT be considered a final match unless: (a) getTransaction confirms exactly one matching SPL Token transfer instruction, AND (b) memo extracted from getTransaction equals intent.memo; if memo is absent in tx, it is a non-match; provider-parsed memo from ChainEvent is only a hint for candidate shortlisting

### Requirement 37A: Observer Source Abstraction

**User Story:** As a system architect, I want the Observer to abstract over multiple transaction discovery mechanisms, so that we can switch between providers without changing matching logic.

#### Acceptance Criteria

1. THE Observer SHALL define an ObserverSource interface with the following contract:
   - subscribe(destinationAta: string, callback: (events: ChainEvent[]) => void): Subscription
   - getHealth(): SourceHealth (healthy, degraded, unavailable)
   - getPriority(): number (lower = higher priority)
2. THE Observer SHALL support multiple ObserverSource implementations: WebhookObserverSource (primary), RpcPollingObserverSource (fallback)
3. THE Observer SHALL route transaction discovery to the highest-priority healthy source
4. WHEN the primary source becomes unavailable or degraded, THE Observer SHALL automatically failover to the next healthy source with a 5-second delay to prevent flapping
5. THE Observer SHALL normalize all discovered transactions into ChainEvent objects (Req 37B) before passing to the matching engine
6. THE matching engine SHALL be provider-agnostic and operate only on normalized ChainEvent objects
7. THE Observer SHALL emit metrics for source health, failover events, and discovery latency per source
8. THE Observer SHALL expose a method isAnyIndexedSourceHealthy(): boolean that MUST be checked before any RPC discovery call; this is the enforcement point for the Observer Source Invariant
9. Any code path that calls getSignaturesForAddress MUST first verify isAnyIndexedSourceHealthy() returns false; violations MUST throw an error and log as critical

### Requirement 37B: Normalized Chain Event Schema

**User Story:** As an observer developer, I want a canonical chain event format, so that matching logic is decoupled from discovery providers.

#### Acceptance Criteria

1. THE Observer SHALL normalize all discovered transactions into ChainEvent objects with the following schema:
   - provider: string (source identifier, e.g., "helius_webhook", "rpc_polling")
   - signature: string (transaction signature)
   - slot: number
   - blockTime: number | null (Unix timestamp)
   - success: boolean (meta.err == null)
   - parsedTransfers: ParsedTransfer[] (array of token transfers in the transaction)
   - firstObservedAt: number (Unix timestamp when Mesh first saw this event)
   - raw: object (provider-specific raw payload for debugging)
2. Each ParsedTransfer SHALL contain:
   - source: string (source token account)
   - destination: string (destination token account)
   - amount: string (base units as string to avoid precision loss)
   - mint: string (token mint address)
   - decimals: number
   - memo: string | null
3. THE Observer SHALL deduplicate ChainEvents by signature across all sources
4. WHEN the same signature is received from multiple sources, THE Observer SHALL use the earliest firstObservedAt and merge any additional data
5. THE Observer SHALL validate ChainEvent schema before passing to matching engine; malformed events SHALL be logged and discarded

### Requirement 37C: RPC Polling Fallback (Non-Primary)

**User Story:** As a reliability engineer, I want RPC polling as an explicit fallback mechanism, so that transaction discovery continues when primary sources are unavailable.

#### Acceptance Criteria

1. THE RpcPollingObserverSource SHALL be configured as a fallback source with lower priority than webhook/stream sources
2. WHEN activated as fallback, THE RpcPollingObserverSource SHALL poll getSignaturesForAddress(destinationSplTokenAccount) every 2 seconds
3. THE RpcPollingObserverSource SHALL persist the newest observed signature per destination ATA (per RPC provider) and use the "before" parameter to page backwards until it reaches the prior cursor or match_window_start coverage
4. THE RpcPollingObserverSource MUST cap pagination to 10 pages per poll; if window coverage is not reached, it MUST backoff polling interval to 5 seconds and record metric observer_window_incomplete
5. IF observer_window_incomplete is triggered during fallback, Mesh MAY delay confirmation webhooks; vendors must poll via status endpoint for reconciliation
6. POC constraint during fallback: vendors MUST use a dedicated USDC ATA per vendor integration and keep inbound transfer volume to ≤100 tx/min per destination ATA; this limit applies only during RPC polling fallback
7. THE RpcPollingObserverSource SHALL emit metrics for poll latency, pages fetched, and window coverage
8. WHEN primary sources recover, THE Observer SHALL automatically switch back and stop polling within 30 seconds
9. THE RpcPollingObserverSource MUST automatically disable itself after 15 minutes of continuous operation and surface an operational alert (metric: observer_fallback_timeout, severity: critical); fallback polling is not intended for sustained operation
10. IF fallback timeout is reached, THE Observer SHALL continue attempting to restore primary sources; intents in CONFIRMING state SHALL remain in that state until primary recovers or state timeout per Req 19
11. Fallback mode is a degraded operational state; THE Mesh_System SHALL emit metric observer_in_fallback_mode continuously while fallback is active; operations MUST treat sustained fallback (>5 minutes) as an incident requiring investigation
12. THE RpcPollingObserverSource MUST NOT be used as a "safety net" alongside healthy indexed sources; it is mutually exclusive with primary sources per the Observer Source Invariant

### Requirement 37D: Webhook/Stream Observer Source (Primary)

**User Story:** As a system architect, I want webhook-based transaction discovery as the primary mechanism, so that we receive real-time notifications without polling overhead.

#### Acceptance Criteria

1. THE WebhookObserverSource SHALL be configured as the primary source with highest priority
2. THE WebhookObserverSource SHALL receive transaction notifications from indexed event providers (e.g., Helius, Triton, QuickNode Streams)
3. WHEN a webhook is received, THE WebhookObserverSource SHALL:
   - Verify webhook signature/authentication per provider requirements
   - Parse the provider-specific payload
   - Normalize into ChainEvent format (Req 37B)
   - Invoke the registered callback with the normalized event
4. THE WebhookObserverSource SHALL track provider health per-provider per-destination-ATA based on:
   - Webhook delivery latency (degraded if >30s behind expected)
   - Missing expected confirmations for known broadcasts (degraded only after N consecutive misses per criteria 5)
   - Provider status page / health endpoint (if available)
5. Health state transitions SHALL use hysteresis to prevent thrashing:
   - Degrade only after 3 consecutive failures (missed known broadcasts or latency violations)
   - Recover only after 5 consecutive successes (timely delivery of expected events)
   - Health tracking is per-provider per-destination-ATA
   - Health state changes MUST be logged with reason and metrics emitted
6. IF the WebhookObserverSource detects degradation, THE Observer SHALL activate fallback sources per Req 37A; fallback activation MUST NOT be instantaneous—wait 5 seconds after degradation detection to avoid flapping
7. THE WebhookObserverSource SHALL support multiple webhook providers for redundancy
8. THE Mesh_System SHALL register webhook subscriptions for all active vendor destination ATAs with the configured provider(s)
9. WHEN a vendor is onboarded, THE Mesh_System SHALL register their destination ATA with webhook providers; when offboarded, subscriptions SHALL be removed
10. POC constraint: Mesh v1.0 assumes ≤100 vendor destination ATAs per provider account; multi-ATA aggregation strategies (program-level subscriptions, account indexing) are out of scope for v1.0; exceeding this limit requires architectural review
11. WebhookObserverSource SHALL track intent-level observation SLA for Mesh-broadcast signatures: if Mesh has a KnownSignature for an intent and no ChainEvent referencing that signature is received within 60 seconds, this counts as a "miss" for hysteresis tracking (criteria 5); after 3 consecutive misses for the same destination ATA, source health MUST move to degraded

### Requirement 38: User Endpoint Idempotency

**User Story:** As a frontend developer, I want idempotent user endpoints, so that double-taps and retries don't cause errors.

#### Acceptance Criteria

1. WHEN /v1/checkout/authorize is called for an already-AUTHORIZED intent, THE Mesh_System SHALL return success with the existing authorization (idempotent)
2. THE Mesh_System SHALL key user endpoint idempotency on (intentId, userId)
3. WHEN /v1/checkout/auth is called for an already-authenticated checkout session, THE Mesh_System SHALL return success and keep the existing cookie session (idempotent)
4. THE Mesh_System SHALL NOT create duplicate authorization artifacts for the same (intentId, userId)

### Requirement 39: Fee Budget and Abuse Controls

**User Story:** As a platform operator, I want fee budget controls, so that abuse doesn't drain operational funds.

#### Acceptance Criteria

1. THE Mesh_System SHALL maintain a SOL fee wallet for paying transaction fees
2. THE Mesh_System SHALL enforce per-vendor daily fee budget (default: 1 SOL/day for POC)
3. THE Mesh_System SHALL enforce per-user rate limits: max 10 authorizations per hour, max 50 per day
4. IF a vendor exceeds their daily fee budget, THEN THE Mesh_System SHALL reject new intent executions with error "fee_budget_exceeded"
5. IF a user exceeds rate limits, THEN THE Mesh_System SHALL reject authorization with error "rate_limit_exceeded"
6. THE Mesh_System SHALL alert operations when fee wallet balance falls below 10 SOL
7. Minimum amountUsdc is enforced per Req 1.7 (≥$5 USDC) to prevent dust-payment fee drain
8. Post-POC: vendor-funded fee model (vendor deposits SOL or pays per-transaction fee) is planned to eliminate Mesh fee exposure; for POC, Mesh absorbs fees within budget limits
9. THE Mesh_System SHALL enforce per-vendor max concurrent in-flight intents limit (default 50) across AUTHORIZED/BROADCASTING/CONFIRMING states
10. IF vendor in-flight limit is exceeded, THE Mesh_System SHALL reject new authorizations with error "vendor_inflight_limit_exceeded"
11. THE Mesh_System SHALL enforce per-user min time between authorizations (cooldown) default 3 seconds; if violated, reject with error "authorization_cooldown"

### Requirement 40: Post-Grace-Window Behavior

**User Story:** As a support operator, I want explicit post-grace-window behavior, so that expectations are clear.

#### Acceptance Criteria

1. WHEN the grace window (5 minutes) expires after EXPIRED or FAILED, THE Mesh_System SHALL stop observing for that intent
2. THE Mesh_System SHALL NOT update intent status after the grace window ends
3. IF a transaction matching an expired-past-grace intent is later discovered (manual audit), THE Mesh_System SHALL log it but take no automatic action
4. THE Mesh_System SHALL document to vendors and users that late payments beyond the grace window require manual reconciliation

### Requirement 41: RPC Provider Disagreement Handling

**User Story:** As a reliability engineer, I want explicit RPC disagreement handling, so that confirmation is deterministic.

#### Acceptance Criteria

1. WHEN using indexed sources (primary), finality is determined by the ChainEvent.success field; RPC provider disagreement does not apply
2. WHEN in fallback polling mode, THE Mesh_System SHALL query the primary RPC provider first
3. IF the primary provider reports finalized during fallback, THE Mesh_System SHALL proceed to verify getTransaction is retrievable per Req 34
4. IF providers report different commitment levels during fallback, THE Mesh_System SHALL ignore lower commitments and continue polling until finalized or timeout
5. THE Mesh_System SHALL NOT implement quorum-based confirmation for POC; single-source finalized (indexed or RPC) is sufficient
6. IF no confirmation is received within the CONFIRMING timeout (from any source), THE Mesh_System SHALL transition to EXPIRED


### Requirement 42: Webhook Secret Rotation Policy

**User Story:** As a vendor, I want to understand webhook secret rotation, so that I can maintain secure integrations.

#### Acceptance Criteria

1. THE Mesh_System SHALL issue a separate webhook secret distinct from the API key during vendor onboarding
2. WHEN a vendor rotates their API key, THE Mesh_System SHALL NOT automatically rotate the webhook secret
3. THE Mesh_System SHALL provide a manual webhook secret rotation endpoint for vendors
4. WHEN a webhook secret is rotated, THE Mesh_System SHALL support both old and new secrets for a 24-hour grace period
5. THE Mesh_System SHALL document that API key rotation and webhook secret rotation are independent operations

### Requirement 43: Prefund Mode (Product Invariant)

**User Story:** As Mesh, we operate in Prefunded-Only Mode where users must have USDC on Solana before paying, so checkout is deterministic and Mesh never handles funding flows.

#### Acceptance Criteria

1. Mesh v1.0 SHALL operate in Prefunded-Only Mode; this is a core product assumption, not just a technical constraint
2. Checkout SHALL never imply instant funding, in-checkout funding, or "pay now, fund later" flows
3. Any UI copy MUST explicitly communicate: "You must have USDC on Solana before paying"
4. Checkout MAY start for authenticated users regardless of balance, but authorization and execution SHALL be blocked until the user's USDC balance in their derived ATA is ≥ amountUsdc, confirmed via /v1/checkout/start or /v1/checkout/refresh
5. The prefund hard gate applies to authorization and execution, not to session creation or UI rendering; users may view the checkout UI and funding instructions even with zero balance
6. IF balance is insufficient at /v1/checkout/start or /v1/checkout/refresh (after user authentication), THEN Mesh SHALL block the "Authorize Payment" action and return insufficient_funds_prefund_required along with a funding instruction bundle (see criteria 7-10); this response MUST only be returned after authentication to avoid leaking account existence
7. WHEN returning insufficient_funds_prefund_required, Mesh SHALL include depositInfo:
   - address: user's derived USDC ATA
   - network: "Solana mainnet-beta" (or "devnet" for testing)
   - cluster: "mainnet-beta" or "devnet"
   - token: "USDC"
   - expectedTokenSymbol: "USDC"
   - mint: USDC_MINT address for the cluster
   - tokenDecimals: 6
8. WHEN returning insufficient_funds_prefund_required, Mesh SHALL include fundingChecklist (generic, not branded):
   - "1. Buy USDC on any exchange that supports Solana withdrawals"
   - "2. Withdraw USDC to Solana network (not Ethereum, Polygon, or Base)"
   - "3. Paste your deposit address: {derivedUsdcAta}"
   - "4. Wait for confirmation (typically 1-2 minutes)"
9. WHEN returning insufficient_funds_prefund_required, Mesh SHALL include warnings:
   - "Do not send on Ethereum, Polygon, Base, or other networks. Wrong network transfers may be unrecoverable."
   - "Do NOT use USDT. Only USDC is accepted."
   - "If your exchange shows ERC-20 or Ethereum anywhere, stop and verify you selected Solana network."
   - "If your exchange does not support USDC withdrawals on Solana, use a different exchange."
   - "Mesh cannot recover misdirected funds."
10. WHEN returning insufficient_funds_prefund_required, Mesh SHALL include failureModeWarnings:
   - wrongToken: "USDT, SOL, or other tokens will not be recognized"
   - wrongNetwork: "ERC-20, Polygon, Base, Arbitrum transfers are not recoverable"
   - exchangeHold: "Some exchanges hold withdrawals for 24-72 hours; check your exchange's policies"
11. Vendors SHALL be informed (documentation + integration guide) that Mesh requires users to pre-fund before attempting checkout
12. Allowed: balance read at /v1/checkout/start and /v1/checkout/refresh to enforce the gate
13. Not allowed: polling, watching inbound transfers, confirmation tracking, auto-refresh, or any form of deposit monitoring
14. Mesh SHALL NOT re-check user balance except via explicit /v1/checkout/start or /v1/checkout/refresh; insufficient funds discovered during execution SHALL result in FAILED with reason "insufficient_funds_at_execution" (non-late-confirmable per Req 12.7)
15. Users MAY fund their wallet and click Refresh to re-check balance; Mesh will re-evaluate balance only via /v1/checkout/refresh (same session) or a new /v1/checkout/start call
16. For canonical UI behavior when balance is insufficient, see Requirement 35A (Hosted Checkout UI States)

### Requirement 44: User Account Bootstrap (Separate from Checkout)

**User Story:** As a new user, I want to create my Mesh account and get my deposit address before attempting checkout, so that I can fund my wallet externally.

#### Acceptance Criteria

1. Mesh SHALL expose POST /v1/account/bootstrap that:
   - Starts email/passkey challenge and returns challengeId (if unauthenticated)
   - On successful verification: creates MPC wallet if user is new
   - Ensures user's USDC ATA exists via Associated Token Account Program (creates if missing; Mesh is payer for account creation instruction)
   - Returns deposit info (userWalletPubkey, derivedUsdcAta, chain, token, cluster, ataExists)
2. This endpoint is NOT checkout and does NOT create intents
3. Bootstrap is idempotent: if user already has MPC wallet, bootstrap SHALL NOT create a new one; it SHALL ensure the ATA exists subject to budgets and return deposit info
4. ATA creation during bootstrap SHALL be rate-limited:
   - Per verified user identity (hashed): max 1 wallet + 1 ATA creation attempt per 24h
   - Per IP: max 10 per hour (secondary signal)
   - Global SOL budget cap: 1 SOL/day with alerting at 0.5 SOL
5. IF ATA creation budget is exceeded, THEN bootstrap SHALL succeed but return ata_not_created flag and instruct user to create ATA externally
6. THE Mesh_System SHALL require email verification or passkey challenge completion before creating MPC wallet
7. THE Mesh_System SHALL NOT observe inbound funding after bootstrap; user is responsible for external transfers
8. IF Mesh creates the ATA, response SHOULD include ataCreationSignature and ataCreatedAt; ATA authority is the user wallet pubkey at creation and Mesh never becomes authority

### Requirement 45: Deposit Info Endpoint (Authenticated)

**User Story:** As an existing user, I want to see my wallet's USDC deposit address so I can add more funds.

#### Acceptance Criteria

1. Mesh SHALL expose GET /v1/wallet/deposit_info (authenticated user) returning: userWalletPubkey, derivedUsdcAta, chain (Solana), token (USDC), cluster (devnet/mainnet), ataExists (boolean)
2. This endpoint MUST NOT create accounts, initiate funding, or track deposits
3. IF ataExists is false, THE Mesh_System SHALL include a link/instruction to POST /v1/account/bootstrap to create the ATA
4. UI MUST warn users: "Wrong chain or token transfers may be unrecoverable. Mesh cannot recover misdirected funds."
5. THE Mesh_System SHALL require user authentication (MPC wallet exists) before returning deposit info


### Requirement 46: Webhook Signing Headers

**User Story:** As a vendor developer, I want standardized webhook signing headers, so that I can verify webhook authenticity consistently.

#### Acceptance Criteria

1. WHEN sending a webhook, THE Mesh_System SHALL include the following headers:
   - Mesh-Signature: t={unix_timestamp},v1={hmac_sha256_hex}
   - Mesh-Event-Id: {unique_event_id_per_delivery_attempt}
   - Mesh-Idempotency-Key: {intentId}_{eventType}
2. THE HMAC signature SHALL be computed as: HMAC-SHA256(webhook_secret, "{timestamp}.{raw_body}")
3. THE Mesh_System SHALL use the raw request body (not parsed JSON) for signature computation
4. Vendors SHALL verify signatures by recomputing HMAC and comparing to v1 value
5. Vendors SHALL reject webhooks where timestamp is older than 5 minutes (replay protection); vendors SHOULD validate against HTTP receipt time, not downstream processing time
6. Vendors SHALL deduplicate using Mesh-Idempotency-Key header

### Requirement 47: Destination Address Validation

**User Story:** As a platform operator, I want explicit destination address validation, so that payments cannot be misdirected.

#### Acceptance Criteria

1. THE destinationSplTokenAccount field SHALL be a valid SPL token account address (not a wallet owner pubkey)
2. WHEN validating destination, THE Mesh_System SHALL fetch the token account from chain and verify:
   - Account exists and is initialized
   - Account mint equals USDC_MINT for the configured cluster
   - Token account authority (owner field in token account data) matches the vendor's verified wallet pubkey
3. THE Mesh_System SHALL derive the expected ATA from vendor's verified pubkey and USDC_MINT and reject if destination does not match
4. IF destination validation fails, THEN THE Mesh_System SHALL reject intent creation with specific error (account_not_found, mint_mismatch, authority_mismatch, not_ata)

### Requirement 48: Vendor Webhook URL Validation and SSRF Protections

**User Story:** As a security engineer, I want webhook URLs validated against SSRF attacks, so that internal infrastructure is protected.

#### Acceptance Criteria

1. Webhook URLs MUST be https://
2. Mesh MUST reject webhook URLs that resolve to loopback, link-local, private RFC1918, multicast, or metadata/service-network ranges
3. Mesh MUST prevent DNS rebinding by resolving and pinning destination IP(s) at registration time and rejecting changes to disallowed ranges on delivery
4. Mesh MUST enforce strict timeouts (10 second max) and response size limits (1MB max)
5. Webhook delivery client MUST NOT follow redirects (3xx) in v1.0
6. Webhook delivery MUST use an egress network policy that prevents access to internal infrastructure

### Requirement 49: Known-Signature RPC Safety Net

**User Story:** As a reliability engineer, I want a narrow RPC verification path for transactions Mesh already broadcast, so I can avoid false expiries when indexers drop events.

#### Acceptance Criteria

1. WHEN Mesh transitions BROADCASTING → CONFIRMING, it SHALL store knownSignature on the intent (the signature returned from sendTransaction)
2. While any indexed source is "healthy," Mesh SHALL NOT call getSignaturesForAddress for discovery (Observer Source Invariant preserved)
3. IF an intent is in CONFIRMING and knownSignature exists, and no indexed ChainEvent referencing that signature is observed within 60 seconds, Mesh MAY call: getSignatureStatuses([knownSignature]) OR getTransaction(knownSignature, finalized) for that signature only
4. IF RPC indicates finalized success and evidence is retrievable per Req 34, Mesh SHALL confirm via Req 34 and transition to CONFIRMED (or CONFIRMED_PENDING_EVIDENCE)
5. IF RPC indicates finalized failure (meta.err != null), Mesh SHALL transition to FAILED with reason "onchain_error"
6. This safety net MUST be rate-limited: max 1 RPC verification attempt per intent per 30 seconds, and max 100/min global
7. This safety net does NOT violate the Observer Source Invariant because:
   - It queries a specific known signature, not address-based discovery
   - It does not call getSignaturesForAddress
   - It is a verification path for a transaction Mesh already knows about, not a discovery mechanism
8. THE Mesh_System SHALL emit metric "known_signature_rpc_fallback" when this path is triggered for operational monitoring
9. IF this safety net triggers frequently (>10% of intents), it indicates indexer reliability issues and MUST trigger operational alert "indexer_reliability_degraded"
10. This safety net is complementary to, not a replacement for, healthy indexed sources; it exists only to catch indexer event drops for transactions Mesh already broadcast


## Observer Architecture Invariant

Mesh SHALL be architected around indexed event sources (webhooks or streams) as the primary transaction discovery mechanism. RPC polling is a fallback mechanism only. The Observer component abstracts over multiple discovery sources and normalizes chain events into a provider-agnostic format for matching.

**Observer Source Invariant:** The matching engine MUST NOT invoke RPC discovery methods (getSignaturesForAddress) when any healthy indexed ObserverSource is active. Polling-based discovery MAY ONLY run when all webhook/stream sources are unavailable or degraded. This invariant prevents accidental reversion to polling at scale.

**Clarification on RPC Usage:**
- getSignaturesForAddress: ONLY in fallback polling mode (Req 37C)
- getTransaction: Permitted for evidence retrieval (Req 34) and known-signature verification (Req 49)
- getSignatureStatuses: ONLY for known-signature safety net (Req 49) when Mesh already has a broadcast signature

The known-signature safety net (Req 49) does NOT violate this invariant because it queries a specific signature Mesh already broadcast, not address-based discovery. This is a narrow verification path, not a discovery mechanism.

**Invariant Enforcement:** Any code path that calls getSignaturesForAddress MUST first check ObserverSource health status. Violations MUST be logged as critical errors and trigger operational alerts.

## Non-Custodial Funding Disclaimer

Mesh does not provide fiat on-ramps, crypto on-ramps, custody, or deposit accounts. Mesh does not monitor inbound funding. Users must fund their wallet externally before initiating checkout. Mesh may create a user's USDC ATA during account bootstrap (Req 44) to reduce friction, but Mesh does not track inbound deposits and does not wait for deposits during checkout. The deposit info page shows the user's derived USDC ATA but is not tied to any checkout flow or intent.

**ATA Creation Invariant:** Mesh SHALL create user ATAs only during /v1/account/bootstrap. Checkout, authorization, execution, and observation paths MUST NOT create ATAs under any circumstance.

**Observer Scope Boundary:** The Observer monitors only vendor destination accounts for intent matching; Mesh does not monitor user ATAs for funding or deposits. This boundary is intentional and must not be expanded.

**Funding Latency Acknowledgment:** Mesh does not guarantee immediate usability after funding. Exchange withdrawal delays are outside Mesh control and may take minutes to hours. Users should verify funds have arrived on-chain before attempting checkout.

**No Monitoring Invariant:** Mesh does not monitor, watch, poll, or automatically detect user deposits. The only balance check mechanisms are: (1) /v1/checkout/start (initial check), (2) /v1/checkout/refresh (user-initiated). Any UI copy that implies background watching, live detection, or automatic updates violates this invariant.

## Provider Constraints and Portability

Prefund-only mode exists because crypto onramps have limited availability for certain vendor categories and introduce regulatory complexity, counterparty risk, and UX fragmentation that outweigh the benefits for v1.0.

Mesh must remain portable across:
- **MPC providers**: Privy, Web3Auth, Turnkey, or future alternatives
- **Indexer providers**: Helius, Triton, QuickNode, or future alternatives
- **RPC providers**: Any Solana RPC with standard API support

No requirement assumes permanent availability of any specific third party. Provider-specific features (e.g., Helius-specific webhook formats) must be abstracted behind provider-agnostic interfaces. If a provider is deplatformed or deprecated, Mesh must be able to migrate without architectural changes.

## Risk Model Summary

### User Error Risks

| Risk | Mitigation |
|------|------------|
| User not pre-funded | Authorization blocked with insufficient_funds_prefund_required; user sees funding instructions and can refresh after funding |
| User funds wrong address | Deposit info page shows user's USDC ATA with warnings; user responsible for external transfers |
| User funds wrong chain | Out of scope; explicit warnings in fundingChecklist and failureModeWarnings |
| User funds wrong token | Balance check verifies mint == USDC_MINT; explicit "Do NOT use USDT" warning |
| Compromised email/device | Single-use authorizations, short TTLs, MPC key share model |
| User tricked into wrong payment | Amount + destination locked at authorization |

### Vendor Integration Risks

| Risk | Mitigation |
|------|------------|
| Vendor fulfillment disputes | Contractual enforcement; Mesh provides tx evidence only |
| Vendor misconfigures destination | ATA derivation + on-chain verification (Req 22, 47) |
| Vendor attempts status override | No override hooks; CONFIRMED is final |
| Vendor reuses order IDs | (vendorId, vendorOrderId) uniqueness enforced |

### Operational Risks

| Risk | Mitigation |
|------|------------|
| Solana network issues | Graceful "pending" UI; status page; incident handling |
| RPC provider failure | 2+ providers with failover (Req 29) |
| MPC provider issues | Attacker cannot sign without user auth factor (Req 36) |
| Signing service issues | Isolated signing service; audit logs; rate limits |
| Mesh business continuity | Non-custodial model; user funds remain on-chain in user-controlled wallets |
| ATA creation abuse | Per-identity rate limits (1 wallet + 1 ATA per 24h), per-IP limits (10/hour), global SOL budget cap (1 SOL/day) with alerting (Req 44) |

### Blockchain Risks

| Risk | Mitigation |
|------|------------|
| Double spend | Solana finality; finalized commitment required |
| Temporary fork/rollback | Rare on Solana; finalized commitment mitigates |
| Transaction replay | Memo uniqueness; single-use authorization |

### UX Risks

| Risk | Mitigation |
|------|------------|
| Phishing attempts | Strict domain allow-listing; CSP + SRI |
| Fake success screens | Branded receipt URLs; vendor verification |
| Malicious embeds | Redirect-only pattern for POC (no iframe) |

---

## Appendix: Operational Policies (Non-Functional)

The following items are operational policies, not product requirements. They are documented here for completeness but are managed through internal policy documents, not the product specification.

### Legal Process Handling

When legal or regulatory requests for data are received, Mesh SHALL follow documented internal legal process requirements. This includes:
- Verification of request authenticity
- Scope limitation to requested data only
- Audit logging of all data disclosures
- Compliance with applicable jurisdiction requirements

This is an operational policy, not a product feature. The product provides audit logs and data export capabilities; the policy governs when and how they are used.

### Vendor Offboarding

When a vendor is offboarded (voluntary or involuntary), Mesh SHALL:
- Revoke API credentials immediately
- Remove webhook subscriptions
- Retain transaction logs per data retention policy
- Provide final reconciliation report if requested

### Incident Response

Mesh SHALL maintain incident response procedures for:
- RPC/indexer provider outages
- MPC provider issues
- Security incidents
- Data breaches

These procedures are documented in internal runbooks, not the product specification.
