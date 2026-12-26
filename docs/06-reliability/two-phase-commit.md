# Two-phase commit (2PC)

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- If two participating transactional resource managers must both commit or both abort, someone must coordinate the decision.
- **Coordinator:** records the final decision.
- **participant:** resource manager that prepares and later commits/aborts.
- **Prepare:** durable agreement that the participant is ready to obey the decision.
- **2PC** concerns atomic commit.
- **2PL** concerns lock acquisition/release for isolation; they are different protocols.

### What, why and where

- Two-phase commit coordinates an atomic commit decision across participants that support a prepare/commit protocol.
- Use when atomicity across transactional resource managers is essential and latency/blocking cost is acceptable.
- It is not consensus by itself, not two-phase locking (2PL), and cannot automatically include arbitrary external APIs.

---

## Part 2 — Engineering deep dive

### Internal working and architecture

- Coordinator sends PREPARE to participants; each checks constraints, writes durable prepare state and votes yes/no.
- If any votes no, coordinator decides ABORT; if all yes it durably records COMMIT, then informs participants.
- Participants commit/abort from durable decision and ACK, recovering prepared state after crash.
- A prepared participant cannot safely decide unilateral rollback simply because timeout elapsed; a commit may already have been decided.
- Coordinator must be recoverable or replicated by suitable protocol.

```mermaid
sequenceDiagram
 participant C as Coordinator
 participant A as Resource A
 participant B as Resource B
 C->>A: PREPARE
 C->>B: PREPARE
 A-->>C: YES; durable prepared state
 B-->>C: YES; durable prepared state
 C->>C: Durably record COMMIT decision
 C->>A: COMMIT
 C->>B: COMMIT
 A-->>C: ACK
 B-->>C: ACK
```

### Algorithms, design choices and worked example

- Example atomic transfer across two supported resource managers: debit A and credit B prepare with locks/resources reserved; no participant reports independent commit until coordinator durable decision.
- Failure before decision with recovery can determine abort if protocol permits; after durable commit, resend COMMIT idempotently until all participants acknowledge.
- Locks and prepared connections/state may persist during recovery, reducing availability.
- XA/JTA can coordinate compatible database/broker resources; verify drivers and support.
- A saga instead offers local commits plus compensation, visible intermediate states and higher application complexity.
- Consensus can replicate coordinator decision, but participants still need atomic commit protocol.

### Production failures and recovery

| Failure | Handling |
|---|---|
| Participant votes no | Persist ABORT, send to all prepared participants, release resources. |
| Coordinator crashes after prepare | Participants may block waiting for authoritative decision; recover coordinator log/replica; do not guess. |
| Commit message lost | Retry same decision idempotently, recover prepared branch via transaction ID. |
| Prepared transaction holds locks | Monitor prepared age and blocked sessions, restore coordinator, controlled operator recovery per protocol. |
| External API not XA-compatible | Model external call as saga/idempotent workflow, not fake 2PC. |

### Interview questions and answers

**Q: 2PC vs 2PL?** 2PC coordinates atomic commit across resource managers; 2PL is lock acquisition/release protocol for transaction isolation.

**Q: Why blocking?** Participant voting yes may need to wait for coordinator decision; can't safely contradict an unknown commit.

**Q: 2PC vs Saga?** Atomic commit vs local commits and compensating actions; workload semantics choose.

### Related concepts and further reading

[Distributed transactions](distributed-transactions.md) · [Saga](saga.md) · [Consensus](consensus.md)
