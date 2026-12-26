# Production Engineering — Interview Question Bank

[Question bank home](README.md) · [Reliability patterns](../06-reliability/reliability-patterns.md) · [Observability](../08-infrastructure/observability.md)

Use these as operational interviews: explain the mechanism, describe a failure, identify evidence, choose a safe mitigation, and verify recovery. Examples of deployment percentages, thresholds and SLOs are illustrative; tune to measured workload, tool versions and actual objectives.

## Core interview questions

### 1. Blue-green vs canary deployment.

**Interview answer:** Blue-green runs a current blue environment and candidate green environment; traffic is switched after validation, with the old environment available for rapid rollback if compatible. Canary exposes a small share of real traffic to a new version, measures impact and increases the share gradually. They solve different rollout risks and can be combined.

~~~mermaid
flowchart LR
 subgraph BG[Blue-green]
 C[Clients] --> R[Traffic switch]
 R -->|before| B[Blue current]
 R -.->|after validation| G[Green candidate]
 end
 subgraph CAN[Canary]
 U[Clients] --> W[Weighted routing]
 W -->|95 percent| V1[Stable]
 W -->|5 percent| V2[Candidate]
 end
~~~

| Concern | Blue-green | Canary |
|---|---|---|
| Exposure | Switch between environments | Gradual traffic share/cohort |
| Capacity | Often duplicate application environment | Smaller candidate capacity initially |
| Risk | Cutover can expose many users immediately | Limit blast radius and compare real signals |
| Rollback | Switch back if data/API compatible | Stop ramp and route back to stable |
| Example | Validate green in isolation, then switch | 1%, 5%, 25%, 50%, 100% with gates |

- Establish baseline p95/p99, throughput, errors, CPU/DB saturation, and user/business success; compare candidate vs stable at similar traffic mix.
- Use readiness and synthetic tests before routing. A canary receiving only 1% may not expose rare failure; require enough statistically useful observations and time.
- Database migrations, message schemas, and API changes must be backwards compatible while versions coexist. Shared DB writes can persist after rollback; switching traffic does not undo business effects.
- Drain old connections, account for persistent WebSockets/long requests, and test rollback. If metrics breach gates, halt/rollback before raising traffic.
- Rolling update is another strategy: gradually replace replicas. It need not deliberately control a real-traffic percentage or compare canary signals by itself.

### 2. What is a circuit breaker?

**Interview answer:** A circuit breaker protects the caller and dependency from repeated failing or very slow calls. It measures recent eligible outcomes and temporarily rejects new attempts after a threshold, then permits limited trial calls to check recovery. It is distinct from timeout, retry and bulkhead.

~~~mermaid
stateDiagram-v2
 [*] --> CLOSED
 CLOSED --> OPEN: failure or slow-call threshold
 OPEN --> HALF_OPEN: cooldown elapsed
 HALF_OPEN --> CLOSED: recovery probes pass
 HALF_OPEN --> OPEN: probes fail
~~~

- **Closed:** calls allowed, record successes/failures/slow calls in a count- or time-based window.
- **Open:** fail fast without contacting dependency; return explicit unavailable response or permitted fallback.
- **Half-open:** admit controlled probe calls. Reopen on unacceptable outcome, close after recovery policy passes.
- Illustrative configuration: 20-call rolling window, minimum 10 samples, 50% eligible failure threshold, 15s open period, 3 half-open probes. Actual settings depend on traffic and SLO.
- Exclude ordinary validation errors from dependency failure counts; classify timeouts/selected transport and server faults. Use meaningful per-dependency/operation isolation rather than global breaker.
- A breaker does not cancel all already-running calls automatically or fix root cause. Pair with bounded timeout, concurrency/bulkhead, jittered few retries and safe fallbacks.

**Scenario:** payment provider p99 grows from 100 ms to 2s. At 400 requests/s, work in flight can rise from about 40 to 800 if waiting remains unconstrained. Circuit breaker reduces futile calls, but payment timeout outcome may be unknown; persist pending and reconcile, never fake a successful payment.

### 3. How do you implement API rate limiting?

**Interview answer:** Identify a trusted caller and route, define allowed rate/burst/cost and scope, implement atomic state changes, decide distributed vs local accuracy, and return clear rejection guidance. Use quotas and concurrency limits together; rate limiting is not the same as load shedding.

| Algorithm | Mechanism | Trade-off |
|---|---|---|
| Fixed window | Count requests per fixed period | Simple, boundary burst |
| Sliding log | Store timestamps in rolling interval | Accurate on defined window, memory cost |
| Sliding counter | Current plus weighted previous counts | Approximate but cheap |
| Token bucket | Refill at rate, spend tokens on requests | Allows bounded bursts |
| Leaky bucket | Drain work at controlled rate | Smoothing with bounded queue/reject policy |

