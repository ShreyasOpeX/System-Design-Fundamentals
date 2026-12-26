# E-Commerce System — Complete HLD

[Module index](README.md) · [Handbook](../../README.md)

## Start here — problem, contracts, data and scale

### 1. Read the system as two paths

- Browse/search/display cart: high-volume, latency-sensitive reads where controlled staleness may be acceptable.
- Checkout/order/payment/inventory: transactional correctness first; asynchronous notifications and fulfillment follow durable order events.
- The existing 60-point design and original high-level architecture below remain the authoritative design notes.

### 2. Illustrative API contracts (not implementation claims)

| Interface | Input | Result |
|---|---|---|
| GET /products/{id} | product identifier | catalog details, price/version |
| GET /search?q=... | query and filters | ranked derived catalog results |
| PUT /cart/items/{sku} | desired quantity | updated user cart |
| POST /checkout | cart, address, Idempotency-Key | orderId and current checkout/payment state; conflict if price/stock changes |
| GET /orders/{id} | authorized orderId | order and payment state |
| POST /payments/webhooks | authenticated provider event | durable idempotent processing |
| POST /orders/{id}/cancel | authorized request, idempotency key | cancellation/compensation status |

### 3. Data model preview

- Catalog: Product(product_id, name, version), SKU(sku_id, product_id, price, currency).
- Inventory: Inventory(sku_id, available, version), Reservation(reservation_id, order_id, sku_id, quantity, expiry, state).
- Order: Order(order_id, user_id, status, total, version), OrderItem(order_id, sku_id, quantity, price_snapshot).
- Payment: PaymentAttempt(attempt_id, order_id, provider_reference, state, idempotency_key); Outbox stores pending events within local commits.
- These are conceptual records for orientation; later sections supply the detailed model. Tables owned by separate services are not assumed to share a transaction.

### 4. Storage estimate extension

- Existing example: 5M orders/day. Assuming 2 KB logical bytes per order including line items, ~10 GB/day or ~3.65 TB for 365 days, before indexes, events, replicas, payments and backups.
- 10M product records × assumed 2 KB = ~20 GB logical metadata; images/media separate.
- These assumptions are for sizing practice, not measured results. Read/write traffic and exact architecture remain as documented below.

---

## Original design and detailed working

The earlier architecture and design notes follow. Read the core flow before moving to the production engineering appendix.

> A production-oriented high-level design for an Amazon/Flipkart-style e-commerce platform. This document consolidates the complete e-commerce system-design discussion into one revision-ready reference.

---

## 1. Problem Statement

Design a large-scale e-commerce platform where users can discover products, search the catalog, maintain carts, check out, pay, and track orders.

The system must support high read traffic for browsing while protecting correctness where mistakes are expensive:

- inventory must not be oversold;
- an order must not accidentally be charged twice;
- payment callbacks must be safely processed more than once;
- order state must move through valid transitions;
- asynchronous side effects must survive service failures;
- users should receive notifications without blocking checkout;
- search and catalog data may be eventually consistent where appropriate.

The central design principle is:

> **Use strong consistency and concurrency control for money, inventory, and order correctness; use asynchronous/eventual-consistency mechanisms for derived data and side effects.**

---

## 2. Functional Requirements

### 2.1 User Management

Users should be able to register/authenticate, maintain profiles, manage addresses, and view order history.

### 2.2 Product Catalog

Support product creation/update, product details, categories, brands, variants, images, pricing, and availability.

### 2.3 Search

Support keyword search, filtering, sorting, partial terms, and autocomplete.

### 2.4 Cart

Users can add/remove products, update quantities, and retrieve their current cart.

The cart is **not** the source of truth for price or inventory.

### 2.5 Checkout

Checkout should:

1. validate the cart;
2. revalidate current prices;
3. validate promotions/tax/shipping;
4. reserve inventory;
5. create the order;
6. initiate payment;
7. finalize the order after successful payment;
8. trigger asynchronous fulfillment and notification work.

### 2.6 Orders

Users should be able to create, view, track, and cancel eligible orders.

### 2.7 Payments

The system should create payment attempts, prevent duplicate charging, handle provider timeouts, process webhooks, reconcile uncertain states, and support refunds.

### 2.8 Notifications

Send order, payment, shipment, delivery, cancellation, and refund notifications asynchronously.

---

## 3. Non-Functional Requirements

### Availability

- Browsing, catalog, search, cart, and order-history paths should remain highly available.
- For checkout, correctness takes precedence over accepting an operation that could corrupt inventory or payment state.

### Low Latency

- Browsing should be fast because users may generate many reads before purchasing.
- CDN, caching, search indexes, connection pooling, and horizontal scaling help.

### Scalability

- Catalog traffic is much larger than order-write traffic.
- Search, checkout, payments, and notifications also have different scaling characteristics.

