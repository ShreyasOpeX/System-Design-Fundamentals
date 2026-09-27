# HLD Fundamentals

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
