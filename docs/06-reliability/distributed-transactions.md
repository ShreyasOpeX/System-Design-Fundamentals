# Distributed Transactions

## Problem
Checkout may touch Order, Inventory, and Payment services. A local DB transaction cannot atomically cover independent services.

Partial failure can produce: Payment ✓, Inventory ✓, Order ✗.

## Two-Phase Commit
**Prepare:** coordinator asks participants whether they can commit. **Commit:** if all prepare successfully, coordinator asks them to commit.

Problems: coordinator is a critical failure boundary, participants may hold resources, latency is higher, and availability can suffer during coordination problems.

## Saga
A Saga breaks the workflow into local transactions plus compensating actions.

Example: Create Order ✓ → Reserve Inventory ✓ → Charge Payment ✓. If a later step fails, compensate with actions such as refund payment, release inventory, and cancel order.

Compensation is a new business action, not a database rollback.

## Choreography vs orchestration
**Choreography:** services react to events. **Orchestration:** a coordinator explicitly commands steps. Choreography avoids a central coordinator but can become difficult to reason about; orchestration is easier to visualize but introduces a coordinator.

## Transactional Outbox
Use one DB transaction for business state and an outbox event, then publish the outbox event to Kafka. This avoids the DB/Kafka dual-write gap.

## Idempotency
Saga steps may be retried, so operations must be idempotent or deduplicated.

## When to use what
- local transaction → one DB owns the invariant
- 2PC → strict atomic coordination is truly required
- Saga → long-running workflow with meaningful compensation
- Outbox → reliable event publication tied to DB state

## Common mistakes
Calling Saga exactly-once; assuming compensation perfectly reverses every side effect; using distributed transactions where a local transaction works; forgetting idempotency; ignoring DB/Kafka failure between independent writes.

## Quick revision
**2PC = coordinated commit. Saga = local commits + compensation. Outbox = reliable DB-to-event publication.**