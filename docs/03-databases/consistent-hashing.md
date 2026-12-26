# Consistent hashing and rendezvous hashing

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- Imagine ten cache servers and keys assigned by hash. Adding one server should not invalidate most cached mappings.
- **Hash function:** maps an input to a numeric value.
- **Hash ring:** circular key/node placement.
- **Virtual node:** one of multiple logical positions belonging to a server.
- **Rendezvous hashing:** select node using per-key/node scores.
- **remapping:** fraction of keys whose owner changes.

### What, why and where

- Consistent hashing maps keys to nodes so membership changes move only a fraction of assignments.
- It is useful for caches, distributed storage routing and affinity, not a complete replication/failover protocol.
- Ordinary hash(key) modulo N changes the divisor when N changes, remapping many keys.

---

## Part 2 — Engineering deep dive

### Internal working and architecture

Hash nodes and keys into a circular range, e.g. 0..99. Each key belongs to first node clockwise; wrap at end. Virtual nodes scatter each physical node across the ring; weighted nodes may own more virtual positions. Replicas can be assigned to distinct physical nodes clockwise or via an explicit topology-aware policy. Membership must converge or clients may route to inconsistent owners.

```mermaid
flowchart LR
 A[0: node A] --> B[20: key x]
 B --> C[35: node B]
 C --> X[45: key z]
 X --> D[60: key y]
 D --> E[75: node C]
 E --> A
 F[Insert node D at 55] -.->|key z moves; y stays| X
```

### Algorithms, design choices and worked example

- Example: nodes at 0,35,75; x=20 maps B; y=60 maps C.
- Add D=55: keys in (35,55] move from C to D; y stays C.
- For balanced placement of N old nodes adding one equal node, expected moved fraction ~1/(N+1); individual rings can be uneven.
- Use ordered tree/sorted array to find clockwise successor in O(log V) for V virtual nodes.
- Rendezvous hashing instead calculates score hash(key,node) for every candidate and selects highest (O(N) naïvely); adding node moves keys only where it wins.
- For database ownership, both require migration/fencing.
- For cache membership changes, remapped misses increase origin traffic; prewarm or limit concurrent fills.

### Production failures and recovery

| Failure | Handling |
|---|---|
| Uneven distribution | Increase virtual nodes or use weighted placement, measure per-node bytes and request heat separately. |
| Hot key | More virtual nodes do not split one key; replicate read-only hot values or partition logical workload. |
| Node flaps | Debounce membership, drain or warm nodes before changes, prevent churn-induced cache misses. |
| Stale ring on router | Shared epoch/version, refresh on redirect; durable writes need fenced ownership. |

### Interview questions and answers

**Q: Why not modulo?** Changing N reassigns many keys; hash ring/remapping reduces movement.

**Q: Does consistent hashing ensure perfect load?** No, key popularity and uneven weights matter.

**Q: Is consistent hashing a consensus protocol?** No, it maps keys; consensus or another authority manages membership and ownership.

### Related concepts and further reading

[Sharding](sharding.md) · [Caching](../04-performance/caching.md) · [Load balancing](../02-traffic/load-balancing.md)
