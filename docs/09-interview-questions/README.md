# Backend and System Design Interview Question Bank

[Handbook home](../../README.md)

This question bank builds on the concept chapters in the main handbook. It includes all 20 questions from the interview prompt and 48 related follow-ups, with interview-ready explanations, internal workings, scenarios, design trade-offs, code/SQL or diagrams where useful, and production failure handling.

## Study order

| Topic | Requested questions | Total |
|---|---:|---:|
| [Kafka and Messaging](kafka-messaging.md) | 6 | 16 |
| [Database and JPA](database-jpa.md) | 4 | 18 |
| [System Design](system-design.md) | 6 | 16 |
| [Production Engineering](production.md) | 4 | 18 |
| **Total** | **20** | **68** |

Read the core requested questions in each file first, then work through the advanced follow-ups. For practice, give the bold interview answer in 30–60 seconds, then draw the mechanism, explain a failure window, and defend the trade-off. Work through the example rather than memorizing exact numbers. Examples assume illustrative workloads/configurations; check the documentation for deployed versions.

## Question index

### [Kafka and Messaging](kafka-messaging.md)

**Core questions:**

1. Why choose Kafka over RabbitMQ?
2. How does partitioning work in Kafka?
3. What happens when a consumer fails mid-batch?
4. How do you guarantee message ordering?
5. How do you design an idempotent consumer?
6. What is a Dead Letter Queue (DLQ), and when should it be used?

**Follow-ups:**

7. What are at-most-once, at-least-once and exactly-once semantics?
8. Explain acknowledgements, replication factor, ISR and min.insync.replicas.
9. What is a consumer group rebalance, and why is it expensive?
10. What is consumer lag and how do you fix it?
11. How do you retry failed Kafka messages without causing a retry storm?
12. How do you avoid lost events between a database write and Kafka publish?
13. Kafka consumer offset reset: earliest vs latest, retention and replay?
14. How do schema evolution and serialization work?
15. How would you handle a broker outage and a hot partition?
16. How do RabbitMQ exchange, queue, publisher confirms and consumer acknowledgements work?

### [Database and JPA](database-jpa.md)

**Core questions:**

1. Explain first-level vs second-level cache in Hibernate.
2. What is the N+1 problem?
3. How do you identify and optimize a slow query?
4. How do you handle concurrent updates to the same row?

**Follow-ups:**

5. Explain ACID and transaction isolation with real examples.
6. Optimistic vs pessimistic locking — when should you use each?
7. What is @Transactional? Why might it not work on a self-invocation?
8. REQUIRED vs REQUIRES_NEW vs NESTED transaction propagation?
9. What is the persistence context, and how do persist, merge, flush and commit differ?
10. Explain LAZY vs EAGER fetching and LazyInitializationException.
11. What are cascade types and orphan removal?
12. How do indexes work, and when can an index make performance worse?
13. How do OFFSET pagination and keyset pagination differ?
14. What is connection pooling, and how do you diagnose pool exhaustion?
15. How do you detect and handle deadlocks?
16. When would you use Spring Data JPA vs JDBC or native SQL?
17. How do read replicas, sharding and database-per-service differ?
18. How do you deploy a database schema change with no avoidable downtime?

### [System Design](system-design.md)

**Core questions:**

1. Design a payment system.
2. How would you scale to 1 million transactions per hour?
3. Saga vs 2PC.
4. What is the Transactional Outbox pattern, and why is it needed?
5. In a database-per-service architecture, how do you query data spanning multiple services?
6. How does distributed locking work?

**Follow-ups:**

7. How would you prevent duplicate payments if the client retries after a timeout?
8. How do you prevent overselling inventory during a flash sale?
9. What consistency model would you choose for different services? Explain CAP in practice.
10. How do you design a reliable webhook delivery and callback system?
11. What is your approach when Redis fails?
12. Load balancer vs reverse proxy vs API gateway — where does each fit?
13. When should you choose a monolith, modular monolith or microservices?
14. How do you design caching without serving incorrect data?
15. What is a good multi-region disaster-recovery strategy?
16. How do you decide synchronous REST/gRPC vs asynchronous messaging?

### [Production Engineering](production.md)

**Core questions:**

1. Blue-green vs canary deployment.
2. What is a circuit breaker?
3. How do you implement API rate limiting?
4. How do you trace a single request across six services?

**Follow-ups:**

5. What is the difference between rolling update, blue-green, canary and feature flag?
6. What are liveness, readiness and startup probes?
7. How do you diagnose a production API suddenly becoming slow?
8. What happens if a downstream microservice becomes unavailable?
9. Explain timeouts, deadlines, retries, exponential backoff and jitter.
10. What are bulkheads, backpressure and load shedding?
11. What happens when a pod, VM or OS crashes on the cloud? Who is responsible?
12. How do you scale an application horizontally in production?
13. How do you choose alerts, metrics, logs and traces for production?
14. How do you handle a database or Kafka outage while preserving business state?
15. How do you manage secrets, configuration and environment differences?
16. How do you investigate a JVM memory leak or repeated container OOM kills?
17. How do you perform an incident response and postmortem?
18. How would you test production resilience before launch?

## Answer pattern

- Begin with the problem or guarantee, not a buzzword.
- Describe how it actually works and what data/resource owns the invariant.
- Explain a concrete example, failure window and recovery path.
- Compare alternatives and state where each is appropriate.
- For architecture questions, show requirements, API/data boundaries, sizing and the critical path before discussing scaling.
- Reference the dedicated handbook chapters for deeper revision.

Original questions are first in each topic; follow-up questions extend the same topic without changing the existing concept notes.
