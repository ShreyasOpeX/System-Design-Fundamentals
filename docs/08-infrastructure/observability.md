# Observability — Logs, Metrics & Tracing

## Architecture Diagram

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


## Why?
Production systems need answers to: what happened, how often, where did time go, and which dependency failed?

## Logs
Logs describe events. Prefer structured fields such as timestamp, level, service, trace ID, request ID, and useful metadata.

Never log secrets, passwords, tokens, or sensitive financial data unnecessarily.

## Metrics
Metrics describe system behavior. Important signals include traffic, latency, errors, and saturation.

Counter = monotonically increasing value. Gauge = current value. Histogram = distribution of observations.

## Percentiles
Average latency can hide tail behavior. P95 means 95% of observations are at or below that latency. P99 exposes slow-tail behavior more clearly.

## Distributed tracing
A trace is the end-to-end request. A span is one operation.

A trace might look like: Gateway 20ms → Order 80ms → DB 60ms; Payment 900ms → Bank API 850ms.

Trace context must propagate between services.

## Logs vs metrics vs traces
| Signal | Question |
|---|---|
| Logs | What happened? |
| Metrics | How is the system behaving? |
| Traces | Where did this request spend time? |

## Production considerations
Centralize logs and buffer them during bursts. Keep metric label cardinality bounded; a unique user ID as a metric label can explode the monitoring system. Trace sampling should be designed for high traffic.

## Interview point
Observability is part of architecture because a production system that cannot be diagnosed is not operationally reliable.

## Quick revision
**Logs explain events. Metrics expose behavior. Traces explain request paths.**

## Observability is more than dashboards

A dashboard shows symptoms. Good observability helps answer why the symptom occurred.

Example:

Metric: P99 checkout latency increased.

Trace: checkout spends 1.2 seconds waiting for payment.

Logs: payment provider returned repeated timeouts.

Now the three signals connect the symptom to the root cause.

## Correlation IDs

A request ID can follow one request through services. A trace ID groups the distributed spans.

For example:

Gateway request → Order Service → Payment Service → DB.

Without propagated context, debugging becomes a manual search across timestamps.

## Metrics design

Use counters for event totals, gauges for current state, and histograms for latency/size distributions.

Avoid unbounded labels such as userId or requestId because every unique value can create a new time series and overload the monitoring system.

## Alerting

Good alerts should represent actionable conditions:
- high error rate
- sustained P99 latency
- growing Kafka lag
- DB connection pool exhaustion
- cache failure
- disk saturation

An alert that fires constantly but requires no action becomes noise.

## Interview takeaway

Observability should be designed alongside the system, not added after the outage.
