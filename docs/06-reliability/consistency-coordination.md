# Consistency, CAP & Distributed Coordination

## Architecture Diagram

```mermaid
flowchart LR
    C[Clients] --> S1[Service A]
    C --> S2[Service B]
    S1 --> P[(Primary)]
    P --> R[(Replicas)]
    S1 --> COORD[Coordination / Consensus]
    S2 --> COORD
    COORD --> STATE[(Shared Coordination State)]
    R -. replication lag .-> R
```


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

## Consistency is a business decision

Not every piece of data needs the same consistency.

Account balance usually needs strong coordination. A social-media like count may tolerate eventual consistency. Analytics can tolerate delayed data. A search index is usually derived and eventually consistent.

The design should therefore start from the invariant and user-visible requirement.

## CAP in a practical scenario

Suppose two regions cannot communicate because of a network partition.

If both continue accepting conflicting writes, availability is preserved but replicas may diverge.

If the system refuses writes until coordination is restored, consistency is protected but availability decreases.

CAP describes this partition-time choice. It does not mean every database permanently chooses only two letters.

## Quorum intuition

With N replicas, a majority can prevent two independent majorities from making conflicting decisions in many quorum-based protocols.

But quorum size alone does not tell the complete consistency story. Read/write quorum rules, leader protocols, conflict resolution, and failure assumptions matter.

## Leader election vs consensus

Leader election answers: which node should coordinate?

Consensus answers: what value or replicated state should distributed nodes agree on?

A system may use consensus to implement reliable leader election, but the concepts are not identical.

## Fencing

A lock lease can expire while a paused worker continues running.

Fencing solves this by attaching an increasing token to ownership. The protected resource accepts only sufficiently new tokens.

This moves safety from trusting the lock holder to making the protected resource reject stale owners.
