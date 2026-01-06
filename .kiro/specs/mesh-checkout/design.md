# Design Document: Mesh Checkout System

## Overview

This document describes the technical design for Mesh, an orchestrated non-custodial crypto checkout platform for USDC payments on Solana. The design implements the requirements specified in `requirements.md`, focusing on deterministic settlement, non-custodial operation, and provider portability.

## Timestamp Convention (CRITICAL)

**All internal timestamps are milliseconds since Unix epoch (ms).**

- Solana `blockTime` from RPC is seconds → multiply by 1000 on ingestion
- All field names use `Ms` suffix to make unit explicit: `createdAtMs`, `blockTimeMs`, `firstObservedAtMs`
- Timeout durations in config are seconds, but enforcement uses `Date.now()` (ms) comparisons
- ChainEvent normalization MUST convert `blockTime` (sec) → `blockTimeMs` (ms) before any matching logic

```typescript
// CORRECT: Normalize on ingestion
function normalizeBlockTime(blockTimeSec: number | null): number | null {
  return blockTimeSec !== null ? blockTimeSec * 1000 : null;
}

// WRONG: Comparing mixed units
// if (event.blockTime >= intent.createdAt) // blockTime=sec, createdAt=ms → BROKEN
```

## Architecture

### System Context

```
┌─────────────┐     ┌─────────────────────────────────────────────────────────┐     ┌─────────────┐
│   Vendor    │────▶│                      Mesh Platform                       │◀────│    User     │
│   System    │◀────│                                                          │────▶│  (Browser)  │
└─────────────┘     └─────────────────────────────────────────────────────────┘     └─────────────┘
                                              │
                    ┌─────────────────────────┼─────────────────────────┐
                    ▼                         ▼                         ▼
            ┌───────────────┐         ┌───────────────┐         ┌───────────────┐
            │  MPC Provider │         │ Solana Chain  │         │    Indexer    │
            │ (Privy/etc)   │         │  (RPC nodes)  │         │ (Helius/etc)  │
            └───────────────┘         └───────────────┘         └───────────────┘
```

### Component Architecture

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                                 Mesh Platform                                    │
├─────────────────────────────────────────────────────────────────────────────────┤
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐                  │
│  │   Vendor API    │  │  Checkout API   │  │   Account API   │   API Layer     │
│  │  (REST + Auth)  │  │ (Cookie Session)│  │  (Bootstrap)    │                  │
│  └────────┬────────┘  └────────┬────────┘  └────────┬────────┘                  │
│           │                    │                    │                           │
├───────────┼────────────────────┼────────────────────┼───────────────────────────┤
│           ▼                    ▼                    ▼                           │
│  ┌─────────────────────────────────────────────────────────────────────┐        │
│  │                        Intent Manager                                │        │
│  │  • State machine enforcement (compare-and-swap)                     │        │
│  │  • Timeout tracking per state                                       │        │
│  │  • Audit log persistence                                            │        │
│  └─────────────────────────────────────────────────────────────────────┘        │
│           │                    │                    │                           │
│           ▼                    ▼                    ▼                           │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐                  │
│  │   Execution     │  │    Observer     │  │    Webhook      │   Core Services │
│  │    Engine       │  │    Service      │  │    Service      │                  │
│  └────────┬────────┘  └────────┬────────┘  └────────┬────────┘                  │
│           │                    │                    │                           │
├───────────┼────────────────────┼────────────────────┼───────────────────────────┤
│           ▼                    ▼                    ▼                           │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐                  │
│  │  MPC Adapter    │  │ Observer Source │  │  RPC Adapter    │   Provider      │
│  │  (Signing)      │  │   Abstraction   │  │  (Solana)       │   Adapters      │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

## Components and Interfaces

### 1. Intent Manager

The Intent Manager is the central coordinator for payment intent lifecycle.

```typescript
interface IntentManager {
  // Intent CRUD
  createIntent(request: CreateIntentRequest): Promise<PaymentIntent>;
  getIntent(intentId: string): Promise<PaymentIntent | null>;
  queryIntents(filters: IntentFilters): Promise<PaginatedIntents>;
  
  // State transitions (compare-and-swap)
  transitionState(
    intentId: string,
    expectedState: IntentState,
    newState: IntentState,
    metadata: TransitionMetadata
  ): Promise<TransitionResult>;
  
  // Timeout management
  checkTimeouts(): Promise<void>; // Called by scheduler
}

interface TransitionResult {
  success: boolean;
  intent: PaymentIntent;
  stale: boolean; // true if expectedState didn't match
}
```

**State Machine Enforcement:**
- All transitions use compare-and-swap on prior state
- Invalid transitions are rejected and logged
- Timestamps recorded for each state entry

### 2. Execution Engine

Handles transaction building, signing, and broadcast.

```typescript
interface ExecutionEngine {
  // Enqueue authorized intent for execution
  enqueueExecution(intentId: string): Promise<void>;
  
  // Process execution queue (called by worker)
  processQueue(): Promise<void>;
  
  // Build and broadcast transaction
  executeIntent(intent: PaymentIntent): Promise<ExecutionResult>;
}

interface ExecutionResult {
  success: boolean;
  signature?: string;
  error?: ExecutionError;
  retriesUsed: number;
}

// Transaction building
interface TransactionBuilder {
  buildTransferTransaction(params: TransferParams): Promise<VersionedTransaction>;
  rebuildWithFreshBlockhash(tx: VersionedTransaction): Promise<VersionedTransaction>;
}

interface TransferParams {
  senderAta: PublicKey;
  destinationAta: PublicKey;
  amount: bigint; // lamports (6 decimals for USDC)
  memo: string;
  feePayer: PublicKey;
}
```

**Retry Semantics (Req 16):**
- max_attempts: 4 (including initial)
- delay: 2s between attempts
- max_elapsed: 10s
- Reuse signed tx if blockhash valid, rebuild otherwise

**Broadcast Uncertainty Handling (CRITICAL):**

Without address discovery, Mesh can only confirm payments via:
1. Indexer reports the transaction (primary)
2. Known-signature safety net (if we have the signature)

If broadcast times out without returning a signature, we cannot discover the payment later.

```typescript
type BroadcastOutcome = 
  | { type: 'success'; signature: string }
  | { type: 'failure'; error: string; retryable: boolean }
  | { type: 'uncertain'; signedTx: VersionedTransaction; allSignatures: SignatureInfo[] };

// Store ALL signatures from the signed transaction, mapped to their signers
interface SignatureInfo {
  signature: string;      // base58 encoded
  signerPubkey: string;   // which key produced this signature
  signerRole: 'fee_payer' | 'authority' | 'other';
}

// Extract all signatures from signed transaction with their signers
function extractSignaturesFromSignedTx(
  signedTx: VersionedTransaction,
  intent: PaymentIntent
): SignatureInfo[] {
  const message = signedTx.message;
  const staticAccountKeys = message.staticAccountKeys;
  const signatures: SignatureInfo[] = [];
  
  // Signatures array corresponds to signers in account keys order
  // First N accounts where N = number of signatures are the signers
  for (let i = 0; i < signedTx.signatures.length; i++) {
    const sigBytes = signedTx.signatures[i];
    if (!sigBytes || sigBytes.every(b => b === 0)) {
      continue; // Empty signature slot
    }
    
    const signerPubkey = staticAccountKeys[i].toBase58();
    let signerRole: SignatureInfo['signerRole'] = 'other';
    
    if (signerPubkey === MESH_FEE_WALLET.toBase58()) {
      signerRole = 'fee_payer';
    } else if (signerPubkey === intent.userWalletPubkey) {
      signerRole = 'authority';
    }
    
    signatures.push({
      signature: bs58.encode(sigBytes),
      signerPubkey,
      signerRole,
    });
  }
  
  return signatures;
}

async function broadcastWithUncertaintyHandling(
  signedTx: VersionedTransaction,
  intent: PaymentIntent
): Promise<BroadcastOutcome> {
  // Extract ALL signatures before broadcast (we need these for safety net)
  const allSignatures = extractSignaturesFromSignedTx(signedTx, intent);
  
  // The "transaction signature" is conventionally the first signature (fee payer's)
  const primarySignature = allSignatures.find(s => s.signerRole === 'fee_payer')?.signature
    ?? allSignatures[0]?.signature;
  
  if (!primarySignature) {
    throw new Error('Signed transaction has no signatures');
  }
  
  try {
    const result = await rpc.sendTransaction(signedTx, {
      skipPreflight: false,
      preflightCommitment: 'processed',
      maxRetries: 0, // We handle retries ourselves
    });
    
    // RPC returned signature - verify it matches what we computed
    if (result !== primarySignature) {
      logger.warn('signature_mismatch_rpc_vs_computed', {
        intentId: intent.id,
        rpcSignature: result,
        computedSignature: primarySignature,
      });
      // Use RPC's signature as authoritative
    }
    
    return { type: 'success', signature: result };
    
  } catch (err) {
    if (isTimeoutError(err)) {
      // UNCERTAIN: RPC may have accepted the tx before timeout
      logger.warn('broadcast_timeout_uncertain', {
        intentId: intent.id,
        primarySignature,
        allSignatures: allSignatures.map(s => s.signature),
      });
      return { 
        type: 'uncertain', 
        signedTx,
        allSignatures,
      };
    }
    
    if (isRpcError(err)) {
      // Definite failure - RPC rejected
      return { 
        type: 'failure', 
        error: err.message,
        retryable: isRetryableRpcError(err),
      };
    }
    
    throw err;
  }
}

// Handle uncertain broadcast outcome - MUST use transitionWithFields for atomicity
async function handleUncertainBroadcast(
  outcome: Extract<BroadcastOutcome, { type: 'uncertain' }>,
  intent: PaymentIntent
): Promise<void> {
  const primarySignature = outcome.allSignatures.find(s => s.signerRole === 'fee_payer')?.signature
    ?? outcome.allSignatures[0]?.signature;
  
  if (primarySignature) {
    // Store signature AND transition atomically - prevents CONFIRMING with null signature
    const transitionOutcome = await intentMutator.transitionWithFields(
      intent.id,
      intent.version,
      'BROADCASTING',
      'CONFIRMING',
      { 
        knownSignature: primarySignature,
        knownSignatures: outcome.allSignatures, // Store all for debugging
        broadcastUncertain: true,
      },
      { broadcastUncertain: true }
    );
    
    switch (transitionOutcome.type) {
      case 'success':
        logger.info('uncertain_broadcast_to_confirming', {
          intentId: intent.id,
          signature: primarySignature,
        });
        break;
      case 'stale':
        // Another worker handled it - check current state
        logger.info('uncertain_broadcast_stale', {
          intentId: intent.id,
          currentStatus: transitionOutcome.currentIntent.status,
        });
        break;
      case 'rejected':
        logger.error('uncertain_broadcast_rejected', {
          intentId: intent.id,
          reason: transitionOutcome.reason,
        });
        break;
    }
  } else {
    // No signature at all - we're blind
    // Transition to FAILED but with special reason
    await intentMutator.transitionState(
      intent.id,
      intent.version,
      'BROADCASTING',
      'FAILED',
      { 
        failedReason: 'broadcast_uncertain_no_signature',
        // This is NOT late-confirmable without indexer
      }
    );
  }
}

// Invariant test: verify computed signature matches RPC on success
// Run this on a sample of successful broadcasts
async function verifySignatureComputation(
  signedTx: VersionedTransaction,
  rpcSignature: string,
  intent: PaymentIntent
): Promise<void> {
  const computed = extractSignaturesFromSignedTx(signedTx, intent);
  const primaryComputed = computed.find(s => s.signerRole === 'fee_payer')?.signature;
  
  if (primaryComputed !== rpcSignature) {
    logger.error('signature_computation_invariant_violation', {
      intentId: intent.id,
      rpcSignature,
      computedSignature: primaryComputed,
      allComputed: computed,
    });
    metrics.emit('signature_computation_mismatch', { intentId: intent.id });
  }
}
```

**Hard Requirement:** Execution MUST obtain a signature (or compute from signed tx) or Mesh cannot guarantee late confirmation. The known-signature safety net only works if we have a signature to check. When setting knownSignature, MUST use `transitionWithFields()` to atomically set it during state transition.

### 2.5. Signing Policy (Server-Side Validation)

**Critical:** Before any MPC signing request, the system MUST validate that the transaction exactly matches the intent. This is a hard boundary, not a comment.