Token bucket pseudocode:

~~~text
elapsed = max(0, now - lastRefill)
tokens = min(capacity, tokens + elapsed * refillRate)
if tokens >= requestCost:
    tokens = tokens - requestCost
    allow = true
else:
    allow = false
persist tokens and time atomically
~~~

- Example capacity 10, refill 2/s, cost=1. After 10 immediate requests, bucket empty; after 500 ms one token refills. Recovery assumes accurate elapsed time and no other requests.
- Per-tenant keys based on authenticated identity plus endpoint/cost; IP alone may be shared/spoofable through untrusted forwarded headers.
- For distributed gateway replicas, use shared atomic Redis script/transaction or explicitly allocate local quotas. Four independent 100/s limiters could allow 400/s globally.
- Set suitable expiration, avoid INCR followed by non-atomic expiry, use a consistent time source and handle clock regressions. In Redis Cluster, multi-key scripts require same slot or redesign.
- Return 429 for client quota exhaustion and Retry-After where meaningful; 503 can represent service overload.
- Redis failure policy: fail closed for sensitive paid/security operations where needed; for permitted low-risk endpoints use bounded local emergency budgets, not unrestricted fail-open. Alert on limiter errors, quota violations and hot keys. Pair with concurrency gate to limit expensive requests.

### 4. How do you trace a single request across six services?

**Interview answer:** Use distributed tracing with a shared trace ID and distinct spans per operation. Propagate standardized trace context across HTTP, gRPC and broker headers. Instrument services, export spans to a tracing backend, correlate structured logs/metrics and investigate the critical path.

~~~mermaid
flowchart LR
 U[Client] --> G[1 Gateway]
 G --> C[2 Checkout]
 C --> I[3 Inventory]
 C --> P[4 Payment]
 P --> E[5 Provider adapter]
 C --> O[6 Order service]
 G & C & I & P & E & O -.-> T[OpenTelemetry Collector]
 T --> S[Tracing backend]
~~~

- Gateway starts or extracts trace context; W3C Trace Context uses traceparent carrying trace ID, parent span ID and flags. Each downstream server extracts it, creates its own span and injects context into outgoing requests.
- For six services, trace ID remains shared, but span IDs and relationships differ. Include safe business correlation ID (e.g. order ID) separately to connect asynchronous/reconciliation workflows. Do not treat user-supplied trace IDs as authorization.
- OpenTelemetry with suitable Spring/Micrometer or Java agent instrumentation can collect server/client/DB spans. Propagate context through async tasks and Kafka record headers deliberately; consumer span links or parentage depend on async topology.
- Export to collector/tracing backend such as Jaeger/Tempo according to deployment. Instrument RED metrics (rate, errors, duration) and resource saturation; structured logs include trace/span IDs where safe.
- Example trace total 800ms: gateway 20ms, checkout work 50ms, parallel inventory 80ms and payment branch 600ms, then order persistence 80ms and other overhead 50ms. Investigate the actual critical path rather than add parallel span durations. Inspect payment child spans, queue/pool wait and provider latency.
- Missing spans may indicate context header dropped at proxy/broker, sampling, async context loss, exporter failure or instrumentation gaps. Measure telemetry loss; do not log secrets, full payment payloads or unbounded high-cardinality IDs in metrics.

## Scenario-based follow-up questions

### 5. What is the difference between rolling update, blue-green, canary and feature flag?

**Interview answer:** Rolling update replaces replicas gradually, blue-green switches environments, canary limits exposure and validates live behavior, and a feature flag changes behavior independently of deployment. Combine deliberately when appropriate.

- For a Kubernetes Deployment, maxSurge and maxUnavailable govern rolling replacement capacity. Readiness and shutdown/draining matter; rollout progress should be observed.
- Blue-green keeps a known-good environment, but duplicate infra costs and schema compatibility remain.
- Canary traffic weighting/cohort selection may be done by routing infrastructure; use meaningful metrics and rollback conditions.
- Feature flags let a new binary ship with a behavior disabled and roll out by cohort. Remove obsolete flags; define secure defaults and avoid flags as authorization substitutes.
- Rollback app binaries may be unsafe if new schema/data or emitted events break old version. Use expand-contract and compatible event evolution.

### 6. What are liveness, readiness and startup probes?

**Interview answer:** Liveness asks whether the container needs restart; readiness asks whether it can receive new service traffic; startup protects slow initialization by delaying regular liveness/readiness checks until startup succeeds when configured.

