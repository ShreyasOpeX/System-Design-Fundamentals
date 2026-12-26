# TradeSentry — Distributed AML Transaction Monitoring

[Module index](README.md) · [Handbook](../../README.md)

## Start here — problem, contracts, data and scale

### 1. Reading guide

- Input: a transaction submitted to core-service. Output: durable screening/investigation decision and associated case/audit evidence.
- Follow the transaction from local DB commit through Kafka, deterministic screening, agent investigation, gRPC enrichment and case/audit consumption.
- The existing project design is retained. This overview does not claim new implemented endpoints, rules or production benchmarks.

### 2. Logical contracts

| Boundary | Request/event | Result |
|---|---|---|
| REST transaction intake | transaction ID, account reference, transaction details | durable acceptance and correlation reference |
| transactions.ingested | accepted transaction record | deterministic screening event/effect |
| transactions.flagged | stable ID and flag reasons | investigation in agent-service |
| gRPC getAccountHistory / retrieveSimilarCases | account/lookback or case query | typed enrichment/evidence |
| transactions.adjudicated | decision, rationale/evidence references | case-mgmt and audit consumption |

The actual gRPC and Kafka contracts are documented below; the REST row describes the logical operation rather than inventing an exact URL.

### 3. Data model preview and scale exercise

- Existing diagram names `transactions`, `outbox_events`, `processed_events`, `audit_records`, `investigation_cases`, `sar_cases`. The transaction ID is the lifecycle reference and (event_id, consumer_name) deduplicates consumption as documented.
- Illustrative workload: 1M transactions/day ≈ 11.6/s average, ~58/s at 5× peak. If 5% are flagged, ~50k investigations/day. These are hypothetical, not project benchmarks.
- At 1 KB raw transaction metadata each, ~1 GB/day before event copies, cases, evidence, audit and indexes. Investigation latency and per-account partition skew must be measured independently.

---

## Original design and detailed working

The earlier architecture and design notes follow. Read the core flow before moving to the production engineering appendix.

TradeSentry is an event-driven AML transaction-monitoring platform designed to make transaction intake, screening, investigation, adjudication, case management, and auditing durable and scalable.

> The thresholds, weights, and rules below are project-specific illustrative policy. They are not universal AML or regulatory thresholds.

## 1. High-Level Architecture

~~~text
Client
  |
  v
REST API + Spring Security + Rate Limiting + Correlation ID
  |
  v
core-service
  |
  +--> PostgreSQL
  |      +--> transactions
  |      +--> outbox_events
  |      +--> processed_events
  |      +--> audit_records
  |      +--> investigation_cases
  |      +--> sar_cases
  |
  +--> Outbox Relay
          |
          v
    Kafka: transactions.ingested
          |
          v
    Deterministic Rule Screening
       |              |
       |              +--> CLEARED_EARLY
       |
       v
    transactions.flagged
          |
          v
    agent-service
       |
       +--> Persistent idempotency
       |
       +--> StateGraph investigation
       |       start
       |        |
       |      enrich
       |        |
       |   retrieveCases
       |        |
       |      assess
       |       /   \
       | borderline terminal
       |     |
       | investigateDeeper
       |     |
       |   reassess
       |
       +--> gRPC --> case-data-service
       |
       v
    transactions.adjudicated
       |
       +--> case-mgmt --> InvestigationCase / SarCase
       |
       +--> audit --> durable AuditRecord
~~~

### Services

| Component | Responsibility |
|---|---|
| core-service | REST intake, authentication, rate limiting, persistence, transactional outbox |
| agent-service | Flagged transaction investigation, risk scoring, decisioning, adjudication |
| case-data-service | Account history and similar-case retrieval over gRPC |
| proto | Shared protobuf contracts |
| Kafka | Durable asynchronous event transport |
| PostgreSQL | Durable business state, inbox/idempotency, cases, and audit data |

Stack: Java 21, Spring Boot 4.1, Spring Kafka, Spring gRPC, PostgreSQL 16, Maven, Docker Compose.

