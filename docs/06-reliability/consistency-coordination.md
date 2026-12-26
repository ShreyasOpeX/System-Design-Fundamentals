# Consistency, CAP & Distributed Coordination

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- A search result can be a few seconds stale, but two buyers cannot both reserve one remaining item. Different operations need different guarantees.
- **Consistency:** rules about observable state and order.
- **Consensus:** agree on a value or log despite specified failures.
- **Leader election:** choose a coordinator.
- **fencing:** reject old authority.
- Use this as the overview; the dedicated [consistency models](consistency-models.md) and [consensus](consensus.md) chapters take the individual mechanisms further.

### Architecture Diagram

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

### Strong consistency
After a successful write, later reads observe the latest value according to the system's consistency contract.

### Eventual consistency
Replicas may temporarily disagree but converge if updates stop. Use it when asynchronous propagation is acceptable.

### CAP
- During a network partition, a distributed system cannot simultaneously guarantee both strong consistency and full availability.
- Partition tolerance is effectively required for distributed systems, so the practical question is how the system behaves during the partition.

### PACELC
If there is a Partition, choose between Availability and Consistency. Else, choose between Latency and Consistency.

### Common mistakes
- saying CAP means choose any two
- treating eventual consistency as permanent inconsistency
- assuming majority quorum always means the same guarantee
- using distributed locks when a DB transaction is enough
- equating leader election with consensus

### Consistency is a business decision

Not every piece of data needs the same consistency.

- Account balance usually needs strong coordination.
- A social-media like count may tolerate eventual consistency.
- Analytics can tolerate delayed data.
- A search index is usually derived and eventually consistent.

The design should therefore start from the invariant and user-visible requirement.

### CAP in a practical scenario

Suppose two regions cannot communicate because of a network partition.

If both continue accepting conflicting writes, availability is preserved but replicas may diverge.

If the system refuses writes until coordination is restored, consistency is protected but availability decreases.

CAP describes this partition-time choice. It does not mean every database permanently chooses only two letters.

### Foundation recap and interview prompts

#### Interview point
> Start from the business invariant. For an account balance, conflicting updates cannot silently overwrite one another. Then choose the minimum coordination needed to protect that invariant.

#### Quick revision
**CAP = partition-time trade-off. PACELC = partition trade-off plus normal latency/consistency trade-off.**

---

## Part 2 — Engineering deep dive

- Continue after you can explain the basic concept and draw the request or data flow.
- The following material covers implementation choices, production failures, and interview follow-ups.

### Advanced topics from the earlier notes

Read these after the core explanations; they build toward the production examples that follow.

#### Quorum
- A quorum is sufficient replica participation for a decision.
- A common majority is floor(N/2) + 1.
- Exact guarantees depend on the replication protocol.

#### Leader election
- Multiple nodes choose one leader to coordinate a role.
- Useful for schedulers, coordinators, and partition leadership.
- Leader election alone is not consensus.

#### Consensus
- Consensus protocols allow distributed nodes to agree on replicated state despite defined failure conditions.
- Examples include Raft and Paxos families.

#### Fencing tokens
- A lease can expire while an old worker is still executing.
- Give each successful acquisition a monotonically increasing token and make the protected resource reject stale tokens.

#### Quorum intuition

With N replicas, a majority can prevent two independent majorities from making conflicting decisions in many quorum-based protocols.

- But quorum size alone does not tell the complete consistency story.
- Read/write quorum rules, leader protocols, conflict resolution, and failure assumptions matter.

#### Leader election vs consensus

Leader election answers: which node should coordinate?

Consensus answers: what value or replicated state should distributed nodes agree on?

A system may use consensus to implement reliable leader election, but the concepts are not identical.

#### Fencing

A lock lease can expire while a paused worker continues running.

Fencing solves this by attaching an increasing token to ownership. The protected resource accepts only sufficiently new tokens.

This moves safety from trusting the lock holder to making the protected resource reject stale owners.

### What, why and where

- Consistency models describe what values operations may observe and ordering constraints.
- CAP concerns systems during a network partition: cannot guarantee both linearizable consistency and availability (every request to nonfailed node eventually returns nonerror response) under partition.
- Ordinary healthy-operation latency vs consistency decisions are captured by PACELC.
- Do not label an entire product CP/AP without specifying operation, configuration and failure.

### Internal working and architecture

- Each domain selects its invariant.
- Orders/inventory often require serialized conditional writes in authoritative store.
- Search/recommendations tolerate lag.
- Replicas use replication and coordination; leader election alone does not establish safely committed state.
- A quorum example N=3, R=2,W=2 means read/write sets overlap, but conflict resolution, versioning, membership and timing are needed for linearizability; sloppy quorums can invalidate simple intersection.
- Fencing tokens prevent a paused old leader/lock holder from mutating protected resource after new ownership.

```mermaid
flowchart LR
 C[Client] --> A[Leader / authoritative write]
 A --> B[(Replica 1)]
 A --> D[(Replica 2)]
 E[Search projection] -.->|async update| A
 C -->|stale-tolerant reads| E
```

### Algorithms, design choices and worked example

- Example: transfer updates ledger under invariant debit+credit; strong transaction at ledger.
- Search index receives order/product events, display version and tolerate seconds of delay.
- If DB partition prevents safe write quorum, reject or leave operation pending rather than reporting success; cart view may remain readable with freshness notice.
- Read repair, version vectors or last-write-wins resolve divergences with different semantics; LWW can lose concurrent updates and clocks skew.
- CRDT counters/sets are useful for convergent merge where operation semantics suit, not for arbitrary nonnegative inventory.

### Production failures and recovery

| Failure | Mitigation |
|---|---|
| Read stale after write | Primary/session token or wait replica to version; separate cache/index consistency. |
| Concurrent updates conflict | Domain merge or conditional version checks; do not prefer timestamp blindly. |
| Network partition | Follow operation's availability/consistency policy, enforce fencing, reconcile after heal. |
| Quorum unavailable | Stop unsafe writes, restore majority/route to authorized region; never create two leaders. |

### Interview questions and answers

**Q: CAP choose 2 of 3 forever?** No; partition tolerance is a reality, trade-off between C/A occurs under partition.

**Q: Is eventual consistency just slow strong consistency?** No; concurrent updates and observed ordering can differ; convergence assumptions must hold.

**Q: Does quorum overlap guarantee linearizability?** Not alone; protocol and membership correctness also matter.

### Related concepts and further reading

[Consistency models](consistency-models.md) · [Consensus](consensus.md) · [Distributed locks](../08-infrastructure/distributed-lock.md)