### Fault Tolerance

The design uses timeouts, retries with backoff, idempotency, circuit breakers, durable databases, transactional outbox, Kafka retention, reconciliation, and compensating actions.

### Correctness

| Operation | Consistency expectation |
|---|---|
| Catalog | Usually eventual is acceptable |
| Search index | Eventual |
| Recommendations | Eventual |
| Cart | User-level consistency |
| Inventory | Strong concurrency control |
| Payment | Strong correctness/idempotency |
| Order state | Strong state-transition correctness |
| Notifications | Eventual |
| Analytics | Eventual |

---

## 4. Capacity Estimation

Assume:

- 100M registered users;
- 30M DAU;
- 10M products;
- 5M orders/day;
- approximately 20 application requests per active user per day.

### Requests

30M × 20 = **600M requests/day**

Average QPS:

600M / 86,400 ≈ **6,944 QPS**

Using a 5× peak factor:

≈ **35K peak QPS**

### Orders

5M orders/day:

5M / 86,400 ≈ **58 orders/sec average**

At 5× peak:

≈ **290 orders/sec peak**

The important observation is:

> **Browse/search traffic is orders of magnitude larger than checkout traffic.**

Therefore read-heavy paths and transactional write paths should scale independently.

---

## 5. Exact High-Level Architecture

The core architecture discussed for the system is:

~~~text
Client
  │
  ▼
CDN
  │
  ▼
Load Balancer
  │
  ▼
API Gateway
  │
  ├──────────────► Catalog Service ─────► Catalog DB
  │                    │
  │                    ▼
  │                  Redis
  │
  ├──────────────► Search Service ─────► Search Index
  │
  ├──────────────► Cart Service ───────► Redis
  │
  └──────────────► Checkout
                       │
                       ▼
                 Order Service
                    │       │
                    │       ├──────────► Payment Service ───► Payment Provider
                    │       │
                    │       └──────────► Inventory Service ──► Inventory DB
                    │
                    ▼
              Transactional Outbox
                    │
                    ▼
                  Kafka
                    │
          ┌─────────┼─────────┐
          ▼         ▼         ▼
     Notification Fulfillment Analytics
       Service       Service    Service
~~~

This diagram intentionally preserves the topology used during the original design.

---

## 6. Why Every Component Exists

### Client

Browser/mobile application through which users browse, search, manage carts, and place orders.

### CDN

Handles cacheable content close to users, especially product images and static assets. It reduces latency and origin traffic.

### Load Balancer

Distributes traffic across healthy application instances and enables horizontal scaling.

### API Gateway

Provides routing, authentication, authorization, rate limiting, validation, TLS termination, versioning, and centralized observability.

### Catalog Service

Owns product catalog operations.

### Catalog DB

Transactional source of truth for catalog metadata.

### Redis for Catalog

Accelerates hot product reads. The database remains authoritative.

### Search Service

Separates full-text search, ranking, filtering, and autocomplete from transactional catalog operations.

### Search Index

Derived search data. Temporary staleness is acceptable; checkout must not trust it for final price or inventory.

### Cart Service

Owns cart operations. Redis is appropriate for high-frequency, low-latency user-keyed cart state.

### Checkout

Orchestrates turning a cart into an order and revalidates critical information.

### Order Service

Owns order creation and valid order-state transitions.

### Payment Service

Encapsulates payment-provider integration, retries, idempotency, webhooks, and reconciliation.

### Payment Provider

External system that authorizes/captures/refunds money.

### Inventory Service

Owns stock correctness and reservation.

### Inventory DB

Source of truth for inventory quantities and reservations.

### Transactional Outbox

Solves the database/Kafka dual-write problem by storing the business change and outbox event in the same local transaction.

### Kafka

Durable event stream that decouples order processing from notifications, fulfillment, analytics, and future consumers.

### Notification Service

Consumes events and asynchronously sends email/SMS/push notifications.

### Fulfillment Service

Consumes order events and handles downstream shipping/fulfillment workflows.

### Analytics Service

Consumes events to build analytical data without loading transactional systems.

---

## 7. Service Boundaries

A useful decomposition is:

- Catalog Service → catalog ownership;
- Search Service → search/index ownership;
- Cart Service → cart ownership;
- Order Service → order lifecycle;
- Inventory Service → inventory ownership;
- Payment Service → payment-provider integration;
- Notification Service → notifications;
- Fulfillment Service → shipping/fulfillment;
- Analytics Service → derived analytical data.

- Do not create a microservice for every table.
- Boundaries should follow ownership, consistency, scaling, failure isolation, and domain responsibility.

---

## 8. Catalog Data

A simplified product model can contain:

- product_id;
- SKU/variant identifiers;
- name;
- description;
- category;
- brand;
- attributes;
- current price;
- currency;
- image references;
- status.