---

## 2. End-to-End Workflow

### Step 1 — REST intake

A client submits a transaction.

The request passes through correlation-ID handling, Spring Security authorization, rate limiting, and TransactionService.

The transaction is considered durable only after PostgreSQL successfully commits it.

### Step 2 — Transactional outbox

TransactionService writes the transaction and its outbox event in the same PostgreSQL transaction.

~~~text
BEGIN
  INSERT transaction
  INSERT outbox_event
COMMIT
~~~

This prevents the classic dual-write problem where the database succeeds but Kafka publication fails.

### Step 3 — Outbox relay

The relay reads pending events using FOR UPDATE SKIP LOCKED, allowing multiple relay workers to divide pending work.

Publication is at-least-once.

- If the relay crashes after Kafka accepts the event but before the outbox row is marked published, the event can be published again.
- Consumers therefore rely on persistent idempotency.

The system does not claim end-to-end exactly-once processing.

### Step 4 — Kafka ingestion

The event enters transactions.ingested.

The reference topic has three partitions and is keyed by accountId.

This gives ordering within a partition, not global ordering.

### Step 5 — Deterministic screening

The rule-screen consumer applies deterministic screening rules.

Reference values:

- reporting threshold: 10,000
- structuring floor: 9,000
- large amount: 50,000
- high-risk countries: KP, IR, SY
- rule version: rules-v1

No reasons:

~~~text
transactions.ingested -> screening -> CLEARED_EARLY
~~~

Reasons found:

~~~text
transactions.ingested -> screening -> transactions.flagged
~~~

### Step 6 — Investigation

Flagged transactions are consumed by the investigation-agent group.

The agent creates an immutable InvestigationState and runs the bounded investigation graph.

### Step 7 — Adjudication

The graph produces CLEAR, FLAG, or ESCALATE.

The agent publishes transactions.adjudicated.

### Step 8 — Case management and audit

case-mgmt consumes adjudications and transactionally creates or updates:

- InvestigationCase
- SarCase when the decision is ESCALATE
- transaction adjudication state

The audit consumer independently persists the lifecycle events as durable AuditRecord entries.

---

## 3. Kafka Design

### Topics

| Topic | Partitions | Key | Purpose |
|---|---:|---|---|
| transactions.ingested | 3 | accountId | Accepted transactions |
| transactions.flagged | 3 | accountId | Transactions requiring investigation |
| transactions.adjudicated | 3 | accountId | Investigation decisions |
| transactions.dlq | 1 | event key | Failed events after retries |

### Consumer groups

| Topic | Group | Purpose |
|---|---|---|
| transactions.ingested | rule-screen | Rule screening |
| transactions.ingested | audit | Audit trail |
| transactions.flagged | investigation-agent | Investigation |
| transactions.adjudicated | case-mgmt | Case/SAR workflow |
| transactions.adjudicated | audit | Audit trail |

Different consumer groups receive the same event independently.

- Three partitions mean at most three active consumers can process that topic in parallel within one consumer group.
- Extra instances do not create additional partition-level parallelism.

Keying by accountId helps preserve per-account ordering but can create hot partitions for very active accounts.

---

## 4. Persistent Idempotency

At-least-once delivery means duplicate events are expected.

The system uses a persistent processed_events/inbox table with a unique key:

~~~text
(event_id, consumer_name)
~~~

The consumer attempts an insert using PostgreSQL ON CONFLICT DO NOTHING.

~~~text
event
 |
 v
claim event
 |
 +--> inserted --> execute side effects
 |
 +--> conflict  --> duplicate --> no-op
~~~

In-memory duplicate tracking is insufficient because state disappears on restart and cannot coordinate horizontally scaled instances.

Where possible, the idempotency claim and business side effects are committed in the same database transaction.

Crash cases:

- Crash before DB commit: transaction rolls back and Kafka can redeliver.
- Crash after DB commit but before offset commit: Kafka redelivers and the idempotency claim makes the duplicate a no-op.

