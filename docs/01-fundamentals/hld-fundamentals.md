# HLD Fundamentals

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- Imagine building a checkout API for 100 users, then for one million users. The features are the same, but the capacity, failure handling, and data guarantees change.
- **HLD (High-Level Design):** services, networks, storage and how they interact.
- **LLD (Low-Level Design):** classes, interfaces and implementation.
- **DAU:** daily active users.
- **QPS:** queries or requests per second.
- **Latency:** duration of one request.
- **throughput:** work completed per second.
- **p95/p99:** latency that about 95%/99% of observed requests complete within. A p99 of 300 ms means roughly 1% take longer.
- **Availability:** proportion of valid requests or time for which the service meets the defined success criterion.
- **SLI:** the measured indicator.
- **SLO:** the target.
- **SLA:** a contractual commitment. An **error budget** is the amount of failure the SLO permits.
- **Invariant:** a rule that must remain true (e.g., stock cannot be negative).
- **Source of truth:** authoritative storage.
- **WAL (write-ahead log):** durable log used by many databases to recover changes.

### Request path: key terms before the diagram

- **DNS:** resolves a name into network address records. **CDN:** serves reusable content from geographically distributed edges.
- **Load balancer:** distributes requests/flows among healthy servers. **API gateway:** applies API policies and routes calls.
- **Stateless service:** does not rely on its local instance memory for durable user state. **Cache:** fast reusable copy. **Database:** durable authoritative data store.
- **Message broker:** carries asynchronous work/events. **Worker:** processes background work. **Replica:** another copy of data; **backup:** independent recovery copy, not the same thing.

### Architecture Diagram

```mermaid
flowchart LR
    C[Clients] --> DNS[DNS / Global Routing]
    DNS --> CDN[CDN]
    CDN --> LB[Load Balancer]
    LB --> GW[API Gateway]
    GW --> S[Stateless Services]
    S --> Cache[(Cache)]
    S --> DB[(Primary Database)]
    S --> Broker[Message Broker]
    Broker --> W[Workers]
    DB --> R[(Replicas / Backups)]
```

### What is HLD?

High-Level Design describes the architecture of a system: major components, responsibilities, data flow, storage, scaling, consistency, and failure handling.

- LLD focuses on classes, interfaces, methods, and object relationships.
- HLD focuses on services, databases, caches, queues, networks, and how they interact.

### Why does it exist?

- A design that works for 100 users can fail at 100 million users.
- HLD forces us to reason about latency, availability, durability, throughput, storage, failures, and cost.

### Functional vs non-functional requirements

**Functional:** what the system does.

Examples:
- create an order
- send a message
- upload a file

**Non-functional:** how well it must do it.

Examples:
- P99 latency under 200 ms
- 99.99% availability
- survive an availability-zone failure
- durable storage

### Capacity estimation

Typical chain:

~~~text
DAU
 ↓
actions/user/day
 ↓
requests/day
 ↓
average QPS
 ↓
peak QPS
 ↓
storage
 ↓
bandwidth
~~~

Average QPS = requests/day / 86,400.

Storage = records/day × bytes/record × retention.

Do not forget indexes, replication, metadata, and backups.

### Core architecture

~~~text
Client
  ↓
DNS
  ↓
CDN (when useful)
  ↓
Load Balancer
  ↓
API Gateway
  ↓
Stateless Services
  ├── Cache
  ├── Database
  └── Message Broker
          ↓
        Workers
~~~

Every box needs a reason.

- Load balancer: distributes traffic and isolates instance failures.
- Gateway: centralized edge policies.
- Stateless service: easy horizontal scaling.
- Cache: reduces latency and DB load.
- Database: durable source of truth.
- Broker: decouples asynchronous work and absorbs bursts.
- Worker: executes expensive background work.

### Scaling

**Vertical scaling:** more CPU/RAM on one machine. Simple, but limited.

**Horizontal scaling:** more instances. Requires statelessness or externalized state.

### Replication

Multiple copies improve availability/read throughput but introduce lag and consistency questions.

### Failure thinking

For every dependency ask:

> If this component disappears for five minutes, what still works?

Examples:
- Redis down → can DB serve?
- Kafka down → can critical state still commit?
- app instance down → does LB reroute?
- primary DB down → is failover defined?

### Golden HLD framework

1. Requirements
2. Capacity estimation
3. APIs
4. Data model
5. High-level architecture
6. Request/data flow
7. Component deep dives
8. Scaling
9. Consistency
10. Failure handling
11. Bottlenecks
12. Trade-offs

### Common mistakes

- drawing technologies before requirements
- adding Kafka without an asynchronous workload
- adding Redis without defining cached data and invalidation
- ignoring peak traffic
- assuming infinite horizontal scaling
- promising exactly-once without defining the boundary

### How to think through a system design

- A good design starts from constraints, not technologies.
- First define what users must be able to do, then estimate traffic and data, then identify the critical path.
- Only after that should you introduce a cache, queue, replica, shard, or CDN.

For every component ask three questions:

1. What problem does this component solve?
2. What new failure mode does it introduce?
3. What trade-off does it make?

For example, Redis may reduce database load dramatically, but now cache invalidation, Redis availability, hot keys, and stale reads become part of the design.

### Capacity estimation in practice