For variants such as size/color, inventory should normally be associated with the sellable SKU/variant.

~~~text
T-Shirt
 ├── Red / S
 ├── Red / M
 ├── Blue / S
 └── Blue / M
~~~

Each sellable variant can have its own SKU and stock.

---

## 9. Product Read Path

~~~text
Client
  │
  ▼
API Gateway
  │
  ▼
Catalog Service
  │
  ▼
Redis
  │
  ├── HIT ─────► Response
  │
  └── MISS
       │
       ▼
   Catalog DB
       │
       ▼
   Populate Redis
       │
       ▼
    Response
~~~

This reduces database load for popular products.

---

## 10. Catalog Cache Strategy

For catalog data, cache-aside is practical.

### Read

1. check Redis;
2. if present, return;
3. otherwise read the database;
4. populate Redis;
5. return.

### Write

1. update the database;
2. invalidate or update the corresponding cache entry.

The database remains authoritative.

---

## 11. Cache Failure and Stampede Protection

Redis is a performance layer, not the primary source of truth.

If Redis fails, services can fall back to the database, but blindly sending all traffic to the database can cause overload.

Useful protections:

- request coalescing;
- short-lived local caches;
- jittered TTLs;
- circuit breakers;
- controlled fallback;
- rate limiting.

A popular product can cause many simultaneous cache misses and create a cache stampede.

---

## 12. Search Architecture

Search should use a dedicated search index.

~~~text
Catalog DB
    │
    │ product changes
    ▼
Indexing Pipeline
    │
    ▼
Search Index
    │
    ▼
Search Service
    │
    ▼
Client
~~~

The index is derived data.

If the index is temporarily stale, the transactional catalog database remains correct.

---

## 13. Search Consistency

A safe update pattern is:

1. commit the authoritative catalog change;
2. publish/propagate the change;
3. update the search index;
4. retry failed indexing operations.

Search may temporarily contain stale information.

Therefore:

> **Checkout must never trust the search result as the final authority for price or inventory.**

---

## 14. Cart Architecture

~~~text
User
 │
 ▼
Cart Service
 │
 ▼
Redis
 │
 ├── product/SKU
 ├── quantity
 └── cart metadata
~~~

The cart should have a clear ownership key such as user_id/session_id.

A TTL can be used for abandoned carts where business requirements permit it.

---

## 15. Why Cart Price Cannot Be Trusted

A user might add an item when it costs ₹1,000 and later the price may become ₹1,200.

Promotions, tax, shipping, or inventory may also change.

Therefore the cart is not a financial source of truth.

At checkout, the server must revalidate:

- product existence;
- current price;
- quantity;
- inventory;
- promotions;
- tax;
- shipping;
- final amount.

The final amount must be calculated server-side.

---

## 16. Checkout as a Revalidation Boundary

~~~text
Cart
 │
 ▼
Validate Cart
 │
 ▼
Revalidate Price
 │
 ▼
Validate Promotions
 │
 ▼
Calculate Tax/Shipping
 │
 ▼
Reserve Inventory
 │
 ▼
Create Order
 │
 ▼
Initiate Payment
~~~

Checkout is a new validation boundary, not merely a continuation of the cart.

---

## 17. Order Data Model

A simplified order contains:

- order_id;
- user_id;
- status;
- currency;
- subtotal;
- discount;
- tax;
- shipping_fee;
- total_amount;
- payment_status;
- timestamps;
- shipping-address snapshot.

Order items contain:

- order_item_id;
- order_id;
- SKU/product_id;
- quantity;
- unit_price;
- discount information;
- tax information where required.

The order item stores the **unit price at purchase time**.

---

## 18. Order State Machine

Normal lifecycle:

~~~text
CREATED
   │
   ▼
INVENTORY_RESERVED
   │
   ▼
PAYMENT_PENDING
   │
   ▼
PAID
   │
   ▼
CONFIRMED
   │
   ▼
SHIPPED
   │
   ▼
DELIVERED
~~~

Failure/cancellation states include:

~~~text
INVENTORY_FAILED
PAYMENT_FAILED
CANCELLED
REFUND_PENDING
REFUNDED
~~~

The service should enforce valid transitions.

---

## 19. Why Order State Must Be Explicit

Without a state machine, concurrent or repeated requests can create invalid states.

Examples:

- a cancelled order must not become shipped;
- payment failure must not accidentally become paid;
- a refund should not be marked complete before confirmation.

Transitions should be explicit, validated, and persisted transactionally.

---

## 20. Inventory as a Strong-Consistency Boundary

Suppose stock = 1 and two users buy concurrently.

Without concurrency control:

~~~text
Stock = 1

User A reads 1 ──┐
                  ├── both think item is available
User B reads 1 ──┘

A writes 0
B writes 0

Result: two purchases for one item
~~~

