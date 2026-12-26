# Consistency models, CAP, PACELC and quorums

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- Imagine changing your profile picture. One device sees the new photo, while another reads the old version briefly. This happens because copies may not update at the same moment.
- **Consistency model:** contract describing what values clients may observe and the ordering of operations. It is not the same as ACID's invariant-preservation meaning of consistency.
- **Replica:** copy of data.
- **Network partition:** healthy nodes cannot communicate reliably with each other.
- **Quorum:** enough members to satisfy a protocol's rule.
- **Availability in CAP:** every request to a nonfailed node eventually gets a non-error response; this is narrower than an availability percentage SLO.

### The same value viewed from different clients

Suppose a product's original price is ₹100, and client A changes it to ₹120.

1. In a linearizable system, once A's successful write completes, B starting a new read must observe ₹120 (or a still-later write).
2. With session read-your-writes, A must see its own update, but another client may still see ₹100 temporarily.
3. In an eventually consistent system, replicas may temporarily disagree; if updates stop and convergence conditions hold, they eventually agree. There is no implied time bound.

| Model | Plain-language guarantee | Example |
|---|---|---|
| Linearizability | One operation appears to happen at a single point between call and response, respecting completed real-time order. | Read stock after a confirmed update; don't see an older version unless a later write actually changes it. |
| Sequential consistency | All clients observe some single operation order that preserves each client's own program order; it need not preserve cross-client wall-clock order. | Another client's read may be ordered before a write even if it happened later by wall clock. |
| Causal consistency | If an update depends on another update, observers respect that dependency. | A reply should not be visible before its parent post. |
| Eventually consistent | Copies converge under the stated conditions when writes stop. | Search results eventually reflect catalog changes. |
| Serializable transactions | The effects of concurrent transactions are equivalent to some serial order. | Two transactions affecting related rows produce a result allowed by running them one at a time. |

- These models address different scopes.
- Strict serializability combines transaction serializability with real-time ordering.
- Do not equate eventual consistency with a specific replication delay, or assume an isolation level automatically guarantees linearizable reads across replicas.

### CAP and PACELC, in plain language

- **CAP:** consistency, availability and partition tolerance. **PACELC:** if Partition, choose between Availability and Consistency; Else, trade Latency against Consistency.
- **CRDT (conflict-free replicated data type):** data type designed to converge under a suitable merge protocol. **LWW (last-write-wins):** resolve conflicts by a chosen timestamp/order; concurrent updates may be discarded. **RPO (recovery point objective):** acceptable data-loss window.

- During a network partition, a replica that cannot communicate with peers must choose how to handle a conflicting or potentially stale request.
- If it rejects a request in order to preserve the required linearizable behavior, it sacrifices CAP availability for that operation.
- If it accepts requests on both sides, it may need to reconcile divergent state later. This does not necessarily mean data loss; it depends on merge semantics.
- PACELC also asks how healthy systems trade latency against consistency. Quorums and consensus belong in the deeper section below; do not rely on a majority count alone as a correctness proof.

---

## Part 2 — Engineering deep dive

### What, why and where

- Linearizability makes each operation appear to take effect atomically between invocation and response, preserving real-time order.
- Sequential consistency preserves each process's program order but not necessarily real-time order.
- Causal consistency preserves causally related operations; session guarantees include read-your-writes and monotonic reads.
- Eventual consistency promises convergence under suitable conditions if updates stop, not a fixed bound unless separately specified.
- Serializable transactions concern equivalence to a serial execution; strict serializability adds real-time ordering.

### Internal working and architecture

- During partition, a node cannot know if unreachable peer accepted a conflicting write.
- A system requiring linearizable writes may reject/timeout instead of violating consistency; one choosing availability may accept on both sides with later merge.
- PACELC additionally asks latency vs consistency when no partition exists.
- Quorums ensure overlap for fixed membership with R+W>N and W+W>N, but do not replace version selection, leader/consensus, fencing and correct failure handling.

```mermaid
flowchart LR
 A[Region A client] --> L[(Replica A)]
 B[Region B client] --> R[(Replica B)]
 L -.->|network partition| R
 Q[Operation policy] -.-> L
 Q -.-> R
```

### Algorithms, design choices and worked example

- Example N=3, W=2, R=2: any read quorum overlaps any completed write quorum within fixed nodes.
- If a read accepts stale replica response without choosing latest valid version or concurrent write protocol, overlap alone is insufficient.
- Causal ordering: user posts message then replies; followers should not see reply before parent.
- Shopping UI can use monotonic/read-your-writes cart reads while search is eventual; reserve inventory through one authoritative conditional mutation.
- Multi-region active-active operations can merge independent likes with a suitable CRDT, but stock decrement requires bounded escrow or strong coordination to preserve nonnegative stock.

### Production failures and recovery

| Failure | Response |
|---|---|
| Divergent writes after partition | Use operation-aware merge and audit; strongly coordinated domains reject conflicting disconnected writes. |
| Old value after failover | Verify replication guarantees/RPO; route critical reads to current authoritative state, carry session version. |
| Clock skew picks wrong LWW winner | Use logical versions/protocol or domain conflict handling; synchronized clock alone not guarantee. |
| Membership change breaks quorum | Use protocol-supported joint/overlap transitions, not independent config edits. |

### Interview questions and answers

**Q: Linearizable vs serializable?** Real-time single-operation behavior vs transaction equivalence to some serial order; strict serializability combines both.

**Q: Can AP design lose updates?** Yes depending merge semantics; convergence doesn't imply all updates preserved.

**Q: Why eventual for search?** Search is a projection; source DB remains authoritative for purchase.

### Related concepts and further reading

[Consensus](consensus.md) · [Replication](../03-databases/replication.md) · [Transactions and isolation](../03-databases/transactions-isolation.md)