- Liveness should check the app's local progress/health, not blindly depend on every shared DB/provider. If a shared database goes down and every pod restarts, outage can worsen.
- Readiness should reflect safe acceptance according to dependency and degraded-mode policies. Too strict shared dependency checks may eject everything; use considered checks, time bounds and circuit breakers.
- Startup probe is useful for cold initialization (JVM, config, caches); it avoids premature restarts. It must eventually fail an unhealthy startup rather than wait forever.
- On shutdown, withdraw readiness, drain active requests, finish or safely abandon work, and honor termination grace. Long-lived sockets and broker consumer rebalances need explicit handling.
- Diagnose events, probe responses, port/path configuration, resource load and startup duration. A running process and a ready service are not the same.

### 7. How do you diagnose a production API suddenly becoming slow?

**Interview answer:** Measure impact and recent changes, use metrics/traces/logs to locate the bottleneck, apply a reversible mitigation, and verify recovery. Avoid restarting or scaling every node blindly.

1. Identify affected endpoints/users/regions/versions, p50/p95/p99, rate/errors and SLO burn. Compare with baseline and deployment/config change timeline.
2. Trace representative slow requests; distinguish queue, DNS/connect/TLS, HTTP, DB acquisition/query/lock, external service and serialization delay.
3. Check CPU, memory/GC, thread/pool wait, disk/network, broker lag and dependency error rates. CPU can be low while threads wait for locks.
4. Correlate source of saturation. If new version introduced slow query, stabilize traffic/rollback safely and fix query/index. If provider slow, cap concurrency, breaker and degrade allowed features.
5. Verify tail latency, goodput and business success after mitigation, not only process uptime. Record incident timeline and preventive tests/alerts.

### 8. What happens if a downstream microservice becomes unavailable?

**Interview answer:** Protect the caller with bounded timeouts/deadlines, idempotent limited retry, circuit breaker and bulkheads. Degrade optional features; preserve correctness and explicitly fail/pending critical operations.

- Separate payment/reporting resource pools so reporting failure does not consume checkout capacity. Bound queues and in-flight calls.
- Retry transient failures only within overall deadline using jitter; non-idempotent/unknown external effects need stable keys and reconciliation.
- Open breaker on meaningful dependency failures; half-open limited probes against recovering service.
- Example: recommendations fail, show products without recommendations. Payment unavailable, show checkout pending/unavailable, don't manufacture success.
- Track dependency health, rejected/breaker counts, fallback rate, p99, pool wait and SLO. Verify recovery with gradual traffic, not an immediate replay storm.

### 9. Explain timeouts, deadlines, retries, exponential backoff and jitter.

**Interview answer:** Timeout bounds one wait; deadline bounds total journey. Retry reattempts eligible transient failures; exponential backoff and jitter spread retry demand. Use one informed retry policy and preserve safety of effects.

- Example end-to-end budget 500ms. Two 120ms attempts plus 100ms delay consume 340ms before other overhead; do not begin another attempt that exceeds remaining budget.
- Cap delay = min(maxDelay, base × 2^attempt); full jitter chooses random 0..cap. Base 100ms gives caps 100, 200, 400, 800ms, bounded by deadline.
- Three nested layers each making three total attempts can create up to 27 leaf calls. Avoid multiplied retries with an explicit owner and global retry budget.
- Do not repeat validation errors unchanged; even selected 5xx or network resets can leave mutation outcome unknown. Use idempotency, classify provider reference and reconcile.
- Set connection/read/overall duration separately where framework supports it; propagate remaining deadline and cancellation. Remote work may still commit after caller cancels.

### 10. What are bulkheads, backpressure and load shedding?

**Interview answer:** Bulkheads isolate resources; backpressure restricts upstream work based on downstream capacity; load shedding rejects excess or low-priority work. Together they prevent a slow component from becoming a system-wide outage.

- Example reporting and checkout share 100 workers. Allocate separate limits/pools, including DB connections or downstream quotas, so reporting cannot consume all capacity.
- At 250 arrivals/s and 200 completions/s, backlog grows 50/s. A 100-entry queue fills in roughly two seconds from empty; unbounded queue only increases latency and memory.
- Apply concurrency/admission before expensive resource acquisition. Reject when work cannot finish within deadline; reserve capacity for critical operations with fairness policy.
- For Kafka consumers, bound outstanding tasks and pause/resume fetch where appropriate while maintaining group liveness and correct offset commit.
- Observe queue age/size, saturation, rejected work, retry pressure and p99. A rate limiter based on requests per minute does not guarantee safe concurrency/variable cost.

### 11. What happens when a pod, VM or OS crashes on the cloud? Who is responsible?

