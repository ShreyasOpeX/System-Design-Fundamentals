# Distributed Scheduler & Task Queue

## Architecture Diagram

```mermaid
flowchart LR
    C[Producer] --> API[Scheduler / Task API]
    API --> S[(Schedule Store)]
    API --> Q[Task Queue]
    Q --> W1[Worker 1]
    Q --> W2[Worker 2]
    Q --> W3[Worker 3]
    W1 --> DEP[Downstream Service]
    W2 --> DEP
    W3 --> DEP
    W1 --> DLQ[DLQ / Retry]
```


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

## Scheduler execution model

A distributed scheduler should separate deciding when a job is due from executing the job.

For example:

Scheduler → task queue → worker.

This prevents a slow job from blocking scheduling and allows worker capacity to scale independently.

## Duplicate scheduling

Two scheduler nodes may both notice that a job is due.

Use leader election, atomic claiming, or a lease to ensure only one scheduler claims the work.

Even then, the worker should be idempotent because crashes can happen after execution but before the completion state is recorded.

## Visibility timeout

A task can be marked as temporarily owned by Worker A. If A crashes before acknowledging completion, the task becomes available again after the lease expires.

This is why task queues commonly provide at-least-once execution rather than magical exactly-once execution.

## DLQ and retries

Transient failures should be retried with backoff. Permanently failing tasks should move to a DLQ where operators can investigate and safely replay them after fixing the cause.
