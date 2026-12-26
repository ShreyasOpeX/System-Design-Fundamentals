# Observability — Logs, Metrics & Tracing

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- When the checkout API is slow, logs tell what happened, metrics show whether the problem is widespread, and traces help locate the slow dependency.
- **Metrics:** numerical measurements.
- **logs:** recorded events.
- **traces:** request/workflow path.
- **span:** individual operation.
- **correlation ID:** links related work.
- **p95/p99:** approximate latency thresholds covering 95%/99% of observations.
- **SLI/SLO:** measured indicator/target.
- **cardinality:** number of distinct label combinations.

### Architecture Diagram

```mermaid
flowchart LR
    APP[Application] --> LOG[Logs]
    APP --> MET[Metrics]
    APP --> TRACE[Traces]
    LOG --> COL[Telemetry Collector]
    MET --> COL
    TRACE --> COL
    COL --> LDB[(Log Store)]
    COL --> MDB[(Metrics Store)]
    COL --> TDB[(Trace Store)]
    COL --> DASH[Dashboards / Alerts]
```

### Why?
Production systems need answers to: what happened, how often, where did time go, and which dependency failed?

### Logs
Logs describe events. Prefer structured fields such as timestamp, level, service, trace ID, request ID, and useful metadata.

Never log secrets, passwords, tokens, or sensitive financial data unnecessarily.

### Metrics
Metrics describe system behavior. Important signals include traffic, latency, errors, and saturation.

Counter = monotonically increasing value. Gauge = current value. Histogram = distribution of observations.

### Percentiles
- Average latency can hide tail behavior.
- P95 means 95% of observations are at or below that latency.
- P99 exposes slow-tail behavior more clearly.

### Distributed tracing
A trace is the end-to-end request. A span is one operation.

A trace might look like: Gateway 20ms → Order 80ms → DB 60ms; Payment 900ms → Bank API 850ms.

Trace context must propagate between services.

### Logs vs metrics vs traces
| Signal | Question |
|---|---|
| Logs | What happened? |
| Metrics | How is the system behaving? |
| Traces | Where did this request spend time? |

### Observability is more than dashboards

A dashboard shows symptoms. Good observability helps answer why the symptom occurred.

Example:

Metric: P99 checkout latency increased.

Trace: checkout spends 1.2 seconds waiting for payment.

Logs: payment provider returned repeated timeouts.

Now the three signals connect the symptom to the root cause.

### Correlation IDs

A request ID can follow one request through services. A trace ID groups the distributed spans.

For example:

Gateway request → Order Service → Payment Service → DB.

Without propagated context, debugging becomes a manual search across timestamps.

### Foundation recap and interview prompts

#### Interview point
Observability is part of architecture because a production system that cannot be diagnosed is not operationally reliable.

#### Quick revision
**Logs explain events. Metrics expose behavior. Traces explain request paths.**

#### Interview takeaway

Observability should be designed alongside the system, not added after the outage.

---

## Part 2 — Engineering deep dive

- Continue after you can explain the basic concept and draw the request or data flow.
- The following material covers implementation choices, production failures, and interview follow-ups.

### Advanced topics from the earlier notes

Read these after the core explanations; they build toward the production examples that follow.

#### Production considerations
- Centralize logs and buffer them during bursts.
- Keep metric label cardinality bounded; a unique user ID as a metric label can explode the monitoring system.
- Trace sampling should be designed for high traffic.

#### Metrics design

Use counters for event totals, gauges for current state, and histograms for latency/size distributions.

Avoid unbounded labels such as userId or requestId because every unique value can create a new time series and overload the monitoring system.

#### Alerting

Good alerts should represent actionable conditions:
- high error rate
- sustained P99 latency
- growing Kafka lag
- DB connection pool exhaustion
- cache failure
- disk saturation

An alert that fires constantly but requires no action becomes noise.

### What, why and where

- Observability enables inferring internal state from emitted signals.
- Metrics summarize distributions/rates; logs preserve event context; traces show causality across a request or workflow.
- Instrument user-visible journeys and dependency boundaries.
- A dashboard without actionable SLO and ownership is not sufficient.

### Internal working and architecture

- Propagate trace context through HTTP/gRPC and messages, link asynchronous spans to publication/consumption as appropriate.
- Emit structured logs with request/event/order ID, outcome and sanitized error.
- Metrics include traffic, errors, duration and saturation (RED for services, USE for resources).
- Export telemetry asynchronously with bounded queues; collector batches/processes exports to backends.
- Never let telemetry outage block business indefinitely.

```mermaid
flowchart LR
 C[Client / synthetic probe] --> A[Service A]
 A --> B[Service B]
 A --> K[(Broker)]
 K --> W[Worker]
 A & B & W --> T[Telemetry collector]
 T --> M[(Metrics backend)]
 T --> L[(Logs backend)]
 T --> R[(Trace backend)]
 M --> S[SLO burn alerts]
```

### Algorithms, design choices and worked example

Use counters for monotonically increasing totals, gauges for current memory/backlog, histograms for request latency distributions; aggregate histogram buckets across instances rather than average p99. Labels route/template, service, result class, zone; avoid user/order IDs as metric dimensions due cardinality, keep IDs in logs/traces with privacy controls. Example 99.9% good-request SLO means 0.1% error budget; 1% bad over interval burns 10× budget rate. Multi-window burn alerts distinguish sustained impact and brief noise. Trace 800ms checkout: edge 20ms, app 50ms, payment 600ms, DB 80ms and overhead 50ms; investigate payment and pool queue timings rather than scale edge. For Kafka monitor consumer lag age, processing duration, ISR, offline partitions; Redis evictions and latency; DB lock wait, pool wait and replication lag.

### Production failures and recovery

| Failure | Runbook |
|---|---|
| p99 up, error low | Compare route/zone/deploy, traces for queue vs dependency, saturating pool and slow queries. |
| Alert floods during one outage | Page on symptoms/SLO, group by dependency/root cause, avoid suppressing unrelated critical alerts. |
| Metric cardinality explodes | Drop high-cardinality labels, cap dimension values, preserve detail via sampled traces/logs. |
| Trace gaps on async hop | Propagate context in message headers, create consumer span/link and preserve event IDs. |
| Telemetry collector down | Bounded local buffer with documented drop policy, monitor exporter failures separately. |
| Sensitive info in logs | Redact tokens/PII, restrict access/retention, rotate exposed credentials when needed. |

### Interview questions and answers

**Q: p95 vs p99?** Percentile latency threshold below which approximately 95%/99% observations fall; tails matter in fan-out.

**Q: Can you average p99?** No; merge histogram/raw observations appropriately.

**Q: Why correlation ID plus trace ID?** Business correlation across long async saga vs trace execution context; both useful.

**Q: What pages on-call?** User impact/error-budget burn, actionable owner and runbook.

### Related concepts and further reading

[OpenTelemetry signals](https://opentelemetry.io/docs/concepts/signals/) · [SLOs](../01-fundamentals/capacity-slos.md) · [Reliability](../06-reliability/reliability-patterns.md)
