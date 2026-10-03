# System Design Fundamentals

A personal SDE-1/SDE-2 system-design handbook built from first principles.

The goal is not to memorize diagrams. Each note explains what problem a component solves, how it works internally, why it is used, what can fail, how it behaves in production, and what trade-offs it introduces.

## Documentation map

### 01 — Fundamentals
- [HLD Fundamentals](docs/01-fundamentals/hld-fundamentals.md)

### 02 — Traffic & APIs
- [Load Balancing](docs/02-traffic/load-balancing.md)
- [API Gateway](docs/02-traffic/api-gateway.md)

### 03 — Databases
- [Database Fundamentals](docs/03-databases/database-fundamentals.md)
- [Indexing, Replication & Sharding](docs/03-databases/indexing-replication-sharding.md)

### 04 — Performance & Protection
- [Caching](docs/04-performance/caching.md)
- [Redis](docs/04-performance/redis.md)
- [Rate Limiting](docs/04-performance/rate-limiting.md)

### 05 — Messaging
- [Kafka & Event-Driven Architecture](docs/05-messaging/kafka.md)

### 06 — Reliability & Distributed Systems
- [Reliability Patterns](docs/06-reliability/reliability-patterns.md)
- [Consistency & Coordination](docs/06-reliability/consistency-coordination.md)
- [Distributed Transactions](docs/06-reliability/distributed-transactions.md)

### 07 — Core HLDs
- [URL Shortener](docs/07-core-systems/url-shortener.md)
- [Notification System](docs/07-core-systems/notification-system.md)
- [File Storage & Upload](docs/07-core-systems/file-storage-upload.md)
- [Search Engine & Autocomplete](docs/07-core-systems/search-autocomplete.md)
- [WhatsApp-like Chat](docs/07-core-systems/whatsapp-chat.md)
- [TradeSentry — Distributed AML Transaction Monitoring](docs/07-core-systems/tradesentry.md)
- [MediSureAI — V1 & V2 Architecture](docs/07-core-systems/medisure-ai.md)

### 08 — Infrastructure
- [Distributed ID Generator](docs/08-infrastructure/distributed-id-generator.md)
- [Distributed Lock](docs/08-infrastructure/distributed-lock.md)
- [Distributed Scheduler & Task Queue](docs/08-infrastructure/scheduler-task-queue.md)
- [Service Discovery](docs/08-infrastructure/service-discovery.md)
- [Observability](docs/08-infrastructure/observability.md)
- [Object Storage](docs/08-infrastructure/object-storage.md)
- [CDN](docs/08-infrastructure/cdn.md)

## Revision rule

For every HLD ask:
1. What are the requirements?
2. How much traffic and data exist?
3. What is the API?
4. What is the source of truth?
5. What is the critical request path?
6. Why does every component exist?
7. How does it scale?
8. What consistency is required?
9. What happens when dependencies fail?
10. What trade-off was chosen?

> Golden rule: do not add a technology because it is popular. Add it because it solves a specific problem at the required scale.