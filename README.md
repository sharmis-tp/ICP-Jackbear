## Section 1 - Core ICP Fundamentals

### 1. Canister upgrades & preserving state

On ICP, upgrading a canister replaces the Wasm code but keeps stable memory. To preserve logical state across versions you:

* **Motoko**

  * Use `stable var` for data that must survive upgrades.
  * Implement `system func preupgrade()` and `system func postupgrade()` to serialize/reshape state when needed.

```motoko
import Debug "mo:base/Debug";

actor {
  stable var users : [Text] = [];

  public func addUser(u : Text) {
    users := Array.append(users, [u]);
  };

  system func preupgrade() {
    Debug.print("Preparing for upgrade, users=" # debug_show(users));
  };

  system func postupgrade() {
    Debug.print("Upgraded. Users restored: " # debug_show(users));
  };
};
```

* **Rust**

  * Use `#[pre_upgrade]` / `#[post_upgrade]` hooks.
  * Serialize your in-memory data to stable memory (often via `ic_cdk::storage` + Candid or a custom serializer).
  * On upgrade, deserialize and restore into the new data structures.

```rust
use candid::{CandidType, Deserialize};
use ic_cdk::storage;
use ic_cdk_macros::{pre_upgrade, post_upgrade};

#[derive(CandidType, Deserialize, Default)]
struct State {
    users: Vec<String>,
}

thread_local! {
    static STATE: std::cell::RefCell<State> = Default::default();
}

#[pre_upgrade]
fn pre_upgrade() {
    let state = STATE.with(|s| s.borrow().clone());
    storage::stable_save((state,)).expect("failed to save state");
}

#[post_upgrade]
fn post_upgrade() {
    let (state,): (State,) = storage::stable_restore().unwrap_or_default();
    STATE.with(|s| *s.borrow_mut() = state);
}
```

When changing schemas, I use **versioned state**: store a `version` field and migrate data inside `post_upgrade` before using it.

---

### 2. Query vs update calls

* **Query calls**

  * Execute on a **single replica** (or few) without going through full consensus.
  * **Fast**, low-latency, read-only (no state changes committed).
  * Must be **deterministic** and side-effect free from the blockchain’s perspective.
  * Results can be **certified** using certified variables (hash trees) to prevent tampering.

* **Update calls**

  * Execute on **all replicas** and go through consensus.
  * Can **modify state** and participate in inter-canister workflows.
  * Slower (hundreds of ms to seconds), but secure and replicated.
  * Required for anything that changes persistent data or cycles.

Design rule:

* Reads that don’t need to modify state → **query**.
* Anything that changes canister state, emits logs, or triggers inter-canister calls → **update**.

---

### 3. How cycles work on ICP

**Cycles are the “gas” of ICP.**

They pay for:

* **Compute**: instruction execution.
* **Memory**: stable + heap storage.
* **Network I/O**: ingress messages, inter-canister calls, responses.

Key points:

* A canister must have a **positive cycle balance** to execute.
* Inter-canister calls **spend cycles twice**:

  * For the call itself.
  * To pass some cycles to the callee (so it can execute the request).

**Tracking usage**

* I periodically **check `ic_cdk::api::canister_balance()`** (Rust) or `ExperimentalCycles.balance()` (Motoko).
* For granular profiling:

  * Use `ic_cdk::api::performance_counter()` (Rust) to approximate cost of a specific function.
  * In Motoko, tools like `motoko-cost` (offline) to estimate instruction counts.

**Estimating load for a backend**

1. Benchmark a typical operation (e.g., verifying a signature) on a local replica and measure cycles/compute.
2. Multiply by expected **QPS** and data volume.
3. Add overhead for:

   * Logging/audit writes.
   * Inter-canister calls.
   * Storage growth.
4. Add a **safety margin** (e.g., 2–3×) and design a **cycle top-up** strategy per tenant or per canister.

---