Suppose a service has 10 million daily active users and each performs 20 operations per day:

~~~text
10M × 20 = 200M operations/day
200M / 86,400 ≈ 2,315 average requests/sec
~~~

Production traffic is not uniform. If peak traffic is 5× average, design around roughly 11.6K requests/sec at peak.

- Storage estimates should include record size, indexes, replication, backups, and retention.
- A 1 KB logical record does not mean the system consumes exactly 1 KB on disk.

### Latency and throughput are different

**Latency** is how long one request takes.

**Throughput** is how much work the system completes per unit time.

A system can have high throughput and poor tail latency if it processes large batches efficiently but individual requests wait in queues.

When discussing latency, P95/P99 are often more useful than averages because users experience the tail.

### Statelessness

- A stateless application instance does not depend on local memory for durable user state.
- This makes horizontal scaling straightforward:

~~~text
          Load Balancer
        /      |      \
      A        B        C
        \      |      /
          shared state
~~~

Sessions, files, jobs, and other state can be stored in databases, caches, object storage, or queues depending on durability requirements.

### Failure-first design

After drawing a healthy architecture, deliberately break each dependency.

- Cache fails → can the database survive fallback traffic?
- Broker fails → can business state still commit?
- DB primary fails → how is failover handled?
- One region fails → where does traffic go?
- consumer crashes after processing → can duplicate processing be tolerated?

This turns a diagram into an actual production design.

### Foundation recap and interview prompts

#### Interview point

A strong answer explains why:

> Redirect traffic is read-heavy, so cache the short-code mapping to reduce database reads; keep the database as the source of truth.

#### Quick revision

**Requirements → Scale → APIs → Data → Architecture → Flow → Scale → Consistency → Failures → Trade-offs.**

> Every box must solve a problem.

#### Interview habit

Do not say “use Kafka for scalability” without specifying what is asynchronous.

A stronger answer is:

> Notification delivery is not required to complete before the order response, so I publish an OrderConfirmed event to Kafka and process notifications asynchronously. This keeps provider latency outside the checkout critical path.

---

## Part 2 — Engineering deep dive

- Continue after you can explain the basic concept and draw the request or data flow.
- The following material covers implementation choices, production failures, and interview follow-ups.

### What, why and where

- Start with business invariants and service-level objectives rather than technology names.
- Functional requirements state what happens; non-functional requirements specify latency, throughput, availability, privacy, consistency and cost constraints.
- Availability is a measurable outcome, not a synonym for fault tolerance.
- Decide which flows are critical (checkout, send message) and which are best effort (recommendations).

### Internal working and architecture

- Translate expected operations per user to request rate, then model reads/writes, request sizes, peak factors, replication and retention.
- Trace the critical request through edge, state owners and async boundaries; choose where acknowledgements become durable.
- Verify the design under a failed node or dependency, not only the happy path.

```mermaid
flowchart TD
 U[Use cases and invariants] --> S[SLOs and traffic assumptions]
 S --> E[Capacity estimates]
 E --> A[API and data model]
 A --> P[Critical request path]
 P --> F[Failure and degradation tests]
 F --> T[Tradeoffs and iteration]
```

### Algorithms, design choices and worked example

- Example: 2M DAU × 20 reads/day = 40M reads/day ≈ 463 average reads/s.
- With a 5× peak factor, peak ≈ 2,315 reads/s. 5 writes/day gives ≈116 average writes/s and 579 peak writes/s.
- At 2 KiB per read, peak response payload is ~4.5 MiB/s excluding headers and retransmissions.
- 10M writes/day × 1 KiB × 365 ≈3.74 TB gross decimal, before indexes, replicas, compression and deletes.
- Little's law L = λW: 2,000 requests/s with 100 ms average time implies ~200 in flight at steady state; size connections and pools from measured service time, not arbitrary thread counts.
- 99.9% availability permits about 43.2 minutes per 30-day month; 99.99% about 4.32 minutes.
- Model API availability across dependencies; independent serial components multiply success probabilities, while common failure domains invalidate independence assumptions.

### Production failures and recovery

| Risk | What to measure and change |
|---|---|
| Average hides peaks | Look at per-second distributions and synchronized traffic; load test peak + failure scenario. |
| p99 worsens before CPU max | Check queueing, dependency latency and pool saturation; reduce concurrency or scale constrained resource. |
| Storage grows faster than estimate | Measure bytes including indexes/WAL/backups; retention, tiering, compaction, sharding when necessary. |
| SLA misses despite every service 'up' | Measure user journey completion from outside; use error budgets and correlate traces. |

### Interview questions and answers

**Q: Why estimate capacity first?** It establishes which bottlenecks matter; a single database may be entirely adequate before unnecessary decomposition.

**Q: QPS vs concurrency?** QPS is work per second; concurrency is work in flight. The relationship depends on average residence time.

**Q: Horizontal vs vertical scale?** Vertical improves one node's capacity; horizontal adds nodes and coordination/routing overhead.

**Q: How decide consistency?** Write explicit invariants: accepting stale catalog is acceptable, but overselling stock is not.

### Related concepts and further reading

[Capacity and SLOs](capacity-slos.md) · [Load balancing](../02-traffic/load-balancing.md) · [Consistency](../06-reliability/consistency-models.md)