```typescript
interface SigningPolicy {
  // Validate transaction message matches intent BEFORE requesting MPC signature
  // Returns error if ANY mismatch detected
  validateIntentToTransaction(
    intent: PaymentIntent,
    txMessage: TransactionMessage
  ): SigningPolicyResult;
}

interface SigningPolicyResult {
  valid: boolean;
  error?: SigningPolicyError;
}

type SigningPolicyError =
  | 'amount_mismatch'
  | 'destination_mismatch'
  | 'sender_mismatch'
  | 'memo_mismatch'
  | 'memo_missing'
  | 'memo_duplicate'
  | 'wrong_program'
  | 'wrong_instruction_type'
  | 'wrong_mint'
  | 'wrong_decimals'
  | 'wrong_authority'
  | 'wrong_fee_payer'              // Fee payer is not Mesh wallet
  | 'unsupported_token_program'    // Token-2022 or other non-standard program
  | 'authority_not_signer'         // Authority not marked as signer in account metas
  | 'extra_instructions'
  | 'too_many_compute_budget'
  | 'compute_budget_too_high'
  | 'multiple_transfers'
  | 'authorization_expired'
  | 'authorization_already_used'
  | 'intent_not_authorized';

// Strict instruction allowlist
const ALLOWED_PROGRAMS = new Set([
  TOKEN_PROGRAM_ID.toBase58(),
  MEMO_PROGRAM_ID.toBase58(),
  COMPUTE_BUDGET_PROGRAM_ID.toBase58(),
]);

// Explicitly supported token program (NOT Token-2022 for now)
const SUPPORTED_TOKEN_PROGRAM = TOKEN_PROGRAM_ID.toBase58();

// Compute budget limits (prevent fee griefing)
const MAX_COMPUTE_UNITS = 200_000;
const MAX_PRIORITY_FEE_LAMPORTS = 100_000; // 0.0001 SOL

// Implementation with strict validation
function validateIntentToTransaction(
  intent: PaymentIntent,
  txMessage: TransactionMessage
): SigningPolicyResult {
  // 0. Validate fee payer is Mesh wallet (CRITICAL)
  if (txMessage.payerKey.toBase58() !== MESH_FEE_WALLET.toBase58()) {
    logger.error('signing_policy_violation', {
      intentId: intent.id,
      error: 'wrong_fee_payer',
      expected: MESH_FEE_WALLET.toBase58(),
      actual: txMessage.payerKey.toBase58(),
    });
    return { valid: false, error: 'wrong_fee_payer' };
  }
  
  // 1. Intent must be in AUTHORIZED state
  if (intent.status !== 'AUTHORIZED') {
    return { valid: false, error: 'intent_not_authorized' };
  }
  
  // 2. Count and validate instruction types
  let transferCount = 0;
  let memoCount = 0;
  let computeBudgetCount = 0;
  let transferIx: ParsedTransferInstruction | null = null;
  let memoData: string | null = null;
  let tokenProgramUsed: string | null = null;
  
  for (const ix of txMessage.instructions) {
    const programId = ix.programId.toBase58();
    
    // Reject unknown programs
    if (!ALLOWED_PROGRAMS.has(programId)) {
      logger.error('signing_policy_violation', {
        intentId: intent.id,
        error: 'wrong_program',
        programId,
      });
      return { valid: false, error: 'wrong_program' };
    }
    
    if (programId === TOKEN_PROGRAM_ID.toBase58()) {
      // Verify it's the supported token program (not Token-2022)
      if (programId !== SUPPORTED_TOKEN_PROGRAM) {
        logger.error('signing_policy_violation', {
          intentId: intent.id,
          error: 'unsupported_token_program',
          expected: SUPPORTED_TOKEN_PROGRAM,
          actual: programId,
        });
        return { valid: false, error: 'unsupported_token_program' };
      }
      tokenProgramUsed = programId;
      
      // Must be TransferChecked (not Transfer) for mint/decimals verification
      if (!isTransferCheckedInstruction(ix)) {
        return { valid: false, error: 'wrong_instruction_type' };
      }
      transferCount++;
      transferIx = parseTransferCheckedInstruction(ix);
    } else if (programId === MEMO_PROGRAM_ID.toBase58()) {
      memoCount++;
      memoData = ix.data.toString('utf8');
    } else if (programId === COMPUTE_BUDGET_PROGRAM_ID.toBase58()) {
      computeBudgetCount++;
      // Validate compute budget limits
      const budgetResult = validateComputeBudget(ix);
      if (!budgetResult.valid) {
        return { valid: false, error: budgetResult.error };
      }
    }
  }
  
  // 3. Exactly one transfer instruction
  if (transferCount !== 1 || !transferIx) {
    logger.error('signing_policy_violation', {
      intentId: intent.id,
      error: 'multiple_transfers',
      transferCount,
    });
    return { valid: false, error: transferCount === 0 ? 'wrong_instruction_type' : 'multiple_transfers' };
  }
  
  // 4. Exactly one memo instruction
  if (memoCount === 0) {
    return { valid: false, error: 'memo_missing' };
  }
  if (memoCount > 1) {
    return { valid: false, error: 'memo_duplicate' };
  }
  
  // 5. Max 2 compute budget instructions (SetComputeUnitLimit + SetComputeUnitPrice)
  if (computeBudgetCount > 2) {
    return { valid: false, error: 'too_many_compute_budget' };
  }
  
  // 6. Verify mint is USDC
  if (transferIx.mint !== USDC_MINT) {
    logger.error('signing_policy_violation', {
      intentId: intent.id,
      error: 'wrong_mint',
      expected: USDC_MINT,
      actual: transferIx.mint,
    });
    return { valid: false, error: 'wrong_mint' };
  }
  
  // 7. Verify decimals is 6
  if (transferIx.decimals !== 6) {
    logger.error('signing_policy_violation', {
      intentId: intent.id,
      error: 'wrong_decimals',
      expected: 6,
      actual: transferIx.decimals,
    });
    return { valid: false, error: 'wrong_decimals' };
  }
  
  // 8. Exact amount match
  if (transferIx.amount !== intent.amountUsdc) {
    logger.error('signing_policy_violation', {
      intentId: intent.id,
      error: 'amount_mismatch',
      expected: intent.amountUsdc.toString(),
      actual: transferIx.amount.toString(),
    });
    return { valid: false, error: 'amount_mismatch' };
  }
  
  // 9. Exact destination match
  if (transferIx.destination !== intent.destinationSplTokenAccount) {
    logger.error('signing_policy_violation', {
      intentId: intent.id,
      error: 'destination_mismatch',
      expected: intent.destinationSplTokenAccount,
      actual: transferIx.destination,
    });
    return { valid: false, error: 'destination_mismatch' };
  }
  
  // 10. Exact sender match
  if (transferIx.source !== intent.senderSplTokenAccount) {
    logger.error('signing_policy_violation', {
      intentId: intent.id,
      error: 'sender_mismatch',
      expected: intent.senderSplTokenAccount,
      actual: transferIx.source,
    });
    return { valid: false, error: 'sender_mismatch' };
  }
  
  // 11. Verify authority is user wallet (not Mesh) AND is a signer
  if (transferIx.authority !== intent.userWalletPubkey) {
    logger.error('signing_policy_violation', {
      intentId: intent.id,
      error: 'wrong_authority',
      expected: intent.userWalletPubkey,
      actual: transferIx.authority,
    });
    return { valid: false, error: 'wrong_authority' };
  }
  
  // 12. Verify authority is marked as signer in account metas
  const authorityAccountMeta = findAccountMeta(txMessage, transferIx.authority);
  if (!authorityAccountMeta || !authorityAccountMeta.isSigner) {
    logger.error('signing_policy_violation', {
      intentId: intent.id,
      error: 'authority_not_signer',
      authority: transferIx.authority,
    });
    return { valid: false, error: 'authority_not_signer' };
  }
  
  // 13. Memo match
  if (memoData !== intent.memo) {
    logger.error('signing_policy_violation', {
      intentId: intent.id,
      error: 'memo_mismatch',
      expected: intent.memo,
      actual: memoData,
    });
    return { valid: false, error: 'memo_mismatch' };
  }
  
  return { valid: true };
}

function validateComputeBudget(ix: TransactionInstruction): { valid: boolean; error?: SigningPolicyError } {
  const data = ix.data;
  const instructionType = data[0];
  
  if (instructionType === 2) { // SetComputeUnitLimit
    const units = data.readUInt32LE(1);
    if (units > MAX_COMPUTE_UNITS) {
      return { valid: false, error: 'compute_budget_too_high' };
    }
  } else if (instructionType === 3) { // SetComputeUnitPrice
    const microLamports = data.readBigUInt64LE(1);
    // Convert to lamports and check
    const estimatedFee = (microLamports * BigInt(MAX_COMPUTE_UNITS)) / 1_000_000n;
    if (estimatedFee > MAX_PRIORITY_FEE_LAMPORTS) {
      return { valid: false, error: 'compute_budget_too_high' };
    }
  }
  
  return { valid: true };
}

// Execution flow with policy check
async function executeIntent(intent: PaymentIntent): Promise<ExecutionResult> {
  // 1. Build transaction (using TransferChecked for mint/decimals verification)
  const tx = await transactionBuilder.buildTransferTransaction({
    senderAta: new PublicKey(intent.senderSplTokenAccount!),
    destinationAta: new PublicKey(intent.destinationSplTokenAccount),
    amount: intent.amountUsdc,
    memo: intent.memo,
    feePayer: MESH_FEE_WALLET,
    mint: USDC_MINT,
    decimals: 6,
    authority: new PublicKey(intent.userWalletPubkey),
  });
  
  // 2. POLICY CHECK (hard boundary - BEFORE signing)
  const policyResult = signingPolicy.validateIntentToTransaction(
    intent,
    tx.message
  );
  if (!policyResult.valid) {
    // DO NOT proceed to signing
    await intentManager.transitionState(
      intent.id,
      'AUTHORIZED',
      'FAILED',
      { failedReason: 'policy_violation', policyError: policyResult.error }
    );
    return { success: false, error: { code: 'policy_violation', detail: policyResult.error } };
  }
  
  // 3. Request MPC signature (only after policy passes)
  const signedTx = await mpcAdapter.sign(tx, intent.userId);
  
  // 4. Broadcast
  return await broadcast(signedTx, intent);
}
```

### 3. Observer Service

Monitors Solana for transaction confirmations using provider-agnostic abstraction.

**Key Design Decision:** Subscriptions are per destination ATA (vendor), not per intent. The Observer maintains subscriptions at the destination level and routes incoming events to the Matching Engine, which queries candidate intents from the database.

```typescript
interface ObserverService {
  // Subscription management (per destination ATA, not per intent)
  ensureSubscription(destinationAta: string): void;
  removeSubscription(destinationAta: string): void;
  
  // Called when intent enters CONFIRMING (registers interest, doesn't create subscription)
  registerIntentForObservation(intentId: string, destinationAta: string): void;
  
  // Called after grace window expires
  unregisterIntent(intentId: string): void;
  
  // Health check
  isAnyIndexedSourceHealthy(): boolean;
  
  // Get active subscriptions (for debugging/metrics)
  getActiveSubscriptions(): string[];
}

// Provider abstraction (Req 37A)
interface ObserverSource {
  subscribe(
    destinationAta: string,
    callback: (events: ChainEvent[]) => void
  ): Subscription;
  
  getHealth(): SourceHealth;
  getPriority(): number;
}

type SourceHealth = 'healthy' | 'degraded' | 'unavailable';

// Normalized chain event (Req 37B)
// ALL TIMESTAMPS IN MILLISECONDS
interface ChainEvent {
  provider: string;
  signature: string;
  slot: number;
  blockTimeMs: number | null;      // Solana blockTime (sec) * 1000
  success: boolean;
  parsedTransfers: ParsedTransfer[];
  firstObservedAtMs: number;       // Date.now() when Mesh first saw this
  raw: unknown;
}

interface ParsedTransfer {
  source: string;
  destination: string;
  amount: string; // base units as string
  mint: string;
  decimals: number;
  memo: string | null;
}

// ChainEvent normalization (CRITICAL: unit conversion)
function normalizeChainEvent(raw: ProviderPayload): ChainEvent {
  return {
    provider: raw.provider,
    signature: raw.signature,
    slot: raw.slot,
    blockTimeMs: raw.blockTime !== null ? raw.blockTime * 1000 : null, // sec → ms
    success: raw.meta?.err === null,
    parsedTransfers: extractTransfers(raw),
    firstObservedAtMs: Date.now(), // ms
    raw,
  };
}
```

**Subscription Lifecycle:**
1. When vendor onboards → `ensureSubscription(vendor.destinationAta)`
2. When vendor offboards → `removeSubscription(vendor.destinationAta)` (after grace period for in-flight intents)
3. When vendor changes destination ATA → add new subscription, keep old until no active intents
4. Subscriptions are shared across all intents for that vendor
5. Intent registration is lightweight (just tracks which intents are "active" for matching)

**Subscription Health and Reconnection:**

```typescript
interface SubscriptionManager {
  // Subscription CRUD
  ensureSubscription(destinationAta: string): Promise<void>;
  removeSubscription(destinationAta: string): Promise<void>;
  
  // Health monitoring (based on TRANSPORT health, not event frequency)
  getSubscriptionHealth(destinationAta: string): SubscriptionHealth;
  
  // Reconnection (called by health monitor)
  reconnect(destinationAta: string): Promise<void>;
  
  // Bulk operations
  reconnectAll(): Promise<void>;
}

interface SubscriptionHealth {
  status: 'healthy' | 'degraded' | 'disconnected';
  // Transport-level health signals (NOT event frequency)
  lastPingAckMs: number | null;
  lastProviderHeartbeatMs: number | null;
  websocketState: 'open' | 'closing' | 'closed';
  providerReportedHealth: 'ok' | 'degraded' | 'down' | 'unknown';
  reconnectAttempts: number;
  provider: string;
}

// Subscription state machine
type SubscriptionState = 'connecting' | 'connected' | 'degraded' | 'disconnected' | 'backoff';

// CRITICAL: Health is based on TRANSPORT signals, NOT "time since last event"
// Low-volume merchants may have no transfers for hours - that's not degradation
function evaluateSubscriptionHealth(sub: Subscription): SubscriptionHealth['status'] {
  const now = Date.now();
  
  // 1. Websocket state is primary signal
  if (sub.websocketState === 'closed') {
    return 'disconnected';
  }
  
  // 2. Provider heartbeat (if supported)
  if (sub.lastProviderHeartbeatMs && now - sub.lastProviderHeartbeatMs > 60_000) {
    return 'degraded'; // No heartbeat in 60s
  }
  
  // 3. Ping/ack latency (if we send pings)
  if (sub.lastPingAckMs && now - sub.lastPingAckMs > 30_000) {
    return 'degraded'; // No ping response in 30s
  }
  
  // 4. Provider-reported health endpoint
  if (sub.providerReportedHealth === 'down') {
    return 'disconnected';
  }
  if (sub.providerReportedHealth === 'degraded') {
    return 'degraded';
  }
  
  // 5. Error callbacks from provider SDK
  if (sub.recentErrorCount > 3) {
    return 'degraded';
  }
  
  return 'healthy';
  
  // NOTE: We do NOT check "time since last event" because:
  // - Low-volume merchants may have no transfers for hours
  // - That's normal, not degradation
  // - Degradation = transport failure, not traffic absence
}

// Reconnection with exponential backoff
const RECONNECT_DELAYS_MS = [1000, 2000, 4000, 8000, 16000, 32000, 60000];
const MAX_RECONNECT_ATTEMPTS = 10;

async function handleSubscriptionDrop(destinationAta: string): Promise<void> {
  const sub = subscriptions.get(destinationAta);
  if (!sub) return;
  
  sub.state = 'disconnected';
  sub.reconnectAttempts++;
  
  if (sub.reconnectAttempts > MAX_RECONNECT_ATTEMPTS) {
    logger.error('subscription_reconnect_exhausted', { destinationAta });
    metrics.emit('subscription_failed', { destinationAta });
    // Alert operations - manual intervention needed
    return;
  }
  
  const delay = RECONNECT_DELAYS_MS[Math.min(sub.reconnectAttempts - 1, RECONNECT_DELAYS_MS.length - 1)];
  sub.state = 'backoff';
  
  await sleep(delay);
  
  try {
    await reconnect(destinationAta);
    sub.state = 'connected';
    sub.reconnectAttempts = 0;
    logger.info('subscription_reconnected', { destinationAta, attempts: sub.reconnectAttempts });
  } catch (err) {
    logger.warn('subscription_reconnect_failed', { destinationAta, err });
    // Will retry on next health check
  }
}

// Health check (runs every 30s) - checks TRANSPORT health
async function checkSubscriptionHealth(): Promise<void> {
  for (const [destinationAta, sub] of subscriptions) {
    const health = evaluateSubscriptionHealth(sub);
    
    if (health === 'disconnected' && sub.state !== 'backoff') {
      handleSubscriptionDrop(destinationAta);
    } else if (health === 'degraded' && sub.state === 'connected') {
      sub.state = 'degraded';
      logger.warn('subscription_degraded', { 
        destinationAta, 
        reason: getDegradationReason(sub),
      });
    } else if (health === 'healthy' && sub.state === 'degraded') {
      sub.state = 'connected';
      logger.info('subscription_recovered', { destinationAta });
    }
  }
}

// Vendor destination ATA change handling
async function handleVendorDestinationChange(
  vendorId: string,
  oldAta: string,
  newAta: string
): Promise<void> {
  // 1. Add subscription for new ATA
  await ensureSubscription(newAta);
  
  // 2. Check if old ATA has active intents
  const activeIntentsOnOld = await db.intent.count({
    where: {
      vendorId,
      destinationSplTokenAccount: oldAta,
      status: { in: ['CREATED', 'AUTHORIZED', 'BROADCASTING', 'CONFIRMING'] },
    },
  });
  
  if (activeIntentsOnOld === 0) {
    // Safe to remove old subscription immediately
    await removeSubscription(oldAta);
  } else {
    // Keep old subscription until intents complete
    // Schedule cleanup check
    scheduleSubscriptionCleanup(oldAta, vendorId);
  }
}
```

**RPC Call Invariant (CRITICAL):**

The real invariant is about which RPC calls are allowed, not about health status:

```typescript
// THE ACTUAL INVARIANT - simple and correct
// 
// ALWAYS ALLOWED (signature-specific, safe):
//   - getTransaction(signature, finalized) ✓
//   - getSignatureStatuses([signatures]) ✓
//
// NEVER ALLOWED (address discovery, forbidden forever):
//   - getSignaturesForAddress ✗
//
// This invariant holds regardless of indexer health status.
// Even if all indexers are down, we do NOT fall back to address discovery.

// Wrapper that enforces the invariant at the RPC layer
class SafeRpcClient {
  private rpc: Connection;
  
  constructor(rpc: Connection) {
    this.rpc = rpc;
  }
  
  // ALLOWED: signature-specific lookup
  async getTransaction(
    signature: string,
    options?: GetTransactionConfig
  ): Promise<GetTransactionResponse | null> {
    return this.rpc.getTransaction(signature, options);
  }
  
  // ALLOWED: batch signature status check
  async getSignatureStatuses(
    signatures: string[],
    options?: SignatureStatusConfig
  ): Promise<RpcResponseAndContext<(SignatureStatus | null)[]>> {
    return this.rpc.getSignatureStatuses(signatures, options);
  }
  
  // FORBIDDEN: This method does not exist on SafeRpcClient
  // getSignaturesForAddress is intentionally not exposed
  
  // If someone tries to access the underlying connection for address discovery,
  // they'll get a type error. The raw connection is private.
}

// All Observer/Matching code MUST use SafeRpcClient, not raw Connection
// This makes the invariant impossible to violate without explicit escape hatch

// For the rare case where we need raw RPC (e.g., sending transactions),
// use a separate client that doesn't have getSignaturesForAddress either
class TransactionRpcClient {
  private rpc: Connection;
  
  constructor(rpc: Connection) {
    this.rpc = rpc;
  }
  
  async sendTransaction(
    tx: VersionedTransaction,
    options?: SendOptions
  ): Promise<string> {
    return this.rpc.sendTransaction(tx, options);
  }
  
  async getLatestBlockhash(): Promise<BlockhashWithExpiryBlockHeight> {
    return this.rpc.getLatestBlockhash();
  }
  
  // No getSignaturesForAddress here either
}
```

**Why this is correct:**
- "Healthy" indexer doesn't mean it's delivering the specific event you need
- Indexers can be "healthy" (heartbeat ok) while missing transfers due to subscription gaps, filtering bugs, queue lag, or brief reconnects
- Hard-banning RPC based on global health would strand intents during partial outages
- The real protection is: never do address discovery, period
- Signature-specific calls are always safe and don't violate the "no discovery" principle

### 4. Matching Engine

Matches chain events to intents using time-primary matching (Req 37).

**Key Design Decision:** Matching queries candidate intents from DB by destination ATA and time window, not by scanning all intents.

```typescript
interface MatchingEngine {
  // Called by Observer when ChainEvent arrives for a destination ATA
  // Queries DB for candidate intents, attempts match
  processEvent(event: ChainEvent, destinationAta: string): Promise<MatchResult[]>;
  
  // Verify match via getTransaction (memo confirmation)
  // MUST NOT call getSignaturesForAddress - only signature-specific RPC calls allowed
  verifyMatch(
    signature: string,
    intent: PaymentIntent
  ): Promise<VerificationResult>;
}

interface VerificationResult {
  verified: boolean;
  evidence?: ConfirmationEvidence;
  error?: 'rpc_unavailable' | 'memo_mismatch' | 'amount_mismatch' | 'no_matching_transfer';
}

// Verification rules (CRITICAL: no address discovery)
// Allowed RPC calls during verification:
//   - getTransaction(signature, finalized) ✓
//   - getSignatureStatuses([signature]) ✓ (for known-signature safety net)
// Forbidden RPC calls during verification:
//   - getSignaturesForAddress ✗ (NEVER, even if indexer is down)
async function verifyMatch(
  signature: string,
  intent: PaymentIntent
): Promise<VerificationResult> {
  // Only allowed: getTransaction for a specific signature
  let txResponse: GetTransactionResponse | null;
  try {
    txResponse = await rpc.getTransaction(signature, {
      encoding: 'jsonParsed',
      commitment: 'finalized',
      maxSupportedTransactionVersion: 0,
    });
  } catch (err) {
    logger.error('verification_rpc_error', { signature, intentId: intent.id, err });
    return { verified: false, error: 'rpc_unavailable' };
  }
  
  if (!txResponse) {
    // Transaction not found - may still be propagating
    return { verified: false, error: 'rpc_unavailable' };
  }
  
  // Extract and verify transfer instruction
  const transfer = extractMatchingTransfer(txResponse, intent);
  if (!transfer) {
    return { verified: false, error: 'no_matching_transfer' };
  }
  
  // Verify memo from getTransaction (authoritative, not indexer hint)
  const memo = extractMemoFromTransaction(txResponse);
  if (memo !== intent.memo) {
    logger.warn('memo_mismatch_during_verification', {
      signature,
      intentId: intent.id,
      expectedMemo: intent.memo,
      actualMemo: memo,
    });
    return { verified: false, error: 'memo_mismatch' };
  }
  
  // Build evidence
  const evidence: ConfirmationEvidence = {
    signature,
    slot: txResponse.slot,
    blockTimeMs: txResponse.blockTime ? txResponse.blockTime * 1000 : Date.now(),
    fee: txResponse.meta?.fee ?? 0,
    retrievedAtMs: Date.now(),
  };
  
  return { verified: true, evidence };
}

// Verify transfer using TOKEN BALANCE DELTAS (robust to inner instructions)
// This is more reliable than scanning instructions because:
// 1. Handles inner instructions automatically (common with wallets/programs)
// 2. Works with both Transfer and TransferChecked
// 3. Works with Token-2022 if we ever support it
// 4. Handles complex multi-instruction transactions
interface TransferVerification {
  verified: boolean;
  sourceBalanceChange?: bigint;
  destinationBalanceChange?: bigint;
  error?: 'no_balance_change' | 'amount_mismatch' | 'wrong_direction' | 'multiple_changes';
}

function verifyTransferViaBalanceDeltas(
  tx: GetTransactionResponse,
  intent: PaymentIntent
): TransferVerification {
  const meta = tx.meta;
  if (!meta) {
    return { verified: false, error: 'no_balance_change' };
  }
  
  const preBalances = meta.preTokenBalances ?? [];
  const postBalances = meta.postTokenBalances ?? [];
  
  // Find balance changes for source and destination ATAs
  let sourceChange: bigint | null = null;
  let destChange: bigint | null = null;
  
  // Build a map of account index -> ATA address
  const accountKeys = tx.transaction.message.accountKeys;
  
  for (const post of postBalances) {
    // Only look at USDC balances
    if (post.mint !== USDC_MINT) continue;
    
    const accountAddress = accountKeys[post.accountIndex]?.pubkey;
    if (!accountAddress) continue;
    
    // Find corresponding pre-balance
    const pre = preBalances.find(
      p => p.accountIndex === post.accountIndex && p.mint === USDC_MINT
    );
    
    const preAmount = BigInt(pre?.uiTokenAmount?.amount ?? '0');
    const postAmount = BigInt(post.uiTokenAmount?.amount ?? '0');
    const delta = postAmount - preAmount;
    
    if (accountAddress === intent.senderSplTokenAccount) {
      if (sourceChange !== null) {
        // Multiple changes to source - ambiguous
        return { verified: false, error: 'multiple_changes' };
      }
      sourceChange = delta;
    }
    
    if (accountAddress === intent.destinationSplTokenAccount) {
      if (destChange !== null) {
        // Multiple changes to destination - ambiguous
        return { verified: false, error: 'multiple_changes' };
      }
      destChange = delta;
    }
  }
  
  // Validate the transfer
  if (sourceChange === null || destChange === null) {
    return { verified: false, error: 'no_balance_change' };
  }
  
  // Source should decrease, destination should increase
  if (sourceChange >= 0n || destChange <= 0n) {
    return { verified: false, error: 'wrong_direction' };
  }
  
  // Amounts should match (source decrease = destination increase = intent amount)
  const expectedAmount = intent.amountUsdc;
  if (-sourceChange !== expectedAmount || destChange !== expectedAmount) {
    logger.warn('balance_delta_amount_mismatch', {
      signature: tx.transaction.signatures[0],
      intentId: intent.id,
      expectedAmount: expectedAmount.toString(),
      sourceChange: sourceChange.toString(),
      destChange: destChange.toString(),
    });
    return { 
      verified: false, 
      error: 'amount_mismatch',
      sourceBalanceChange: sourceChange,
      destinationBalanceChange: destChange,
    };
  }
  
  return {
    verified: true,
    sourceBalanceChange: sourceChange,
    destinationBalanceChange: destChange,
  };
}

// Verify memo separately (memo is in instructions, not balance deltas)
function extractMemoFromTransaction(tx: GetTransactionResponse): string | null {
  // Check both outer instructions and inner instructions
  const allInstructions = [
    ...tx.transaction.message.instructions,
    ...(tx.meta?.innerInstructions?.flatMap(ii => ii.instructions) ?? []),
  ];
  
  for (const ix of allInstructions) {
    if (isMemoInstruction(ix)) {
      // Memo data is the instruction data as UTF-8
      if ('parsed' in ix && typeof ix.parsed === 'string') {
        return ix.parsed;
      }
      if ('data' in ix && typeof ix.data === 'string') {
        // Base58 encoded - decode it
        return Buffer.from(bs58.decode(ix.data)).toString('utf8');
      }
    }
  }
  
  return null;
}

// Combined verification: balance deltas + memo
async function verifyMatchComplete(
  signature: string,
  intent: PaymentIntent
): Promise<VerificationResult> {
  let txResponse: GetTransactionResponse | null;
  try {
    txResponse = await safeRpc.getTransaction(signature, {
      encoding: 'jsonParsed',
      commitment: 'finalized',
      maxSupportedTransactionVersion: 0,
    });
  } catch (err) {
    logger.error('verification_rpc_error', { signature, intentId: intent.id, err });
    return { verified: false, error: 'rpc_unavailable' };
  }
  
  if (!txResponse) {
    return { verified: false, error: 'rpc_unavailable' };
  }
  
  // 1. Verify transfer via balance deltas (handles inner instructions)
  const transferVerification = verifyTransferViaBalanceDeltas(txResponse, intent);
  if (!transferVerification.verified) {
    logger.warn('transfer_verification_failed', {
      signature,
      intentId: intent.id,
      error: transferVerification.error,
    });
    return { 
      verified: false, 
      error: transferVerification.error === 'amount_mismatch' 
        ? 'amount_mismatch' 
        : 'no_matching_transfer',
    };
  }
  
  // 2. Verify memo (authoritative, not indexer hint)
  const memo = extractMemoFromTransaction(txResponse);
  if (memo !== intent.memo) {
    logger.warn('memo_mismatch_during_verification', {
      signature,
      intentId: intent.id,
      expectedMemo: intent.memo,
      actualMemo: memo,
    });
    return { verified: false, error: 'memo_mismatch' };
  }
  
  // 3. Build evidence
  const evidence: ConfirmationEvidence = {
    signature,
    slot: txResponse.slot,
    blockTimeMs: txResponse.blockTime ? txResponse.blockTime * 1000 : Date.now(),
    fee: txResponse.meta?.fee ?? 0,
    retrievedAtMs: Date.now(),
  };
  
  return { verified: true, evidence };
}

interface MatchResult {
  matched: boolean;
  intentId?: string;
  reason?: string; // 'no_matching_transfer', 'outside_window', 'amount_mismatch', etc.
}

// Candidate query: use IMMUTABLE match window fields, not mutable state timestamps
// This prevents query behavior from depending on when state transitions happened
async function getCandidateIntents(
  destinationAta: string,
  eventTimeMs: number
): Promise<PaymentIntent[]> {
  // Use the event's time to query, not "now" - the event may be delayed
  
  return db.intent.findMany({
    where: {
      destinationSplTokenAccount: destinationAta,
      // Use immutable match windows - these never change after creation
      matchWindowStartMs: { lte: eventTimeMs },
      OR: [
        // CONFIRMING: event within normal match window
        // Add timeout filter to prevent stuck intents from poisoning scans
        {
          status: 'CONFIRMING',
          matchWindowEndMs: { gte: eventTimeMs },
          // Stuck intent filter: only consider if entered CONFIRMING recently
          // 10 min is generous - normal confirmation is <30s
          confirmingAtMs: { gte: eventTimeMs - (10 * 60 * 1000) },
        },
        // EXPIRED: event within late match window
        {
          status: 'EXPIRED',
          lateMatchWindowEndMs: { gte: eventTimeMs },
        },
        // FAILED: event within late match window AND has late-confirmable reason
        {
          status: 'FAILED',
          lateMatchWindowEndMs: { gte: eventTimeMs },
          failedReason: { in: LATE_CONFIRMABLE_REASONS },
        },
      ],
    },
    // Limit results to prevent explosion on high-volume vendors
    take: 100,
    orderBy: { createdAtMs: 'desc' }, // Most recent first
  });
}

// Required indexes for efficient candidate queries
// CREATE INDEX idx_intent_destination_confirming ON intent 
//   (destination_spl_token_account, status, match_window_end_ms, confirming_at_ms)
//   WHERE status = 'CONFIRMING';
//
// CREATE INDEX idx_intent_destination_late ON intent
//   (destination_spl_token_account, status, late_match_window_end_ms, failed_reason)
//   WHERE status IN ('EXPIRED', 'FAILED');
//
// CREATE INDEX idx_intent_destination_match_window ON intent
//   (destination_spl_token_account, match_window_start_ms, match_window_end_ms);

// After getting candidates, apply strict time-window matching
// This is the actual match logic, not the DB query
function filterCandidatesByTimeWindow(
  candidates: PaymentIntent[],
  event: ChainEvent
): PaymentIntent[] {
  const eventTimeMs = event.blockTimeMs ?? event.firstObservedAtMs;
  return candidates.filter(intent => isWithinMatchWindow(eventTimeMs, intent));
}

// Time-primary matching window using IMMUTABLE fields
// ALL TIMESTAMPS IN MILLISECONDS
function isWithinMatchWindow(eventTimeMs: number, intent: PaymentIntent): boolean {
  // For normal matching (CONFIRMING), use matchWindowEndMs
  if (intent.status === 'CONFIRMING') {
    return eventTimeMs >= intent.matchWindowStartMs && 
           eventTimeMs <= intent.matchWindowEndMs;
  }
  
  // For late matching (EXPIRED/FAILED), use lateMatchWindowEndMs
  return eventTimeMs >= intent.matchWindowStartMs && 
         eventTimeMs <= intent.lateMatchWindowEndMs;
}

// CRITICAL: Handle null blockTime with wider tolerance
// When blockTime is null, firstObservedAtMs reflects provider latency, not chain time
// We must be more lenient to avoid false "outside_window" rejections
function getEffectiveEventTimeMs(event: ChainEvent, intent: PaymentIntent): {
  timeMs: number;
  confidence: 'high' | 'low';
  requiresVerification: boolean;
} {
  if (event.blockTimeMs !== null) {
    return { 
      timeMs: event.blockTimeMs, 
      confidence: 'high',
      requiresVerification: false,
    };
  }
  
  // blockTime is null - use firstObservedAtMs with caveats
  const observedMs = event.firstObservedAtMs;
  
  // Determine which window end to use based on intent status
  const windowEndMs = intent.status === 'CONFIRMING' 
    ? intent.matchWindowEndMs 
    : intent.lateMatchWindowEndMs;
  
  // If firstObservedAtMs is within window, accept with low confidence
  if (observedMs <= windowEndMs) {
    return {
      timeMs: observedMs,
      confidence: 'low',
      requiresVerification: false,
    };
  }
  
  // If firstObservedAtMs is OUTSIDE window but within extended tolerance (indexer lag),
  // don't reject outright - require getTransaction verification
  const extendedToleranceMs = 5 * 60 * 1000; // 5 min extra for indexer delays
  if (observedMs <= windowEndMs + extendedToleranceMs) {
    return {
      timeMs: observedMs,
      confidence: 'low',
      requiresVerification: true, // MUST verify via getTransaction before rejecting
    };
  }
  
  // Truly outside window even with tolerance
  return {
    timeMs: observedMs,
    confidence: 'low',
    requiresVerification: false, // Can reject
  };
}

// Updated matching flow with null blockTime handling
async function attemptMatch(
  event: ChainEvent,
  intent: PaymentIntent
): Promise<MatchAttemptResult> {
  const effectiveTime = getEffectiveEventTimeMs(event, intent);
  
  // Check time window
  if (!isWithinMatchWindow(effectiveTime.timeMs, intent)) {
    if (effectiveTime.requiresVerification) {
      // Don't reject yet - verify via getTransaction to get actual blockTime
      const verification = await verifyMatch(event.signature, intent);
      if (verification.verified && verification.evidence) {
        // getTransaction gave us real blockTime - re-check window
        if (isWithinMatchWindow(verification.evidence.blockTimeMs, intent)) {
          return { matched: true, evidence: verification.evidence };
        }
      }
    }
    return { matched: false, reason: 'outside_window' };
  }
  
  // ... rest of matching logic
}

// Log slot advisory mismatch (doesn't affect matching in v1.0)
function checkSlotAdvisory(event: ChainEvent, intent: PaymentIntent): void {
  if (event.slot) {
    const slotStart = intent.createdSlot - 150;
    const slotEnd = intent.createdSlot + 1612;
    if (event.slot < slotStart || event.slot > slotEnd) {
      logger.warn('slot_outside_advisory_range', { 
        signature: event.signature,
        intentId: intent.id,
        eventSlot: event.slot,
        expectedRange: [slotStart, slotEnd],
      });
    }
  }
}
```

