# Database replication and failover

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- If the primary database fails, a second copy can help restore service. A replica can also serve suitable reads to reduce primary demand.
- **Leader/primary:** authoritative writer in a single-leader design.
- **Follower/replica:** copy of data.
- **replication lag:** delay before changes reach or apply on it.
- **Synchronous vs asynchronous:** whether acknowledgement waits for configured replica confirmation.
- **Failover:** change active authority.
- **fencing:** prevent stale owners from writing.

### What, why and where

- Replication copies logical changes or physical log/state to other nodes for fault tolerance and sometimes read scaling.
- A replica is not a backup and replication is not sharding.
- Leader-follower replication centralizes writes; multi-leader can accept multiple write locations but needs conflict semantics; leaderless systems coordinate reads and writes across replicas.

---

## Part 2 — Engineering deep dive

### Internal working and architecture

- The primary commits a transaction and emits log records; replicas receive, persist and apply them.
- Asynchronous acknowledgement can return before replicas catch up, so a primary crash may lose acknowledged recent updates.
- Synchronous replication waits for configured acknowledgments; whether waiting is for receive, durable flush or apply is engine-specific.
- Failover elects/promotes a suitable replica and fences the old primary; clients refresh topology and reconnect.

```mermaid
flowchart LR
 W[Write client] --> P[(Primary)]
 P -->|WAL / change stream| R1[(Replica 1)]
 P -->|WAL / change stream| R2[(Replica 2)]
 C[Read client] -->|staleness allowed| R1
 C -->|fresh read| P
 F[Failover authority] -.-> P
 F -.-> R1
```

### Algorithms, design choices and worked example

**Read-your-writes:** direct same-session reads to primary, or use a commit-log position and wait for a replica to catch up (bounded). **Lag:** measure bytes/time behind and distinguish receive from apply lag. **Promotion:** select eligible replica, fence old leader, update routing and rejoin old primary safely. Example: primary acknowledges write at t0, follower receives at t0+80 ms. A read routed to follower at t0+20 ms may see old state. A read-after-write token or primary read solves that session requirement; globally forcing every read to primary loses read scaling. For majority replication, a 3-node consensus group tolerates one failure but a 2-node loss prevents a majority; simple asynchronous replicas do not automatically provide these consensus guarantees.

### Production failures and recovery

| Failure | Recovery |
|---|---|
| Replica lag | Measure apply/receive, slow queries, bandwidth, disk; remove lagging nodes from freshness-sensitive pool, add capacity or tune queries. |
| Primary crash | Promote via authoritative failover, fence old primary, choose restore point and reconcile potential lost writes. |
| Split brain | Stop conflicting writes, isolate old leader; restore one authority and reconcile divergences with domain rules. |
| Replication copies accidental deletion | Restore point-in-time from independent backups, verify and recover selected rows. |
| Slow synchronous replica stalls writes | Check configured quorum; failover or change policy only with explicit RPO/availability tradeoff. |

### Interview questions and answers

**Q: Why async replicas can lose data?** Acknowledged primary updates may not have reached surviving nodes.

**Q: Does synchronous guarantee read-your-writes anywhere?** Not necessarily; replica apply may lag or reads may target a non-acknowledging replica.

**Q: Why fence old primary?** A partitioned old primary may still accept writes after promotion without fencing.

**Q: Can you use replicas to scale write traffic?** Single-primary replication primarily scales reads/availability; partitioning distributes writes.

### Related concepts and further reading

[Sharding](sharding.md) · [Consensus](../06-reliability/consensus.md) · [PostgreSQL replication](https://www.postgresql.org/docs/current/warm-standby.html)