**Interview answer:** It depends on the failure layer and service model. For infrastructure-as-a-service, the cloud provider generally owns physical host and virtualization/host infrastructure, while the customer manages the guest OS, patching, application and configurations. Managed platforms/services remove some OS/runtime responsibilities; contracts and service documentation define exact boundaries. Even when provider infrastructure is responsible for the fault, the application team designs for recovery and communicates impact.

| Model | Typical provider responsibility | Typical application/customer responsibility |
|---|---|---|
| IaaS VM | Physical hardware, hypervisor/host infrastructure | Guest OS/configuration, application, data, network/permissions choices |
| Managed PaaS | Managed underlying platform/OS components as defined | App code, supported runtime/config, data/access and service usage |
| Managed Kubernetes | Managed control plane as contracted; worker ownership varies | Workloads, container images, config, secrets, network/permissions, often worker/node choices |
| Serverless/FaaS | Managed host/runtime infrastructure as defined | Function code/configuration, dependencies, data, access, limits, resilience |

- If self-managed guest kernel panics after your OS patch, investigate customer OS configuration; if physical host fails, provider infrastructure is implicated. Do not assign blame without evidence.
- Inspect cloud health/events, VM status/system logs, instance and app metrics, recent updates and provider-specific advisories. Engage support when provider layer suspected.
- Design stateless replicas across fault domains, health checks, durable storage and backup, automated replacement, tested failover and RTO/RPO. A pod restart alone cannot restore data lost from ephemeral storage.
- For container OOM or bad app configuration, investigate resource limits, memory/GC and logs before scaling or blaming cloud. See the shared responsibility model of the specific service.

### 12. How do you scale an application horizontally in production?

**Interview answer:** Measure sustainable per-instance throughput at target p99, scale stateless service replicas behind healthy routing, ensure shared DB/dependencies can handle the growth, and validate peak/failure conditions.

- If steady peak is 6,000 QPS and each replica handles 1,000 QPS at target latency, 6 is only nominal capacity. At 70% safe utilization, ceil(6000/700)=9 healthy; add failure-domain headroom.
- Externalize durable sessions/state, make in-flight work restart-safe, and size total DB connections across replicas.
- Autoscaling can use CPU, concurrency, queue age or workload-specific demand; configure limits, stabilization and readiness. It cannot immediately solve burst or a hard provider quota.
- Use load balancer, readiness/startup probes, drain and rollout safety; distribute across zones if availability objective requires it.
- Scale consumers up to partition assignment limits; hot keys, locks and shared DB may require optimization not more app instances.
- Benchmark and monitor goodput, p99 and error budget. More replicas are not a cure for poor queries or unlimited retries.

### 13. How do you choose alerts, metrics, logs and traces for production?

**Interview answer:** Use metrics for trends/rates and alerting, logs for discrete evidence, and traces for causal request paths. Start with a user-visible SLO and alert on sustained error-budget burn; add actionable diagnostics.

- RED: rate, errors, duration for request services. USE: utilization, saturation, errors for resources. Add queue age, DB pool/lock wait, Kafka lag/ISR, Redis evictions, dependency latency and business outcome counts.
- Prefer histograms for latency aggregation across instances; do not average per-instance p99 values. Track p50/p95/p99 and volume.
- For 99.9% good-request SLO, allowed bad fraction is 0.1%. Observing 1% bad in a relevant window burns at 10× budget rate; evaluate multiple windows and denominator.
- Logs should be structured with service, version, route, sanitized error, trace/span IDs and business reference. Avoid secrets, credentials or sensitive customer payloads.
- Avoid user/order IDs as metric labels (unbounded cardinality). Traces/logs provide detailed correlation with access/retention controls.
- Alert must have owner/runbook and actionable impact. Telemetry pipelines need bounded buffering; monitoring failure should not indefinitely block business work.

### 14. How do you handle a database or Kafka outage while preserving business state?

**Interview answer:** Decide which flows can safely continue when each dependency is absent. Protect source-of-truth invariants, bound fallback traffic, preserve already committed intent, and recover through explicit reconciliation.

- DB primary down: stop unsafe writes until authoritative failover, fence old primary, restore routing/pool connections, reconcile acknowledged writes according to replication RPO.
- Cache hits may serve stale-tolerant reads while DB unavailable; no false confirmation of checkout or fresh stock. Protect recovery from stampede and retries.
- Kafka down: if order + outbox commits in DB, internal business state can survive while notifications/analytics lag. Monitor outbox count/oldest age/DB disk, bound intake if backlog unacceptable.
- After Kafka recovery, relay republishes stable events; consumers dedupe and advance offsets after durable effect. Drain backlog at sustainable spare throughput.
- If both dependencies fail, surface unavailable/pending honestly. Use backups/recovery plans and verify business invariants before declaring recovery.

