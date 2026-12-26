# System Design — Interview Question Bank

[Question bank home](README.md) · [HLD fundamentals](../01-fundamentals/hld-fundamentals.md) · [E-commerce HLD](../07-core-systems/ecommerce.md)

General-purpose backend design practice. All API shapes, schemas, workloads and SLO targets below are illustrations, not statements about any real payment provider or deployed system. Start with the six requested interview questions, then work through the scenario follow-ups.

## Core interview questions

### 1. Design a payment system.

**Interview answer:** I would separate the payment intent and order lifecycle from provider execution. The critical requirements are durable state, correct amounts, no duplicate logical charge, verified callbacks, reconciliation of ambiguous outcomes, and an auditable ledger. External calls are not part of a normal local DB transaction, so I would combine idempotency, a durable state machine and outbox-driven asynchronous processing.

#### Scope and requirements

- Create payment intent for an authorized order, authorize/capture where supported, get status, receive provider webhooks, refund eligible successful payments, and reconcile uncertain attempts.
- Money uses an exact decimal or integer minor-unit representation with currency and defined rounding. Never trust price/amount from the client; derive from authoritative order data.
- Example objectives: fast submission/status API, payment correctness over unsafe availability, durable audit/reconciliation, and no exposure of sensitive card data. Delegate sensitive payment credentials to an appropriate provider/tokenization flow.

#### Contracts and persistence

| Interface | Purpose |
|---|---|
| POST /payment-intents (Idempotency-Key) | Create/reuse logical intent; orderId, validated amount/currency; return paymentId and state |
| GET /payments/{id} | Authorized current payment state |
| POST /payments/{id}/refunds (Idempotency-Key) | Create durable refund request with validated amount |
| POST /webhooks/provider | Authenticate/verify callback and durably accept provider event |

| Record | Important fields/invariant |
|---|---|
| Payment | payment_id, order_id, amount_minor, currency, state, version |
| PaymentAttempt | attempt_id, payment_id, provider_reference, stable provider key, state |
| Refund | refund_id, payment_id, amount_minor, provider_ref, state; sum of completed/reserved refunds cannot exceed refundable amount |
| Idempotency | principal/operation/key UNIQUE, request fingerprint, logical result |
| ProviderEvent | provider/event_id UNIQUE, received_at, processing status |
| LedgerEntry | immutable journal entry and transaction reference; balanced debit/credit per currency where double-entry ledger is used |
| Outbox | event_id, aggregate_id/version, payload, delivery state |

~~~mermaid
flowchart LR
 C[Client] --> G[API gateway]
 G --> O[Order service]
 O --> P[Payment service]
 P --> D[(Payment DB: intent, attempts, ledger, outbox)]
 P --> E[External payment provider]
 E --> W[Verified webhook endpoint]
 W --> P
 R[Reconciliation worker] --> E
 R --> D
 D --> L[Outbox relay]
 L --> K[Kafka]
 K --> O
 K --> N[Notification and fulfillment]
~~~

#### Critical request and failure flow

1. Validate authorized order, amount and currency. Claim a scoped stable idempotency key, store intent and attempt ID transactionally; reuse same logical result on duplicate input.
2. Call provider outside a long-held DB transaction using stable attempt/reference. Configure bounded deadline, concurrency and safe retry rules.
3. A confirmed success updates state through a conditional transition and records appropriate ledger/audit/outbox entries in one local transaction. Confirmed decline becomes failure according to workflow.
4. If timeout or connection loss leaves outcome unknown, persist PENDING/UNKNOWN. Query provider using stable reference or process a verified callback; never declare failed merely because a response was lost.
5. A refund is a new tracked operation. Validate limits and atomically reserve refundable amount; commit terminal status only on confirmed provider outcome.
6. Consumers dedupe stable events. Fulfillment only begins after required order and payment invariants hold.

