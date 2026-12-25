# Consistency models, CAP, PACELC and quorums

[Module index](README.md) · [Handbook](../../README.md)

## What, why and where

Linearizability makes each operation appear to take effect atomically between invocation and response, preserving real-time order. Sequential consistency preserves each process's program order but not necessarily real-time order. Causal consistency preserves causally related operations; session guarantees include read-your-writes and monotonic reads. Eventual consistency promises convergence under suitable conditions if updates stop, not a fixed bound unless separately specified. Serializable transactions concern equivalence to a serial execution; strict serializability adds real-time ordering.

## Internal working and architecture

During partition, a node cannot know if unreachable peer accepted a conflicting write. A system requiring linearizable writes may reject/timeout instead of violating consistency; one choosing availability may accept on both sides with later merge. PACELC additionally asks latency vs consistency when no partition exists. Quorums ensure overlap for fixed membership with R+W>N and W+W>N, but do not replace version selection, leader/consensus, fencing and correct failure handling.

```mermaid
flowchart LR
 A[Region A client] --> L[(Replica A)]
 B[Region B client] --> R[(Replica B)]
 L -.->|network partition| R
 Q[Operation policy] -.-> L
 Q -.-> R
```

## Algorithms, design choices and worked example

Example N=3, W=2, R=2: any read quorum overlaps any completed write quorum within fixed nodes. If a read accepts stale replica response without choosing latest valid version or concurrent write protocol, overlap alone is insufficient. Causal ordering: user posts message then replies; followers should not see reply before parent. Shopping UI can use monotonic/read-your-writes cart reads while search is eventual; reserve inventory through one authoritative conditional mutation. Multi-region active-active operations can merge independent likes with a suitable CRDT, but stock decrement requires bounded escrow or strong coordination to preserve nonnegative stock.

## Production failures and recovery

| Failure | Response |
|---|---|
| Divergent writes after partition | Use operation-aware merge and audit; strongly coordinated domains reject conflicting disconnected writes. |
| Old value after failover | Verify replication guarantees/RPO; route critical reads to current authoritative state, carry session version. |
| Clock skew picks wrong LWW winner | Use logical versions/protocol or domain conflict handling; synchronized clock alone not guarantee. |
| Membership change breaks quorum | Use protocol-supported joint/overlap transitions, not independent config edits. |

## Interview questions and answers

**Q: Linearizable vs serializable?** Real-time single-operation behavior vs transaction equivalence to some serial order; strict serializability combines both.

**Q: Can AP design lose updates?** Yes depending merge semantics; convergence doesn't imply all updates preserved.

**Q: Why eventual for search?** Search is a projection; source DB remains authoritative for purchase.

## Related concepts and further reading

[Consensus](consensus.md) · [Replication](../03-databases/replication.md) · [Transactions and isolation](../03-databases/transactions-isolation.md)