### 5. Webhook Service

Delivers webhook notifications to vendors with retry and signing.

```typescript
interface WebhookService {
  // Emit webhook event (stores to event log, then delivers)
  emit(event: WebhookEvent): Promise<void>;
  
  // Replay webhook for vendor (from event store)
  replay(intentId: string, vendorId: string, eventTypes?: WebhookEventType[]): Promise<ReplayResult>;
}

interface ReplayResult {
  success: boolean;
  eventsReplayed: number;
  error?: 'intent_not_found' | 'vendor_mismatch' | 'too_old' | 'no_events';
}

interface WebhookEvent {
  id: string;                      // Unique event ID (for storage)
  type: WebhookEventType;
  intentId: string;
  vendorId: string;
  vendorOrderId: string;
  status: IntentState;
  timestampMs: number;             // Internal: milliseconds
  
  // Finality indicator (CRITICAL for vendor integration)
  finality: 'provisional' | 'final';
  
  // For provisional terminals
  graceEndsAtMs?: number;          // When this becomes final if not superseded
  
  // For events that supersede previous events
  supersedesEventIds?: string[];   // Specific event IDs being superseded
  supersedesEventTypes?: string[]; // Event types being superseded (for reference)
  
  // Payment details
  signature?: string;
  evidencePending?: boolean;
  
  // Vendor guidance (helps simplistic integrations)
  recommendedAction?: 'ship' | 'hold' | 'do_not_ship' | 'cancel_hold';
}

type WebhookEventType =
  | 'payment.authorized'
  | 'payment.confirmed'
  | 'payment.confirmed_late'
  | 'payment.expired'
  | 'payment.failed'
  | 'payment.evidence_available';

// Webhook payload construction with finality
function buildWebhookPayload(event: WebhookEvent): WebhookPayload {
  return {
    id: event.id,
    type: event.type,
    intentId: event.intentId,
    vendorOrderId: event.vendorOrderId,
    status: event.status,
    timestamp: Math.floor(event.timestampMs / 1000), // Seconds for external API
    
    // Finality is ALWAYS present - vendors must check this
    finality: event.finality,
    
    // Conditional fields
    ...(event.finality === 'provisional' && {
      graceEndsAt: event.graceEndsAtMs ? Math.floor(event.graceEndsAtMs / 1000) : undefined,
    }),
    ...(event.supersedesEventIds && {
      supersedesEventIds: event.supersedesEventIds,
    }),
    ...(event.signature && {
      signature: event.signature,
    }),
    ...(event.evidencePending !== undefined && {
      evidencePending: event.evidencePending,
    }),
    ...(event.recommendedAction && {
      recommendedAction: event.recommendedAction,
    }),
  };
}

// Webhook signing (Req 46)
// IMPORTANT: Signature uses SECONDS (Unix timestamp), not milliseconds
// This matches industry standard (Stripe, etc.) and prevents ms/sec confusion
function signWebhook(body: string, secret: string, timestampSec: number): string {
  const payload = `${timestampSec}.${body}`;
  return crypto.createHmac('sha256', secret).update(payload).digest('hex');
}

// Generate webhook headers
function generateWebhookHeaders(
  event: WebhookEvent,
  body: string,
  secret: string
): Record<string, string> {
  // Convert internal ms to seconds for signature
  const timestampSec = Math.floor(event.timestampMs / 1000);
  const signature = signWebhook(body, secret, timestampSec);
  
  return {
    'Mesh-Signature': `t=${timestampSec},v1=${signature}`,
    'Mesh-Event-Id': event.id,
    'Mesh-Idempotency-Key': `${event.intentId}_${event.type}`,
    'Mesh-Timestamp': String(timestampSec), // Seconds (for vendor convenience)
    'Content-Type': 'application/json',
  };
}
```

**Webhook Event Store (Required for Replay):**

```typescript
// Persisted webhook events for replay capability
interface WebhookEventRecord {
  id: string;                      // UUID, unique per event
  intentId: string;
  vendorId: string;
  eventType: WebhookEventType;
  payload: string;                 // JSON stringified payload
  idempotencyKey: string;          // {intentId}_{eventType}
  createdAtMs: number;
  
  // Delivery tracking
  deliveredAtMs?: number;
  deliveryAttempts: number;
  lastAttemptAtMs?: number;
  lastError?: string;
  inDeadLetterQueue: boolean;
}

// Replay implementation
async function replay(
  intentId: string, 
  vendorId: string,
  eventTypes?: WebhookEventType[]
): Promise<ReplayResult> {
  const intent = await db.intent.findUnique({ where: { id: intentId } });
  
  if (!intent) {
    return { success: false, eventsReplayed: 0, error: 'intent_not_found' };
  }
  
  if (intent.vendorId !== vendorId) {
    return { success: false, eventsReplayed: 0, error: 'vendor_mismatch' };
  }
  
  // 7-day cutoff (Req 31.6)
  const sevenDaysAgoMs = Date.now() - (7 * 24 * 60 * 60 * 1000);
  if (intent.createdAtMs < sevenDaysAgoMs) {
    return { success: false, eventsReplayed: 0, error: 'too_old' };
  }
  
  const events = await db.webhookEvent.findMany({
    where: {
      intentId,
      eventType: eventTypes ? { in: eventTypes } : undefined,
    },
    orderBy: { createdAtMs: 'asc' },
  });
  
  if (events.length === 0) {
    return { success: false, eventsReplayed: 0, error: 'no_events' };
  }
  
  // Re-deliver with same idempotency keys
  for (const event of events) {
    await deliverWebhook(event, { isReplay: true });
  }
  
  return { success: true, eventsReplayed: events.length };
}
```

**Retry Policy (Req 11):**
- max_attempts: 6 (including initial)
- delays: [1s, 2s, 4s, 8s, 16s]
- total max elapsed: ~31s

**Webhook Delivery Semantics:**

```typescript
// Retry decision based on response
function shouldRetryWebhook(response: Response | null, error: Error | null): boolean {
  // Network errors: always retry
  if (error && isNetworkError(error)) {
    return true;
  }
  
  if (!response) {
    return true; // No response = network issue
  }
  
  const status = response.status;
  
  // 2xx: Success, no retry
  if (status >= 200 && status < 300) {
    return false;
  }
  
  // 4xx: Client error - DO NOT retry (except 429)
  // Vendor's endpoint is rejecting the request - retrying won't help
  // Common cases: 400 bad request, 401 auth failed, 404 not found
  if (status >= 400 && status < 500 && status !== 429) {
    return false;
  }
  
  // 429 Too Many Requests: Retry with backoff
  if (status === 429) {
    return true;
  }
  
  // 408 Request Timeout: Retry
  if (status === 408) {
    return true;
  }
  
  // 5xx: Server error - retry
  if (status >= 500) {
    return true;
  }
  
  return false;
}

// Circuit breaker per vendor
interface VendorCircuitBreaker {
  vendorId: string;
  state: 'closed' | 'open' | 'half_open';
  failureCount: number;
  lastFailureMs: number;
  openedAtMs?: number;
}

const CIRCUIT_BREAKER_CONFIG = {
  failureThreshold: 10,        // Open after 10 consecutive failures
  resetTimeoutMs: 5 * 60_000,  // Try again after 5 minutes
  halfOpenMaxAttempts: 3,      // Allow 3 test requests in half-open
};

async function deliverWithCircuitBreaker(
  event: WebhookEventRecord,
  vendor: VendorConfig
): Promise<DeliveryResult> {
  const breaker = await getCircuitBreaker(vendor.id);
  
  // Check circuit state
  if (breaker.state === 'open') {
    const elapsed = Date.now() - breaker.openedAtMs!;
    if (elapsed < CIRCUIT_BREAKER_CONFIG.resetTimeoutMs) {
      // Circuit open - send to DLQ immediately
      await sendToDeadLetterQueue(event, 'circuit_open');
      return { success: false, error: 'circuit_open' };
    }
    // Transition to half-open
    await updateCircuitBreaker(vendor.id, { state: 'half_open' });
  }
  
  // Attempt delivery
  const result = await deliverWebhook(event, vendor);
  
  if (result.success) {
    // Reset circuit on success
    await updateCircuitBreaker(vendor.id, { 
      state: 'closed', 
      failureCount: 0 
    });
    return result;
  }
  
  // Handle failure
  const newFailureCount = breaker.failureCount + 1;
  if (newFailureCount >= CIRCUIT_BREAKER_CONFIG.failureThreshold) {
    await updateCircuitBreaker(vendor.id, {
      state: 'open',
      failureCount: newFailureCount,
      openedAtMs: Date.now(),
    });
    logger.warn('webhook_circuit_opened', { vendorId: vendor.id });
    metrics.emit('webhook_circuit_opened', { vendorId: vendor.id });
  } else {
    await updateCircuitBreaker(vendor.id, { failureCount: newFailureCount });
  }
  
  return result;
}

// Dead Letter Queue for failed webhooks
interface DeadLetterEntry {
  id: string;
  eventId: string;
  vendorId: string;
  intentId: string;
  eventType: WebhookEventType;
  payload: string;
  failedAtMs: number;
  failureReason: string;
  retryCount: number;
  lastRetryAtMs?: number;
}

// DLQ replay UI endpoint (vendor dashboard)
interface DlqReplayRequest {
  vendorId: string;
  entryIds?: string[];     // Specific entries, or all if omitted
  maxAge?: number;         // Only entries newer than this (ms)
}
```

**Vendor Idempotency Guidance:**

Vendors MUST implement idempotent webhook handlers. Mesh provides:
- `Mesh-Idempotency-Key` header: `{intentId}_{eventType}` (stable across retries/replays)
- `Mesh-Event-Id` header: unique per event instance

Recommended vendor implementation:
```typescript
// Vendor-side webhook handler (example)
async function handleMeshWebhook(req: Request): Promise<Response> {
  const idempotencyKey = req.headers.get('Mesh-Idempotency-Key');
  
  // Check if already processed
  const existing = await db.webhookLog.findUnique({
    where: { idempotencyKey }
  });
  
  if (existing) {
    // Already processed - return success (idempotent)
    return new Response('OK', { status: 200 });
  }
  
  // Process the webhook
  const body = await req.json();
  await processPaymentEvent(body);
  
  // Record as processed
  await db.webhookLog.create({
    data: {
      idempotencyKey,
      eventId: req.headers.get('Mesh-Event-Id'),
      processedAtMs: Date.now(),
    }
  });
  
  return new Response('OK', { status: 200 });
}
```

**Vendor Dashboard Features:**
- Webhook delivery history with status codes
- DLQ viewer with manual replay
- Circuit breaker status
- Delivery latency metrics

### 6. Checkout Session Manager

Manages user checkout sessions with cookie-based auth.

```typescript
interface CheckoutSessionManager {
  // Start checkout (exchange checkoutSessionId for session)
  startCheckout(checkoutSessionId: string): Promise<CheckoutStartResult>;
  
  // Authenticate user
  authenticate(sessionId: string, authMethod: AuthMethod): Promise<AuthResult>;
  
  // Refresh balance check
  refreshBalance(sessionId: string): Promise<RefreshResult>;
  
  // Authorize payment
  authorize(sessionId: string): Promise<AuthorizeResult>;
}

interface CheckoutStartResult {
  success: boolean;
  error?: 'account_required' | 'insufficient_funds_prefund_required';
  intent?: IntentDetails;
  depositInfo?: DepositInfo;
  fundingChecklist?: string[];
  warnings?: string[];
  failureModeWarnings?: FailureModeWarnings;
}

interface RefreshResult {
  sufficient: boolean;
  currentBalance: string;
  requiredAmount: string;
  depositInfo: DepositInfo;
  recommendedWaitSeconds: number; // 30
}

// Rate limiting: 1 refresh per 3 seconds per session
```

## Data Models

### PaymentIntent

```typescript
// ALL TIMESTAMPS IN MILLISECONDS (Ms suffix)
interface PaymentIntent {
  // Immutable core fields
  id: string;
  vendorId: string;
  vendorOrderId: string;
  amountUsdc: bigint; // 6 decimals, min 5_000_000
  destinationSplTokenAccount: string;
  memo: string; // "mesh:v1:{32 hex chars}"
  createdAtMs: number; // Unix ms
  createdSlot: number;
  
  // User wallet (set during checkout/start after auth)
  userId: string;
  userWalletPubkey: string; // MPC wallet pubkey (transfer authority)
  
  // Computed deadlines (all ms) - IMMUTABLE after creation
  authorizationDeadlineMs: number; // createdAtMs + 300_000
  maxFinalDeadlineMs: number; // createdAtMs + 645_000
  
  // Deterministic match windows (IMMUTABLE - computed at creation, never changed)
  // These prevent match logic from depending on mutable state timestamps
  matchWindowStartMs: number;    // createdAtMs - 60_000 (1 min before)
  matchWindowEndMs: number;      // maxFinalDeadlineMs + 60_000 (1 min buffer)
  lateMatchWindowEndMs: number;  // matchWindowEndMs + 300_000 + 60_000 (grace + buffer)
  
  // Mutable state
  status: IntentState;
  version: number; // Monotonic version for CAS (starts at 1, increments on every write)
  senderSplTokenAccount?: string; // Set after balance verification
  
  // State timestamps (all ms)
  authorizedAtMs?: number;
  broadcastingAtMs?: number;
  confirmingAtMs?: number;
  confirmedAtMs?: number;
  expiredAtMs?: number;
  failedAtMs?: number;
  graceEndsAtMs?: number; // expiredAtMs/failedAtMs + 300_000 (5min)
  
  // Execution tracking
  knownSignature?: string;
  knownSignatures?: SignatureInfo[]; // All signatures from signed tx
  broadcastUncertain?: boolean;
  failedReason?: FailedReason;
  
  // Confirmation evidence (stored separately, reference here)
  evidenceId?: string;
  evidencePending?: boolean;
}

// Intent creation - compute all windows deterministically
function createIntent(request: CreateIntentRequest): PaymentIntent {
  const createdAtMs = Date.now();
  const createdSlot = await getCurrentSlot();
  
  const authorizationDeadlineMs = createdAtMs + 300_000;  // 5 min
  const maxFinalDeadlineMs = createdAtMs + 645_000;       // 10.75 min
  
  // Match windows are IMMUTABLE - computed once at creation
  const matchWindowStartMs = createdAtMs - 60_000;        // 1 min before creation
  const matchWindowEndMs = maxFinalDeadlineMs + 60_000;   // 1 min after max deadline
  const graceWindowMs = 300_000;                          // 5 min grace
  const lateMatchWindowEndMs = matchWindowEndMs + graceWindowMs + 60_000;
  
  return {
    id: generateIntentId(),
    ...request,
    createdAtMs,
    createdSlot,
    authorizationDeadlineMs,
    maxFinalDeadlineMs,
    matchWindowStartMs,
    matchWindowEndMs,
    lateMatchWindowEndMs,
    status: 'CREATED',
    version: 1,
    memo: generateMemo(request),
  };
}

type IntentState =
  | 'CREATED'
  | 'AUTHORIZED'
  | 'BROADCASTING'
  | 'CONFIRMING'
  | 'CONFIRMED'
  | 'CONFIRMED_PENDING_EVIDENCE'
  | 'CONFIRMED_LATE'
  | 'EXPIRED'
  | 'FAILED';

type FailedReason =
  | 'broadcast_exhausted'
  | 'rpc_unavailable'
  | 'blockhash_expired_during_retry'
  | 'insufficient_funds_at_execution'
  | 'onchain_error'
  | 'invalid_signature'
  | 'policy_violation';

// Only these reasons allow late confirmation
const LATE_CONFIRMABLE_REASONS: FailedReason[] = [
  'broadcast_exhausted',
  'rpc_unavailable',
  'blockhash_expired_during_retry',
];
```

