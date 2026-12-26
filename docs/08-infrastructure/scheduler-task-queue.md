# Distributed Scheduler & Task Queue

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- A reservation expiry is scheduled for a certain time, then a worker must execute the expiration safely even if it restarts.
- **Scheduler:** decides when work becomes due.
- **Queue:** distributes execution.
- **Lease/visibility timeout:** time-bound claim.
- **Misfire:** scheduled occurrence missed due to downtime or delay.
- **Run ID:** stable identity of one occurrence.
- **DLQ:** quarantine for exhausted tasks.

### Architecture Diagram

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

### Scheduler
A scheduler answers: **when should work become eligible?** Multiple scheduler nodes must not accidentally execute the same job.

Approaches include leader election, atomic job claiming, and lease-based ownership.

The scheduler should normally enqueue work rather than perform expensive work itself.

Scheduler → Task Queue → Workers.

### Task queue
A task queue answers: **which worker should execute this job?**

Lifecycle: PENDING → PROCESSING → SUCCESS. Failure path: FAILED → RETRY → DLQ.

### Scheduler vs queue
Scheduler = when. Queue = who executes. Worker = performs.

### Task queue vs Kafka
- A task queue means “execute this job.”
- Kafka means “publish this durable stream/event so multiple consumer groups can independently process and replay it.”

### Common mistakes
Doing heavy work inside scheduler nodes; no recovery lease; assuming one execution; forgetting DLQ; allowing duplicate scheduled executions.

### Scheduler execution model

A distributed scheduler should separate deciding when a job is due from executing the job.

For example:

Scheduler → task queue → worker.

This prevents a slow job from blocking scheduling and allows worker capacity to scale independently.

### Foundation recap and interview prompts

#### Quick revision
**Scheduler decides when. Queue distributes. Worker executes.**

---

## Part 2 — Engineering deep dive

- Continue after you can explain the basic concept and draw the request or data flow.
- The following material covers implementation choices, production failures, and interview follow-ups.

### Advanced topics from the earlier notes

Read these after the core explanations; they build toward the production examples that follow.

#### Visibility timeout / lease
- A worker temporarily claims a task.
- If it crashes before completion, the task becomes visible again.
- This gives at-least-once execution, so workers should be idempotent.

#### Exactly-once business effect
Not automatic. Use idempotency keys, durable state transitions, and deduplication where required.

#### Duplicate scheduling

Two scheduler nodes may both notice that a job is due.

Use leader election, atomic claiming, or a lease to ensure only one scheduler claims the work.

Even then, the worker should be idempotent because crashes can happen after execution but before the completion state is recorded.

#### Visibility timeout

- A task can be marked as temporarily owned by Worker A.
- If A crashes before acknowledging completion, the task becomes available again after the lease expires.

This is why task queues commonly provide at-least-once execution rather than magical exactly-once execution.

#### DLQ and retries

- Transient failures should be retried with backoff.
- Permanently failing tasks should move to a DLQ where operators can investigate and safely replay them after fixing the cause.

### What, why and where

- A scheduler decides when work becomes eligible; queue holds eligible work for workers.
- Separate timing from execution to scale independently and survive restarts.
- Use for reservations expiry, reports, retry jobs, webhook deliveries.
- Define cron timezone, DST behavior, missed run policy, recurrence and maximum execution time.

### Internal working and architecture

- Scheduler scans due jobs or uses time-index/delayed queue; uniquely inserts run (schedule_id, scheduled_at) to durable queue/outbox.
- Workers claim available jobs with lease/visibility timeout; acknowledge after effect.
- If worker dies before ack, job reappears; renew lease for long work with ownership checks, with fencing/idempotency for critical effects.
- Separate retry due time and terminal DLQ from original schedule.

```mermaid
flowchart LR
 S[Scheduler replicas] --> D[(Schedule + unique run ledger)]
 D --> Q[(Due task queue)]
 Q --> W1[Worker A]
 Q --> W2[Worker B]
 W1 -->|effect then ack| E[(Business store)]
 W2 --> E
 Q -->|failed or attempts exhausted| X[(DLQ)]
```

### Algorithms, design choices and worked example

**Priority queue:** min-heap by due timestamp O(log N) local; distributed durable index by next_run_at plus bounded queries. **Timing wheel:** bucket timers by resolution, efficient for many in-memory timers but durability requires backing journal; coarse timing tradeoff. **Claim:** transaction update PENDING→RUNNING with unique attempt/lease; use SKIP LOCKED if supported, reclaim expired leases with fencing. Example due 10k jobs/min =167/s, 50ms average worker service gives nominal 20/s per concurrent slot; at least 9 slots before headroom, benchmark real provider limits. Misfire policy: skip, run once, or catch up bounded; do not naively run every missed recurring job after outage.

### Production failures and recovery

| Failure | Handling |
|---|---|
| Two scheduler replicas fire same occurrence | UNIQUE(schedule_id, scheduled_at), atomic claim, idempotent downstream run. |
| Worker dies after effect | Lease reappears, dedupe with run ID before repeating. |
| Clock skew/DST duplicates | UTC storage, explicit timezone/DST policy and unique scheduled instant; monitor clocks. |
| Scheduler downtime | Apply defined misfire/catch-up policy with rate cap and metrics. |
| Long job lease expires | Fenced renewal, safe takeover; old worker may still run. |
| Poison task | Finite attempts, delayed retry, quarantine with original context. |

### Interview questions and answers

**Q: Scheduler vs queue?** When to execute vs how to distribute execution.

**Q: Is visibility timeout exclusive forever?** No, expires; old worker can still execute, so dedupe/fencing.

**Q: How ensure every scheduled run once?** Unique durable occurrence record and idempotent effect; delivery can repeat.

### Related concepts and further reading

[Retries and DLQ](../05-messaging/retry-dlq.md) · [Distributed locks](distributed-lock.md) · [Idempotency](../06-reliability/idempotency.md)
