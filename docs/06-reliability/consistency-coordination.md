# Consistency, CAP & Distributed Coordination

## Strong consistency
After a successful write, later reads observe the latest value according to the system's consistency contract.

## Eventual consistency
Replicas may temporarily disagree but converge if updates stop. Use it when asynchronous propagation is acceptable.

## CAP
During a network partition, a distributed system cannot simultaneously guarantee both strong consistency and full availability. Partition tolerance is effectively required for distributed systems, so the practical question is how the system behaves during the partition.

## PACELC
If there is a Partition, choose between Availability and Consistency. Else, choose between Latency and Consistency.

## Quorum
A quorum is sufficient replica participation for a decision. A common majority is floor(N/2) + 1. Exact guarantees depend on the replication protocol.

## Leader election
Multiple nodes choose one leader to coordinate a role. Useful for schedulers, coordinators, and partition leadership. Leader election alone is not consensus.

## Consensus
Consensus protocols allow distributed nodes to agree on replicated state despite defined failure conditions. Examples include Raft and Paxos families.

## Fencing tokens
A lease can expire while an old worker is still executing. Give each successful acquisition a monotonically increasing token and make the protected resource reject stale tokens.

## Common mistakes
- saying CAP means choose any two
- treating eventual consistency as permanent inconsistency
- assuming majority quorum always means the same guarantee
- using distributed locks when a DB transaction is enough
- equating leader election with consensus

## Interview point
> Start from the business invariant. For an account balance, conflicting updates cannot silently overwrite one another. Then choose the minimum coordination needed to protect that invariant.

## Quick revision
**CAP = partition-time trade-off. PACELC = partition trade-off plus normal latency/consistency trade-off.**