This is overselling.

---

## 21. Optimistic Locking for Inventory

A version-based update can be:

~~~sql
UPDATE inventory
SET quantity = 0,
    version = 11
WHERE product_id = 'X'
  AND version = 10
  AND quantity >= 1;
~~~

If one row is affected, the operation succeeded.

If zero rows are affected, another transaction changed the row first, so the request must retry or report insufficient stock.

This prevents lost updates.

---

## 22. Pessimistic Locking

Another approach is to lock the inventory row while updating it.

Conceptually:

~~~text
BEGIN
  lock inventory row
  verify quantity
  decrement/reserve
COMMIT
~~~

This can provide strong correctness but may increase contention.

The choice depends on workload and database behavior.

---

## 23. Inventory Reservation

Separate:

- AVAILABLE;
- RESERVED;
- CONFIRMED.

~~~text
AVAILABLE
    │
    ▼
RESERVED
    │
    ├── payment succeeds ──► CONFIRMED
    │
    └── payment fails/timeouts
                    │
                    ▼
                  RELEASE
                    │
                    ▼
                AVAILABLE
~~~

A reservation can have a TTL so abandoned checkout attempts do not hold stock forever.

---

## 24. Why Reserve Before Payment

If the system charges the customer first and discovers that inventory is unavailable afterward, it may have to refund immediately.

Reservation reduces this risk.

- However, reservation and payment are still separate distributed operations.
- They cannot generally be wrapped in one global ACID transaction across an external payment provider.

Therefore compensation is required.

---

## 25. Checkout as a Saga

~~~text
Create Order
    │
    ▼
Reserve Inventory
    │
    ▼
Initiate Payment
    │
    ▼
Payment Success
    │
    ▼
Confirm Order
~~~

Failure requires compensating actions.

For example:

~~~text
Inventory Reserved
       │
       ▼
Payment Failed
       │
       ├── Release Inventory
       │
       └── Cancel Order
~~~

A Saga is a sequence of local transactions plus compensating actions, not a distributed ACID transaction.

---

## 26. Inventory Failure After Payment

A critical failure case:

1. order created;
2. inventory reservation fails;
3. payment should ideally not be captured.

If payment has already succeeded because of ordering/race conditions, the system must compensate:

~~~text
Payment Success
      │
      ▼
Inventory Failure
      │
      ▼
Refund
      │
      ▼
Cancel Order
~~~

Explicit states and reconciliation are required.

---

## 27. Payment State Machine

~~~text
CREATED
   │
   ▼
PENDING
   │
   ├────────► SUCCESS
   │
   └────────► FAILED

SUCCESS
   │
   ▼
REFUND_PENDING
   │
   ▼
REFUNDED
~~~

A pending/uncertain state is important when the provider outcome is unknown.

---

## 28. Payment Idempotency

Payment requests may be retried because of network timeouts, client retries, service retries, load balancer retries, or provider behavior.

A retry must not create a second charge.

Use an idempotency key, for example:

~~~text
idempotency_key = payment-attempt identifier
~~~

The Payment Service stores the key and resulting state.

A repeated request with the same key returns the existing state/result rather than starting a new charge.

---

## 29. Lost Payment Response

Consider:

1. Payment Service sends a request.
2. Provider successfully charges the customer.
3. The response is lost.
4. Payment Service times out.

The system cannot safely assume timeout means failure.

Instead, keep the operation pending/unknown and resolve it through:

- provider query;
- webhook;
- reconciliation.

This prevents accidental duplicate charging.

---

## 30. Payment Webhooks

~~~text
Payment Provider
      │
      ▼
Webhook Endpoint
      │
      ├── authenticate/signature validation
      │
      ├── validate event
      │
      ├── deduplicate
      │
      ▼
Persist Event / Payment State
      │
      ▼
Process State Transition
~~~

Webhook handling must be idempotent because providers can retry events.

Do not blindly trust a client-supplied order ID.

---

## 31. Webhook Authentication and Validation

Validate:

- provider signature;
- event authenticity;
- event type;
- provider transaction identifier;
- amount/currency where appropriate;
- expected order/payment relationship;
- event uniqueness.

State transitions must also be valid.

A duplicated SUCCESS event must not repeat business side effects.

---

## 32. Transactional Outbox

The dual-write problem looks like:

~~~text
DB transaction ─────► SUCCESS
Kafka publish ──────► FAILURE
~~~

The order exists but downstream consumers never receive its event.

The opposite is also possible.

The transactional outbox solves this by writing the business record and outbox event in one local database transaction.

---

## 33. Outbox Flow

~~~text
BEGIN TRANSACTION
    │
    ├── write/update order
    │
    └── write outbox event
          │
COMMIT
~~~

Then:

~~~text
Outbox Table
     │
     ▼