### AuthorizationArtifact

```typescript
interface AuthorizationArtifact {
  id: string;
  intentId: string;
  userId: string;
  createdAtMs: number;
  expiresAtMs: number;
  usedAtMs?: number;
  state: 'PENDING' | 'USED' | 'EXPIRED' | 'INVALIDATED';
}
```

### ConfirmationEvidence

Evidence is stored in a SEPARATE TABLE keyed by signature, not embedded in intent.
This prevents intent row bloat and allows evidence to be shared if needed.

```typescript
// Stored in separate evidence table, not in intent row
interface ConfirmationEvidence {
  signature: string;           // Primary key
  slot: number;
  blockTimeMs: number;         // Converted from Solana seconds
  fee: number;
  retrievedAtMs: number;
  
  // Raw transaction data (for audit/debugging)
  rawTransaction?: string;     // Base64 encoded
}

// Evidence retrieval state machine
interface EvidenceRetrieval {
  signature: string;
  intentId: string;
  status: 'pending' | 'retrieved' | 'failed_permanent';
  attempts: number;
  lastAttemptMs: number;
  nextAttemptMs?: number;
  createdAtMs: number;
}

// Evidence retrieval terminalization rules
const EVIDENCE_RETRIEVAL_CONFIG = {
  maxAttempts: 20,              // ~1 hour with backoff
  maxDurationMs: 60 * 60 * 1000, // 1 hour hard limit
  initialDelayMs: 5_000,        // 5 seconds
  maxDelayMs: 5 * 60 * 1000,    // 5 minutes max between attempts
  backoffMultiplier: 1.5,
};

async function processEvidenceRetrieval(retrieval: EvidenceRetrieval): Promise<void> {
  const now = Date.now();
  
  // Check hard time limit
  if (now - retrieval.createdAtMs > EVIDENCE_RETRIEVAL_CONFIG.maxDurationMs) {
    await terminateEvidenceRetrieval(retrieval, 'timeout');
    return;
  }
  
  // Check attempt limit
  if (retrieval.attempts >= EVIDENCE_RETRIEVAL_CONFIG.maxAttempts) {
    await terminateEvidenceRetrieval(retrieval, 'max_attempts');
    return;
  }
  
  // Attempt retrieval
  try {
    const tx = await safeRpc.getTransaction(retrieval.signature, {
      encoding: 'jsonParsed',
      commitment: 'finalized',
      maxSupportedTransactionVersion: 0,
    });
    
    if (tx) {
      // Success - store evidence
      await db.evidence.create({
        data: {
          signature: retrieval.signature,
          slot: tx.slot,
          blockTimeMs: tx.blockTime ? tx.blockTime * 1000 : now,
          fee: tx.meta?.fee ?? 0,
          retrievedAtMs: now,
        },
      });
      
      // Update intent
      await intentMutator.updateFields(
        retrieval.intentId,
        // Need to fetch current version
        (await db.intent.findUnique({ where: { id: retrieval.intentId } }))!.version,
        'CONFIRMED_PENDING_EVIDENCE',
        { evidenceId: retrieval.signature, evidencePending: false }
      );
      
      // Transition to CONFIRMED
      // ... (handle stale as per CAS rules)
      
      // Emit evidence_available webhook
      await webhookService.emit({
        type: 'payment.evidence_available',
        intentId: retrieval.intentId,
        finality: 'final',
        signature: retrieval.signature,
        // ...
      });
      
      // Mark retrieval complete
      await db.evidenceRetrieval.update({
        where: { signature: retrieval.signature },
        data: { status: 'retrieved' },
      });
      
      return;
    }
  } catch (err) {
    logger.warn('evidence_retrieval_attempt_failed', {
      signature: retrieval.signature,
      attempt: retrieval.attempts + 1,
      err,
    });
  }
  
  // Schedule next attempt with backoff
  const delay = Math.min(
    EVIDENCE_RETRIEVAL_CONFIG.initialDelayMs * 
      Math.pow(EVIDENCE_RETRIEVAL_CONFIG.backoffMultiplier, retrieval.attempts),
    EVIDENCE_RETRIEVAL_CONFIG.maxDelayMs
  );
  
  await db.evidenceRetrieval.update({
    where: { signature: retrieval.signature },
    data: {
      attempts: retrieval.attempts + 1,
      lastAttemptMs: now,
      nextAttemptMs: now + delay,
    },
  });
}

// Terminalization: after 1 hour, stop retrying and keep state as CONFIRMED
// Evidence is optional enrichment, not part of correctness
async function terminateEvidenceRetrieval(
  retrieval: EvidenceRetrieval,
  reason: 'timeout' | 'max_attempts'
): Promise<void> {
  logger.warn('evidence_retrieval_terminated', {
    signature: retrieval.signature,
    intentId: retrieval.intentId,
    reason,
    attempts: retrieval.attempts,
  });
  
  // Mark retrieval as permanently failed
  await db.evidenceRetrieval.update({
    where: { signature: retrieval.signature },
    data: { status: 'failed_permanent' },
  });
  
  // Transition intent from CONFIRMED_PENDING_EVIDENCE to CONFIRMED
  // with evidencePending=true permanently
  const intent = await db.intent.findUnique({ where: { id: retrieval.intentId } });
  if (intent && intent.status === 'CONFIRMED_PENDING_EVIDENCE') {
    await intentMutator.transitionState(
      intent.id,
      intent.version,
      'CONFIRMED_PENDING_EVIDENCE',
      'CONFIRMED',
      { evidencePending: true } // Stays true - evidence never retrieved
    );
  }
  
  metrics.emit('evidence_retrieval_failed_permanent', {
    intentId: retrieval.intentId,
    reason,
  });
}
```

### Vendor Configuration

```typescript
interface VendorConfig {
  id: string;
  name: string;
  apiKeyHash: string;
  webhookUrl: string;
  webhookSecretHash: string;
  destinationSplTokenAccount: string;
  verifiedOwnerPubkey: string;
  
  // Registered destinations (beyond derived ATA)
  registeredDestinations?: VendorDestination[];
  
  // Capabilities (Req 20, 26)
  capabilities: {
    allowOrderIdReuseAfterTerminal: boolean; // default: false
    handlesConfirmedLate: boolean; // required: true
    delayProvisionalTerminalWebhooks: boolean; // default: TRUE (see below)
  };
  
  // Limits
  dailyFeeBudgetSol: number; // default: 1
  maxConcurrentInflight: number; // default: 50
  
  // KYB status
  kybVerified: boolean;
  kybVerifiedAt?: number;
  
  // Webhook delivery state
  webhookPinnedIps?: string[];
  webhookPinnedAtMs?: number;
}

/**
 * Provisional Terminal Webhook Behavior (delayProvisionalTerminalWebhooks)
 * 
 * When an intent reaches EXPIRED or FAILED, it's "provisionally terminal" - 
 * it might still late-confirm within the grace window.
 * 
 * delayProvisionalTerminalWebhooks = true (DEFAULT - RECOMMENDED):
 *   - Wait until grace window expires before emitting terminal webhook
 *   - If late confirmation occurs during grace, emit payment.confirmed_late instead
 *   - No "reversal" scenario - vendor only sees final state
 *   - Recommended for: most vendors (simpler integration)
 *   - Tradeoff: delayed notification (up to 5 min) for truly failed payments
 * 
 * delayProvisionalTerminalWebhooks = false (OPT-IN for advanced vendors):
 *   - Emit payment.expired/payment.failed immediately
 *   - Include finality='provisional' and graceEndsAtMs in payload
 *   - If late confirmation occurs, emit payment.confirmed_late with supersedesEventIds
 *   - Vendor MUST handle potential reversal of terminal state
 *   - Recommended for: vendors who want immediate notification AND can handle reversals
 * 
 * DEFAULT IS TRUE because:
 *   - Most vendors implement webhooks badly and can't handle state reversals
 *   - "Order cancelled then un-cancelled" causes operational chaos
 *   - 5 min delay for truly failed payments is acceptable tradeoff
 *   - Vendors who want immediate notification can opt-in with understanding of complexity
 */

// Webhook emission logic for provisional terminals
async function emitTerminalWebhook(
  intent: PaymentIntent,
  vendor: VendorConfig,
  terminalState: 'EXPIRED' | 'FAILED'
): Promise<void> {
  const eventType = terminalState === 'EXPIRED' ? 'payment.expired' : 'payment.failed';
  const eventId = generateEventId();
  
  if (vendor.capabilities.delayProvisionalTerminalWebhooks) {
    // DEFAULT BEHAVIOR: Schedule delayed emission at grace window end
    // This prevents "order cancelled then un-cancelled" confusion
    await scheduleDelayedWebhook({
      intentId: intent.id,
      vendorId: vendor.id,
      eventId, // Pre-generate so we can reference it later
      eventType,
      emitAtMs: intent.graceEndsAtMs!,
      // If intent transitions to CONFIRMED_LATE before this fires, cancel it
      cancelOnStates: ['CONFIRMED_LATE'],
      // When it fires, it will be final
      finality: 'final',
    });
    
    logger.info('terminal_webhook_delayed', {
      intentId: intent.id,
      eventType,
      emitAtMs: intent.graceEndsAtMs,
    });
  } else {
    // OPT-IN BEHAVIOR: Emit immediately with provisional finality
    // Store the event ID so we can reference it in supersedes
    await db.webhookEvent.create({
      data: {
        id: eventId,
        intentId: intent.id,
        vendorId: vendor.id,
        eventType,
        finality: 'provisional',
        createdAtMs: Date.now(),
      },
    });
    
    await webhookService.emit({
      id: eventId,
      type: eventType,
      intentId: intent.id,
      vendorId: vendor.id,
      vendorOrderId: intent.vendorOrderId,
      status: terminalState,
      timestampMs: Date.now(),
      finality: 'provisional', // CRITICAL: vendor must check this
      graceEndsAtMs: intent.graceEndsAtMs,
      recommendedAction: 'do_not_ship', // Clear guidance
    });
  }
}

// When late confirmation occurs
async function emitLateConfirmationWebhook(
  intent: PaymentIntent,
  vendor: VendorConfig
): Promise<void> {
  // Cancel any pending delayed terminal webhook
  await cancelDelayedWebhook(intent.id);
  
  // Find any provisional terminal events we emitted (for supersedes)
  const provisionalEvents = await db.webhookEvent.findMany({
    where: {
      intentId: intent.id,
      eventType: { in: ['payment.expired', 'payment.failed'] },
      finality: 'provisional',
    },
    select: { id: true, eventType: true },
  });
  
  await webhookService.emit({
    id: generateEventId(),
    type: 'payment.confirmed_late',
    intentId: intent.id,
    vendorId: vendor.id,
    vendorOrderId: intent.vendorOrderId,
    status: 'CONFIRMED_LATE',
    timestampMs: Date.now(),
    finality: 'final',
    signature: intent.knownSignature,
    // Reference specific event IDs being superseded (not just types)
    supersedesEventIds: provisionalEvents.map(e => e.id),
    supersedesEventTypes: provisionalEvents.map(e => e.eventType),
    recommendedAction: 'ship', // Clear guidance
  });
}
```

## State Machine

### State Transition Diagram

```
                                    ┌──────────────────────────────────────┐
                                    │                                      │
                                    ▼                                      │
┌─────────┐  user authorizes  ┌────────────┐  execution starts  ┌─────────────────┐
│ CREATED │ ────────────────▶ │ AUTHORIZED │ ─────────────────▶ │  BROADCASTING   │
└─────────┘                   └────────────┘                    └─────────────────┘
     │                              │                                  │
     │ timeout                      │ timeout                          │
     │                              │                                  ├─── broadcast success
     │                              │                                  │         │
     │                              │                                  │         ▼
     │                              │                                  │   ┌────────────┐
     │                              │                                  │   │ CONFIRMING │
     │                              │                                  │   └────────────┘
     │                              │                                  │         │
     │                              │                                  │         ├─── finalized + evidence OK
     │                              │                                  │         │         │
     │                              │                                  │         │         ▼
     │                              │                                  │         │   ┌───────────┐
     │                              │                                  │         │   │ CONFIRMED │
     │                              │                                  │         │   └───────────┘
     │                              │                                  │         │
     │                              │                                  │         ├─── finalized + evidence pending
     │                              │                                  │         │         │
     │                              │                                  │         │         ▼
     │                              │                                  │         │   ┌─────────────────────────────┐
     │                              │                                  │         │   │ CONFIRMED_PENDING_EVIDENCE  │
     │                              │                                  │         │   └─────────────────────────────┘
     │                              │                                  │         │         │
     │                              │                                  │         │         │ evidence retrieved
     │                              │                                  │         │         ▼
     │                              │                                  │         │   ┌───────────┐
     │                              │                                  │         └──▶│ CONFIRMED │
     │                              │                                  │             └───────────┘
     │                              │                                  │
     │                              │                                  ├─── broadcast failed (retries exhausted)
     │                              │                                  │         │
     ▼                              ▼                                  ▼         ▼
┌─────────┐◀────────────────────────────────────────────────────────────────┬─────────┐
│ EXPIRED │                                                                 │ FAILED  │
└─────────┘                                                                 └─────────┘
     │                                                                           │
     │ late confirm (within grace)                    late confirm (within grace)│
     │                                                                           │
     └───────────────────────────────┬───────────────────────────────────────────┘
                                     │
                                     ▼
                              ┌────────────────┐
                              │ CONFIRMED_LATE │
                              └────────────────┘
```

