# Consensus and Raft leader election

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- Suppose three nodes store configuration. If one crashes, the remaining two must agree on who can accept changes without creating two conflicting histories.
- **Term:** election epoch.
- **leader:** coordinates log replication.
- **follower:** follows leader.
- **candidate:** seeks votes.
- **majority:** more than half of members.
- **Committed log entry:** entry determined safe under the protocol.
- **state machine:** applies committed operations in order.
- **fencing:** reject older authority at protected resource.

### What, why and where

- Consensus allows distributed nodes to agree on a value or ordered log despite specified failures.
- Raft manages a replicated state machine using terms, leader election, log replication and commit rules.
- Use for metadata, coordination and authoritative distributed state when safety matters.
- It is not merely detecting a live server; and ordinary Raft models crash failures rather than arbitrary Byzantine behavior.

---

## Part 2 — Engineering deep dive

### Internal working and architecture

- Followers receive heartbeats.
- On randomized election timeout a candidate increments term, requests votes; a majority voting for an up-to-date candidate elects leader.
- Leader appends client commands and sends AppendEntries with preceding log metadata; followers reject mismatched prefix, leader repairs divergence.
- Leader advances commit for current-term entries replicated to majority under Raft rules; committing also commits preceding entries.
- Each replica applies committed ordered log to state machine.
- Higher term causes older leader/candidate to step down; external resources still need fencing.

```mermaid
sequenceDiagram
 participant C as Client
 participant L as Leader term 7
 participant F as Follower 1
 participant G as Follower 2
 C->>L: command
 L->>F: AppendEntries
 L->>G: AppendEntries
 F-->>L: log appended
 Note over L: Majority includes leader and F
 L->>L: Commit current-term entry and apply
 L-->>C: Result
 L->>F: Commit index on next heartbeat
 L->>G: Commit index when caught up
```

### Algorithms, design choices and worked example

Majority=floor(N/2)+1. Three members tolerate one unavailable node; five tolerate two, with latency/storage overhead. Adding fourth node still tolerates one. Randomized election timeout reduces simultaneous candidacies; heartbeat interval shorter than election timeout, tuned relative to measured network and disk delays. Log matching requires same index/term prefix; up-to-date election restricts who can become leader. State machine snapshots compact applied log; lagging replica can install snapshot. Linearizable reads need protocol-specific current leadership/commit verification (e.g. read-index/quorum with appropriate conditions), not arbitrary follower read or assumed lease.

### Production failures and recovery

| Failure | Handling |
|---|---|
| Leader crashes | Majority elects eligible new leader; brief write unavailability, client retry with operation IDs. |
| Isolated old leader | Cannot commit new majority entries; fence external writes and reconnect clients. |
| Election churn | Examine RTT, disk fsync, pauses, heartbeat timeouts; fix underlying load, tune cautiously. |
| Lost majority | Restore enough nodes/storage, do not bootstrap isolated competing cluster unless disaster process establishes new authority/RPO. |
| Replica far behind | Snapshot/catch-up, throttle, monitor log growth and apply lag. |

### Interview questions and answers

**Q: Why odd cluster?** Odd membership generally maximizes fault tolerance per node for majority.

**Q: Leader election vs consensus?** Election chooses authority; consensus safely agrees on log/state under failure.

**Q: Can majority fail and cluster continue writes?** Standard majority Raft cannot safely commit without one.

**Q: Why fence extra external resource?** A paused leader may still hold old credentials; the resource must reject stale ownership tokens.

### Related concepts and further reading

[Raft paper](https://raft.github.io/raft.pdf) · [Consistency models](consistency-models.md) · [Distributed locks](../08-infrastructure/distributed-lock.md)
