# Reliability, consistency and coordination

[Handbook home](../../README.md)

Treat correctness and failure propagation as explicit engineering requirements.

## Learning sequence

- **First pass:** read the foundations and core working in each chapter. Understand the terms and draw the basic request/data path.
- **Second pass:** return to the engineering deep dive for algorithms, trade-offs, operational failure recovery and interview follow-ups.
- **Revision:** use comparison and overview chapters as references; they intentionally retain earlier material, without requiring a second reading on the first pass.

## Suggested study order

1. [Resilience patterns overview](reliability-patterns.md) — introductory orientation
2. [Timeouts, deadlines and retries](timeouts-retries.md)
3. [Circuit breaker](circuit-breaker.md)
4. [Bulkheads, backpressure and load shedding](backpressure-load-shedding.md)
5. [Idempotency](idempotency.md)
6. [Consistency models, CAP, PACELC and quorums](consistency-models.md)
7. [Consensus and Raft](consensus.md)
8. [Consistency and coordination overview](consistency-coordination.md) — revision/comparison
9. [Distributed transactions overview](distributed-transactions.md) — orientation before dedicated mechanisms
10. [Two-phase commit (2PC)](two-phase-commit.md)
11. [Saga](saga.md)
12. [Transactional outbox, CDC and inbox](transactional-outbox.md)

Adjacent chapters: [Distributed locks](../08-infrastructure/distributed-lock.md), [Replication](../03-databases/replication.md), [Retries and DLQ](../05-messaging/retry-dlq.md).

## How to study this module

For each chapter, explain the problem, draw the working path without notes, compare alternatives, work through the numerical/pseudocode example where relevant, and explain the listed failure modes from detection to recovery. Use the interview Q&A to test understanding rather than memorizing definitions.