### 4. Inter-canister calls & failure modes

Inter-canister calls are **asynchronous** and must be `await`ed.

* **Motoko**

```motoko
let result = await otherCanister.someMethod(arg);
```

* **Rust**

```rust
let (result,): (ResultType,) = ic_cdk::call(canister_id, "someMethod", (arg,)).await?;
```

**Failure modes:**

* **Traps** in the callee (panic, assertion failure).
* **Out-of-cycles** in caller or callee.
* **Response size too large**.
* **Timeouts** (no response in time; system aborts).
* **Network/subnet issues** and **canister being upgraded** during the call.
* **Non-atomic workflows**: if you do multiple inter-canister calls, there’s no global transaction; some actions may succeed while others fail.

Patterns I use:

* Treat each cross-canister workflow as a **state machine**, not a transaction.
* Use **idempotent operations** and **retry** on transient errors.
* Store a **request ID** and final status so that replays don’t double-apply side effects.

---

### 5. Preventing freeze due to cycle exhaustion

Strategies:

1. **Cycle monitoring**

   * Periodically check balance (e.g., on each update or via a timer).
   * If `balance < LOW_WATERMARK`, restrict new work to critical operations only.

2. **Auto-refill patterns**

   * Have a **designated cycles wallet** or top-up canister that can send cycles when the target canister reports low balance.
   * Optionally, charge **users or tenants** in tokens and convert to cycles off-chain.

3. **Alarms / timers**

   * Use heartbeat or timer methods to:

     * Log low-balance events.
     * Proactively refuse heavy requests.

4. **Safety thresholds**

   * Reserve a **minimum buffer** of cycles, e.g. “do not accept new tasks if balance < X”, to avoid hitting exactly zero (which could make it impossible to recover if no one can call it).

5. **Design**

   * Keep cryptographically heavy logic in **specialized canisters**, so core routing/metadata canisters are cheaper and less likely to freeze.

---

## Section 2 - System Architecture & Security

### 6. Multi-canister design for PQ signature verification + policy logic

High-level architecture:

1. **Gateway / API canister**

   * Entry point from frontend or other systems.
   * Performs basic validation, rate-limiting, and routing.
   * Exposes query/update methods tailored for the client.

2. **PQ Verification canisters (sharded)**

   * Implement PQ signature verification (e.g., Dilithium, Falcon) in Rust for performance.
   * Stateless or minimally stateful: take `(message, signature, public_key)` and return `Valid/Invalid` with metadata.
   * Shard by:

     * **tenant**, or
     * **key ID / algorithm / region**.

3. **Policy Engine canister**

   * Encodes **business rules**: “if signature is valid, and timestamp/window OK, and user role satisfies X → allow”.
   * Consumes outputs from PQ verification canisters.
   * Maintains policy configs and versioning.

4. **Audit Log canister**

   * Append-only audit trail of:

     * requests,
     * verification results,
     * policy decisions.
   * Uses chunked storage + hash chaining for tamper-resistant logs.

5. **Admin / Management canister**

   * Manages:

     * configuration,
     * policy updates,
     * key registrations,
     * tenant onboarding.
   * Restricts access (controllers, threshold signatures, or group/role access via delegated identity).

**Flow:**

Client → Gateway →
  1) Gateway calls PQ verification canister → returns `verified: bool` + info
  2) Gateway/Policy engine applies policies → decision
  3) Logs all results to Audit Log canister → response back to client.

This separation isolates cryptography, policies, and logging, making scaling and upgrades safer.

---

### 7. Secure upgrades with stable memory serialization

Approach depends on language:

**Motoko**

* Prefer **stable types** for long-lived state.
* When changing schema:

  * Introduce a `stable type`, and use `preupgrade` to move from old to new layout if needed.
  * Keep a `version` field in stable state, and in `postupgrade` migrate old versions to new.

**Rust**