Outbox Publisher
     │
     ▼
Kafka
~~~

If Kafka is unavailable, the outbox event remains durable and can be retried.

---

## 34. Kafka Domain Events

Useful events discussed include:

- OrderCreated;
- InventoryReserved;
- PaymentSucceeded;
- PaymentFailed;
- OrderConfirmed;
- OrderCancelled;
- OrderShipped;
- OrderDelivered;
- RefundCompleted.

Events should contain stable identifiers and enough metadata for consumers to process them safely.

---

## 35. Kafka Consumer Semantics

Consumers can process a message more than once.

Therefore downstream handlers should be idempotent.

~~~text
OrderConfirmed event
       │
       ▼
Notification Service
       │
       ├── already processed? ──► ignore
       │
       └── new event ───────────► send notification
~~~

At-least-once delivery plus idempotent consumers is a practical model.

---

## 36. Notification Architecture

~~~text
Order Service
     │
     ▼
Outbox
     │
     ▼
Kafka
     │
     ▼
Notification Service
     │
     ├── Email Provider
     ├── SMS Provider
     └── Push Provider
~~~

Checkout should not wait for notification delivery.

---

## 37. Notification Retries and DLQ

Failures can come from provider outages, rate limits, malformed data, or transient network problems.

Transient failures should use bounded retries with backoff.

Persistent poison messages should eventually move to a dead-letter topic/queue for investigation or replay.

---

## 38. Fulfillment Service

Fulfillment consumes order events and handles downstream operational work such as:

- preparing shipments;
- fulfillment operations;
- shipment state;
- carrier integration;
- delivery updates.

It should not be tightly coupled to synchronous checkout.

---

## 39. Analytics Service

Analytics can consume events instead of repeatedly querying transactional tables.

~~~text
OrderCreated
PaymentSucceeded
OrderDelivered
RefundCompleted
      │
      ▼
    Kafka
      │
      ▼
Analytics Service
      │
      ▼
Analytics Store / Warehouse
~~~

Analytics is eventually consistent.

---

## 40. Cancellation Flow

~~~text
User requests cancellation
          │
          ▼
Validate order state
          │
          ▼
Can cancel?
     ┌────┴────┐
     │         │
    YES        NO
     │         │
     ▼         ▼
Cancel order  Reject
     │
     ├── release inventory if reserved
     │
     └── refund payment if already captured
~~~

Cancellation must be idempotent.

Two cancellation requests must not produce two refunds.

---

## 41. Refund Flow

~~~text
REFUND_PENDING
      │
      ▼
Payment Provider
      │
   ┌──┴──┐
   ▼     ▼
SUCCESS  FAILURE
   │
   ▼
REFUNDED
~~~

A timeout does not automatically mean the refund failed. Provider state may need to be queried or reconciled.

---

## 42. Payment Provider Failure

If the provider becomes unavailable:

- apply timeouts;
- use bounded retries;
- use exponential backoff with jitter;
- use a circuit breaker;
- avoid retry storms;
- preserve payment/order state;
- retry or reconcile safely later.

Payment retries must remain idempotent.

---

## 43. Redis Failure

Redis is not the source of truth for final order state, authoritative inventory, payment state, or historical order price.

If Redis fails:

- catalog reads can fall back to the database;
- cart behavior depends on persistence/business requirements;
- ephemeral rate-limit/presence state may degrade;
- connection state may need rebuilding.

Fallback must be controlled to avoid a database stampede.

---

## 44. Kafka Failure

If Kafka is unavailable after an order transaction, the order remains durable because the event exists in the transactional outbox.

~~~text
Outbox
  │
  │ retry
  ▼
Kafka
  │
  ▼
Consumers
~~~

This is one of the primary reasons the outbox exists.

---

## 45. Order Service Failure

Suppose the Order Service commits the database transaction but crashes before returning the HTTP response.

The client may retry.

Order creation should therefore support an idempotency/request identifier.

The retry returns the existing order rather than creating another order.

---

## 46. Payment Success + Order Service Crash

Consider:

1. payment succeeds;
2. Order Service crashes before recording the final state.

The payment provider and local system may temporarily disagree.

A reconciliation process can query provider state and repair missing local transitions.

~~~text
Payment Provider
      │
      ▼
Reconciliation Job
      │
      ▼
Payment / Order State
      │
      ▼
Correct missing transition
~~~

---

## 47. Inventory Reservation Expiration

A user can reserve inventory and abandon checkout.

Reservations therefore need an expiry/lease.

When a reservation expires:

1. verify it is still unconfirmed;
2. release the quantity;
3. transition reservation state;
4. make inventory available again.

The release operation must itself be idempotent.

---

## 48. Flash Sales and Hot Inventory

Flash sales create:

- enormous read traffic;
- extremely high concurrent purchase attempts;
- tiny available inventory.

