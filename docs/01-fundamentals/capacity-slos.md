# Capacity estimation, SLI/SLO and error budgets

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- Start with a service that receives 100 requests per second. If each request takes 200 ms on average, about 20 are in progress at a time in steady state. This is why traffic and concurrency are different.
- **QPS:** requests per second.
- **DAU:** daily active users.
- **peak factor:** assumed ratio of peak to average traffic.
- **SLI:** a measured user-visible property.
- **SLO:** its target.
- **SLA:** a contractual agreement.
- **error budget:** permitted bad outcomes during the SLO window.
- **p99:** latency threshold covering about 99% of observations.
- **RTO/RPO:** target recovery time and acceptable recovery-point data loss.

### What, why and where

- Capacity planning estimates how much traffic, storage, CPU, memory, bandwidth and concurrency a design must support.
- An SLI is a measured indicator, an SLO a target over an interval, and an SLA a contractual commitment.
- Build capacity and alerting from user-visible service properties, not a target of 100% availability.

---

## Part 2 — Engineering deep dive

### Internal working and architecture

- Choose a denominator (valid request attempts or completed user journeys), define successful and timely outcomes, collect histograms and counters, and compute error budget from allowed bad outcomes.
- Split average traffic from peak traffic and bursts, account for skew and failure domains.
- Benchmark a realistic instance with production-like data and the intended p99 bound, then derive replicas with safety headroom.

```mermaid
flowchart LR
 A[Traffic model] --> B[Load test per instance]
 B --> C[Replica and headroom estimate]
 C --> D[Peak and zone-loss test]
 D --> E[SLI and budget]
 E -->|observed saturation| A
```

### Algorithms, design choices and worked example

- Example: 100M monthly valid requests, SLO 99.95% good: budget = 50,000 bad requests.
- A 20% burn in one hour is urgent; use short and long windows rather than alerting on isolated spikes.
- At peak 12,000 QPS and a measured 1,500 QPS per instance at latency target, allowing 70% utilization gives 1,050 QPS safe capacity; ceil(12000/1050)=12 healthy instances.
- To survive loss of one of three equally populated zones, provision at least 18 (six per zone) with this simplified calculation.
- Actual allocation should account for cross-zone traffic and autoscaling lag.
- For queue consumers, backlog growth = arrival rate − processing rate; if backlog is 30,000 and spare processing capacity 500/s, nominal catch-up time is 60 seconds.
- Latency percentiles must be computed from merged observations/histograms; averaging per-host p99 is incorrect.

### Production failures and recovery

| Failure | Response |
|---|---|
| Autoscaler lags burst | Pre-scale known events, scale on useful demand/queue indicators and use admission control. |
| Low average utilization but error budget burns | Look at per-route p99, fan-out, lock contention, dependency rate limits and hotspots. |
| Goodput falls as offered load grows | Find saturation point, cap in-flight work, shed overload, prioritize critical requests. |
| Traffic grows without data growth estimate | Track write amplification, compaction and retention; forecast capacity from real measurements. |

### Interview questions and answers

**Q: Why not size at average QPS?** Bursts, skew and failure redistribute work, and queueing latency becomes nonlinear near saturation.

**Q: Is an HTTP 200 always good?** No; a failed business result or SLO breach may count as bad.

**Q: How do RTO/RPO differ?** Recovery time objective bounds restoration time; recovery point objective bounds acceptable data loss measured in time.

**Q: Does adding instances always help?** No, shared database, locks or quotas can be fixed bottlenecks.

### Related concepts and further reading

[HLD fundamentals](hld-fundamentals.md) · [Observability](../08-infrastructure/observability.md) · [Backpressure and load shedding](../06-reliability/backpressure-load-shedding.md)