---

## 5. Investigation StateGraph

The agent uses a typed Java StateGraph inspired by LangGraph-style orchestration.

~~~text
start
  |
  v
enrich
  |
  v
retrieveCases
  |
  v
assess
  |
  +---- terminal decision
  |
  +---- borderline
           |
           v
    investigateDeeper
           |
           v
         assess
~~~

The graph has:

- immutable InvestigationState
- fixed edges
- conditional routing
- explicit entry point
- explicit END
- graph validation
- maxSteps safety limit of 50

The infrastructure maxSteps limit is separate from the business investigation-depth limit.

### InvestigationState

The state contains:

- transactionId
- accountId
- amount
- counterpartyCountry
- flagReason
- accountRiskBand
- priorSar
- similarCaseCount
- worstPriorOutcome
- riskScore
- investigationDepth
- evidence
- decision
- rationale

Evidence is copied into immutable collections when state changes.

---

## 6. Enrichment

The enrich node calls CaseDataClient.getAccountHistory.

Initial investigation:

- 90-day lookback

Deeper investigation:

- 365-day lookback

Evidence includes:

- lookback period
- account risk band
- prior flags
- prior SAR indicator
- maximum historical amount

~~~text
InvestigationState
      |
      v
getAccountHistory()
      |
      v
append evidence
      |
      v
new InvestigationState
~~~

---

## 7. Similar-Case Retrieval

The retrieveCases node calls the gRPC case-data service.

Initial investigation retrieves up to 5 cases.

Deeper investigation retrieves up to 10.

Only cases with similarity >= 0.70 contribute to prior-outcome analysis.

Worst prior outcome is derived as:

~~~text
SAR_FILED > ESCALATED > CLEARED
~~~

If no qualifying case exists, the result is NONE.

- The current case-data implementation is deterministic/synthetic.
- A production implementation could replace it with a database-backed or governed retrieval service without changing the graph contract.

---

## 8. gRPC Boundary

CaseDataClient exposes:

~~~text
getAccountHistory(accountId, lookbackDays)

retrieveSimilarCases(summary, amount, counterpartyCountry, maxResults)
~~~

The current implementation uses:

- blocking gRPC stub
- unary GetAccountHistory
- server-streaming RetrieveSimilarCases
- explicit deadline
- configurable deadline with a 2-second default
- channel name case-data

Blocking gRPC currently runs inside the Kafka listener thread.

Therefore max.poll.interval.ms must exceed worst-case investigation time.

Production alternatives include:

- bounded worker pools
- asynchronous gRPC stubs
- strict latency budgets
- selective retries
- circuit breakers
- bulkheads

---

## 9. Risk Scoring

Risk scoring and decision policy are deliberately separate.

~~~text
RiskScorer
    |
    v
riskScore
    |
    v
DecisionPolicy
    |
    v
decision
~~~

The reference DeterministicRiskScorer uses project-specific weights:

| Signal | Weight |
|---|---:|
| Structuring | 0.30 |
| High-risk country | 0.30 |
| Large amount | 0.20 |
| High account risk | 0.20 |
| Prior SAR | 0.25 |
| Prior SAR filed outcome | 0.20 |
| Prior escalated outcome | 0.10 |
| Investigation depth | 0.08 |

The score is clamped to 1.0.

The score is a project-specific risk score, not a probability of money laundering.

The RiskScorer interface provides a strategy boundary for a future governed ML/model-based scorer without rewriting the graph.

---

## 10. Decision Policy

The reference ThresholdDecisionPolicy is:

| Risk score | Decision |
|---|---|
| < 0.40 | CLEAR |
| 0.40 to < 0.70 | FLAG |
| >= 0.70 | ESCALATE |

These thresholds are project-specific policy, not universal AML thresholds.

Separating the scorer from the policy allows independent evolution and versioning:

- rules-v1
- score-v1
- policy-v1

---

## 11. Borderline Investigation

