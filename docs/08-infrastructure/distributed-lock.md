# Distributed Lock

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- Two workers across different machines may try to modify the same resource. A distributed lock coordinates them, but correctness requires more than a timer.
- **Lease:** ownership that expires.
- **owner token:** proves which holder can renew/release.
- **fencing token:** monotonically increasing ownership epoch checked by the protected resource.
- **Mutual exclusion:** at most one permitted holder in the defined model. A local database constraint may be a simpler solution.

### Architecture Diagram

```mermaid
flowchart LR
    A[Worker A] --> L[Lock / Lease Service]
    B[Worker B] --> L
    L --> R[(Redis / Coordination Store)]
    L -->|grant| A
    L -->|reject / wait| B
    A --> CS[Critical Section]
    CS --> DB[(Shared Resource)]
    A --> REL[Release / Renew]
    REL --> L
```

### Problem
Multiple processes may attempt the same exclusive operation. A distributed lock coordinates ownership.

### Lifecycle
ACQUIRE → RENEW lease → CRITICAL SECTION → RELEASE.

### When not to use it
If a DB transaction or row lock already protects the invariant, a distributed lock can be unnecessary complexity.

### Common mistakes
No expiration; releasing another owner's lock; assuming lease expiration stops the old process; ignoring fencing; locking work that a local transaction can protect.

### Why a lock needs ownership

A lock should not be released merely because a caller knows the lock key.

A safer pattern associates the lock with an owner token:

Acquire → owner token → renew → release only if owner still matches.

Otherwise a delayed process could accidentally release a lock acquired by another worker.

### When a DB lock is enough

If the invariant is entirely inside one relational database, a transaction and row-level locking may be simpler and safer than adding Redis or another distributed lock service.

Use distributed coordination when ownership spans resources or processes that cannot be protected by one local transaction.

### Foundation recap and interview prompts

#### Quick revision
**A distributed lock coordinates ownership; fencing protects the resource from stale owners.**

---

## Part 2 — Engineering deep dive

- Continue after you can explain the basic concept and draw the request or data flow.
- The following material covers implementation choices, production failures, and interview follow-ups.

### Advanced topics from the earlier notes

Read these after the core explanations; they build toward the production examples that follow.

#### Lease/TTL
A lock should expire if the owner crashes. But TTL alone does not solve stale-owner problems.

#### Stale owner problem
A gets token 10, pauses, lease expires, B gets token 11, then A resumes and writes. The old owner may still act.

#### Fencing tokens
Give each successful acquisition a monotonically increasing token. The protected resource rejects stale tokens.

#### Implementations
Common coordination systems include Redis, etcd, ZooKeeper, and Consul. Guarantees depend on the implementation.

#### Lease expiration is not cancellation

Suppose Worker A acquires a lease and pauses because of a long GC pause. The lease expires and Worker B acquires the lock.

Worker A can later resume and continue its critical section.

This is why fencing tokens are important for critical shared resources.

### What, why and where

- A distributed lock coordinates competing actors across processes for a resource.
- A lease has expiry to prevent indefinite lock after crash, but expiry cannot stop a paused owner from resuming.
- For correctness-critical mutations, the resource itself must reject stale owners or enforce invariant atomically; lock alone is not enough.

### Internal working and architecture

- Client acquires key with ownership token and expiry (e.g.
- Redis SET key randomToken NX PX duration).
- Release or renew only if token still matches, using atomic compare-and-delete/update.
- If A pauses past expiry and B acquires lock, A may still execute later.
- A fencing token is monotonically increasing ownership epoch from a reliable authority; resource accepts mutation only if token is at least current valid epoch according to defined protocol.
- Token validation and mutation must be atomic at protected resource.

```mermaid
sequenceDiagram
 participant A as Old holder
 participant L as Lock authority
 participant B as New holder
 participant D as Protected resource
 A->>L: Acquire; fence 7
 Note over A: GC pause past lease expiry
 B->>L: Acquire; fence 8
 B->>D: Write with fence 8
 D-->>B: Accepted; record 8
 A->>D: Late write with fence 7
 D-->>A: Reject stale fence
```

### Algorithms, design choices and worked example

**DB alternative:** for inventory in same database, UPDATE ... WHERE available>=n or SELECT FOR UPDATE in short transaction often safer and simpler. **Lease renewal:** renew before expiry only if owner matches; stop work on renewal failure, but also fence because cancellation may not be reliable. **Lock granularity:** per order/SKU not global; global lock becomes throughput bottleneck. **Consensus service:** use session/lease with monotonic modification/ownership tokens as available; verify guarantees. Multi-node Redis lock algorithms make assumptions about time and failures; asynchronous failover can allow two owners. For noncritical cache-fill coordination approximate lease may be acceptable, not for guaranteeing no double charge.

### Production failures and recovery

| Failure | Response |
|---|---|
| A pauses beyond TTL | Fencing rejection at resource, bounded lease renewal and idempotent operations. |
| A deletes B's fresh lock | Atomic check token before DEL, never unconditional release. |
| Lock lost on Redis failover | Use durable DB constraint/consensus for critical state, don't assume async replica means safe mutual exclusion. |
| Deadlock multiple locks | Acquire consistent order, timeout, minimize lock scope; release only acquired owned locks. |
| Hot lock | Inspect contention/hold time, partition independent invariants or use atomic conditional DB mutation. |

### Interview questions and answers

**Q: Why random token isn't fencing token?** Random token proves ownership for release but not chronological precedence; monotonic fence rejects old actions.

**Q: Does lease expiry kill old process?** No; GC/network pause can resume.

**Q: When no distributed lock?** DB constraints/versioned transaction on same authoritative resource enforce invariant without external lock.

### Related concepts and further reading

[Consensus](../06-reliability/consensus.md) · [Transactions](../03-databases/transactions-isolation.md) · [Redis](../04-performance/redis.md)
