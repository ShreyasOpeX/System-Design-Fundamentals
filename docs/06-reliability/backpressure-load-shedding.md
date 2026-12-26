# Bulkheads, backpressure and load shedding

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- A service handling 100 requests/s may receive 500 requests/s during a burst. An unlimited queue only delays failure.
- **Bulkhead:** isolate thread, connection or concurrency capacity.
- **Backpressure:** tell upstream to slow or stop.
- **Load shedding:** reject excess work.
- **In-flight:** accepted but unfinished work.
- **queue age:** time spent waiting.
- **Admission control:** decide if work can be accepted within capacity.

### What, why and where

- Bulkhead isolates resources to prevent one failure domain consuming everything.
- Backpressure communicates downstream capacity limits to upstream (e.g. bounded queue, demand-based stream, broker prefetch).
- Load shedding drops/rejects work that cannot be served within capacity or deadline.
- Rate limits control admission by policy; concurrency gates cap in-flight resource use.

---

## Part 2 — Engineering deep dive

### Internal working and architecture

- Classify traffic by priority and cost.
- Allocate independent executor pools, semaphores or per-dependency connection quotas.
- Accept only bounded work; if queue is full or deadline unlikely, reject early and propagate retry guidance.
- Use feedback from queue age, concurrency and p99 to tune limits.
- A queue absorbs bursts, but unbounded buffering hides outage and introduces unbounded latency.

```mermaid
flowchart LR
 A[Incoming requests] --> G{Admission / priority}
 G --> P[Checkout pool]
 G --> R[Reporting pool]
 P --> PD[Payment dependency]
 R --> RD[Reporting dependency]
 G -->|capacity exhausted| X[Reject / degrade]
 P -.->|queue and saturation feedback| G
 R -.->|queue and saturation feedback| G
```

### Algorithms, design choices and worked example

- Example: 100 threads shared by checkout/reporting.
- Allocate 60 checkout, 30 reporting, 10 reserve/other with separate dependency connection pools; reporting cannot consume checkout workers, but shared DB still needs isolation.
- Semaphore limit 20 in-flight at 100ms average implies roughly 200/s throughput under steady conditions.
- With arrival 250/s backlog grows 50/s; finite 100-entry queue fills in ~2s.
- Prefer early 503 when overloaded, and 429 for policy quota.
- Adaptive concurrency can adjust using latency/queue signal; use smoothing, min/max and hysteresis to avoid oscillation.
- In broker jobs, pause fetch/prefetch when local queue full, ensure heartbeats/poll and commit only completed work.

### Production failures and recovery

| Failure | Mitigation |
|---|---|
| Reporting consumes all DB connections | Dedicated pools/quotas and DB resource controls; inspect pool waiters. |
| Queue grows without bound | Hard capacity, max age/deadline and admission rejection; scale constrained worker. |
| Priority starves low-priority forever | Reserved capacity or weighted fair queues, aging and explicit SLOs. |
| Retry defeats shedding | Retry-After, jitter and budget, client concurrency control. |
| Adaptive limiter oscillates | Smooth measurements, cooldown, cap changes; validate under burst and recovery. |

### Interview questions and answers

**Q: Backpressure vs load shedding?** Backpressure slows producer or limits admitted work; shedding explicitly rejects excess.

**Q: Why separate thread pools if using virtual threads?** Scarce DB connections, memory, remote concurrency and quotas still need limits.

**Q: Is Kafka a permanent solution for overload?** No, sustainable processing must match arrival rate; retention and age constraints limit buffering.

### Related concepts and further reading

[Rate limiting](../04-performance/rate-limiting.md) · [Scheduler and task queue](../08-infrastructure/scheduler-task-queue.md) · [Circuit breaker](circuit-breaker.md)
