# Saga orchestration and compensation

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- Checkout can reserve stock, authorize payment, and confirm the order in separate services. If payment fails, release the reservation.
- **Local transaction:** changes within one resource commit together.
- **Orchestration:** explicit coordinator.
- **choreography:** reactions to events.
- **compensation:** corrective business action.
- **Intermediate state:** workflow remains pending until all required actions and any compensation are resolved.

### What, why and where

- A saga is a sequence of local transactions that together implement a distributed business workflow.
- Unlike 2PC it avoids holding distributed prepare locks for whole workflow, but requires explicit intermediate states, idempotent commands, compensation and reconciliation.
- Use for order, reservation, payment and fulfillment workflows.

---

## Part 2 — Engineering deep dive

### Internal working and architecture

- Orchestrator owns workflow state and durable step IDs; it dispatches commands, consumes responses, moves state conditionally, schedules timeout and compensates if necessary.
- Participants own their data and enforce invariants independently.
- In choreography participants react to domain events; no central coordinator owns sequence, making dependency cycles and debugging more difficult as graph grows.
- Use outbox to avoid dual writes.

```mermaid
stateDiagram-v2
 [*] --> PENDING
 PENDING --> RESERVED: reserve success
 PENDING --> CANCELLED: reserve rejected
 RESERVED --> PAYMENT_PENDING: authorize command
 PAYMENT_PENDING --> CONFIRMED: payment and reservation valid
 PAYMENT_PENDING --> COMPENSATING: payment declined or reservation invalid
 PAYMENT_PENDING --> PAYMENT_PENDING: unknown outcome; reconcile
 COMPENSATING --> CANCELLED: compensation confirmed
 CONFIRMED --> [*]
 CANCELLED --> [*]
```

### Algorithms, design choices and worked example

- Each transition uses expected state/version and unique step command ID.
- Example reservation expires while payment confirmation in flight; inventory service must use reservation ID and status check under transaction to avoid double-release.
- Payment succeeded but inventory no longer valid → reconcile and refund/void with stable refund ID, then record final status.
- Cancellation races confirmation; define allowed transitions, atomically compare-and-set order state, use business rule for refund/finalization.
- Saga isolation countermeasures include semantic locks (PENDING), reservation, reread before irreversible action and version checks.
- Use durable timers, not in-memory thread sleeping, because restart must preserve timeout policy.

### Production failures and recovery

| Failure | Recovery |
|---|---|
| Duplicate message | Transactional dedupe plus versioned transition; return existing step result. |
| Lost event | Outbox relay retry and reconciliation job checking aged saga states. |
| Timeout while provider processed | Outcome unknown, query provider, avoid duplicate charge. |
| Compensating action rejected | Persist pending compensation, retry safe errors, escalate for reconciliation. |
| Late event arrives after terminal state | Ignore only after verifying invariant; compensate late successful side effects if needed, record audit. |

### Interview questions and answers

**Q: Does Saga ensure ACID isolation?** No, intermediate states visible; design explicit gating/reservations.

**Q: What if compensation itself fails?** Durable compensation is its own workflow, with retries and operator escalation.

**Q: Why orchestrator not SPOF?** Stateless replicated workers with durable state and atomic step claiming; still design availability of state store.

### Related concepts and further reading

[Distributed transactions](distributed-transactions.md) · [Outbox](transactional-outbox.md) · [E-commerce](../07-core-systems/ecommerce.md)