**Transition Rules:**
- CREATED → AUTHORIZED: User confirms authorization
- CREATED → EXPIRED: authorizationDeadlineMs exceeded
- AUTHORIZED → BROADCASTING: Execution worker picks up intent
- AUTHORIZED → EXPIRED: 30s timeout from authorizedAtMs
- BROADCASTING → CONFIRMING: Broadcast returns signature
- BROADCASTING → FAILED: All broadcast attempts exhausted
- CONFIRMING → CONFIRMED: Finalized on-chain, evidence retrieved
- CONFIRMING → CONFIRMED_PENDING_EVIDENCE: Finalized, evidence temporarily unavailable
- CONFIRMING → FAILED: Finalized but meta.err != null
- CONFIRMING → EXPIRED: 300s timeout from confirmingAtMs
- CONFIRMED_PENDING_EVIDENCE → CONFIRMED: Evidence retrieved (internal)
- EXPIRED → CONFIRMED_LATE: Late confirmation within grace window
- FAILED → CONFIRMED_LATE: Late confirmation within grace window (only for LATE_CONFIRMABLE_REASONS)

### Timeout Enforcement

| State | Max Duration | Tracked From |
|-------|--------------|--------------|
| CREATED | 300s | createdAt |
| AUTHORIZED | 30s | authorizedAt |
| BROADCASTING | 15s | broadcastingAt |
| CONFIRMING | 300s | confirmingAt |

### Compare-and-Swap Implementation

**Critical Invariant:** ALL writes to PaymentIntent MUST go through versioned CAS. No direct field updates allowed.

**Note:** This uses conditional UPDATE with version check (optimistic concurrency). Validation happens BEFORE any write.

### Mandatory Stale Handling (CRITICAL)

With multiple concurrent writers (Execution, Observer/Matching, Timeout sweeper, Evidence retriever, Webhook scheduler), stale results are routine. Silent drops are deadly in payments.

**Hard Rule:** On stale result, callers MUST either:
1. Re-read and re-derive next action from current state, OR
2. Enqueue a compensating job, OR
3. Stop (idempotent no-op - only valid if current state is acceptable)

The return type forces explicit handling - callers cannot ignore stale results.

```typescript
// ALL intent mutations MUST use this interface
interface IntentMutator {
  // State transition with version CAS
  transitionState(
    intentId: string,
    expectedVersion: number,
    expectedState: IntentState,
    newState: IntentState,
    metadata: TransitionMetadata
  ): Promise<TransitionOutcome>;
  
  // Field update WITHOUT state change (still requires version CAS)
  // Use for: setting knownSignature, updating evidence, etc.
  updateFields(
    intentId: string,
    expectedVersion: number,
    expectedState: IntentState, // Must match - no updates to wrong-state intents
    fields: Partial<PaymentIntent>
  ): Promise<UpdateOutcome>;
  
  // Atomic: set fields AND transition in one CAS
  // Use for: setting knownSignature during BROADCASTING→CONFIRMING
  transitionWithFields(
    intentId: string,
    expectedVersion: number,
    expectedState: IntentState,
    newState: IntentState,
    fields: Partial<PaymentIntent>,
    metadata: TransitionMetadata
  ): Promise<TransitionOutcome>;
}

// Discriminated union forces callers to handle all cases
type TransitionOutcome =
  | { type: 'success'; intent: PaymentIntent }
  | { type: 'stale'; currentIntent: PaymentIntent; reason: 'version_mismatch' | 'state_mismatch' }
  | { type: 'rejected'; intent: PaymentIntent; reason: 'invalid_transition' | 'guard_failed'; detail?: string };

type UpdateOutcome =
  | { type: 'success'; intent: PaymentIntent }
  | { type: 'stale'; currentIntent: PaymentIntent };

// Example: Execution worker handling stale results correctly
async function executeIntentWithStaleHandling(intentId: string): Promise<void> {
  const intent = await db.intent.findUnique({ where: { id: intentId } });
  if (!intent) return;
  
  // Attempt transition AUTHORIZED → BROADCASTING
  const outcome = await intentMutator.transitionState(
    intentId,
    intent.version,
    'AUTHORIZED',
    'BROADCASTING',
    {}
  );
  
  // MUST handle all outcome types - TypeScript enforces this
  switch (outcome.type) {
    case 'success':
      // Proceed with execution
      await performBroadcast(outcome.intent);
      break;
      
    case 'stale':
      // Re-derive action from current state
      const current = outcome.currentIntent;
      if (current.status === 'BROADCASTING') {
        // Another worker already started - idempotent no-op
        logger.info('execution_already_started', { intentId });
        return;
      }
      if (current.status === 'EXPIRED' || current.status === 'FAILED') {
        // Intent already terminal - no action needed
        logger.info('execution_skipped_terminal', { intentId, status: current.status });
        return;
      }
      if (current.status === 'AUTHORIZED') {
        // Version changed but still authorized - retry with new version
        logger.info('execution_retry_new_version', { intentId });
        return executeIntentWithStaleHandling(intentId); // Recursive retry
      }
      // Unexpected state - log and investigate
      logger.error('execution_unexpected_state', { intentId, status: current.status });
      break;
      
    case 'rejected':
      // Invalid transition or guard failed - this is a bug
      logger.error('execution_transition_rejected', { 
        intentId, 
        reason: outcome.reason,
        detail: outcome.detail,
      });
      break;
  }
}

// Example: Observer handling stale during confirmation
async function confirmIntentWithStaleHandling(
  intentId: string,
  signature: string,
  evidence: ConfirmationEvidence
): Promise<void> {
  const intent = await db.intent.findUnique({ where: { id: intentId } });
  if (!intent) return;
  
  // Use transitionWithFields to atomically set signature + transition
  const outcome = await intentMutator.transitionWithFields(
    intentId,
    intent.version,
    'CONFIRMING',
    'CONFIRMED',
    { knownSignature: signature, evidence },
    {}
  );
  
  switch (outcome.type) {
    case 'success':
      await webhookService.emit({ type: 'payment.confirmed', ... });
      break;
      
    case 'stale':
      const current = outcome.currentIntent;
      if (current.status === 'CONFIRMED' || current.status === 'CONFIRMED_LATE') {
        // Already confirmed - check if same signature
        if (current.knownSignature === signature) {
          logger.info('confirmation_idempotent', { intentId });
        } else {
          logger.error('confirmation_signature_conflict', { 
            intentId, 
            existing: current.knownSignature,
            attempted: signature,
          });
        }
        return;
      }
      if (current.status === 'EXPIRED' || current.status === 'FAILED') {
        // Try late confirmation instead
        await attemptLateConfirmation(current, signature, evidence);
        return;
      }
      logger.warn('confirmation_stale_unexpected', { intentId, status: current.status });
      break;
      
    case 'rejected':
      logger.error('confirmation_rejected', { intentId, reason: outcome.reason });
      break;
  }
}

async function transitionState(
  intentId: string,
  expectedVersion: number,
  expectedState: IntentState,
  newState: IntentState,
  metadata: TransitionMetadata
): Promise<TransitionOutcome> {
  return await db.$transaction(async (tx) => {
    // 1. Load current state
    const intent = await tx.intent.findUnique({ where: { id: intentId } });
    
    if (!intent) {
      throw new IntentNotFoundError(intentId);
    }
    
    // 2. Check version matches (prevents ALL races, not just state races)
    if (intent.version !== expectedVersion) {
      return { type: 'stale', currentIntent: intent, reason: 'version_mismatch' };
    }
    
    // 3. Check expected state matches
    if (intent.status !== expectedState) {
      return { type: 'stale', currentIntent: intent, reason: 'state_mismatch' };
    }
    
    // 4. Validate transition is legal BEFORE any write
    if (!isValidTransition(expectedState, newState)) {
      logger.error('invalid_state_transition', {
        intentId,
        from: expectedState,
        to: newState,
      });
      return { type: 'rejected', intent, reason: 'invalid_transition' };
    }
    
    // 5. Validate guards pass BEFORE any write
    const guardResult = validateTransitionGuards(intent, newState, metadata);
    if (!guardResult.valid) {
      logger.error('transition_guard_failed', {
        intentId,
        from: expectedState,
        to: newState,
        guard: guardResult.failedGuard,
      });
      return { 
        type: 'rejected', 
        intent, 
        reason: 'guard_failed',
        detail: guardResult.failedGuard,
      };
    }
    
    // 6. NOW perform the conditional update with VERSION check
    const updateResult = await tx.intent.updateMany({
      where: { 
        id: intentId, 
        version: expectedVersion, // VERSION CAS (not just status)
        status: expectedState,
      },
      data: {
        status: newState,
        version: expectedVersion + 1, // Increment version
        ...getTimestampFieldsMs(newState),
        ...metadata,
      },
    });
    
    if (updateResult.count === 0) {
      // Race condition: version or state changed between read and write
      const currentIntent = await tx.intent.findUnique({ where: { id: intentId } });
      return { type: 'stale', currentIntent: currentIntent!, reason: 'version_mismatch' };
    }
    
    // 7. Append audit log (inside transaction)
    await tx.auditLog.create({
      data: {
        intentId,
        fromState: expectedState,
        toState: newState,
        fromVersion: expectedVersion,
        toVersion: expectedVersion + 1,
        timestampMs: Date.now(),
        metadata,
      },
    });
    
    const updated = await tx.intent.findUnique({ where: { id: intentId } });
    return { type: 'success', intent: updated! };
  });
}

// Atomic field update + state transition (e.g., set knownSignature during BROADCASTING→CONFIRMING)
async function transitionWithFields(
  intentId: string,
  expectedVersion: number,
  expectedState: IntentState,
  newState: IntentState,
  fields: Partial<PaymentIntent>,
  metadata: TransitionMetadata
): Promise<TransitionOutcome> {
  // Validate fields don't include forbidden ones
  const FORBIDDEN_IN_FIELDS = ['status', 'version'];
  for (const field of Object.keys(fields)) {
    if (FORBIDDEN_IN_FIELDS.includes(field)) {
      throw new Error(`Field ${field} cannot be set via transitionWithFields()`);
    }
  }
  
  return await db.$transaction(async (tx) => {
    const intent = await tx.intent.findUnique({ where: { id: intentId } });
    if (!intent) throw new IntentNotFoundError(intentId);
    
    if (intent.version !== expectedVersion) {
      return { type: 'stale', currentIntent: intent, reason: 'version_mismatch' };
    }
    if (intent.status !== expectedState) {
      return { type: 'stale', currentIntent: intent, reason: 'state_mismatch' };
    }
    if (!isValidTransition(expectedState, newState)) {
      return { type: 'rejected', intent, reason: 'invalid_transition' };
    }
    const guardResult = validateTransitionGuards(intent, newState, metadata);
    if (!guardResult.valid) {
      return { type: 'rejected', intent, reason: 'guard_failed', detail: guardResult.failedGuard };
    }
    
    const updateResult = await tx.intent.updateMany({
      where: { id: intentId, version: expectedVersion, status: expectedState },
      data: {
        ...fields,
        status: newState,
        version: expectedVersion + 1,
        ...getTimestampFieldsMs(newState),
        ...metadata,
      },
    });
    
    if (updateResult.count === 0) {
      const currentIntent = await tx.intent.findUnique({ where: { id: intentId } });
      return { type: 'stale', currentIntent: currentIntent!, reason: 'version_mismatch' };
    }
    
    await tx.auditLog.create({
      data: {
        intentId,
        fromState: expectedState,
        toState: newState,
        fromVersion: expectedVersion,
        toVersion: expectedVersion + 1,
        timestampMs: Date.now(),
        metadata,
        fieldsUpdated: Object.keys(fields),
      },
    });
    
    const updated = await tx.intent.findUnique({ where: { id: intentId } });
    return { type: 'success', intent: updated! };
  });
}

// Field update WITHOUT state change (e.g., updating evidence after confirmation)
// STILL requires version CAS to prevent races
async function updateFields(
  intentId: string,
  expectedVersion: number,
  expectedState: IntentState,
  fields: Partial<PaymentIntent>
): Promise<UpdateOutcome> {
  // Forbidden fields that can only be set via transitionState
  const TRANSITION_ONLY_FIELDS = ['status', 'version', 'authorizedAtMs', 'broadcastingAtMs', 
    'confirmingAtMs', 'confirmedAtMs', 'expiredAtMs', 'failedAtMs', 'graceEndsAtMs'];
  
  for (const field of Object.keys(fields)) {
    if (TRANSITION_ONLY_FIELDS.includes(field)) {
      throw new Error(`Field ${field} can only be set via transitionState()`);
    }
  }
  
  const updateResult = await db.intent.updateMany({
    where: {
      id: intentId,
      version: expectedVersion,
      status: expectedState,
    },
    data: {
      ...fields,
      version: expectedVersion + 1,
    },
  });
  
  if (updateResult.count === 0) {
    const current = await db.intent.findUnique({ where: { id: intentId } });
    return { type: 'stale', currentIntent: current! };
  }
  
  const updated = await db.intent.findUnique({ where: { id: intentId } });
  return { type: 'success', intent: updated! };
}
```

**Hard Rule:** No code path may write to `intent` table except through `transitionState()`, `transitionWithFields()`, or `updateFields()`. All require version CAS. This prevents:
- Split-brain state from concurrent workers
- Partial updates that bypass guards
- Evidence/signature updates racing with state transitions
- Silent drops from ignored stale results

// Transition guards beyond state graph validity
interface GuardResult {
  valid: boolean;
  failedGuard?: string;
}

function validateTransitionGuards(
  intent: PaymentIntent,
  newState: IntentState,
  metadata: TransitionMetadata
): GuardResult {
  // AUTHORIZED → FAILED requires specific reasons
  if (intent.status === 'AUTHORIZED' && newState === 'FAILED') {
    const allowedReasons: FailedReason[] = ['policy_violation'];
    if (!metadata.failedReason || !allowedReasons.includes(metadata.failedReason)) {
      return { valid: false, failedGuard: 'authorized_to_failed_requires_policy_violation' };
    }
  }
  
  // BROADCASTING → FAILED requires broadcast-related reasons
  if (intent.status === 'BROADCASTING' && newState === 'FAILED') {
    const allowedReasons: FailedReason[] = [
      'broadcast_exhausted',
      'rpc_unavailable',
      'blockhash_expired_during_retry',
    ];
    if (!metadata.failedReason || !allowedReasons.includes(metadata.failedReason)) {
      return { valid: false, failedGuard: 'broadcasting_to_failed_requires_broadcast_reason' };
    }
  }
  
  // CONFIRMING → FAILED requires onchain_error
  if (intent.status === 'CONFIRMING' && newState === 'FAILED') {
    if (metadata.failedReason !== 'onchain_error') {
      return { valid: false, failedGuard: 'confirming_to_failed_requires_onchain_error' };
    }
  }
  
  // EXPIRED/FAILED → CONFIRMED_LATE requires late-confirmable reason
  if ((intent.status === 'EXPIRED' || intent.status === 'FAILED') && newState === 'CONFIRMED_LATE') {
    // EXPIRED can always late-confirm
    if (intent.status === 'FAILED') {
      if (!intent.failedReason || !LATE_CONFIRMABLE_REASONS.includes(intent.failedReason)) {
        return { valid: false, failedGuard: 'failed_to_confirmed_late_requires_late_confirmable_reason' };
      }
    }
    // Must be within grace window
    if (intent.graceEndsAtMs && Date.now() > intent.graceEndsAtMs) {
      return { valid: false, failedGuard: 'grace_window_expired' };
    }
  }
  
  return { valid: true };
}

