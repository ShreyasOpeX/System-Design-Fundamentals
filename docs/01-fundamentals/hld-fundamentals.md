# HLD Fundamentals

## Architecture Diagram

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


## What is HLD?

High-Level Design describes the architecture of a system: major components, responsibilities, data flow, storage, scaling, consistency, and failure handling.

LLD focuses on classes, interfaces, methods, and object relationships. HLD focuses on services, databases, caches, queues, networks, and how they interact.

## Why does it exist?

A design that works for 100 users can fail at 100 million users. HLD forces us to reason about latency, availability, durability, throughput, storage, failures, and cost.

## Functional vs non-functional requirements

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

## Capacity estimation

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

## Core architecture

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

## Scaling

**Vertical scaling:** more CPU/RAM on one machine. Simple, but limited.

**Horizontal scaling:** more instances. Requires statelessness or externalized state.

## Replication

Multiple copies improve availability/read throughput but introduce lag and consistency questions.

## Failure thinking

For every dependency ask:

> If this component disappears for five minutes, what still works?

Examples:
- Redis down → can DB serve?
- Kafka down → can critical state still commit?
- app instance down → does LB reroute?
- primary DB down → is failover defined?

## Golden HLD framework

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

## Common mistakes

- drawing technologies before requirements
- adding Kafka without an asynchronous workload
- adding Redis without defining cached data and invalidation
- ignoring peak traffic
- assuming infinite horizontal scaling
- promising exactly-once without defining the boundary

## Interview point

A strong answer explains why:

> Redirect traffic is read-heavy, so cache the short-code mapping to reduce database reads; keep the database as the source of truth.

## Quick revision

**Requirements → Scale → APIs → Data → Architecture → Flow → Scale → Consistency → Failures → Trade-offs.**

> Every box must solve a problem.


## How to think through a system design

A good design starts from constraints, not technologies. First define what users must be able to do, then estimate traffic and data, then identify the critical path. Only after that should you introduce a cache, queue, replica, shard, or CDN.

For every component ask three questions:

1. What problem does this component solve?
2. What new failure mode does it introduce?
3. What trade-off does it make?

For example, Redis may reduce database load dramatically, but now cache invalidation, Redis availability, hot keys, and stale reads become part of the design.

## Capacity estimation in practice

Suppose a service has 10 million daily active users and each performs 20 operations per day:

~~~text
10M × 20 = 200M operations/day
200M / 86,400 ≈ 2,315 average requests/sec
~~~

Production traffic is not uniform. If peak traffic is 5× average, design around roughly 11.6K requests/sec at peak.

Storage estimates should include record size, indexes, replication, backups, and retention. A 1 KB logical record does not mean the system consumes exactly 1 KB on disk.

## Latency and throughput are different

**Latency** is how long one request takes.

**Throughput** is how much work the system completes per unit time.

A system can have high throughput and poor tail latency if it processes large batches efficiently but individual requests wait in queues.

When discussing latency, P95/P99 are often more useful than averages because users experience the tail.

## Statelessness

A stateless application instance does not depend on local memory for durable user state. This makes horizontal scaling straightforward:

~~~text
          Load Balancer
        /      |      \
      A        B        C
        \      |      /
          shared state
~~~

Sessions, files, jobs, and other state can be stored in databases, caches, object storage, or queues depending on durability requirements.

## Failure-first design

After drawing a healthy architecture, deliberately break each dependency.

- Cache fails → can the database survive fallback traffic?
- Broker fails → can business state still commit?
- DB primary fails → how is failover handled?
- One region fails → where does traffic go?
- consumer crashes after processing → can duplicate processing be tolerated?

This turns a diagram into an actual production design.

## Interview habit

Do not say “use Kafka for scalability” without specifying what is asynchronous.

A stronger answer is:

> Notification delivery is not required to complete before the order response, so I publish an OrderConfirmed event to Kafka and process notifications asynchronously. This keeps provider latency outside the checkout critical path.