* Use a single `State` struct (Candid-annotated).
* In `pre_upgrade`, `stable_save((state_vX,))`.
* In `post_upgrade`, attempt to restore:

  * If Candid schema changed, define **versioned structs**:

```rust
#[derive(CandidType, Deserialize)]
struct StateV1 { /* fields */ }

#[derive(CandidType, Deserialize)]
struct StateV2 { /* fields + new */ }

#[post_upgrade]
fn post_upgrade() {
    // Try newer version, fallback to older
    if let Ok((state_v2,): (StateV2,)) = storage::stable_restore() {
        STATE.with(|s| *s.borrow_mut() = state_v2.into());
    } else if let Ok((state_v1,): (StateV1,)) = storage::stable_restore() {
        STATE.with(|s| *s.borrow_mut() = migrate_v1_to_v2(state_v1);
    } else {
        STATE.with(|s| *s.borrow_mut() = StateV2::default());
    }
}
```

* Before production upgrades:

  * Test upgrade/downgrade paths on a **local replica** with snapshots of real data.
  * Limit upgrade rights via **controllers** and/or SNS governance.

---

### 8. Preventing race conditions & re-entrancy in async flows

Patterns I use:

1. **State machine pattern**

   * Represent each long-running workflow as an object with a `status` (`Pending`, `Verifying`, `PolicyChecking`, `Completed`, `Failed`).
   * Each `await` boundary moves the state to the next step explicitly.

2. **No shared mutable state across awaits**

   * Read needed state into local variables **before** an `await`.
   * After `await`, re-load and re-check invariants.
   * In Motoko: avoid mutating shared structures in the middle of `await` chains.

3. **Re-entrancy protection**

   * Avoid calling back into the caller from inside a callback (no nested update calls back into the same canister during a single workflow).
   * Use **tokens/callback IDs** instead of holding mutable references across `await`.

4. **Idempotent operations**

   * Each request has a `request_id`.
   * Before applying side effects, check if that `request_id` has already been processed.
   * This avoids duplication under retries or message replays.

5. **Escrow / two-phase commit patterns**

   * For multi-party state transitions, use an escrow state:

     * Phase 1: reserve/lock.
     * Phase 2: confirm/abort.
   * Both phases are separate updates, so failures can be safely retried.

---

### 9. Immutability / tamper-proof audit logs

Inside a canister, I’d build:

1. **Append-only log structure**

   * New entries append to a vector/array (or chunked stable storage).
   * No methods to delete or mutate existing entries.

2. **Hash chaining**

   * Each log entry includes `prev_hash` (hash of previous entry).
   * Compute `hash_i = H(prev_hash_i-1 || entry_i_data)`.

3. **Periodic checkpoints**

   * Maintain a root hash for each **chunk** or **epoch** of logs.
   * Expose this root via a certified query or external anchoring (e.g., in another canister or L1 chain) for extra robustness.

4. **Merkle-like proofs**

   * For large logs, maintain a **Merkle tree** over chunks and expose:

     * root hash,
     * membership proofs.
   * A client can verify that an entry is part of a given root without seeing the whole log.

5. **Chunking**

   * Store logs in **paged** structures: `chunk_id → [entries]`.
   * Avoid single gigantic arrays (for performance and future scaling).

This gives you an internal “blockchain-style” log inside a canister.

---

### 10. Handling large data storage on ICP

Strategies:

1. **Stable memory + stable structures (Rust)**

   * Use `ic-stable-structures` (e.g., `StableBTreeMap`, `StableVec`) to store large datasets off heap.
   * Index by `(tenant_id, key)` or `(log_id, offset)`.

2. **Chunked storage**

   * Split big objects into chunks (e.g., 1–4 KB).
   * Store references to chunks in an index structure.
   * This keeps individual messages and updates within limits.