function getTimestampFieldsMs(state: IntentState): Partial<PaymentIntent> {
  const now = Date.now();
  switch (state) {
    case 'AUTHORIZED':
      return { authorizedAtMs: now };
    case 'BROADCASTING':
      return { broadcastingAtMs: now };
    case 'CONFIRMING':
      return { confirmingAtMs: now };
    case 'CONFIRMED':
    case 'CONFIRMED_PENDING_EVIDENCE':
    case 'CONFIRMED_LATE':
      return { confirmedAtMs: now };
    case 'EXPIRED':
      return { expiredAtMs: now, graceEndsAtMs: now + 5 * 60 * 1000 };
    case 'FAILED':
      return { failedAtMs: now, graceEndsAtMs: now + 5 * 60 * 1000 };
    default:
      return {};
  }
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Non-Custodial Invariant

*For any* transaction built by the Execution Engine, the fee payer SHALL be the Mesh fee wallet AND the SPL token transfer authority SHALL be the user's MPC wallet pubkey. Mesh fee wallet MUST NOT appear as token authority for any transfer instruction.

**Validates: Requirements 3.2, 6.1, 6.4**

### Property 2: Single-Use Authorization

*For any* AuthorizationArtifact, once it transitions to USED state, any subsequent attempt to use it for signing MUST be rejected. Additionally, the amount and destination locked at authorization time MUST match the transaction exactly.

**Validates: Requirements 2.5, 9.1, 9.2**

### Property 3: Exact Amount Matching

*For any* ChainEvent and PaymentIntent pair, the matching engine SHALL return matched=true ONLY IF the transfer amount equals intent.amountUsdc exactly (no tolerance). Partial payments (amount < intent) and overpayments (amount > intent) MUST NOT match.

**Validates: Requirements 4.1, 28.1, 28.2, 28.3**

### Property 4: Memo Uniqueness and Format

*For any* set of PaymentIntents, all memos SHALL be globally unique. Each memo SHALL follow the format "mesh:v1:{32 hex chars}" where the hash is derived from (intentId + vendorId + amountUsdc + createdAt).

**Validates: Requirements 15.1, 15.2, 15.3, 15.4**

### Property 5: Time-Primary Matching Window

*For any* ChainEvent with blockTimeMs (or firstObservedAtMs as fallback), the event SHALL only be considered a candidate match for intents where:
- blockTimeMs >= intent.createdAtMs - 60_000
- blockTimeMs <= intent.maxFinalDeadlineMs + graceWindow + 60_000

Events outside this window MUST NOT match regardless of other criteria.

**Validates: Requirements 37.1, 37.5**

### Property 6: State Machine Validity

*For any* state transition attempt, the transition SHALL succeed ONLY IF it is in the valid transition set. Invalid transitions MUST be rejected and logged. All transitions MUST use compare-and-swap on prior state.

**Validates: Requirements 12.2, 12.4, 12.8**

### Property 7: Grace Window Late Confirmation

*For any* intent in EXPIRED or FAILED state with a late-confirmable failedReason, if a matching transaction is confirmed before graceEndsAtMs, the intent SHALL transition to CONFIRMED_LATE. After graceEndsAtMs, no transition is allowed.

**Validates: Requirements 12.7, 26.2, 26.3, 26.4, 26.7**

### Property 8: Intent Serialization Round-Trip

*For any* valid PaymentIntent object, serializing to JSON then deserializing SHALL produce an equivalent object with all fields preserved.

**Note:** `amountUsdc` is stored as `bigint` internally but serialized as `string` in JSON (since JSON cannot represent BigInt). The round-trip property holds when using the custom serializer/deserializer.

```typescript
// Serialization boundary: bigint <-> string
interface PaymentIntentJson {
  // ... all fields same as PaymentIntent except:
  amountUsdc: string; // "5000000" not 5000000n
}

function serializeIntent(intent: PaymentIntent): string {
  const json: PaymentIntentJson = {
    ...intent,
    amountUsdc: intent.amountUsdc.toString(),
  };
  return JSON.stringify(json);
}

function deserializeIntent(json: string): PaymentIntent {
  const parsed: PaymentIntentJson = JSON.parse(json);
  return {
    ...parsed,
    amountUsdc: BigInt(parsed.amountUsdc),
  };
}

// Property test
property('intent_serialization_roundtrip', () => {
  const intent = arbitraryValidIntent();
  const serialized = serializeIntent(intent);
  const deserialized = deserializeIntent(serialized);
  assert(intentsEqual(intent, deserialized));
});
```

**Validates: Requirements 7.1, 7.2, 7.3**

### Property 9: Prefund Gate Enforcement

*For any* checkout session, authorization SHALL be blocked until the user's USDC balance in their derived ATA is >= intent.amountUsdc. The senderSplTokenAccount field SHALL only be persisted after successful balance verification.

**Validates: Requirements 43.4, 43.5, 25.4**

### Property 10: Signing Policy Validation

*For any* transaction submitted for MPC signing, the SigningPolicy.validateIntentToTransaction check MUST pass. If the transaction's amount, destination, sender, or memo differs from the intent, signing MUST be rejected with policy_violation.

**Validates: Requirements 2.4, 2.5**

### Property 11: Webhook Idempotency Key Stability

*For any* webhook event, the Mesh-Idempotency-Key header SHALL be computed as {intentId}_{eventType} and SHALL remain stable across retries and replays. Different delivery attempts of the same event MUST use the same idempotency key.

**Validates: Requirements 11.3, 11.9, 46.1**

### Property 12: Timestamp Unit Consistency

*For any* ChainEvent normalized from a provider payload, blockTimeMs SHALL be in milliseconds (Solana blockTime seconds * 1000). All internal timestamp comparisons SHALL use millisecond units consistently.

**Validates: Requirements 37.1, 37.4 (implicit)**

### Property 13: Destination ATA Validation

*For any* intent creation request, the destinationSplTokenAccount SHALL be validated as EITHER:
1. The derived ATA of the vendor's verified pubkey + USDC_MINT (automatic), OR
2. A vendor-registered destination with proof of control (explicit registration)

Destinations not matching either criterion MUST be rejected.

**Vendor-Registered Destinations:**
Vendors may register additional destination ATAs beyond their derived ATA. Registration requires:
- Proof of control: signed message from the ATA's owner pubkey
- Explicit registration via vendor API
- Stored in vendor config with owner pubkey for audit

This allows vendors to use:
- Multi-sig controlled ATAs
- Program-owned ATAs (e.g., escrow contracts)
- ATAs owned by different keys than their primary verified pubkey

```typescript
interface VendorDestination {
  ata: string;                    // The SPL token account address
  ownerPubkey: string;            // Who controls this ATA
  registeredAtMs: number;
  proofSignature: string;         // Signed message proving control
  proofMessage: string;           // "mesh:register:{vendorId}:{ata}:{timestamp}"
}

// Validation at intent creation
async function validateDestination(
  vendorId: string,
  destinationAta: string
): Promise<{ valid: boolean; error?: string }> {
  const vendor = await getVendor(vendorId);
  
  // Option 1: Derived ATA from verified pubkey
  const derivedAta = getAssociatedTokenAddress(
    USDC_MINT,
    new PublicKey(vendor.verifiedOwnerPubkey)
  );
  if (destinationAta === derivedAta.toBase58()) {
    return { valid: true };
  }
  
  // Option 2: Explicitly registered destination
  const registered = vendor.registeredDestinations?.find(
    d => d.ata === destinationAta
  );
  if (registered) {
    return { valid: true };
  }
  
  return { 
    valid: false, 
    error: 'destination_not_authorized' 
  };
}
```

**Validates: Requirements 47.2, 47.3, 47.4**

### Property 14: VendorOrderId Uniqueness

*For any* (vendorId, vendorOrderId) tuple, creating an intent with a duplicate tuple SHALL return the existing intent (idempotent lookup). New intents MUST have unique vendorOrderId per vendor (unless allowOrderIdReuseAfterTerminal=true and prior intent is permanently terminal).

**Validates: Requirements 20.1, 20.2, 20.6, 20.7**

### Property 15: Observer Source Invariant

*For any* code path that invokes getSignaturesForAddress, the check isAnyIndexedSourceHealthy() MUST return false. Violations MUST throw and log as critical errors.

**Validates: Requirements 29.7, 37A.8, 37A.9**

### Property 16: Multi-Transfer Transaction Handling

*For any* transaction containing multiple USDC transfers, the matching engine SHALL:
1. Find ALL transfers matching (destination, source, amount, mint)
2. Require EXACTLY ONE matching transfer (reject if zero or multiple)
3. Verify memo via getTransaction equals intent.memo (indexer memo is hint only)
4. If memo is missing from transaction, treat as non-match

This prevents false positives when a single transaction contains multiple transfers to the same destination.

**Validates: Requirements 4.1, 15.6, 37.6, 37.9**

### Property 17: Verification Never Uses Address Discovery

*For any* call to verifyMatch(), the implementation SHALL only use:
- `getTransaction(signature, finalized)` ✓
- `getSignatureStatuses([signature])` ✓ (for known-signature safety net)

And SHALL NEVER use:
- `getSignaturesForAddress` ✗

Even if RPC is down during verification, the system SHALL NOT fall back to address discovery. Instead, it SHALL either:
- Transition to CONFIRMED_PENDING_EVIDENCE (if indexer reported success)
- Keep in CONFIRMING and retry verification later

**Validates: Requirements 29.4, 34.1, 49.3**

### Property 18: IntentId Global Uniqueness

*For any* PaymentIntent, the `id` field SHALL be globally unique across all intents, all vendors, all time. This is enforced via:
- UUID v4 generation (122 bits of randomness)
- Database primary key constraint

The intentId appears in the memo (`mesh:v1:{hash}`) and is used for:
- Webhook idempotency keys
- Audit log correlation
- API lookups

**Validates: Requirements 15.1, 15.2**

### Property 19: Signature Deduplication

*For any* transaction signature, once it has been used to confirm an intent, it SHALL NOT be used to confirm any other intent. This prevents:
- Double-spend attacks where one transaction is claimed by multiple intents
- Replay attacks where old signatures are resubmitted

```typescript
// Signature deduplication check during matching
async function checkSignatureNotUsed(
  signature: string,
  candidateIntentId: string
): Promise<{ available: boolean; usedByIntentId?: string }> {
  // Check if signature already used by ANY intent
  const existing = await db.intent.findFirst({
    where: {
      knownSignature: signature,
      status: { in: ['CONFIRMED', 'CONFIRMED_PENDING_EVIDENCE', 'CONFIRMED_LATE'] },
    },
    select: { id: true },
  });
  
  if (existing && existing.id !== candidateIntentId) {
    logger.warn('signature_already_used', {
      signature,
      candidateIntentId,
      usedByIntentId: existing.id,
    });
    return { available: false, usedByIntentId: existing.id };
  }
  
  return { available: true };
}

// Called before confirming an intent
async function confirmIntent(
  intent: PaymentIntent,
  signature: string,
  evidence: ConfirmationEvidence
): Promise<ConfirmResult> {
  // 1. Check signature not already used
  const sigCheck = await checkSignatureNotUsed(signature, intent.id);
  if (!sigCheck.available) {
    logger.error('signature_reuse_attempt', {
      intentId: intent.id,
      signature,
      usedByIntentId: sigCheck.usedByIntentId,
    });
    return { 
      success: false, 
      error: 'signature_already_used',
      usedByIntentId: sigCheck.usedByIntentId,
    };
  }
  
  // 2. Proceed with confirmation (CAS will prevent races)
  return await intentMutator.transitionState(
    intent.id,
    intent.version,
    intent.status,
    'CONFIRMED',
    { knownSignature: signature, evidence }
  );
}
```

**Database Constraint:**
```sql
-- Unique constraint on knownSignature for confirmed intents
-- Partial index: only applies to confirmed states
CREATE UNIQUE INDEX idx_intent_signature_unique 
ON intent (known_signature) 
WHERE status IN ('CONFIRMED', 'CONFIRMED_PENDING_EVIDENCE', 'CONFIRMED_LATE')
  AND known_signature IS NOT NULL;
```

**Validates: Requirements 4.1, 15.6**

## Error Handling

### Error Categories

```typescript
type MeshError =
  | UserError      // User action required
  | VendorError    // Vendor configuration issue
  | SystemError    // Internal failure, retry may help
  | ChainError;    // Blockchain-related failure

interface ErrorResponse {
  error: string;           // Machine-readable code
  message: string;         // Human-readable description
  retryable: boolean;
  details?: Record<string, unknown>;
}
```

### Key Error Codes

| Code | Category | Retryable | Description |
|------|----------|-----------|-------------|
| `insufficient_funds_prefund_required` | User | No | User must fund wallet externally |
| `account_required` | User | No | User must complete bootstrap |
| `authorization_expired` | User | No | Must re-authorize |
| `rate_limit_exceeded` | User | Yes | Wait and retry |
| `fee_budget_exceeded` | Vendor | No | Daily limit reached |
| `vendor_inflight_limit_exceeded` | Vendor | Yes | Wait for intents to complete |
| `broadcast_exhausted` | System | No | All broadcast attempts failed |
| `rpc_unavailable` | System | Yes | RPC provider down |
| `onchain_error` | Chain | No | Transaction failed on-chain |

### Recovery Strategies

**Broadcast Failures:**
1. Retry with same signed tx if blockhash valid
2. Rebuild with fresh blockhash if expired
3. After max attempts, mark FAILED with reason
4. Observer continues monitoring for late confirmation

**Evidence Retrieval Failures:**
1. Transition to CONFIRMED_PENDING_EVIDENCE
2. Background retry for up to 1 hour
3. Emit `payment.confirmed` with `evidencePending=true`
4. Vendors treat as confirmed for fulfillment

**Indexer Failures:**
1. Detect via health monitoring (latency, missed events)
2. Failover to RPC polling after 5s delay
3. Alert if fallback exceeds 5 minutes
4. Auto-disable fallback after 15 minutes

## Testing Strategy

### Unit Tests

**State Machine:**
- All valid transitions succeed
- Invalid transitions rejected
- Compare-and-swap prevents race conditions
- Timeout enforcement per state

**Matching Engine:**
- Time-window boundary conditions
- Exact amount matching (no tolerance)
- Memo verification
- Multi-transfer transaction handling

**Webhook Service:**
- Signature computation
- Retry backoff timing
- Idempotency key stability

### Integration Tests

**End-to-End Flows:**
- Happy path: create → authorize → confirm
- Timeout: create → expire
- Late confirmation: expire → confirm_late (within grace)
- Insufficient funds: blocked at authorization

**Provider Failover:**
- Webhook source degradation → RPC fallback
- RPC recovery → automatic switch back
- Known-signature safety net activation

### Property-Based Tests

```typescript
// P1: Non-custodial - Mesh never signs as token authority
property('mesh_never_token_authority', () => {
  const tx = buildTransferTransaction(arbitraryParams());
  const meshSignatures = tx.signatures.filter(s => s.pubkey === MESH_FEE_WALLET);
  assert(meshSignatures.every(s => !isTokenAuthority(s, tx)));
});

// P3: Exact matching - no false positives
property('exact_amount_matching', () => {
  const intent = arbitraryIntent();
  const event = arbitraryChainEvent();
  if (matchEvent(event, intent).matched) {
    assert(BigInt(event.parsedTransfers[0].amount) === intent.amountUsdc);
  }
});

// P4: Memo uniqueness
property('memo_uniqueness', () => {
  const intents = generateIntents(1000);
  const memos = intents.map(i => i.memo);
  assert(new Set(memos).size === memos.length);
});

// P7: Grace window bounds (using Ms timestamps)
property('grace_window_bounds', () => {
  const intent = arbitraryExpiredIntent();
  const lateEvent = arbitraryChainEvent({
    blockTimeMs: intent.expiredAtMs + 4 * 60 * 1000, // 4 min after (within grace)
  });
  assert(canLateConfirm(intent, lateEvent) === true);
  
  const tooLateEvent = arbitraryChainEvent({
    blockTimeMs: intent.expiredAtMs + 6 * 60 * 1000, // 6 min after (outside grace)
  });
  assert(canLateConfirm(intent, tooLateEvent) === false);
});

// P9: Timestamp unit consistency
property('timestamp_units_consistent', () => {
  const event = normalizeChainEvent(arbitraryProviderPayload());
  // blockTimeMs should be in ms range (> 1_000_000_000_000 for dates after 2001)
  if (event.blockTimeMs !== null) {
    assert(event.blockTimeMs > 1_000_000_000_000, 'blockTimeMs should be milliseconds');
  }
  assert(event.firstObservedAtMs > 1_000_000_000_000, 'firstObservedAtMs should be milliseconds');
});

// P10: Signing policy prevents mismatched transactions
property('signing_policy_rejects_mismatches', () => {
  const intent = arbitraryAuthorizedIntent();
  const wrongAmountTx = buildTransferTransaction({
    ...intentToParams(intent),
    amount: intent.amountUsdc + 1n, // Wrong amount
  });
  const result = signingPolicy.validateIntentToTransaction(intent, wrongAmountTx.message);
  assert(result.valid === false);
  assert(result.error === 'amount_mismatch');
});
```

### Load Tests

- 100 concurrent intents per vendor
- Webhook delivery under load
- RPC failover under degraded conditions
- Observer throughput with multiple destination ATAs

## Deployment Considerations

### Database

- PostgreSQL with optimistic concurrency via conditional UPDATE (CAS)
- Append-only audit log table
- Webhook event store table (for replay capability)
- Evidence table (separate from intent, keyed by signature)
- Evidence retrieval queue table

**Required Schema Constraints:**

```sql
-- 1. Memo uniqueness (CRITICAL - prevents double-matching)
ALTER TABLE intent ADD CONSTRAINT intent_memo_unique UNIQUE (memo);

-- 2. Signature uniqueness for confirmed intents (prevents double-spend)
CREATE UNIQUE INDEX idx_intent_signature_unique 
ON intent (known_signature) 
WHERE status IN ('CONFIRMED', 'CONFIRMED_PENDING_EVIDENCE', 'CONFIRMED_LATE')
  AND known_signature IS NOT NULL;

-- 3. VendorOrderId uniqueness strategy using orderKey
-- This handles allowOrderIdReuseAfterTerminal correctly
--
-- orderKey = vendorOrderId for normal vendors
-- orderKey = vendorOrderId + ':' + terminalSequence for reuse-enabled vendors
--
-- terminalSequence increments each time an order reaches permanent terminal
-- (CONFIRMED, CONFIRMED_LATE, or EXPIRED/FAILED after grace window)

ALTER TABLE intent ADD COLUMN order_key VARCHAR(255) NOT NULL;
ALTER TABLE intent ADD COLUMN terminal_sequence INTEGER NOT NULL DEFAULT 0;

-- Unique constraint on (vendorId, orderKey)
ALTER TABLE intent ADD CONSTRAINT intent_vendor_order_key_unique 
  UNIQUE (vendor_id, order_key);

-- Trigger to compute orderKey on insert
CREATE OR REPLACE FUNCTION compute_order_key()
RETURNS TRIGGER AS $$
BEGIN
  IF (SELECT allow_order_id_reuse_after_terminal 
      FROM vendor WHERE id = NEW.vendor_id) THEN
    -- For reuse-enabled vendors, include sequence
    NEW.order_key := NEW.vendor_order_id || ':' || NEW.terminal_sequence::text;
  ELSE
    -- For normal vendors, just use vendorOrderId
    NEW.order_key := NEW.vendor_order_id;
  END IF;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER intent_compute_order_key
  BEFORE INSERT ON intent
  FOR EACH ROW
  EXECUTE FUNCTION compute_order_key();
```

**VendorOrderId Reuse Logic:**

```typescript
// Intent creation with orderKey handling
async function createIntent(request: CreateIntentRequest): Promise<PaymentIntent | ExistingIntent> {
  const vendor = await getVendor(request.vendorId);
  
  if (vendor.capabilities.allowOrderIdReuseAfterTerminal) {
    // Check for existing non-terminal intent with same vendorOrderId
    const existing = await db.intent.findFirst({
      where: {
        vendorId: request.vendorId,
        vendorOrderId: request.vendorOrderId,
        status: { notIn: PERMANENT_TERMINAL_STATES },
      },
    });
    
    if (existing) {
      // Return existing intent (idempotent)
      return { type: 'existing', intent: existing };
    }
    
    // Find highest terminal_sequence for this vendorOrderId
    const maxSeq = await db.intent.aggregate({
      where: {
        vendorId: request.vendorId,
        vendorOrderId: request.vendorOrderId,
      },
      _max: { terminalSequence: true },
    });
    
    const newSequence = (maxSeq._max.terminalSequence ?? -1) + 1;
    
    // Create with new sequence
    return { 
      type: 'new', 
      intent: await db.intent.create({
        data: {
          ...request,
          terminalSequence: newSequence,
          // orderKey computed by trigger
        },
      }),
    };
  } else {
    // Normal vendor - vendorOrderId must be unique
    const existing = await db.intent.findFirst({
      where: {
        vendorId: request.vendorId,
        vendorOrderId: request.vendorOrderId,
      },
    });
    
    if (existing) {
      // Return existing intent (idempotent lookup)
      return { type: 'existing', intent: existing };
    }
    
    return { 
      type: 'new', 
      intent: await db.intent.create({
        data: {
          ...request,
          terminalSequence: 0,
        },
      }),
    };
  }
}

// Permanent terminal states (no late confirmation possible)
const PERMANENT_TERMINAL_STATES: IntentState[] = [
  'CONFIRMED',
  'CONFIRMED_LATE',
  // EXPIRED and FAILED are NOT permanent until grace window expires
];

// Check if intent is permanently terminal
function isPermanentlyTerminal(intent: PaymentIntent): boolean {
  if (PERMANENT_TERMINAL_STATES.includes(intent.status)) {
    return true;
  }
  
  // EXPIRED/FAILED become permanent after grace window
  if (intent.status === 'EXPIRED' || intent.status === 'FAILED') {
    return intent.graceEndsAtMs !== null && Date.now() > intent.graceEndsAtMs;
  }
  
  return false;
}
```

**Indexes for Candidate Queries:**

```sql
-- Candidate matching using immutable match windows
CREATE INDEX idx_intent_destination_confirming ON intent 
  (destination_spl_token_account, match_window_start_ms, match_window_end_ms)
  WHERE status = 'CONFIRMING';

CREATE INDEX idx_intent_destination_late ON intent
  (destination_spl_token_account, match_window_start_ms, late_match_window_end_ms, failed_reason)
  WHERE status IN ('EXPIRED', 'FAILED');

-- Timeout scanning
CREATE INDEX idx_intent_timeout_created ON intent (status, authorization_deadline_ms)
  WHERE status = 'CREATED';

CREATE INDEX idx_intent_timeout_authorized ON intent (status, authorized_at_ms)
  WHERE status = 'AUTHORIZED';

CREATE INDEX idx_intent_timeout_confirming ON intent (status, confirming_at_ms)
  WHERE status = 'CONFIRMING';

-- Evidence retrieval queue
CREATE INDEX idx_evidence_retrieval_pending ON evidence_retrieval (next_attempt_ms)
  WHERE status = 'pending';
```

### Caching

- Vendor config: Redis with 5min TTL
- Session data: Redis with session TTL
- No caching of intent state (always read from DB)

### Observability

**Metrics:**
- `intent_state_transitions` (counter, by from/to state)
- `broadcast_attempts` (histogram)
- `webhook_delivery_latency` (histogram)
- `observer_source_health` (gauge, by provider)
- `known_signature_rpc_fallback` (counter)
- `evidence_retrieval_attempts` (histogram)
- `evidence_retrieval_failed_permanent` (counter)
- `signature_computation_mismatch` (counter)
- `stale_cas_retries` (counter, by operation)

**Alerts:**
- `indexer_reliability_degraded` (warning)
- `fee_wallet_low_balance` (warning, <10 SOL)
- `webhook_dlq_growing` (warning)
- `evidence_retrieval_backlog` (warning)
- `signature_computation_mismatch` (critical - investigate immediately)

### Security

**API Authentication:**
- API keys hashed with bcrypt
- Webhook secrets stored encrypted at rest
- Session cookies: HttpOnly, Secure, SameSite=Strict

**CSRF Protection:**
- SameSite=Strict on all session cookies
- No cross-origin endpoints for checkout flow
- All state-changing endpoints require valid session cookie
- If SameSite is ever loosened for vendor redirects, MUST add explicit CSRF tokens

**SSRF Protection (Webhook URLs - Req 48):**

```typescript
interface WebhookUrlValidator {
  // Called at vendor registration and URL update
  validateAndPin(url: string): Promise<WebhookUrlValidation>;
  
  // Called before each delivery - returns pinned target
  getDeliveryTarget(vendorId: string): Promise<DeliveryTarget>;
  
  // Periodic revalidation (daily cron)
  revalidateAll(): Promise<RevalidationReport>;
}

interface WebhookUrlValidation {
  valid: boolean;
  error?: 'not_https' | 'private_ip' | 'loopback' | 'link_local' | 'metadata_range' | 'dns_failure' | 'cname_to_private';
  pinnedIps?: string[]; // ALL resolved IPs (not just first)
  pinnedAtMs?: number;
}

interface DeliveryTarget {
  url: string;
  pinnedIps: string[];  // Connect to ANY of these
  pinnedAtMs: number;
}

interface RevalidationReport {
  vendorsChecked: number;
  vendorsUpdated: number;
  vendorsFailed: string[]; // vendorIds that now fail validation
}

// SSRF validation rules
const BLOCKED_IP_RANGES = [
  '127.0.0.0/8',      // Loopback
  '10.0.0.0/8',       // Private (RFC1918)
  '172.16.0.0/12',    // Private (RFC1918)
  '192.168.0.0/16',   // Private (RFC1918)
  '169.254.0.0/16',   // Link-local
  '224.0.0.0/4',      // Multicast
  '100.64.0.0/10',    // Carrier-grade NAT
  '192.0.0.0/24',     // IETF Protocol Assignments
  '192.0.2.0/24',     // TEST-NET-1
  '198.51.100.0/24',  // TEST-NET-2
  '203.0.113.0/24',   // TEST-NET-3
  '::1/128',          // IPv6 loopback
  'fc00::/7',         // IPv6 unique local
  'fe80::/10',        // IPv6 link-local
];

// AWS/GCP/Azure metadata endpoints
const BLOCKED_METADATA_IPS = [
  '169.254.169.254',  // AWS/GCP metadata
  '169.254.170.2',    // AWS ECS metadata
  'fd00:ec2::254',    // AWS IPv6 metadata
];

async function validateAndPin(url: string): Promise<WebhookUrlValidation> {
  // 1. Must be HTTPS
  const parsed = new URL(url);
  if (parsed.protocol !== 'https:') {
    return { valid: false, error: 'not_https' };
  }
  
  // 2. Resolve DNS (get ALL records, not just first)
  let ips: string[];
  try {
    const [ipv4, ipv6] = await Promise.all([
      dns.resolve4(parsed.hostname).catch(() => []),
      dns.resolve6(parsed.hostname).catch(() => []),
    ]);
    ips = [...ipv4, ...ipv6];
  } catch {
    return { valid: false, error: 'dns_failure' };
  }
  
  if (ips.length === 0) {
    return { valid: false, error: 'dns_failure' };
  }
  
  // 3. Check ALL resolved IPs against blocked ranges
  for (const ip of ips) {
    if (isInBlockedRange(ip)) {
      return { valid: false, error: 'private_ip' };
    }
    if (BLOCKED_METADATA_IPS.includes(ip)) {
      return { valid: false, error: 'metadata_range' };
    }
  }
  
  // 4. Check for CNAME chains to private ranges
  try {
    const cnames = await resolveCnameChain(parsed.hostname);
    for (const cname of cnames) {
      const cnameIps = await dns.resolve(cname).catch(() => []);
      for (const ip of cnameIps) {
        if (isInBlockedRange(ip) || BLOCKED_METADATA_IPS.includes(ip)) {
          return { valid: false, error: 'cname_to_private' };
        }
      }
    }
  } catch {
    // CNAME resolution failure is okay - we already have direct IPs
  }
  
  // 5. Pin ALL resolved IPs
  return { 
    valid: true, 
    pinnedIps: ips,
    pinnedAtMs: Date.now(),
  };
}

// Webhook HTTP client configuration
const WEBHOOK_CLIENT_CONFIG = {
  timeout: 10_000,            // 10 second max
  maxResponseSize: 1_048_576, // 1MB max response
  followRedirects: false,     // DO NOT follow redirects
};

// Delivery with pinned IP selection
async function deliverWebhook(
  event: WebhookEventRecord,
  vendor: VendorConfig
): Promise<DeliveryResult> {
  const target = await getDeliveryTarget(vendor.id);
  
  // Try each pinned IP until one succeeds
  let lastError: Error | null = null;
  for (const ip of target.pinnedIps) {
    try {
      const response = await fetch(target.url, {
        method: 'POST',
        headers: generateWebhookHeaders(event, event.payload, vendor.webhookSecret),
        body: event.payload,
        // Force connection to specific IP
        agent: createPinnedAgent(ip, target.url),
        signal: AbortSignal.timeout(WEBHOOK_CLIENT_CONFIG.timeout),
      });
      
      if (response.ok) {
        return { success: true, statusCode: response.status };
      }
      
      // Non-2xx but connection succeeded - don't try other IPs
      return { success: false, statusCode: response.status };
    } catch (err) {
      lastError = err as Error;
      // Try next IP
    }
  }
  
  return { success: false, error: lastError?.message };
}

// Create HTTP agent that connects to specific IP
function createPinnedAgent(ip: string, url: string): https.Agent {
  const parsed = new URL(url);
  return new https.Agent({
    // Override DNS lookup to return pinned IP
    lookup: (hostname, options, callback) => {
      if (hostname === parsed.hostname) {
        const family = ip.includes(':') ? 6 : 4;
        callback(null, ip, family);
      } else {
        // Should never happen - reject
        callback(new Error('Unexpected hostname in pinned agent'));
      }
    },
    // Don't reuse connections across different pinned IPs
    maxSockets: 1,
  });
}

// Daily revalidation cron
async function revalidateAll(): Promise<RevalidationReport> {
  const vendors = await db.vendor.findMany({ where: { webhookUrl: { not: null } } });
  const report: RevalidationReport = {
    vendorsChecked: vendors.length,
    vendorsUpdated: 0,
    vendorsFailed: [],
  };
  
  for (const vendor of vendors) {
    const result = await validateAndPin(vendor.webhookUrl!);
    if (result.valid) {
      // Update pinned IPs if changed
      const currentPinned = vendor.webhookPinnedIps ?? [];
      if (!arraysEqual(currentPinned, result.pinnedIps!)) {
        await db.vendor.update({
          where: { id: vendor.id },
          data: { 
            webhookPinnedIps: result.pinnedIps,
            webhookPinnedAtMs: result.pinnedAtMs,
          },
        });
        report.vendorsUpdated++;
      }
    } else {
      // Vendor's webhook URL now fails validation
      report.vendorsFailed.push(vendor.id);
      logger.warn('webhook_revalidation_failed', {
        vendorId: vendor.id,
        error: result.error,
      });
      // Don't delete pinned IPs - keep delivering to old IPs until vendor fixes
      // But alert operations
    }
  }
  
  return report;
}
```

**Rate Limiting:**
- API gateway level rate limiting
- Per-vendor: 100 req/min on intent creation
- Per-user: 10 authorizations/hour, 50/day
- Per-session: 1 refresh per 3 seconds
