# Timeouts, deadlines, retries and jitter

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- If a network request takes longer than the user's time budget, waiting forever cannot help. A later attempt might succeed, but could duplicate a write.
- **Timeout:** local wait limit.
- **deadline:** overall time budget.
- **backoff:** delay between attempts.
- **jitter:** randomization.
- **retry budget:** limit on extra traffic.
- **Transient failure:** may recover.
- **permanent failure:** repeating unchanged request is unlikely to fix it.
- **unknown outcome:** remote action may already have committed.

### What, why and where

- Timeout limits local waiting for an operation; deadline is absolute end-to-end time budget.
- Retry may recover transient failure but amplifies load and can duplicate effects.
- Use a single overall deadline and per-attempt limits; distinguish connect, TLS/read and total duration.

---

## Part 2 — Engineering deep dive

### Internal working and architecture

- Propagate remaining request deadline to each downstream call.
- Classify result and operation: safe/idempotent or guarded by durable key, retryable transport/selected server error, deadline remaining and retry budget.
- After failed attempt delay with jitter; recompute remaining time and stop on permanent error or budget exhaustion.
- Use cancellation to release caller resources when supported; remote side may already have executed.

```mermaid
flowchart TD
 S[Start with deadline] --> A[Attempt bounded by remaining time]
 A -->|success| O[Return]
 A -->|failure| D{Safe transient and budget?}
 D -->|yes| B[Exponential backoff with jitter]
 B --> A
 D -->|no| E[Return error / reconcile unknown result]
```

### Algorithms, design choices and worked example

- Exponential cap d=min(maxDelay,base×2^attempt); full jitter random uniform 0..d.
- Base 100ms, cap 1s yields caps 100,200,400,800,1000 ms for successive retries; actual delays random and truncated by overall deadline.
- For 500ms budget, two 120ms attempts plus 100ms backoff consume 340ms before other overhead; never start attempt requiring more than remaining bound.
- Respect Retry-After for 429/503 when reasonable.
- Retry budget e.g. max additional attempts per interval as fraction of normal traffic, separate from per-request count.
- Hedging read-only requests may reduce tail at load cost; cancel loser and ensure safe read semantics, never hedge unguarded money movement.

### Production failures and recovery

| Failure | Response |
|---|---|
| POST timed out after successful commit | Query operation by idempotency key, return stored result, avoid blind duplicate. |
| Retry storm during outage | Limit layers/attempts, jitter, breaker, global retry budget and load shedding. |
| Too-short timeouts | Inspect latency percentile and network phases; tune with user deadline, not only mean latency. |
| Too-long timeouts exhaust pools | Bound queue/connect/read duration, cancel where possible, isolate slow dependency. |
| Retry permanent 4xx | Classify exact operation/status; correct request/auth instead of repeating. |

### Interview questions and answers

**Q: Is 500 always retryable?** No; deterministic app failure and ambiguous writes require classification and safety.

**Q: Is timeout evidence write failed?** No, outcome can be unknown.

**Q: Why jitter?** Prevent synchronized recovery bursts.

**Q: Timeout vs deadline?** Timeout local interval; deadline limits total journey and propagates remaining budget.

### Related concepts and further reading

[Idempotency](idempotency.md) · [Circuit breaker](circuit-breaker.md) · [AWS Builders Library: timeouts, retries and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