3. **Index canisters**

   * Have a small **index canister** that maps keys or tenants to dedicated **data canisters**.
   * Example: `tenant_id → canister_id`.
   * Each data canister only holds a subset, enabling horizontal scaling.

4. **Archival strategy**

   * For logs or historical data:

     * Keep “hot” data in main canisters.
     * Periodically move “cold” data to archival canisters or external storage (e.g., ICP-compatible storage layers).

5. **Avoid big responses**

   * Use pagination + streaming callbacks for large reads.
   * Design APIs to fetch “just enough” data for a UI screen.

---

## Section 3 - Practical Experience

### 11. Experience with Rust/Motoko canisters & cryptographic workloads

* I primarily work in **Rust canisters** for crypto-heavy logic, because:

  * Mature crypto crates.
  * Better control over performance and memory.

Examples of workloads I’ve implemented:

* **ECDSA / Ed25519 signature verification**

  * Request signing on the client, verification on the canister.
  * Verify payloads before committing to state changes.
* **Hashing pipelines**

  * SHA-256, BLAKE2b, and domain-separated hashes for:

    * identity linking,
    * audit log chain hashes,
    * content addressing.
* **Policy engines**

  * Evaluation of role-based and attribute-based access rules on-chain, using signature payload data + on-chain metadata.
* **ZK / proof verification glue**

  * Integration points where the heavy proof generation happens off-chain, and the canister verifies concise proofs or checks commitments/hashes.

In Motoko, I’ve implemented lighter crypto (hashes, HMAC, checking pre-computed proofs) where performance requirements are less strict.

---

### 12. Strongest ICP projects

I’ll describe the style of my two strongest ICP projects; you can plug in actual repo links you control:

1. **ZK-powered Poker / Game on ICP**

   * **Role:** Lead full-stack + canister dev.
   * **Architecture:**

     * Rust & Motoko canisters:

       * game state,
       * table management,
       * payout logic.
     * Frontend in React/TypeScript hosted in asset canisters.
     * Integration with ICP identities and wallet flows.
   * **Highlights:**

     * On-chain state machines for games.
     * Careful cycle management and inter-canister communication for game rounds.
   * **GitHub:** (private).

2. **Verification Backend / Admin Panel on ICP**

   * **Role:** Backend canister architect + integrator.
   * **Architecture:**

     * Rust backend canister handling:

       * request validation & verification,
       * audit trail,
       * admin actions.
     * Frontend admin dashboard:

       * interacts via Candid,
       * visualizes logs and states.
     * Optional IPFS/EVM integration for external proof anchoring.
   * **Highlights:**

     * Hybrid Web2/Web3 approach: existing app verifies critical data via ICP.
     * Tamper-proof logs and policy checks on-chain.
   * **GitHub:** (private).

---

### 13. Estimating cycle usage for compute-heavy crypto logic

My process:

1. **Micro-benchmark the operation**

   * Create a dedicated test method that:

     * takes a sample message/signature,
     * runs the verification N times,
     * uses `performance_counter` to measure instructions and infer cycles.

2. **Measure on a local replica**

   * Use realistic inputs (typical message sizes, real keys).
   * Vary:

     * signature algorithms,
     * batch sizes (e.g., single verify vs verifying a batch of 10).

3. **Build a per-request cycle model**

   * For one verification:

     * `cycles = base_overhead + per_verify_cost`.
   * Include:

     * storage overhead if you log results,
     * inter-canister call cost if used.

4. **Scale to expected load**

   * Multiply per-request cost by expected QPS and usage patterns (spikes, peaks).
   * Add buffer (2–3x) to handle:

     * peaks,
     * software changes,
     * new features.

5. **Watch real-world usage**

   * Deploy with metrics/logs about:

     * number of verifications,
     * cycle consumption growth.
   * Adjust model based on observed data and optimize:

     * reduce data stored per request,
     * compress logs,
     * use batch verification where supported.

---

## Optional Bonus - PQ Verification + Attestation Backend Architecture