The borderline range is [0.40, 0.70).

A borderline transaction is investigated more deeply:

1. increment investigation depth
2. expand history from 90 to 365 days
3. retrieve up to 10 similar cases
4. reassess evidence
5. recalculate risk
6. reapply the decision policy

Example:

~~~text
0.56
 |
 +--> deeper investigation
        |
        +--> additional history
        +--> similar cases
        |
        v
      0.76
        |
        v
    ESCALATE
~~~

MAX_INVESTIGATION_DEPTH is 2, allowing the initial pass plus up to two deeper passes.

If a transaction remains borderline at maximum depth, the intended production policy is to terminate explicitly as FLAG and route it for manual analyst review rather than silently clearing unresolved risk.

---

## 12. Case Management

case-mgmt consumes transactions.adjudicated with persistent idempotency.

It transactionally:

1. records the adjudication on the transaction
2. creates an InvestigationCase
3. creates a SarCase when the decision is ESCALATE

InvestigationCase tracks:

- id
- transactionId
- accountId
- type
- status
- decision
- riskScore
- rationale
- evidence
- ruleVersion
- scoringVersion
- decisionPolicyVersion
- investigationDepth
- timestamps

transactionId is unique to prevent duplicate investigation cases.

SarCase tracks:

- id
- transactionId
- accountId
- status
- rationale
- createdAt

A SarCase represents the internal SAR workflow boundary. Actual regulatory filing is outside the prototype.

---

## 13. Audit Trail

AuditRecord contains:

- generated UUID
- unique eventId
- transactionId
- accountId
- eventType
- payload
- occurredAt

Audit consumers independently process:

- ingested
- flagged
- adjudicated

Application logs are not treated as the compliance source of truth.

Production hardening can add:

- append-only storage
- actor/service identity
- schema version
- correlation ID
- payload hash
- retention controls
- restricted mutation permissions

---

## 14. Retry and DLQ

The reference Kafka error handler uses:

- DefaultErrorHandler
- DeadLetterPublishingRecoverer
- 1-second fixed backoff
- 2 retries

After retry exhaustion the event is sent to transactions.dlq.

The DLQ is a recovery boundary, not a discard queue.

Production hardening:

- exponential backoff
- jitter
- selective retry by exception
- circuit breakers
- bulkheads
- replay tooling
- DLQ alerting

---

## 15. Security

The reference API uses Spring Security.

Authorization:

