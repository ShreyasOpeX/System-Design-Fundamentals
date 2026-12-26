# System Design Fundamentals — Engineering Handbook

A first-principles, interview-to-production system design notebook for backend engineers. Learn the mechanism, then its trade-offs, failure modes and recovery procedures; do not memorize architecture diagrams without understanding the request paths.

## How to use this handbook

**Pass 1 — foundations and core working:** learn the problem, terms, request/data flow and everyday examples in Part 1. Read the foundations of every module before attempting the deeper material.

**Pass 2 — production engineering:** return to Part 2 for algorithms, precise guarantees, trade-offs, sizing drills, failure diagnosis and scenario-driven interview questions. The difficult material has been retained, not simplified away.

**Pass 3 — apply:** start with URL shortener and notification, then file storage, search, chat, commerce and the project designs. Each has a front-loaded problem, API/event contract, data-model guide and capacity example; read the existing architecture next, and the failure drills last.

The broad comparison/overview chapters are optional revision companions to dedicated topic chapters. They are retained for reference; no need to read a repeated explanation twice in your first pass.

## Learning map

### [Foundations and quantitative design](docs/01-fundamentals/README.md)

Start with business requirements, traffic, data sizing and reliability objectives.

- [HLD fundamentals](docs/01-fundamentals/hld-fundamentals.md)
- [Capacity estimation, SLIs and SLOs](docs/01-fundamentals/capacity-slos.md)

### [Traffic, networking and APIs](docs/02-traffic/README.md)

Follow a request from DNS and TLS through proxies, load balancers and API boundaries.

- [DNS, TLS and HTTP](docs/02-traffic/dns-tls-http.md)
- [Forward proxy](docs/02-traffic/forward-proxy.md)
- [Reverse proxy](docs/02-traffic/reverse-proxy.md)
- [Load balancing](docs/02-traffic/load-balancing.md)
- [API gateway](docs/02-traffic/api-gateway.md)
- [REST, gRPC, WebSocket and SSE](docs/02-traffic/rest-grpc-websocket.md)

### [Databases and data distribution](docs/03-databases/README.md)

Learn the source of truth, query execution, transaction guarantees and scale mechanisms independently.

- [Database fundamentals](docs/03-databases/database-fundamentals.md)
- [Transactions, isolation and MVCC](docs/03-databases/transactions-isolation.md)
- [Database indexes](docs/03-databases/indexing.md)
- [Replication](docs/03-databases/replication.md)
- [Sharding](docs/03-databases/sharding.md)
- [Consistent hashing](docs/03-databases/consistent-hashing.md)
- [Indexing, replication and sharding comparison](docs/03-databases/indexing-replication-sharding.md)

### [Performance, caching and protection](docs/04-performance/README.md)

Reduce origin work and keep demand within sustainable limits.

- [Caching](docs/04-performance/caching.md)
- [Redis](docs/04-performance/redis.md)
- [Rate limiting](docs/04-performance/rate-limiting.md)

### [Messaging and event-driven systems](docs/05-messaging/README.md)

Understand transport guarantees, broker internals, retries, dead letters and replay.

- [Messaging models](docs/05-messaging/messaging-models.md)
- [Apache Kafka internals](docs/05-messaging/kafka.md)
- [RabbitMQ](docs/05-messaging/rabbitmq.md)
- [Retries, DLQ/DLT and redrive](docs/05-messaging/retry-dlq.md)

### [Reliability, consistency and coordination](docs/06-reliability/README.md)

Treat correctness and failure propagation as explicit engineering requirements.

- [Resilience patterns overview](docs/06-reliability/reliability-patterns.md)
- [Timeouts, deadlines and retries](docs/06-reliability/timeouts-retries.md)
- [Circuit breaker](docs/06-reliability/circuit-breaker.md)
- [Bulkheads, backpressure and load shedding](docs/06-reliability/backpressure-load-shedding.md)
- [Idempotency](docs/06-reliability/idempotency.md)
- [Consistency models, CAP, PACELC and quorums](docs/06-reliability/consistency-models.md)
- [Consensus and Raft](docs/06-reliability/consensus.md)
- [Consistency and coordination overview](docs/06-reliability/consistency-coordination.md)
- [Distributed transactions overview](docs/06-reliability/distributed-transactions.md)
- [Two-phase commit (2PC)](docs/06-reliability/two-phase-commit.md)
- [Saga](docs/06-reliability/saga.md)
- [Transactional outbox, CDC and inbox](docs/06-reliability/transactional-outbox.md)

