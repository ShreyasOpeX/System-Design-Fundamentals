# Distributed Transactions

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- An order database and an external payment provider cannot normally share one local database transaction. A crash could leave only one step complete.
- **2PC:** two-phase commit coordinates prepare and final decision among supported resources.
- **Saga:** local transactions coordinated with compensation.
- **Outbox:** store business change and pending event in one local transaction.
- **Compensation:** a new corrective action such as a refund; it is not necessarily an exact rollback.
- **Idempotency:** repeat-safe business effects.

### Architecture Diagram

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

### Problem
Checkout may touch Order, Inventory, and Payment services. A local DB transaction cannot atomically cover independent services.

Partial failure can produce: Payment ✓, Inventory ✓, Order ✗.

### Idempotency
Saga steps may be retried, so operations must be idempotent or deduplicated.

### When to use what
- local transaction → one DB owns the invariant
- 2PC → strict atomic coordination is truly required
- Saga → long-running workflow with meaningful compensation
- Outbox → reliable event publication tied to DB state

### Common mistakes
Calling Saga exactly-once; assuming compensation perfectly reverses every side effect; using distributed transactions where a local transaction works; forgetting idempotency; ignoring DB/Kafka failure between independent writes.

### Why distributed transactions are difficult

- A local transaction can rely on one database's atomic commit mechanism.
- Across services there is no single local transaction boundary unless the architecture introduces a distributed transaction protocol.

Failures can happen between any two steps, leaving partial business state.

### Foundation recap and interview prompts

#### Quick revision
**2PC = coordinated commit. Saga = local commits + compensation. Outbox = reliable DB-to-event publication.**

#### Interview takeaway

- Do not immediately choose 2PC.
- First ask whether the business process can tolerate eventual completion and compensation.
- Many real workflows are better represented as Sagas with an outbox.

---

## Part 2 — Engineering deep dive

- Continue after you can explain the basic concept and draw the request or data flow.
- The following material covers implementation choices, production failures, and interview follow-ups.

### Advanced topics from the earlier notes

Read these after the core explanations; they build toward the production examples that follow.

#### Two-Phase Commit
**Prepare:** coordinator asks participants whether they can commit. **Commit:** if all prepare successfully, coordinator asks them to commit.

Problems: coordinator is a critical failure boundary, participants may hold resources, latency is higher, and availability can suffer during coordination problems.

#### Saga
A Saga breaks the workflow into local transactions plus compensating actions.

- Example: Create Order ✓ → Reserve Inventory ✓ → Charge Payment ✓.
- If a later step fails, compensate with actions such as refund payment, release inventory, and cancel order.

Compensation is a new business action, not a database rollback.

#### Choreography vs orchestration
**Choreography:** services react to events. **Orchestration:** a coordinator explicitly commands steps. Choreography avoids a central coordinator but can become difficult to reason about; orchestration is easier to visualize but introduces a coordinator.

#### Transactional Outbox
- Use one DB transaction for business state and an outbox event, then publish the outbox event to Kafka.
- This avoids the DB/Kafka dual-write gap.

#### 2PC in detail

The coordinator first asks participants to prepare. Participants perform checks and promise they can commit.

Only after all participants are ready does the coordinator issue commit.

- The problem is that participants may hold resources while waiting for the coordinator.
- A coordinator failure can therefore affect progress.

#### Saga in detail

- A Saga turns one distributed transaction into a sequence of local transactions.
- If a later step fails, earlier business effects are compensated.

Compensation is business logic. A payment refund can itself fail and require retry or reconciliation.

#### Outbox

The dual-write problem is that a DB commit can succeed while Kafka publish fails, or Kafka can publish while the DB transaction fails.

- The transactional outbox writes the business change and event record in one DB transaction.
- A separate publisher sends outbox records to Kafka.

This usually gives at-least-once event publication, so consumers still need idempotency.

### What, why and where

- Distributed transactions are difficult because independent databases/external APIs cannot usually share local commit.
- Pick 2PC when participants and coordinator support a common protocol with required atomicity, or a saga for long business workflows with compensations and eventual coordination.
- A saga does not provide global ACID isolation or automatic undo of irreversible actions.

### Internal working and architecture

- 2PC coordinator asks participants prepare; prepared participants persist vote/hold necessary resources, then commit/abort after durable decision.
- Coordinator crash can leave prepared participants blocking until outcome resolved.
- Saga orchestrator persists state and sends idempotent commands; each participant commits local state and publishes result reliably.
- When a later step fails, compensate completed steps in reverse dependency order where valid.
- Choreography uses events without central command owner but still needs explicit state/invariants and observability.

```mermaid
flowchart TD
 A[Create pending order] --> B[Reserve inventory]
 B -->|success| C[Authorize payment]
 B -->|fail| X[Reject order]
 C -->|success| D[Confirm order]
 C -->|definite fail| E[Release reservation]
 C -->|unknown| R[Reconcile provider]
 R -->|authorized| D
 R -->|declined| E
 E --> X
 D --> F[Outbox: order confirmed]
```

### Algorithms, design choices and worked example

- Worked checkout: reserve 2 units with durable expiry and reservation ID, authorize payment using order ID as provider idempotency key, confirm order only after successful authorization and valid reservation.
- If payment outcome ambiguous, keep order PAYMENT_PENDING and query provider/webhook; if payment succeeded after reservation expired, attempt valid re-reservation or void/refund and record exception.
- If refund fails, persist COMPENSATION_PENDING and retry/reconcile; never mark refunded before provider confirmation.
- **2PC** gives an atomic decision under supported participants but prepared locks and coordinator availability cost; it does not cover arbitrary external HTTP API.
- **Saga** allows progress and compensation but intermediate state visible; reserve capacity and gate other actions explicitly.

### Production failures and recovery

| Failure | Recovery |
|---|---|
| Crash before step dispatch | Persist saga state and command in same local outbox transaction, resume worker. |
| Duplicate outcome event | Unique event ID and conditional expected-state transition. |
| Orchestrator crashes after payment | Load durable saga state, reconcile provider by reference, resume idempotently. |
| Compensation fails | Durable compensation state, bounded retries, alert/manual reconciliation; never silently drop. |
| Participant prepared & coordinator unavailable | Recover durable coordinator decision, follow protocol; heuristic unilateral decision risks atomicity. |

### Interview questions and answers

**Q: Why not hold DB transaction during network call?** Locks/pools held across unbounded remote wait, external action cannot roll back with DB.

**Q: Compensation = rollback?** No, a new semantic action such as refund; may fail or be irreversible.

**Q: When prefer orchestration?** Complex long flows with explicit progress, timeouts and compensation; choreography for simpler independent reactions.

**Q: How guarantee events after local commit?** Transactional outbox.

### Related concepts and further reading

[Two-phase commit](two-phase-commit.md) · [Saga](saga.md) · [Transactional outbox](transactional-outbox.md) · [Idempotency](idempotency.md) · [E-commerce HLD](../07-core-systems/ecommerce.md)
