# Distributed Scheduler & Task Queue

## Scheduler
A scheduler answers: **when should work become eligible?** Multiple scheduler nodes must not accidentally execute the same job.

Approaches include leader election, atomic job claiming, and lease-based ownership.

The scheduler should normally enqueue work rather than perform expensive work itself.

Scheduler → Task Queue → Workers.

## Task queue
A task queue answers: **which worker should execute this job?**

Lifecycle: PENDING → PROCESSING → SUCCESS. Failure path: FAILED → RETRY → DLQ.

## Visibility timeout / lease
A worker temporarily claims a task. If it crashes before completion, the task becomes visible again. This gives at-least-once execution, so workers should be idempotent.

## Scheduler vs queue
Scheduler = when. Queue = who executes. Worker = performs.

## Exactly-once business effect
Not automatic. Use idempotency keys, durable state transitions, and deduplication where required.

## Task queue vs Kafka
A task queue means “execute this job.” Kafka means “publish this durable stream/event so multiple consumer groups can independently process and replay it.”

## Common mistakes
Doing heavy work inside scheduler nodes; no recovery lease; assuming one execution; forgetting DLQ; allowing duplicate scheduled executions.

## Quick revision
**Scheduler decides when. Queue distributes. Worker executes.**