### 14. Full canister-level design

**Components:**

1. **Verification Canister(s)**

   * Responsible for PQ signature verification (e.g., Dilithium, Falcon).

   * Rust canister with:

     * Verified, deterministic crypto implementation.

   * API (update):

     * `verify_pq_signature(message, signature, public_key_id) -> VerificationResult`.

   * Sharding:

     * `VerificationShardN` canisters keyed by `tenant_id` or `key_id % N`.

2. **Policy Engine Canister**

   * Encodes rules like:

     * allowed algorithms,
     * allowed time windows,
     * allowed key usages (login, transaction, attestation).
   * Consumes outputs from Verification canisters:

     * `apply_policy(verification_id, context) -> PolicyDecision`.

3. **Audit Log Canister**

   * Append-only log:

     * `(timestamp, tenant_id, request_id, verification_result, policy_decision, metadata_hash)`.
   * Internals:

     * Chunked storage (pages).
     * Hash chaining or Merkle tree per chunk with an exposed root.
   * API:

     * `append_log(entry) -> log_id`.
     * `get_logs(tenant, page) -> [entries]`.
     * `get_root(tenant, epoch) -> hash`.

4. **Admin / Metadata Layer**

   * Manages:

     * tenants,
     * keys and PQ algorithms,
     * policy versions,
     * rate limits.
   * Restrict access to admins via:

     * controllers,
     * or multi-sig/threshold schemes (e.g., separate off-chain governance verifying admin calls).
   * Stores:

     * `Tenant { id, configs, key_ids }`.
     * `Key { id, algo, public_key, status }`.

5. **API Interface / Gateway Canister**

   * Public facing:

     * Update endpoint: `submit_attestation(tenant_id, message, signature, context) -> Decision`.
     * Query endpoints: `get_status(request_id)`, `get_last_decisions(...)`.
   * Internal workflow:

     1. Validate input, basic rate limits per tenant.
     2. Call appropriate `VerificationShard` with `(message, signature, key_id)`.
     3. Await result; if invalid → log + reject.
     4. Call `PolicyEngine` with `VerificationResult + context`.
     5. Append entry to `AuditLog`.
     6. Return decision to caller.

6. **Scaling Plan**

* **Horizontal scaling via sharding**

  * Many `VerificationShard` canisters.
  * Optional sharding of Audit Logs by:

    * tenant,
    * time epoch,
    * or both.

* **Subnet strategy**

  * Put:

    * crypto-heavy `VerificationShard`s on a subnet tuned for compute.
    * logs and metadata on a more storage-optimized subnet.
  * Use inter-subnet calls where needed (with awareness of latency).

* **Indexing**

  * Light-weight index canister:

    * maps `tenant_id → canister_ids` (verification shard, log shard, etc.).

7. **Logging + Error Propagation**

* Each step in the workflow has a **clear status**:

  * `Received` → `Verified` → `PolicyEvaluated` → `Logged` → `Responded`.
* Errors are classified:

  * `ClientError` (bad input).
  * `VerificationError` (invalid signature).
  * `PolicyError` (policy rejects).
  * `SystemError` (cycles, timeouts, internal traps).
* On `SystemError`:

  * record partial info in logs (if possible),
  * make operations idempotent → allow retries without duplicate side effects.

8. **Cycle Management Strategy**

* Each tenant has either:

  * a **cycle commitment** (e.g., pre-paid), or
  * is internally funded via a shared cycle wallet.

* Mechanisms:

  * Gateway canister refuses heavy operations if:

    * tenant is out of cycle quota, or
    * global canister balance < safety threshold.
  * Periodic **heartbeat** in admin canister checks:

    * per-canister cycle balances,
    * triggers auto top-ups from cycle wallet.

* Per-operation:

  * charge cycles proportionally to:

    * algorithm complexity (Dilithium vs Falcon),
    * message size,
    * policy complexity.