~~~mermaid
stateDiagram-v2
 [*] --> CREATED
 CREATED --> AUTH_PENDING
 AUTH_PENDING --> AUTHORIZED: confirmed
 AUTH_PENDING --> DECLINED: confirmed rejection
 AUTH_PENDING --> UNKNOWN: timeout or ambiguous result
 UNKNOWN --> AUTHORIZED: reconciled
 UNKNOWN --> DECLINED: reconciled
 AUTHORIZED --> CAPTURED: confirmed capture
 AUTHORIZED --> VOIDED: confirmed void
 CAPTURED --> REFUND_PENDING
 REFUND_PENDING --> PARTIALLY_REFUNDED: confirmed partial refund
 REFUND_PENDING --> REFUNDED: confirmed full refund
 PARTIALLY_REFUNDED --> REFUND_PENDING: remaining amount
~~~

- The diagram illustrates one authorize-then-capture provider flow; direct capture and alternative states depend on provider/business contract.
- Webhooks can arrive duplicated, delayed or out of order. Verify authenticity and replay policy, compare amount/currency and provider/account reference, enforce allowed state transitions, record the unique event ID, reconcile inconsistencies.
- Monitor payment pending age, duplicate attempts, provider latency/error rate, reconciliation mismatches, refund backlog and ledger invariants. Alert without logging sensitive card details.
- If provider is unavailable, circuit-break new attempts, show pending/unavailable honestly, keep durable state and reconcile after recovery. Failover to another provider is unsafe if the first might already have charged; resolve ambiguity first.

**Capacity follow-up:** If 1M payment intents/hour, average ~278/s and a 5× illustrative peak ~1,389/s. At 1 KB per intent record, ~1 GB/hour of raw intent data before attempts, ledger, events, indexes and replicas. Size dependent provider quotas and DB writes per intent separately. Payment correctness and request count are distinct.

### 2. How would you scale to 1 million transactions per hour?

**Interview answer:** Convert workload to peak per-second demand and per-transaction cost, establish latency/correctness targets, measure the bottleneck and scale that component. One million per hour is not automatically a sharding problem.

#### Estimate first

| Metric | Example assumption | Result |
|---|---|---:|
| Average transactions/sec | 1,000,000 / 3,600 | ~278 |
| Peak transactions/sec | 5× average | ~1,389 |
| Concurrent work | Peak × 200 ms mean residence time | ~278 in-flight |
| Input payload | 1,389 × 2 KB | ~2.78 MB/s peak |
| Logical storage/day | 24M events × 1 KB | ~24 GB/day |
| 30 days retained | 24 GB × 30 | ~720 GB raw |

Assumes sustained 1M/hour during all 24 hours for storage, decimal units, and illustrative service time/peak factor. Include indexes, outbox, audit, replicas and backups. A transaction may generate multiple SQL statements and events, so request rate is not DB QPS or Kafka record rate.

#### Scale systematically

- Establish SLO, source of truth, idempotency and peak mix. Load test with realistic cardinality and dependency behavior.
- Optimize critical SQL, indexes, connections, transaction duration, and expensive calls. Tune database resources; do not distribute prematurely.
- Use stateless service replicas and load balancer. If each replica sustains 300/s at target latency and safe utilization target gives 210/s, ceil(1,389/210) = 7 healthy replicas. For one replica loss, provision at least 8 under simplified equal-load assumptions; zone failures require additional capacity.
- Offload independent notifications/analytics to durable broker, use outbox, bounded workers and consumer lag metrics. Kafka partitions are chosen by measured capacity/key ordering, not abstract throughput alone.
- Cache reusable reads where freshness permits. Add read replicas for sustained read pressure; shard only if measured storage/write limits remain and the key/transaction boundaries support it.
- Rate limit tenants, cap concurrency, isolate slow dependencies, circuit-break and shed optional work during overload.
- Run peak, failover and soak tests. Compare goodput, p95/p99, queue age, CPU, disk, DB lock/pool, broker lag and recovery time. Autoscaling cannot instantly absorb all bursts or overcome a shared quota.

### 3. Saga vs 2PC.

**Interview answer:** Two-phase commit coordinates one atomic commit/abort across compatible transactional resource managers; a saga coordinates multiple already-committed local transactions with business compensations. 2PC can preserve all-or-nothing decision across participants but may block and hold resources. Saga favors independently available services but exposes intermediate states and requires compensation/reconciliation.

