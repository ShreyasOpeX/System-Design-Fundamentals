# Partitioning, sharding and rebalancing

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- A database that cannot store or write all orders on one machine can split orders across machines, for example by customer ID.
- **Partition:** logical subdivision of data.
- **Shard:** subset hosted on a distinct database/node group.
- **Shard key:** field determining routing.
- **Hot shard:** disproportionate traffic/data.
- **Rebalancing:** move ownership of some data.
- **CDC:** change data capture, streaming committed changes.

### What, why and where

- Horizontal partitioning divides rows by key; sharding distributes partitions across independent nodes/failure domains.
- Vertical partitioning splits columns or service-owned domains.
- Sharding increases storage/write capacity but creates routing, cross-shard joins, rebalancing and distributed transaction costs.
- Prefer scaling a single database first when it meets measured requirements.

---

## Part 2 — Engineering deep dive

### Internal working and architecture

- A routing layer maps a key to a shard using hash, range or a directory.
- Shards typically have independent replicas.
- Partition-local reads and writes avoid coordination.
- Cross-shard reads fan out to several shards and merge results; cross-shard writes require a defined saga or transaction protocol.
- Shard metadata and epoch must be reliable to prevent two owners accepting the same logical key.

```mermaid
flowchart TD
 A[Request with tenant key] --> R[Router + shard map]
 R -->|range or hash A| S1[(Shard 1)]
 R -->|range or hash B| S2[(Shard 2)]
 R -->|range or hash C| S3[(Shard 3)]
 M[Migration coordinator] -.-> R
 S1 -.->|snapshot + CDC| S3
```

### Algorithms, design choices and worked example

**Range:** good for range scans, risks sequential write hotspot. **Hash:** balances many distinct keys, scatters range queries. **Directory:** explicit tenant→shard mapping, flexible migrations but metadata service critical. **Virtual shards:** fixed large logical buckets (e.g. 1,024), map buckets to physical nodes to move small subsets rather than rehash full dataset. Example: for global orders by customer_id, each customer's timeline is local; a worldwide newest-50 query can request top 50 per shard and merge with a heap (O(K log S) merge for S sorted lists, after initializing heap). For rebalancing, snapshot source, stream change log, catch up, validate counts/checksums and business invariants, fence writes at old owner, atomically publish new epoch; support rollback before deleting old copy. A hot key cannot be distributed by simple hash alone; split independent subkeys, isolate or serialize admission.

### Production failures and recovery

| Failure | Mitigation |
|---|---|
| One tenant dominates shard | Per-tenant metrics; isolate tenant or partition by second dimension if cross-subkey invariants allow. |
| Cross-shard timeout | Bound fan-out, partial result semantics only for tolerant queries, materialize global views asynchronously. |
| Stale routing during migration | Epoch checks at owner, redirect or refresh on stale map, never permit uncoordinated dual writes. |
| Migration saturates DB | Throttle copy and CDC, monitor lag and p99, pause if budget violated. |
| Shard down | Replicate and fail over per shard; do not pretend partial data is complete. |

### Interview questions and answers

**Q: Hash vs range?** Hash balances many keys; range preserves locality and ordered scans but hot ranges need splitting.

**Q: Why shard by tenant?** Tenant-local queries/transactions benefit, but large tenants must be handled.

**Q: How increase shard count?** Move virtual buckets or consistent-hash ranges; validate and cut over ownership safely.

**Q: Unique global IDs across shards?** Generate globally unique IDs or allocate disjoint ranges; a local UNIQUE constraint is not a global guarantee.

### Related concepts and further reading

[Consistent hashing](consistent-hashing.md) · [Replication](replication.md) · [Distributed IDs](../08-infrastructure/distributed-id-generator.md)
