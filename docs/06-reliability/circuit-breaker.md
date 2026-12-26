# Circuit breaker

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- A payment dependency is failing repeatedly. Instead of using a thread and socket for each doomed call, temporarily stop sending normal traffic and probe recovery.
- **Closed:** normal calls.
- **open:** fail fast.
- **half-open:** limited recovery probes.
- **Rolling window:** recent observations used for failure/slow-call thresholds.
- **Cooldown:** time before recovery probes.
- **fallback:** explicitly safe alternate response, not invented payment success.

### What, why and where

- A circuit breaker protects a caller from repeatedly spending time and scarce resources on a failing dependency.
- Use per dependency/operation or meaningful failure domain, not one global breaker for unrelated APIs.
- It is distinct from a timeout (bounds one attempt), retry (new attempt) and bulkhead (caps resource isolation).

---

## Part 2 — Engineering deep dive

### Internal working and architecture

- Closed permits calls and records results in a rolling count/time window.
- When configured thresholds and minimum observation volume are met, open rejects calls without contacting dependency.
- After open duration, half-open permits a small bounded number of probes; successful recovery closes and resets window; failed/slow probes reopen.
- Implement atomic state transitions and permit release in concurrent code; metrics should label circuit state and rejected calls.
- A breaker may be local per instance; distributed breaker state is optional and can introduce shared dependency.

```mermaid
stateDiagram-v2
 [*] --> CLOSED
 CLOSED --> OPEN: threshold reached
 OPEN --> HALF_OPEN: cool-down elapsed
 HALF_OPEN --> CLOSED: probe success policy met
 HALF_OPEN --> OPEN: probe failure policy met
```

### Algorithms, design choices and worked example

- Example: rolling 20 completed calls, minimum 10, failure threshold 50% and slow threshold 2s under policy.
- After 10 eligible failures among 20 calls the breaker opens for 15s.
- Half-open permits 3 calls; if recovery criterion passes, close, otherwise reopen with controlled cooldown.
- Exact policy differs by library, so define inclusive threshold, slow-call classification and permit accounting.
- A time window tracks buckets by timestamp and evicts old samples; count window maintains fixed-size circular buffer and rolling failure counts.
- A library such as Resilience4j can provide states and metrics; configure time limiter separately and order decorator composition deliberately.

### Production failures and recovery

| Failure | Detection and response |
|---|---|
| Circuit flaps | Inspect sparse traffic or too-aggressive threshold; minimum sample size, cooldown and cautious half-open ramp. |
| All circuits open for 400s | Exclude ordinary business/client validation errors; separate upstream/system faults. |
| Half-open stampede | Small probe permits and jitter across replicas, no full traffic until health confirmed. |
| Fallback overload | Bound its own resources; return explicit degraded result or fail fast instead of hammering alternate dependency. |
| Breaker never opens despite slow dependency | Track slow calls and deadlines, include appropriate timeouts; monitor saturation even with low error rate. |

### Interview questions and answers

**Q: Why breaker if timeouts already exist?** A timeout still consumes capacity for every call; open breaker fails fast before expensive work.

**Q: What happens to requests in flight when breaker opens?** Usually they finish/timeout independently; opening does not automatically cancel or roll back them.

**Q: What is half-open?** Controlled probes to test recovery, not full resumption.

**Q: Should all errors count?** No, select dependency failures and slow responses meaningful to its health.

### Related concepts and further reading

[Timeouts and retries](timeouts-retries.md) · [Backpressure and bulkheads](backpressure-load-shedding.md) · [Reliability overview](reliability-patterns.md)