### 15. How do you manage secrets, configuration and environment differences?

**Interview answer:** Build immutable versioned artifacts; inject environment-specific configuration and secrets through controlled runtime mechanisms. Use least privilege, secret managers and rotation, never commit credentials or bake them into images.

- Separate dev/staging/prod accounts or environments according to security policy; use explicit network/service permissions and workload identity where available.
- Validate required config at startup. Store secrets in approved manager/Kubernetes mechanisms with access control, encryption and audit; avoid exposing values through logs, Actuator, command lines or broad environment access.
- Roll credential rotation with overlap where supported; verify new connections before revoking old credentials, handle restart semantics.
- Use short-lived tokens/credentials where practical and avoid giving every service access to all DBs. Keep config versioned or tracked without secret contents.
- A config change can cause outage just like code. Canary/validate configuration, keep rollback version, monitor errors and readiness.

### 16. How do you investigate a JVM memory leak or repeated container OOM kills?

**Interview answer:** Determine whether the JVM reports a Java heap OOM, the container is killed by its memory limit, memory is genuinely leaked, or load exceeds capacity. Collect evidence before increasing memory blindly.

- Inspect container termination reason/events, restart count, previous logs, JVM heap/GC and process resident memory. Container memory includes more than heap: metaspace, thread stacks, direct buffers, native memory and other overhead.
- Heap usage after full GC trending upward may indicate retained objects. Use safe profiling, class histograms/heap dump in controlled environment, compare retained references; protect sensitive data and disk space.
- High allocation/GC churn can be different from retained leak. Thread count, unbounded caches, work queues, large payloads and DB result sets may drive memory.
- Ensure heap sizing leaves headroom under container limit and resource settings; do not automatically set max heap equal to total container memory.
- Mitigate with bounded queues, payload limits, cache eviction, shorter persistence contexts or controlled rollback. Validate with soak test and monitor memory/GC, restart rate and p99.

### 17. How do you perform an incident response and postmortem?

**Interview answer:** Restore safe service first while preserving evidence, coordinate ownership and communication, then find contributing causes and prevent recurrence. Blameless doesn't mean accountability is absent; focus on system conditions and corrective actions.

- Acknowledge alert, assess severity/impact, assign incident lead and owners, establish timeline and communication.
- Stop risky rollout, mitigate with rollback, traffic shift, rate limit, isolate unhealthy dependency or scale the measured bottleneck. Preserve correctness; never disable auth/constraints just to restore green dashboards.
- Record metrics, traces, logs and configuration versions. Use least access and privacy-safe evidence; don't delete needed events.
- Verify recovery using user journey success and p99, backlog drain, reconciliation and business invariants; monitor for recurrence after restoring traffic.
- Postmortem: describe impact, timeline, triggering change, contributing factors, detection/mitigation gaps, prevention actions, owners and due dates. Test changes and update runbooks.

### 18. How would you test production resilience before launch?

**Interview answer:** Validate not only the happy path but peak load, fault isolation, data correctness and recovery. Use controlled environments and carefully approved experiments, measurable hypotheses and stopping conditions.

- Load test: peak plus headroom, representative read/write mix, realistic data cardinality and dependency limits. Monitor end-to-end p99, goodput, saturation and error budget.
- Soak test: steady load to reveal leaks, slow accumulation, connection exhaustion, compaction/maintenance and queue age.
- Fault injection: kill one replica during checkout, delay provider, simulate lost response after commit, pause Kafka consumer, lose Redis, slow database. Define expected behavior and stop if impact exceeds safety limits.
- Assert business invariants: no duplicate logical payment, stock never negative, accepted order recoverable, outbox eventually delivered or clearly quarantined, unauthorized requests never succeed.
- Exercise rollback, failover and restore from backup with RTO/RPO. Verify old/new schema/event compatibility and phase rollout.
- Document failure drill results, assumptions, incident runbook and alert criteria. Do not start disruptive experiments in production without appropriate safeguards.

## Further reading

- [Kubernetes deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/)
- [OpenTelemetry context propagation](https://opentelemetry.io/docs/concepts/context-propagation/)
- [AWS shared responsibility model](https://aws.amazon.com/compliance/shared-responsibility-model/)
- [AWS Builders Library: timeouts, retries and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
- [Circuit breaker](../06-reliability/circuit-breaker.md) · [Rate limiting](../04-performance/rate-limiting.md) · [Observability](../08-infrastructure/observability.md)
