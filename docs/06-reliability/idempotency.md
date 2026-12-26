# Idempotency and duplicate-safe effects

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- A user taps Pay twice, or retries after a lost response. The system should not charge twice for the same logical purchase.
- **Idempotency key:** stable identifier for a logical operation.
- **Dedupe:** detect repeat IDs.
- **Unique constraint:** database enforcement that a key cannot be inserted twice.
- **Request hash:** fingerprint of input to detect reuse with different payload.
- **Reconciliation:** determine actual external outcome before repeating.

### What, why and where

- Idempotency means repeating the same logical operation has the same intended effect.
- It is required because timeouts, retries, broker redelivery and concurrent client submissions create ambiguous outcomes.
- Deduplication filters duplicate IDs; idempotency also defines the result and semantics when operations race or are repeated.

---

## Part 2 — Engineering deep dive

### Internal working and architecture

- A client sends an idempotency key scoped to tenant and operation.
- Server persists a unique key, canonical request hash, state and response/operation ID.
- Atomically claim a new key and apply the DB effect within a transaction where possible.
- A duplicate with same hash returns stored result or in-progress status; same key with different hash returns conflict.
- External provider calls use stable provider idempotency key; if outcome unknown, query/reconcile rather than claiming failure.
- Durable consumer dedupe uses unique (consumer, event_id) in same transaction as business update, then ACK.

```mermaid
sequenceDiagram
 participant C as Client
 participant A as Checkout API
 participant D as DB
 C->>A: POST key K payload X
 A->>D: Unique K + hash + order effect
 D-->>A: Commit order and response
 Note over A,C: First response lost
 C->>A: Retry K payload X
 A->>D: Lookup K and verify hash
 D-->>A: Stored order result
 A-->>C: Same logical response
```

### Algorithms, design choices and worked example

- Concurrent same-key requests: rely on UNIQUE(tenant,operation,key), not SELECT then INSERT race.
- If first transaction commits, second resolves stored result; if it rolls back, second may claim.
- For long-running saga separate IN_PROGRESS from terminal SUCCESS/FAILED, use durable step ledger and lease/fencing for takeover.
- Avoid treating every failure as final: validation may be terminal, transient unknown outcome needs reconciliation.
- Retain keys at least full retry/redrive/business risk horizon; if TTL expires while replay still possible, duplicate effects can occur.
- For money, audit record and unique business transaction reference often retained much longer than temporary response cache.

### Production failures and recovery

| Failure | Handling |
|---|---|
| Same key different payload | Compare canonical hash and reject conflict; do not reuse original result silently. |
| Crash after external call before saving result | Query provider by stable key/reference, reconcile; do not blindly create new charge. |
| Stuck IN_PROGRESS | Inspect lease age and durable step state; takeover with fencing, reconcile side effects first. |
| Redis dedupe evaporates | Enforce durable uniqueness at source of truth for critical effects; cache only accelerates. |
| Replay older than TTL | Extend durable dedupe horizon or require authorized replay mode that cannot repeat irreversible effects. |

### Interview questions and answers

**Q: Is GET naturally safe?** HTTP GET is intended safe/idempotent; never implement state-changing checkout via GET.

**Q: Why not just UUID per attempt?** Every retry must use same logical key; new IDs defeat dedupe.

**Q: Is idempotency exactly-once delivery?** No, delivery may still duplicate; effect is protected within defined invariant.

### Related concepts and further reading

[Distributed transactions](distributed-transactions.md) · [Kafka DLQ](../05-messaging/retry-dlq.md) · [Timeouts and retries](timeouts-retries.md)