A naive architecture can overload API servers, Redis, the inventory DB, and the payment provider.

Protection techniques include:

- CDN/cache for product pages;
- rate limiting;
- admission control;
- request queues;
- inventory reservation;
- atomic stock operations;
- controlled concurrency;
- hot-key protection;
- asynchronous processing where appropriate.

The key idea:

> **Do not allow an unlimited number of concurrent requests to hammer the inventory database for a tiny stock pool.**

---

## 49. Hot Keys and Database Protection

A viral product can create:

- one Redis key receiving extreme traffic;
- one database row becoming highly contended;
- exhausted connection pools;
- retry amplification.

Possible protections:

- local caching for immutable/read-heavy data;
- request coalescing;
- admission control;
- sharding where applicable;
- atomic inventory operations;
- queues;
- rate limits;
- backpressure.

Read replicas help read scale; they do not solve a single hot inventory-row write bottleneck.

---

## 50. Complete Request and Failure Flows

### 50.1 Normal Purchase

~~~text
Client
  │
  ▼
API Gateway
  │
  ▼
Checkout
  │
  ▼
Validate Cart
  │
  ▼
Revalidate Price
  │
  ▼
Inventory Service
  │
  ▼
Reserve Inventory
  │
  ▼
Order Service
  │
  ├──────────────► Payment Service ─────► Payment Provider
  │
  ▼
Order Transaction
  │
  ├── Order State
  └── Outbox Event
          │
          ▼
        Kafka
          │
     ┌────┼───────────┐
     ▼    ▼           ▼
Notification Fulfillment Analytics
~~~

### 50.2 Inventory Failure

~~~text
Checkout
   │
   ▼
Reserve Inventory
   │
   X
   │
   ▼
INVENTORY_FAILED
   │
   ▼
Cancel / reject checkout
~~~

### 50.3 Payment Failure After Reservation

~~~text
Inventory Reserved
       │
       ▼
Payment Failed
       │
       ├────────► Release Inventory
       │
       └────────► Cancel Order
~~~

### 50.4 Payment Success + Inventory Failure

~~~text
Payment Success
      │
      ▼
Inventory Failure
      │
      ▼
Refund
      │
      ▼
Cancel Order
~~~

### 50.5 Payment Timeout

~~~text
Payment Request
      │
      ▼
Provider
      │
      X response lost
      │
      ▼
PENDING / UNKNOWN
      │
      ├── Provider Query
      ├── Webhook
      └── Reconciliation
      │
      ▼
SUCCESS / FAILED
~~~

---

## 51. Idempotency Across the System

Idempotency should exist at multiple boundaries.

### Order creation

Request idempotency prevents duplicate orders.

### Payment

Payment idempotency prevents duplicate charges.

### Webhooks

Provider event IDs prevent duplicate webhook processing.

### Kafka consumers

Event IDs or consumer-side state prevent duplicate side effects.

### Inventory release

Reservation IDs prevent the same reservation from being released twice.

### Refunds

Refund identifiers prevent duplicate refund operations.

The general rule:

> **Any operation that can be retried must have safe retry behavior.**

---

## 52. Exactly-Once Reality

Do not casually claim that the entire e-commerce workflow is exactly once.

There are multiple boundaries:

- client → API;
- service → database;
- database → Kafka;
- Kafka → consumer;
- service → payment provider;
- payment provider → webhook.

End-to-end exactly-once side effects across all these systems are extremely difficult.

A practical design uses:

- durable local transactions;
- transactional outbox;
- at-least-once messaging;
- idempotent consumers;
- idempotency keys;
- provider reconciliation.

This provides reliable business behavior without assuming every network operation occurs exactly once.

---

## 53. Consistency Model by Domain

The platform intentionally uses different consistency models.

### Catalog

Eventual consistency is acceptable for many read paths.

### Search

Eventual consistency is expected because the index is derived.

### Cart

User-level consistency is important, but global serializability is unnecessary.

### Inventory

Strong concurrency control is required to prevent overselling.

### Payment

Strong correctness and idempotency are required.

### Orders

Valid state transitions must be enforced transactionally.

### Notifications

Eventual consistency is acceptable.

### Analytics

Eventual consistency is expected.

This is **domain-specific consistency**, not one consistency model for the whole platform.

---

## 54. Database Design Principles

Choose storage based on:

- consistency requirements;
- access patterns;
- transaction boundaries;
- scale;
- query patterns;
- operational characteristics.

Orders, payments, and inventory naturally fit transactional relational storage because they require atomic updates and well-defined relationships.

Redis is useful for high-speed access-pattern-specific state.

A search engine is useful for full-text search.

Kafka is useful for durable event streaming.

---

## 55. Historical Order Data

Suppose a customer bought:

~~~text
Product X
Quantity: 2
Unit price: ₹1,000
~~~