| Dimension | 2PC | Saga |
|---|---|---|
| Steps | Prepare then durable commit/abort decision | Sequence of local transactions |
| Failure | Prepared participants may wait for coordinator recovery | Resume/retry or compensate completed steps |
| Isolation | Depends on participant protocols and locking | No automatic global ACID isolation |
| External HTTP provider | Usually cannot join prepare protocol | Supported via idempotent actions/reconciliation |
| Example | Atomic transaction across XA-compatible resources | Checkout inventory/payment/order workflow |

- In 2PC, participants durably record prepared state and vote. Coordinator decides commit if all yes; participants recover the same decision. A participant that voted yes cannot safely guess abort just due to timeout.
- In Saga, reserve stock, authorize payment, confirm order. If definite payment failure, release stock. If payment response is unknown, reconcile rather than release and blindly retry charge. If charge succeeded but stock expired, void/refund and track compensation outcome.
- Choreography reacts to events; orchestration has a durable workflow owner. Choose orchestration for more complex state transitions and visibility, choreography for independent simple reactions.
- Use transactional outbox, versioned state transitions, idempotent commands and durable timers. Compensation is another business action, not a guaranteed rollback. If refund fails, persist COMPENSATION_PENDING, retry/reconcile, alert.

### 4. What is the Transactional Outbox pattern, and why is it needed?

**Interview answer:** The pattern avoids the dual-write gap between a business database and a broker. Commit the business row and pending event together in the same local database transaction; publish committed events later via relay or CDC. It preserves intent through crashes but permits duplicate publication.

~~~mermaid
sequenceDiagram
 participant S as Order service
 participant D as Order DB
 participant R as Outbox relay
 participant K as Kafka
 participant W as Consumer
 S->>D: Commit order and outbox row together
 R->>D: Claim pending event
 R->>K: Publish stable event ID
 K-->>R: Confirm
 R->>D: Mark published
 K->>W: Deliver event
 W->>W: Dedupe and apply effect atomically
 W-->>K: Commit offset
~~~

- If publishing first then database rolls back, downstream observes an event for nonexistent state. If DB commits then process crashes before publish, downstream never learns of the change.
- Polling relay claims bounded batches using a lease or suitable SELECT FOR UPDATE SKIP LOCKED strategy; publish outside long-held locks where possible. CDC reads committed change logs and records progress.
- If broker accepted but marking failed, relay publishes same ID again. Consumers must atomically dedupe effect.
- Preserve aggregate ID/version, event type/schema and timestamp. Order per aggregate where required.
- If Kafka down, outbox retains work; monitor oldest pending age, relay throughput, storage and retry budget. Backpressure intake when backlog threatens DB capacity.
- Outbox is not exactly-once delivery, and it doesn't make a remote payment call atomic with local commit.

### 5. In a database-per-service architecture, how do you query data spanning multiple services?

**Interview answer:** Keep each service authoritative for its own data. For cross-domain reads, choose API composition for small fresh lookups, a materialized read model for repeated high-volume queries, or a warehouse for analytics. Do not casually join separate services' private databases or treat separate local transactions as globally atomic.

Suppose order history must display order status, product name and shipment tracking.

| Pattern | Approach | Trade-off |
|---|---|---|
| API composition/BFF | Call order and shipment/catalog APIs, combine response | Fresh-ish per service, network fan-out and partial failures |
| CQRS/materialized view | Subscribe to domain events and build order-history projection | Fast independent reads, eventual freshness and replay/rebuild |
| Data warehouse | ETL/CDC into analytics store | Efficient reporting, delay; not for checkout correctness |
| Domain snapshot | Store purchase-time product name/price on order | Correct historical facts, not live catalog |

- For API composition, fetch related entities in bounded batch APIs rather than one call per order. Parallelize independent calls, propagate deadline, cap fan-out, and explicitly handle optional partial responses.
- A distributed multi-call read is not automatically one consistent snapshot. For correctness-sensitive workflows use authoritative service commands/validation, not stale combined views.
- Materialized read models consume stable IDs and versions; tolerate replay, detect gaps, rebuild from source snapshot and event stream, track freshness. Use outbox for reliable source updates.
- Checkout cannot trust a stale search projection or cart price; revalidate inventory and amount at owning services.
- Do not introduce direct DB dependencies between microservices merely to eliminate joins; it couples schema, permissions, deployments and migration ownership.