### [Applied system-design case studies](docs/07-core-systems/README.md)

Study complete designs, then trace correctness, scale and failure recovery. Existing architecture diagrams and project details are retained; supplemental diagrams focus on specific behavior.

- [URL shortener](docs/07-core-systems/url-shortener.md)
- [Notification system](docs/07-core-systems/notification-system.md)
- [File storage and upload](docs/07-core-systems/file-storage-upload.md)
- [Search and autocomplete](docs/07-core-systems/search-autocomplete.md)
- [WhatsApp-like chat](docs/07-core-systems/whatsapp-chat.md)
- [E-commerce system](docs/07-core-systems/ecommerce.md)
- [TradeSentry — Distributed AML platform](docs/07-core-systems/tradesentry.md)
- [MediSureAI — V1 and V2 architecture](docs/07-core-systems/medisure-ai.md)

### [Infrastructure and shared services](docs/08-infrastructure/README.md)

Learn reusable components underlying the designs, including discovery, storage, observability and coordination.

- [Service discovery](docs/08-infrastructure/service-discovery.md)
- [CDN](docs/08-infrastructure/cdn.md)
- [Object storage](docs/08-infrastructure/object-storage.md)
- [Distributed ID generator](docs/08-infrastructure/distributed-id-generator.md)
- [Distributed lock and fencing](docs/08-infrastructure/distributed-lock.md)
- [Distributed scheduler and task queue](docs/08-infrastructure/scheduler-task-queue.md)
- [Observability](docs/08-infrastructure/observability.md)

### [Backend and System Design Interview Question Bank](docs/09-interview-questions/README.md)

68 questions with in-depth answers across messaging, Database/JPA, system design and production engineering. The 20 original interview questions are covered first, followed by related scenario-based questions.

- [Kafka and Messaging](docs/09-interview-questions/kafka-messaging.md)
- [Database and JPA](docs/09-interview-questions/database-jpa.md)
- [System Design](docs/09-interview-questions/system-design.md)
- [Production Engineering](docs/09-interview-questions/production.md)

## Chapter structure

- **Part 1 — Foundations:** plain-language intuition, key terminology before formal definitions, core working and foundational diagrams.
- **Part 2 — Engineering deep dive:** internal mechanisms, algorithms and worked examples, design choices, production failure diagnosis and recovery, interview Q&As, and related reading.
- **Case studies:** start with requirements, APIs/events, logical storage and capacity estimates; then study the original architecture and complete detailed notes; finish with the advanced production engineering appendix.

Existing technical content, original architecture diagrams and detailed project explanations are retained. New schemas, API contracts and sizing estimates are explicitly illustrative unless documented as existing implementation. TradeSentry and MediSureAI continue to distinguish implemented features from recommendations.

## Revision checklist

1. Clarify functional requirements, non-functional SLOs and business invariants.
2. Estimate average/peak QPS, bandwidth, storage and concurrency.
3. Define API contracts, entities and durable sources of truth.
4. Draw critical read/write paths and async boundaries.
5. Explain routing, algorithms, data guarantees and scaling bottlenecks.
6. Simulate dependency slowdown, failover, duplicate delivery, lost response and restart.
7. Identify signals, recovery steps, safe degradation and trade-offs.

> Add a component because it solves a measured or clearly stated requirement, not because it is fashionable.

## Documentation maintenance

49 topic and case-study chapters across eight modules, plus the independent interview question bank. Add a dedicated file for every substantial concept; use overview chapters for comparison and revision. Define terms before using them and prefer short bullet points, tables and worked examples. Preserve original case-study architecture when updating operational notes. Update both module and root indexes and check relative links before submitting a PR. Algorithms and numerical examples are illustrative unless stated otherwise; validate settings against the deployed version and measured workload.
