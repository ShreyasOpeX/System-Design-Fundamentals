# Distributed Transactions

## Architecture Diagram

```mermaid
flowchart LR
    C[Client] --> O[Orchestrator]
    O --> S1[Service A]
    O --> S2[Service B]
    O --> S3[Service C]
    S1 --> DB1[(DB A)]
    S2 --> DB2[(DB B)]
    S3 --> DB3[(DB C)]
    O --> EVT[Events / Compensation]
    EVT --> S1
    EVT --> S2
    EVT --> S3
```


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

## Why distributed transactions are difficult

A local transaction can rely on one database's atomic commit mechanism. Across services there is no single local transaction boundary unless the architecture introduces a distributed transaction protocol.

Failures can happen between any two steps, leaving partial business state.

## 2PC in detail

The coordinator first asks participants to prepare. Participants perform checks and promise they can commit.

Only after all participants are ready does the coordinator issue commit.

The problem is that participants may hold resources while waiting for the coordinator. A coordinator failure can therefore affect progress.

## Saga in detail

A Saga turns one distributed transaction into a sequence of local transactions. If a later step fails, earlier business effects are compensated.

Compensation is business logic. A payment refund can itself fail and require retry or reconciliation.

## Outbox

The dual-write problem is that a DB commit can succeed while Kafka publish fails, or Kafka can publish while the DB transaction fails.

The transactional outbox writes the business change and event record in one DB transaction. A separate publisher sends outbox records to Kafka.

This usually gives at-least-once event publication, so consumers still need idempotency.

## Interview takeaway

Do not immediately choose 2PC. First ask whether the business process can tolerate eventual completion and compensation. Many real workflows are better represented as Sagas with an outbox.