### 6. How does distributed locking work?

**Interview answer:** A distributed lock coordinates contenders across processes using a shared authority. A time-limited lease avoids indefinite lock after crash, but expiry cannot prevent a paused old holder from resuming. For critical correctness, the protected resource must enforce an atomic invariant or reject stale owners using fencing.

~~~mermaid
sequenceDiagram
 participant A as Worker A
 participant L as Lock authority
 participant B as Worker B
 participant D as Protected DB
 A->>L: Acquire with fence 7
 Note over A: Pause past lease expiration
 B->>L: Acquire with fence 8
 B->>D: Mutation with token 8
 D-->>B: Accept and record 8
 A->>D: Late mutation with token 7
 D-->>A: Reject stale owner
~~~

- A Redis single-instance lease example: SET resource randomToken NX PX duration. NX claims only if absent, PX bounds expiry. Release/renew with an atomic compare-token operation, never unconditional DEL.
- Random ownership token prevents deleting another holder's key; a monotonically increasing fence is a different mechanism and must be produced by reliable ordering authority and checked atomically by the protected resource.
- Redis async replication/failover can lose a lock write. A lease alone is not a strict consensus proof. For money/stock, prefer transactional DB constraints/conditional writes or appropriate consensus-backed coordination.
- Examples: approximate lock around cache refresh may tolerate duplicate fills. A double-charge or oversell cannot rely on approximate lease correctness.
- Bound lock acquisition, lock hold time and renewal; choose per-resource granularity. Acquire multiple locks in consistent order. Monitor contention and expired/failed renewals.
- For one DB row, SELECT FOR UPDATE, version check or atomic SQL predicate is often simpler than introducing distributed locking.

## Scenario-based follow-up questions

### 7. How would you prevent duplicate payments if the client retries after a timeout?

**Interview answer:** Use scoped durable idempotency at API entry and stable provider attempt IDs. A timeout proves only that the caller did not receive a response, not whether the charge happened.

- Require stable Idempotency-Key per logical checkout, unique with tenant/principal and operation. Store canonical request fingerprint and current result/state. Same key + different payload returns conflict.
- Atomically claim key and intent in DB, so 100 concurrent retries cannot create 100 intents. For long-running work expose PENDING and allow safe resume.
- Use the same provider idempotency/reference for the same attempt. Keep a durable ledger of external attempts, query by reference on unknown result, process authenticated webhooks.
- Crash after provider success before local commit: reconcile, then transition once with conditional state/version; do not invent a new charge.
- Dedupe refunds separately using refund ID and remaining refundable amount invariant. Retain keys according to payment and replay/audit requirements.
- Test lost response, replica kill, duplicate webhook and concurrent same-key submissions; assert one logical charge rather than assuming exactly-once network delivery.

### 8. How do you prevent overselling inventory during a flash sale?

**Interview answer:** Use an authoritative atomic stock reservation under database concurrency control. Admit traffic within sustainable capacity; cache or distributed locks can reduce work but cannot be the sole stock correctness guarantee.

~~~sql
UPDATE inventory
SET available = available - :qty
WHERE sku_id = :sku AND available >= :qty;
~~~

- Validate qty positive; if affected rows=1, create reservation with unique ID and expiry atomically; 0 means insufficient/unknown SKU.
- With 100 one-unit requests and 8 units, at most 8 reservations can commit before replenishment if every mutation obeys the invariant.
- Transition RESERVED to CONFIRMED or EXPIRED conditionally and release exactly once. If expiry races payment callback, handle late authorization by re-reservation if allowed or refund/void, recording state.
- Hot SKU can serialize at single row. Rate-limit/admission queue, reject beyond safe capacity, keep transaction short, use partitioning only for independent stock/escrow budgets with explicit allocation.
- Redis may prefilter or queue but DB remains authoritative; do not claim a token equals a guaranteed reservation.

### 9. What consistency model would you choose for different services? Explain CAP in practice.