- GET /actuator/health: public
- POST /api/transactions: AML_OPERATOR
- GET /api/transactions/**: AML_ANALYST or AML_OPERATOR
- remaining endpoints: authenticated

The reference setup uses HTTP Basic with environment-supplied credentials.

CSRF is disabled because the reference API is stateless and does not use a browser session.

Production should use OIDC/OAuth2 with centralized identity, role management, secret rotation, and stronger operational controls.

---

## 16. Rate Limiting

RateLimitFilter is implemented with OncePerRequestFilter and an in-memory ConcurrentHashMap.

The reference limiter uses:

- one-second windows
- remote address as the key
- configurable requests-per-second limit
- default 50 requests/second per instance
- HTTP 429 when exceeded
- Retry-After: 1

Because the limiter is per instance, it is not a cluster-wide limit.

Production deployments should generally enforce shared rate limits at an API gateway or with a distributed mechanism such as Redis where appropriate.

---

## 17. Correlation and Observability

CorrelationIdFilter accepts or creates X-Correlation-Id, places it in MDC, and returns it in the response.

Correlation data should propagate across asynchronous boundaries so a transaction can be traced across:

~~~text
HTTP -> core-service -> outbox -> Kafka -> screening
     -> agent -> gRPC -> case management -> audit
~~~

Observability uses Actuator, Micrometer/OTel tracing support, OTLP export, and Prometheus-compatible metrics.

Monitor:

- API latency
- Kafka lag
- outbox backlog
- DLQ depth
- investigation latency
- gRPC latency/errors
- retries
- throughput
- flag rate
- escalation rate
- database latency
- rate-limit rejections

---

## 18. Scaling and Backpressure

Kafka partitions are the primary consumer parallelism unit.

Three partitions allow up to three active consumers in one consumer group.

Increasing service replicas beyond the partition count does not automatically increase Kafka parallelism.

Kafka absorbs temporary bursts, but not sustained overload.

If lag continuously grows, investigate:

- consumer CPU
- partition count
- database latency
- gRPC latency
- retry storms
- poison events
- hot partitions

The accountId key preserves per-account ordering but can create a hot-key bottleneck.

The current blocking gRPC model also means Kafka consumer poll timing must be tuned carefully.

---

## 19. Failure Modes

| Failure | Behavior |
|---|---|
| PostgreSQL unavailable during intake | Request fails; no durable transaction/outbox pair |
| Kafka unavailable | Outbox remains pending |
| Relay crash after Kafka publication | Duplicate possible; idempotency handles it |
| Consumer crash before DB commit | Rollback and redelivery |
| Consumer crash after DB commit before offset commit | Redelivery becomes idempotent no-op |
| gRPC timeout | Retry, then DLQ if exhausted |
| Case-management crash | Kafka retains adjudication |
| Audit consumer crash | Audit consumer resumes |
| DLQ growth | Alert, diagnose, replay |
| Hot account key | One partition may become bottleneck |
| Agent DB commit followed by Kafka failure | Agent-side outbox recommended |

---

## 20. Agent-Side Outbox Gap

The core service has a transactional outbox.

The current agent flow persists investigation state and then publishes adjudication.

That creates a potential atomicity gap:

~~~text
agent DB commit
      |
      +--> success
      |
Kafka publication
      |
      +--> failure
~~~

A production-hardened agent would instead commit:

~~~text
agent DB transaction
   |
   +--> investigation state
   +--> adjudication outbox
            |
          commit
            |
            v
       outbox relay
            |
            v
   transactions.adjudicated
~~~

This is one of the most important hardening improvements in the architecture.

---

## 21. Distributed-System Guarantees

TradeSentry intentionally separates guarantees:

- Durable intake: transaction and outbox commit before asynchronous publication.
- At-least-once publication: relay duplicates are possible.
- At-least-once consumption: Kafka redelivery is expected.
- Idempotent side effects: persistent inbox claims prevent duplicate business effects.
- Partition-local ordering: ordering exists within Kafka partitions.
- No global exactly-once claim: PostgreSQL, Kafka, gRPC, and consumers are separate failure domains.

The system therefore relies on durable state plus idempotency rather than attempting a global distributed transaction.

---

## 22. Production Hardening Roadmap

1. Add agent-side transactional outbox.
2. Replace in-memory authentication with OIDC/OAuth2.
3. Use shared/distributed rate limiting.
4. Move blocking gRPC work to bounded asynchronous execution where needed.
5. Add exponential retry with jitter.
6. Add selective retry policies.
7. Add circuit breakers and bulkheads.
8. Add DLQ replay tooling.
9. Version and validate Kafka event schemas.
10. Strengthen audit storage and access controls.
11. Centralize secret management.
12. Plan Kafka partitions against expected throughput and key distribution.
13. Add HA for Kafka and PostgreSQL.
14. Alert on lag, outbox backlog, DLQ depth, and investigation latency.
15. Govern changes to scoring and decision policy.
16. Add formal evaluation and approval processes if ML scoring is introduced.

---

## 23. Interview Takeaways

TradeSentry combines:

- Transactional Outbox
- At-least-once delivery
- Persistent Inbox/Idempotency
- Kafka consumer groups and partitioning
- Event-driven architecture
- State-machine/graph orchestration
- gRPC service boundaries
- Deterministic risk scoring
- Policy/scoring separation
- Retry and DLQ
- Case management
- Durable audit
- Rate limiting
- Correlation IDs
- Observability
- Backpressure
- Hot-key analysis
- Failure-mode driven design

The central design principle is to make every distributed boundary explicit:

~~~text
Database boundary    -> durable state
Kafka boundary       -> asynchronous delivery
Idempotency boundary -> duplicate protection
gRPC boundary        -> bounded synchronous enrichment
Graph boundary       -> bounded investigation
Policy boundary      -> explainable decisioning
Audit boundary       -> durable history
~~~

This separation makes the system easier to reason about, scale, test, audit, and evolve.

---

## Part 2 — Advanced production engineering appendix: Operational correctness and fault-injection exercises

### What, why and where

- TradeSentry's existing architecture, service boundaries and StateGraph workflow above are preserved.
- This appendix is a hardening exercise, not a claim of additional implemented features.
- A key goal is to preserve auditability and avoid lost/duplicate case effects in Core Service → Kafka → Agent Service → gRPC enrichment/case-data flow.

### Internal working and architecture

- Kafka consumer should process stable transaction/case event IDs, persist durable processing state and audit trail, call gRPC enrichment with bounded deadline, and commit offset only after defined durable success or verified quarantine.
- A model/agent decision is advisory according to explicit policy; unavailable enrichment, timeout or insufficient evidence must not silently imply CLEAR.
- If publishing a downstream decision and writing DB state are both required, transactional outbox is a recommended production upgrade.
- Diagram focuses on recovery semantics, retaining prior high-level design.

```mermaid
flowchart TD
 K[(Input Kafka event)] --> C[Consumer dedupe and case state]
 C --> A[Agent workflow and evidence]
 A --> G[gRPC case-data enrichment]
 G --> A
 A --> R{Decision evidence sufficient?}
 R -->|yes| S[Persist decision + audit]
 R -->|no or dependency failed| H[Pending / review / controlled retry]
 S --> O[Recommended durable outbox]
 O --> E[(Decision event)]
 S --> ACK[Commit input offset after durable policy]
```

### Algorithms, design choices and worked example

- Partition by stable account/case key only when ordering requirements justify it; monitor hot accounts and per-partition lag. gRPC deadlines propagate remaining budget; classify UNAVAILABLE/transient failures separately from INVALID_ARGUMENT or authorization errors, and retry only safe enrichment calls within budget.
- For a durable case transition use unique event ID and expected version, keep original input/evidence/model configuration references and decision/rationale in audit.
- Example 1,000 events/s ingress with 800/s processing grows backlog by 200/s =720k/hour; scale up to partition/coordinator and dependency capacity, throttle intake and expose lag age.
- For borderline risk decisions use explicit escalation based on documented policy, not invented confidence precision.
- Test redelivery after database commit but before offset commit, gRPC partial streaming failure, model unavailable, and malformed transaction record.

### Production failures and recovery

| Failure | Recovery and test |
|---|---|
| Kafka replay after effect | Same event ID dedupe in durable transaction; assert one case decision/version update. |
| gRPC enrichment timed out | Bound deadline, record incomplete evidence, retry or human-review path per policy; no blind CLEAR. |
| Case data service unavailable | Circuit breaker and bounded consumer concurrency, alert lag and dependency error. |
| Agent crash at decision publication | Recommended outbox persists intent and relay handles retry; check audit state and downstream dedupe. |
| Poison message | DLT after classification and confirmed publish, record source offset/ID, controlled replay. |

### Interview questions and answers

**Q: Why gRPC here?** Typed service contract, unary/streaming and deadlines fit internal case retrieval; Kafka fits asynchronous event processing.

**Q: How prevent duplicate investigation?** Unique durable event/case operation plus resumable state, not just Kafka producer idempotence.

**Q: What happens if model fails?** Treat as insufficient/failed investigation with explicit review/retry policy, not automatic safe classification.

### Related concepts and further reading

[Kafka](../05-messaging/kafka.md) · [DLQ](../05-messaging/retry-dlq.md) · [Circuit breaker](../06-reliability/circuit-breaker.md) · [Outbox](../06-reliability/transactional-outbox.md)