Later the catalog price becomes ₹1,300.

The historical order must still show:

~~~text
2 × ₹1,000
~~~

Therefore order items store purchase-time values instead of dynamically using the current catalog price.

The same snapshot principle applies to important historical address/tax/discount information where required.

---

## 56. Security Considerations

Protect:

- authentication credentials;
- payment references;
- user information;
- addresses;
- order data;
- service-to-service communication.

Important practices:

- TLS;
- authentication and authorization;
- least-privilege access;
- input validation;
- authenticated payment webhooks;
- secrets management;
- audit logging;
- minimizing storage of sensitive payment data.

Where appropriate, use payment-provider tokenization rather than storing raw card data in the e-commerce platform.

---

## 57. Observability

### Traffic

- request rate;
- QPS;
- endpoint latency;
- error rate.

### Checkout

- checkout success rate;
- inventory reservation failures;
- payment failures;
- order creation failures;
- cancellation rate.

### Inventory

- reservation latency;
- available stock;
- reservation expiration rate;
- contention/conflict rate.

### Payment

- authorization success rate;
- provider latency;
- timeout rate;
- webhook delay;
- reconciliation backlog.

### Kafka

- consumer lag;
- publish failures;
- retry volume;
- DLQ volume.

### Redis

- hit rate;
- latency;
- memory usage;
- evictions;
- hot keys.

Distributed tracing should make it possible to follow one order across services.

---

## 58. Retry, Timeout, and Circuit-Breaker Strategy

Retries should be used only when the operation is safe to retry.

For transient failures:

~~~text
Request
  │
  ▼
Attempt
  │
  X transient failure
  │
  ▼
Backoff + Jitter
  │
  ▼
Retry
~~~

Timeouts prevent dependencies from holding resources indefinitely.

Circuit breakers prevent a failing dependency from receiving unlimited traffic.

For payment operations, idempotency must accompany retries.

---

## 59. Scaling Strategy

Each layer scales independently.

### CDN

Distributed edge infrastructure.

### API Gateway

Multiple stateless instances.

### Catalog

Horizontally scaled service instances plus caching.

### Search

Scale search nodes/index shards according to query/index workload.

### Cart

Scale Redis and Cart Service horizontally.

### Order

Scale stateless service instances while protecting the transactional database.

### Inventory

Scale the service while paying special attention to hot-SKU contention.

### Payment

Scale service instances, but external provider limits remain a constraint.

### Kafka

Use partitions to scale producers and consumer groups.

### Notifications

Scale workers independently from checkout.

---

## 60. Final Interview-Level Mental Model

The system can be remembered as four major zones:

~~~text
                 E-COMMERCE
                     │
       ┌─────────────┼─────────────┐
       ▼             ▼             ▼
   DISCOVERY      TRANSACTION     ASYNC
       │             │             │
 Catalog/Search   Cart/Checkout   Kafka
       │             │             │
     Redis       Order/Inventory  Notification
 Search Index       Payment       Fulfillment
                    │             Analytics
                    ▼
             Correctness Boundary
~~~

The important interview insight is not merely listing services.

It is explaining **why different parts use different guarantees**:

- CDN/cache for massive read traffic;
- search index for search workloads;
- Redis for fast cart/cache state;
- transactional database for orders/inventory/payment state;
- concurrency control for inventory;
- reservations to hold stock safely;
- idempotency for retried operations;
- Saga/compensation across distributed checkout steps;
- transactional outbox for reliable event publication;
- Kafka for asynchronous decoupling;
- idempotent consumers for at-least-once delivery;
- reconciliation for uncertain external payment outcomes;
- asynchronous notifications/fulfillment/analytics;
- rate limiting and admission control for flash-sale protection.

> **The strongest e-commerce HLD answer is a consistency-and-failure design, not merely a collection of microservices.**

---

## Quick Revision Checklist

- [ ] Requirements
- [ ] Non-functional requirements
- [ ] Capacity estimation
- [ ] Peak QPS
- [ ] Service boundaries
- [ ] Exact high-level architecture
- [ ] CDN
- [ ] Load balancer
- [ ] API gateway
- [ ] Catalog service and DB
- [ ] Catalog caching
- [ ] Cache-aside
- [ ] Cache stampede
- [ ] Search service/index
- [ ] Eventual consistency
- [ ] Cart service/Redis
- [ ] Why cart price is not trusted
- [ ] Checkout revalidation
- [ ] Order service/schema
- [ ] Historical unit price
- [ ] Order state machine
- [ ] Inventory service/DB
- [ ] Overselling race condition
- [ ] Optimistic locking
- [ ] Pessimistic locking
- [ ] Inventory reservation
- [ ] Reservation TTL
- [ ] Payment service/state machine
- [ ] Payment idempotency
- [ ] Lost payment response
- [ ] Payment webhooks
- [ ] Webhook authentication
- [ ] Saga
- [ ] Compensation
- [ ] Transactional outbox
- [ ] Kafka events
- [ ] At-least-once processing
- [ ] Idempotent consumers
- [ ] Notification service
- [ ] Retry/DLQ
- [ ] Fulfillment
- [ ] Analytics
- [ ] Cancellation
- [ ] Refunds
- [ ] Reconciliation
- [ ] Redis failure
- [ ] Kafka failure
- [ ] Order-service failure
- [ ] Flash sales
- [ ] Hot keys
- [ ] Security
- [ ] Observability
- [ ] Scaling
- [ ] Consistency model
- [ ] Exactly-once reality
- [ ] Failure scenarios

