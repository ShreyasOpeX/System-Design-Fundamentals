# Reliability Patterns

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- If payment becomes slow, checkout threads can pile up. Retries may make the problem worse unless we limit waiting, isolation and admission.
- **Timeout:** bound waiting on a call.
- **Retry:** reattempt safe transient failure.
- **Circuit breaker:** temporarily reject attempts to an unhealthy dependency.
- **Bulkhead:** isolate resources.
- **Backpressure:** restrict admitted work to capacity.
- **Load shedding:** reject excess work.
- **Fallback:** a permitted alternate behavior. Learn the dedicated chapters after this overview.

### Architecture Diagram

```mermaid
flowchart LR
    C[Client] --> LB[Load Balancer]
    LB --> S[Service]
    S --> CB[Circuit Breaker]
    CB --> TO[Timeout]
    TO --> DEP[Dependency]
    S --> RET[Retry + Backoff]
    S --> RL[Rate Limit / Load Shedding]
    S --> FB[Fallback]
    DEP --> OBS[Metrics / Logs / Traces]
    S --> OBS
```

### Timeout
A timeout answers: how long will I wait? Every network call should have a bounded timeout.

### Retry
A retry answers: should I try again? Retry transient failures, not permanent failures. Use exponential backoff and jitter.

#### Retry + idempotency
- Never blindly retry state-changing operations.
- If a payment succeeds but its response is lost, a retry can charge twice.
- Use an idempotency key or equivalent mechanism.

### Circuit breaker
A circuit breaker moves through CLOSED → OPEN → HALF-OPEN and stops repeatedly calling a failing dependency.

### Bulkhead
- Separate resource pools so one dependency cannot consume everything.
- For example, isolate payment, notification, and reporting workers.

### Graceful degradation
Keep the core feature working while dropping optional features. Example: recommendations fail, but checkout continues.

### Backpressure
Slow or queue upstream work when downstream cannot keep up.

### Load shedding
Reject lower-priority work under overload to protect critical operations.

### Idempotency
- An idempotent operation can be repeated without changing the intended business effect.
- A common pattern is Idempotency-Key → stored operation/result → same key returns the same logical result.

### Foundation recap and interview prompts

#### Interview point
> Timeout bounds waiting. Retry handles transient errors. Backoff/jitter controls retry pressure. Circuit breaker stops calls to a failing dependency. Bulkhead limits blast radius.

#### Quick revision
**Reliability means controlled behavior when components fail, slow down, or become overloaded.**

#### Interview takeaway

> Reliability is about controlling failure propagation, not pretending failures will never happen.

---

## Part 2 — Engineering deep dive

- Continue after you can explain the basic concept and draw the request or data flow.
- The following material covers implementation choices, production failures, and interview follow-ups.

### Advanced topics from the earlier notes

Read these after the core explanations; they build toward the production examples that follow.

#### Failure chain
Dependency slow → requests wait → threads/connections exhaust → retries increase traffic → dependency gets slower → system-wide outage.

Timeouts, bounded retries, backoff, circuit breakers, and bulkheads break this feedback loop.

#### How the patterns work together

Reliability patterns are most effective as a chain rather than isolated features.

Timeout bounds waiting. Retry handles transient failure. Exponential backoff and jitter control retry pressure. Circuit breakers stop calls to a dependency that is repeatedly failing. Bulkheads prevent one dependency from consuming every resource. Graceful degradation and load shedding protect the most important functionality.

- A timeout without a retry policy can fail transient requests unnecessarily.
- A retry without a timeout can wait indefinitely.
- A retry without backoff can create a retry storm.

#### Retry classification

Usually retryable failures include temporary network failures, connection resets, transient dependency overload, and selected 5xx responses.

Usually non-retryable failures include invalid requests, authentication failures, authorization failures, and deterministic validation failures.

State-changing operations need idempotency before retries are introduced.

#### Circuit breaker states

**Closed:** requests flow normally and failures are counted.

**Open:** calls are rejected quickly because the dependency is considered unhealthy.

**Half-open:** a small number of test requests are allowed. Success closes the circuit; failure opens it again.

The breaker protects the caller from wasting threads, connections, and latency on a dependency that is already failing.

#### Bulkhead example

- Imagine one service has 100 worker threads.
- If all 100 can call a slow reporting API, reporting can consume every thread and prevent payment requests from running.

Separate pools for payment, notification, and reporting reduce the blast radius of a failure.

### What, why and where

- Resilience is controlled behavior when a dependency is slow, unavailable or overloaded.
- The goal is to preserve the critical journey while limiting resource consumption and blast radius.
- Timeouts, retries, breakers, bulkheads and admission control solve different problems and must be coordinated.

### Internal working and architecture

- A request enters an admission gate, reserves bounded concurrency, receives an end-to-end deadline, and calls dependencies under remaining time.
- A circuit breaker may reject a call before socket acquisition.
- A retry is considered only when operation is safe and budget remains; fallback is valid only if business requirements permit degraded data.
- Cancellation should propagate where supported, but cannot undo already-committed work.

```mermaid
flowchart TD
 A[Incoming request] --> G{Admission / bulkhead}
 G -->|accepted| D[Deadline budget]
 G -->|overload| X[503 or 429]
 D --> C{Circuit permits?}
 C -->|yes| S[Dependency call]
 C -->|no| F[Safe fallback or fail fast]
 S -->|transient safe and budget left| R[Bounded jittered retry]
 R --> C
 S -->|success| O[Response]
 S -->|permanent or deadline| F
```

### Algorithms, design choices and worked example

- Worked failure chain: 400 req/s normally needs 40 in-flight dependency calls at 100 ms; latency expands to 2s → ~800 in flight before additional retry amplification.
- A pool of 100 saturates, queues and deadlines expire, retry storms increase load.
- Cap in-flight calls, set finite queue, deadline propagation, retry budget and breaker.
- If three layers each make original + two retries, worst case up to 3³=27 leaf attempts for one logical request.
- Prefer one informed retry owner.
- Preserve optional recommendations via cached/stale content only if acceptable; never substitute fake payment success.

### Production failures and recovery

| Failure | Mitigation |
|---|---|
| Queue time grows before dependency call | Bound pool queue, shed early, track queue vs execution latency. |
| Retry amplification | One policy owner, retry budget, jitter, deadline, circuit breaker. |
| Breaker trips on client invalid requests | Classify failure by route/dependency; count appropriate system faults not all 4xx. |
| Entire app waits for reporting | Separate executor/connection pools and concurrency for reporting vs checkout. |
| Fallback masks outage | Tag degraded results, monitor fallback rate and alert on user-visible SLO. |

### Interview questions and answers

**Q: Difference between timeout, retry, breaker?** Timeout limits waiting; retry reattempts eligible operations; breaker rejects known-unhealthy calls rapidly.

**Q: Can breaker restore dependency?** No, it protects callers and reduces pressure; underlying cause still needs recovery.

**Q: Can failure handling itself fail?** Yes: fallback overload, retry storms and health check cascades require finite budgets/tested policies.

### Related concepts and further reading

[Circuit breaker](circuit-breaker.md) · [Timeouts and retries](timeouts-retries.md) · [Bulkheads/backpressure](backpressure-load-shedding.md) · [Idempotency](idempotency.md)