**Interview answer:** Define correctness per operation. Payments/inventory require authoritative conditional updates and controlled state transitions; product search, notifications and analytics can often tolerate bounded or eventual lag. During a network partition, linearizable consistency and CAP availability cannot both be guaranteed for all operations.

- For inventory, if safe coordination is unavailable, reject or keep pending rather than oversell. Browsing a stale catalog can continue with a freshness disclosure where appropriate.
- CAP availability has a precise definition: every request to a nonfailed node eventually returns a non-error response. It is not a blanket promise about latency or percentage uptime.
- PACELC also describes latency vs consistency when no partition exists. A synchronous quorum adds coordination latency; asynchronous replicas may be stale.
- A majority overlap alone is not proof of linearizability. Use a protocol with correct version/leadership/membership behavior.
- Transactions and serializability concern execution of concurrent DB transactions; read freshness across replicas is a separate model. Choose read-your-writes for related user sessions where needed.

### 10. How do you design a reliable webhook delivery and callback system?

**Interview answer:** Treat webhooks as asynchronous at-least-once delivery over HTTP. Persist intent, send signed requests with stable event IDs, acknowledge only after durable acceptance, retry with backoff, and verify/dedupe on the receiver.

- Delivery service stores endpoint/subscription and event ID, payload version, attempt count, next retry, state. Queue workers own bounded delivery concurrency.
- Sign exact request bytes with secret and timestamp according to protocol; receiver verifies signature, timestamp/replay policy, endpoint/account scope and event ID. Rotate secrets safely.
- Sender treats contractually accepted 2xx as acknowledgement, selected 429/5xx/network errors as transient, and terminal validation errors by policy. Bound retries and age, quarantine exhausted attempts.
- Receiver records unique event and effect or durable pending work transactionally, then returns success; callback timeout can trigger repeated delivery.
- For provider payment callback, validate amount/currency and provider reference; suspicious or out-of-order events enter reconciliation. Never assume callback alone is sufficient proof for every state change.
- For user-configured URLs, restrict egress and validate destinations/redirects to reduce SSRF risk and prevent internal endpoint access.

### 11. What is your approach when Redis fails?

**Interview answer:** First separate Redis use cases. A disposable cache can be bypassed only within a safe origin capacity budget. Sessions, quotas, leases or dedupe state may require different degradation policies. Durable business invariants should live at their authoritative store.

- At 10k reads/s and 95% hit rate, normal DB traffic ~500/s. Full bypass creates 10k/s, a twentyfold rise. Limit fallback/concurrency, use permitted stale/local cache, shed noncritical traffic, and warm gradually.
- Check Redis connectivity, memory/evictions, latency, hot keys, cluster slots, primary/replica status. Use bounded retries rather than amplify outage.
- Quota policy may fail closed for high-risk operations or use bounded emergency local budget for allowed low-risk flows. Local per-replica limit is not exact global quota.
- Ephemeral presence/typing can degrade without losing chat messages. Critical deduplication/stock locks must not rely on lost cache state; enforce durable uniqueness/conditional updates.
- Monitor fallback rate, DB saturation and customer-visible SLOs, then restore traffic gradually.

### 12. Load balancer vs reverse proxy vs API gateway — where does each fit?

**Interview answer:** A load balancer distributes work among healthy targets; a reverse proxy forwards on behalf of origin servers; an API gateway centralizes API-specific routing and policy. One product may perform multiple roles, so distinguish responsibilities rather than component names.

- Client → DNS/edge LB → gateway replicas → services is one possible topology, not mandatory. A reverse proxy can implement L7 balancing and TLS termination.
- L4 routing works at transport-flow level; L7 can inspect HTTP host/path/header and route by application. HTTP/2 streams mean connection counts may not represent work.
- Gateway validates authentication, route authorization, quota/body rules and context; owning services still enforce data access and business invariants.
- Choose algorithms: round robin for similar workloads, weighted for unequal capacity, least outstanding requests for varying durations, consistent hashing where affinity matters.
- Use redundant ingress, health checks/readiness, connection drain, bounded timeouts and traffic canaries. Test N-1 capacity and configuration rollback.

### 13. When should you choose a monolith, modular monolith or microservices?