---

## Part 2 — Advanced production engineering appendix: Operational drills and interview deep dives

### What, why and where

- The preceding 60 sections and exact architecture are retained.
- In practice the authoritative boundaries matter more than component count: catalog/search can be stale, checkout revalidates price and availability, inventory is authoritative for reservations, order state records workflow, and payment provider outcome must be reconciled rather than inferred from network errors.
- Notifications and analytics are independent asynchronous effects.

### Internal working and architecture

- At checkout, validate current price/version and cart ownership, claim durable idempotency key, create pending order, reserve inventory conditionally, authorize payment with stable provider reference and reconcile unknown results, confirm only when business invariants hold.
- Insert domain event in outbox in same local commit, publish with stable event ID, consume using durable dedupe.
- The diagram below is a failure-path drill, not a replacement for the architecture above.

```mermaid
sequenceDiagram
 participant C as Client
 participant O as Order service
 participant I as Inventory service
 participant P as Payment provider
 C->>O: Checkout with stable key
 O->>I: Reserve order units
 I-->>O: Reserved with expiry
 O->>P: Authorize stable payment key
 Note over O,P: Response times out; outcome unknown
 O->>O: Persist PAYMENT_PENDING
 O->>P: Reconcile via provider reference
 alt Authorized and reservation valid
 O->>I: Confirm reservation
 O->>O: Confirm order + outbox commit
 else Declined or reservation invalid
 O->>I: Release if still reserved
 O->>P: Void/refund only if needed
 O->>O: Record compensation outcome
 end
```

### Algorithms, design choices and worked example

**Inventory contention:** conditional UPDATE inventory SET available=available-n WHERE sku=? AND available>=n; affected rows determines accepted reservation, with reservation row in same transaction. For 100 buyers and stock 8, at most 8 one-unit reservations succeed assuming atomic invariant and no replenishment; remaining receive insufficient inventory. **Reservation expiry:** state RESERVED→CONFIRMED or EXPIRED by compare-and-set; release stock exactly once in same transaction. **Flash sale:** queue/admission tokens protect hot SKU DB, but admitted token does not guarantee inventory; authoritative reservation still required. **Payment:** store provider payment/refund IDs and state; duplicate webhook verified via signature/event ID, do not trust amounts from untrusted client. **Read models:** search and cached product price may lag; checkout stores price snapshot and verifies current offer. **Testing:** simulate concurrent reservation+expiry, lost provider response, outbox replay and crash at each transition, assert stock conservation, no duplicate payment and terminal order consistency.

### Production failures and recovery

| Trigger | Production drill and expected invariant |
|---|---|
| Redis loss | Bypass within bounded DB budget, degrade browse and cache warm; inventory correctness unchanged. |
| Kafka unavailable | Outbox age grows; checkout local state durable, async notifications delayed; monitor disk, throttle if backlog exceeds safe budget. |
| Payment succeeds then order replica dies | Recover durable saga, reconcile provider by ID; no duplicate charge. |
| Expiry races payment callback | Conditional reservation transition ensures stock released once; if payment succeeded but no valid stock, compensate and audit. |
| Stale search price checkout | Revalidate and return updated price/confirmation requirement; no client price trust. |
| Flash-sale hot key | Per-SKU admission/queue, bounded wait, atomic stock reservation; reject excess rather than oversell. |

### Interview questions and answers

**Q: Why saga vs 2PC?** External payment provider doesn't generally join DB prepare protocol; use durable workflow plus compensation.

**Q: How guarantee no oversell?** Atomic predicate/transaction at inventory owner, not cache lock alone.

**Q: Why outbox if Kafka reliable?** Broker durability does not make DB commit and publish atomic.

**Q: How test unknown payment?** Inject timeout after provider accepted, restart order worker, then assert reconciliation finds one provider transaction and one order state.

### Related concepts and further reading

[Transactions](../03-databases/transactions-isolation.md) · [Saga](../06-reliability/saga.md) · [Idempotency](../06-reliability/idempotency.md) · [Outbox](../06-reliability/transactional-outbox.md)