**Interview answer:** Begin with requirements, team and operational maturity. A modular monolith can preserve clear domain boundaries while avoiding distributed failure and transaction complexity. Extract services when independent deployment, ownership, isolation or scaling benefit justifies the cost.

- A single deployable app may serve 1,389 peak requests/s on well-sized replicas; traffic count alone does not mandate microservices.
- Split around business capability and ownership boundaries, e.g. checkout vs notification. Do not create one service per table.
- Distribution adds network latency, observability, service discovery, schema/API contracts, eventual consistency and saga/outbox needs.
- Modular code can evolve by extracting a bounded context with contract, migration and data ownership strategy. Avoid shared mutable schemas that make deployments inseparable.
- Choose based on measured bottlenecks, independent release needs, failure blast radius and team capacity.

### 14. How do you design caching without serving incorrect data?

**Interview answer:** Choose a cache strategy only for reads whose freshness and authority are explicitly defined. Cache is a derived copy unless deliberately engineered as source of truth; critical writes still validate against authoritative state.

- Cache-aside: read cache, fetch DB on miss, populate TTL. On write commit DB then invalidate or emit versioned invalidation via outbox.
- A concurrent reader may fetch old value before write and refill cache after invalidation. Version-aware compare/set or revalidation can mitigate; strict operations bypass stale cache.
- TTL bounds normal lifetime, not global consistency. Key by tenant, authorization/representation as needed; never share private responses under generic keys.
- Stampede: single-flight per key, jittered TTL, allowed stale-while-revalidate. Penetration: short negative cache/validation without treating DB error as not-found.
- Define failure budget, monitor hit rate and origin saturation; losing cache must not crash DB.

### 15. What is a good multi-region disaster-recovery strategy?

**Interview answer:** Begin with explicit RPO and RTO, data consistency/availability objectives, failure domains and traffic routing. Replication alone is not backup. Choose active-passive or active-active according to business conflict semantics.

- RPO: tolerated data-loss window. RTO: target time to restore service. Async cross-region writes may improve latency but lose recent unreplicated changes on failover. Sync coordination adds latency and may sacrifice availability on partition.
- Active-passive: replicate, maintain warm capacity, detect failure, promote/fence old writer and redirect traffic. Existing DNS cache/connections delay failover.
- Active-active: route locally for compatible operations; globally unique IDs, conflict resolution or strong coordination for sensitive writes. Prevent split brain; do not accept conflicting payment/stock mutations on disconnected authorities.
- Maintain independent, tested backups and point-in-time recovery against deletion/corruption. Restore into isolated target, verify invariants, practice failover and failback.
- Monitor replication lag, health, capacity of surviving region and recovery readiness. Failover at peak without spare capacity can cause secondary outage.

### 16. How do you decide synchronous REST/gRPC vs asynchronous messaging?

**Interview answer:** Use synchronous calls when the caller needs an immediate authoritative response or validation; use durable asynchronous messaging for independent work, decoupling, delayed retries or replay. Make business completion boundaries explicit.

- REST: resource-oriented contract, broadly accessible. gRPC: typed RPC contracts, efficient supported streaming/deadline propagation. Neither inherently provides retries safe for arbitrary writes or durable work.
- Checkout needs authoritative inventory reservation/payment state before confirmation. Notification and analytics need not delay initial response and can use outbox + broker.
- Async operations return accepted/pending state with an operation ID if not completed; do not claim success just because queued. Design idempotency, retry/DLQ, lag and reconciliation.
- Synchronous fan-out can compound tail latency/failure; parallelize independent calls, cap concurrency and propagate deadline.
- Broker buffers burst, but if consumer throughput stays below producer rate, backlog grows indefinitely until retention/capacity. Monitor age and protect dependency.

## Further reading

- [E-commerce case study](../07-core-systems/ecommerce.md)
- [Capacity and SLOs](../01-fundamentals/capacity-slos.md)
- [Distributed transactions](../06-reliability/distributed-transactions.md)
- [Transactional outbox](../06-reliability/transactional-outbox.md)
- [Distributed locking](../08-infrastructure/distributed-lock.md)
- [Consistency models](../06-reliability/consistency-models.md)
