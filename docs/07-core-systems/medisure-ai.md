# MediSureAI — V1 & V2 System Design

MediSureAI is an AI-assisted healthcare insurance system that combines document-grounded retrieval, agent-based routing, and an SRLM (Structured Reasoning / RAG-style reasoning) pipeline.

This note separates:

- **V1:** the functional architecture and request flows implemented in the project.
- **V2:** the engineering evolution focused on scalability, latency, and controlled resource usage.

> **Important:** V2 describes the intended scaling/latency design. It should not be presented as functionality already implemented in V1.

---

# 1. V1 — Functional Architecture

## 1.1 High-Level Architecture

\`\`\`text
                         USER
                           |
                           v
                      React UI
                           |
                           v
                    Spring Boot API
                           |
             +-------------+-------------+
             |                           |
             v                           v
      Agent / Query Path          Document Upload Path
             |                           |
             v                           v
       AgentOrchestrator             RabbitMQ
             |                           |
       +-----+------+              Async Worker
       |            |                   |
       v            v                   v
 Patient Data    Policy/RAG       Extract -> Chunk
    Tool          Tools                 |
       |            |                   v
       |            |             Embeddings
       |            |                   |
       |            |                   v
       |            |              PGVector
       |            |
       +------+-----+
              |
              v
             SRLM
              |
              v
           Final Answer
\`\`\`

The application is a Spring Boot backend with a React frontend. The important AI flow is split between:

1. **Agent orchestration** — decides what kind of query it is and what context/tools are required.
2. **SRLM** — performs evidence-grounded reasoning when deeper reasoning is required.
3. **Document/RAG infrastructure** — makes uploaded policy/document content searchable.

---

# 2. V1 — Document Ingestion Flow

Documents must first become searchable evidence.

\`\`\`text
Document Upload
      |
      v
Validate Upload
      |
      v
Store Document Metadata
      |
      v
Publish Document ID
to RabbitMQ
      |
      v
Async Document Worker
      |
      v
Apache Tika
(Text Extraction)
      |
      v
Chunking
      |
      v
Store Extracted Content
      |
      v
Generate Embeddings
      |
      v
PGVector
      |
      v
Document becomes searchable
\`\`\`

### Why asynchronous processing?

PDF extraction, chunking and embedding generation can be expensive. The API should not make the user wait for the entire ingestion pipeline before accepting the upload.

RabbitMQ separates the upload request from the heavier processing work.

---

# 3. V1 — Chunking Strategy

The current chunker uses:

- character-based maximum chunk size
- configurable overlap
- sentence/newline boundary snapping

Conceptually:

\`\`\`text
Extracted Text
     |
     +---- Chunk 1 --------+
     |                     |
     |       overlap       |
     |                     |
     +---------- Chunk 2 --+
                         ...
\`\`\`

The implementation first takes a maximum character window and, when possible, moves the boundary backward to a period or newline. Adjacent chunks overlap so information near boundaries is not completely separated.

For a future document-quality improvement, structure-aware clause/table chunking would be a reasonable evolution, but it is **not required to describe V1**.

---

# 4. V1 — Agent Architecture

The Agent is the routing/decision layer.

It does **not** replace SRLM.

Think of the responsibilities as:

\`\`\`text
Agent = What kind of query is this?
        What information/tools does it need?

SRLM  = Given the relevant evidence/context,
        how should the system reason over it?
\`\`\`

The Agent starts with intent detection.

\`\`\`text
User Query
    |
    v
Intent Detection
    |
    +-------------------------------+
    |                               |
    v                               v
Patient-specific              Other query types
medical/treatment             |
    |                         v
    v                    Task Planning
PATIENT_DATA                   |
    |                           v
    |                    Required Tools
    |                           |
    +-------------+-------------+
                  |
                  v
             Context
\`\`\`

The current Agent explicitly routes:

- \`TREATMENT_EXPLANATION\`
- \`MEDICAL_INTERPRETATION\`

through the SRLM treatment path.

---

# 5. V1 — Patient-Specific Treatment Flow

Example:

> "Explain my treatment plan and the medicines I was prescribed."

The actual conceptual flow is:

\`\`\`text
User Query
    |
    v
AgentOrchestrator
    |
    v
Intent Detection
    |
    v
TREATMENT_EXPLANATION
    |
    v
PATIENT_DATA Tool
    |
    v
Patient Context
    |
    +---- Verified Drug Knowledge
    |
    v
SRLM Treatment Path
    |
    v
Multiple Reasoning Paths
    |
    v
Reflection
    |
    v
Scoring
    |
    v
Synthesis
    |
    v
Medical Safety Pass
    |
    v
Answer
\`\`\`

The important point is:

> The Agent retrieves the patient's relevant context first and passes that context to \`processTreatmentQuery()\`. This treatment path does **not** run the normal policy vector-retrieval pipeline.

---

# 6. V1 — Full SRLM Policy/Evidence Flow

For the direct SRLM path, the pipeline is:

\`\`\`text
Query
  |
  v
Intent Detection
  |
  v
Hybrid Retrieval
  |
  v
Context Validation
  |
  +---- insufficient ----> refine query / retry retrieval
  |
  v
Reranking
  |
  v
Policy Clause Classification
  |
  v
Multiple Reasoning Paths
  |
  v
Self Reflection
  |
  v
Contradiction Detection
  |
  v
Scoring
  |
  +---- rejected paths removed
  |
  v
Synthesis
  |
  v
Evidence Guardrail
  |
  +---- unsafe/unsupported ----> retry reasoning/retrieval
  |
  v
Citation Extraction
  |
  v
Financial/Constraint Reasoning
  |
  v
Structured Answer
  |
  v
Final Response
\`\`\`

---

# 7. What Each SRLM Stage Does

## 7.1 Retrieval

Find potentially relevant policy/document chunks.

The project uses hybrid retrieval, combining semantic/vector retrieval with keyword-based signals.

\`\`\`text
Query
  |
  +--> Vector similarity
  |
  +--> Keyword relevance
  |
  v
Candidate chunks
\`\`\`

**Purpose:** give the reasoning layer relevant evidence instead of the entire document.

---

## 7.2 Context Validation

Retrieval can return relevant-looking but insufficient evidence.

Validation checks whether the retrieved context is sufficient for the question.

If it is not sufficient, the current pipeline can refine the query and retry retrieval with a larger candidate set.

**Purpose:** reduce the chance that the LLM answers from incomplete evidence.

---

## 7.3 Reranking

Retrieval produces candidates. Reranking improves their order using additional relevance signals.

\`\`\`text
Retrieved chunks
      |
      v
Reranker
      |
      v
Most useful evidence first
\`\`\`

**Purpose:** improve the quality of the context given to reasoning.

---

## 7.4 Multiple Reasoning Paths

Instead of relying on one generated reasoning candidate, SRLM generates multiple candidate reasoning paths from the retrieved evidence.

\`\`\`text
Evidence
   |
   +--> Candidate A
   +--> Candidate B
   +--> Candidate C
\`\`\`

**Purpose:** give the system multiple candidate interpretations that can later be evaluated.

---

## 7.5 Reflection

Each reasoning candidate is critically evaluated.

The system looks for issues such as missing evidence or unsupported conclusions.

**Purpose:** separate "generate a conclusion" from "critically examine the conclusion."

---

## 7.6 Contradiction Detection

Insurance policies can contain exclusions, limits, exceptions and clauses that modify other clauses.

The contradiction stage checks whether a reasoning candidate conflicts with the retrieved evidence.

**Purpose:** prevent an answer from being based on only one apparently positive clause while ignoring conflicting or limiting evidence.

---

## 7.7 Scoring

Candidates are evaluated using the available reasoning/reflection/contradiction information.

Weak or rejected candidates are removed before synthesis.

**Purpose:** prevent unsupported candidates from influencing the final answer.

---

## 7.8 Synthesis

The surviving reasoning candidates are combined into one coherent answer.

\`\`\`text
Candidate A ----+
Candidate B ----+--> Synthesis --> Answer
Candidate C ----+
\`\`\`

**Purpose:** produce one understandable answer instead of returning multiple raw reasoning outputs.

---

## 7.9 Guardrails

The final answer is checked against the available evidence and safety rules.

If the answer is not acceptable, the SRLM flow can retry the reasoning path within its configured limits.

**Purpose:** prevent unsupported/fabricated conclusions from reaching the user.

---

## 7.10 Citations

The system maps answer content back to retrieved evidence chunks.

**Purpose:** make the answer traceable to the source evidence.

---

# 8. V1 — Important Query Routing Examples

## Example A: Treatment question

> "Explain my treatment plan."

\`\`\`text
Agent
  |
  v
TREATMENT_EXPLANATION
  |
  v
PATIENT_DATA
  |
  v
Patient Context
  |
  v
SRLM Treatment Reasoning
  |
  v
Answer
\`\`\`

---

## Example B: Policy coverage question

> "Does my insurance cover hospitalization?"

The Agent can identify this as a coverage question and use the relevant tools, including patient data and vector/policy search where required.

\`\`\`text
Agent
  |
  v
COVERAGE_QUESTION
  |
  +--> PATIENT_DATA
  |
  +--> VECTOR_SEARCH
  |
  v
Combined Context
  |
  v
Answer
\`\`\`

---

## Example C: Policy-details question

> "What does my policy say about room-rent limits?"

\`\`\`text
Agent
  |
  v
POLICY_DETAILS
  |
  v
VECTOR_SEARCH
  |
  v
Policy Evidence
  |
  v
Answer
\`\`\`

---

# 9. V1 — Legacy RAG Path

The repository also contains an earlier simpler \`RAGService\` path.

Conceptually:

\`\`\`text
Query
  |
  v
Vector Search
  |
  v
Context
  |
  v
LLM
  |
  v
Answer
\`\`\`

This is simpler than SRLM.

It is useful to understand the evolution:

\`\`\`text
Simple RAG
   |
   v
Agent routing
   |
   v
SRLM evidence-grounded reasoning
\`\`\`

The important interview point is that these are not three competing systems. The repository contains an older/simple RAG path alongside the newer Agent/SRLM architecture.

---

# 10. V2 — Scaling & Latency Evolution

V2 does not fundamentally change the product. It improves the ability of the existing architecture to handle more traffic and control latency.

The main goals are:

\`\`\`text
V1:
"It works."

V2:
"It continues working as traffic grows,
and we understand and control latency."
\`\`\`

---

# 11. V2 — Horizontal Scaling

The Spring Boot query layer should remain stateless so multiple instances can serve requests.

\`\`\`text
                         Load Balancer
                              |
             +----------------+----------------+
             |                |                |
             v                v                v
        Backend 1        Backend 2        Backend 3
             |                |                |
             +----------------+----------------+
                              |
                 Shared data/services
\`\`\`

Instead of making one JVM larger indefinitely, capacity can increase by adding instances.

**Reason:** horizontal scaling increases request-serving capacity and provides better fault isolation.

---

# 12. V2 — Scale Document Processing Independently

Query serving and document ingestion have different workloads.

Keep RabbitMQ between the API and processing workers:

\`\`\`text
Upload
  |
  v
RabbitMQ
  |
  +------> Worker 1
  |
  +------> Worker 2
  |
  +------> Worker 3
  |
  v
Extraction / Chunking / Embeddings / Storage
\`\`\`

When document ingestion increases, workers can be scaled independently from API instances.

**Reason:** a large ingestion spike should not consume all resources needed by interactive query serving.

---

# 13. V2 — Database Protection

As backend instances increase, the database becomes a shared bottleneck.

Use:

- bounded database connection pools
- appropriate indexes based on actual query patterns
- query-plan analysis for slow queries
- appropriate vector indexing and retrieval tuning

The principle is:

\`\`\`text
More API instances
       |
       v
More potential DB connections
       |
       v
Must protect the database
\`\`\`

**Do not simply increase the database connection pool without limits.**

That can turn application traffic into a database connection storm.

---

# 14. V2 — RAG/Vector Retrieval Scaling

The retrieval path is:

\`\`\`text
Query
  |
  v
Embedding
  |
  v
Vector Search
  |
  v
Candidate Chunks
  |
  v
Reranking
\`\`\`

As the number of stored chunks grows, vector retrieval needs to remain efficient.

The V2 direction is:

\`\`\`text
Query Vector
     |
     v
Approximate / indexed vector search
     |
     v
Small candidate set
     |
     v
Application reranking
\`\`\`

The principle is to avoid expensive work over the entire corpus and keep the reranking stage focused on a manageable candidate set.

---

# 15. V2 — Latency Decomposition

Do not treat "SRLM latency" as one number.

A request can contain multiple stages:

\`\`\`text
Total Latency
    =
API/network
+
Intent Detection
+
Embedding
+
Retrieval
+
Reranking
+
Reasoning
+
Reflection
+
Scoring
+
Synthesis
+
Guardrails
\`\`\`

The actual bottleneck should be measured rather than assumed.

For example:

\`\`\`text
Request = 5 seconds

Intent       300 ms
Retrieval     80 ms
Reranking     20 ms
Reasoning   1700 ms
Reflection   900 ms
Scoring       30 ms
Synthesis    900 ms
Guardrail    400 ms
Other        670 ms
\`\`\`

This example is illustrative only, not a benchmark for MediSureAI.

The key engineering question is:

> **Which stage consumes most of the request's latency budget?**

---

# 16. V2 — Adaptive Reasoning Depth

Not every query needs the most expensive reasoning path.

A simple lookup should not necessarily pay for the full reasoning pipeline.

Conceptually:

\`\`\`text
                    Query
                      |
                      v
               Complexity / risk
                 assessment
                 /          \
                /            \
               v              v
          Simple query    Complex/high-risk
               |               |
               v               v
        Lightweight path    Full SRLM
\`\`\`

For example:

\`\`\`text
"What is my policy number?"
\`\`\`

does not need the same reasoning depth as:

\`\`\`text
"Does this treatment qualify under my policy
given these exclusions and conditions?"
\`\`\`

**Reason:** reduce unnecessary LLM computation and therefore reduce latency and cost.

This is a V2 design direction, not a claim that V1 already implements adaptive reasoning depth.

---

# 17. V2 — Parallelize Independent Work

Some reasoning checks can be performed independently.

Conceptually:

\`\`\`text
             Reasoning Candidates
                    |
             +------+------+
             |             |
             v             v
        Reflection   Contradiction Check
             |             |
             +------+------+
                    |
                    v
                 Scoring
\`\`\`

If independent operations are executed concurrently, their wall-clock contribution can approach the slower operation rather than the sum of both.

**Reason:** reduce end-to-end latency.

The current code should not be described as fully parallel merely because the SRLM documentation/comment mentions parallelism. This diagram describes the V2 optimization direction.

---

# 18. V2 — Targeted Caching

Caching should be applied to expensive, repeatable work rather than added everywhere.

Potential candidates include:

### Embedding cache

\`\`\`text
Text
 |
 +--> Cache hit -> existing embedding
 |
 +--> Cache miss -> generate embedding -> cache
\`\`\`

### Retrieval cache

For appropriate repeated queries, retrieved evidence can potentially be cached using a key that includes relevant document/policy version information.

A cache must be invalidated or versioned when its underlying source changes.

**Reason:** avoid repeating expensive computation while preventing stale answers.

---

# 19. V2 — Streaming and Perceived Latency

Total response time and perceived response time are different.

For an LLM response:

\`\`\`text
Request
   |
   v
Time To First Token (TTFT)
   |
   v
Tokens stream
   |
   v
Complete answer
\`\`\`

Streaming can allow the user to see the response beginning while the complete answer is still being generated.

**Reason:** improve perceived responsiveness even when total computation cannot be eliminated.

---

# 20. V2 — Rate Limiting and Backpressure

Expensive AI requests should not be allowed to grow without bound.

Conceptually:

\`\`\`text
Users
  |
  v
Rate Limiting / Admission Control
  |
  v
Backend
  |
  v
Bounded AI workload
\`\`\`

For document processing:

\`\`\`text
Uploads
   |
   v
RabbitMQ
   |
   v
Bounded worker concurrency
\`\`\`

**Reason:** protect the application, database, vector store and external AI services during traffic spikes.

---

# 21. V2 — Observability

To improve latency, first measure it.

A request should be traceable across stages:

\`\`\`text
Trace ID: abc123

Agent
 └── Intent Detection

SRLM
 ├── Retrieval
 ├── Reranking
 ├── Reasoning
 ├── Reflection
 ├── Scoring
 ├── Synthesis
 └── Guardrails
\`\`\`

Important measurements:

- request throughput
- error rate
- p50 latency
- p95 latency
- p99 latency
- LLM latency
- retrieval latency
- token usage
- database latency
- queue depth
- worker processing time

### Why p95/p99?

Average latency can hide slow requests.

\`\`\`text
p50 -> typical request
p95 -> slower tail
p99 -> extreme/common tail behavior
\`\`\`

This gives a better picture of user experience under load.

---

# 22. V2 — Load Testing

Do not claim a capacity number without measuring it.

A proper benchmark should vary:

\`\`\`text
Concurrency
   |
   +--> 10
   +--> 50
   +--> 100
   +--> ...
\`\`\`

and record:

\`\`\`text
RPS
p50
p95
p99
error rate
CPU
memory
DB connections
queue depth
LLM latency
\`\`\`

The benchmark should use realistic query mixes rather than only a single easy query.

---

# 23. V1 vs V2

| Area | V1 | V2 |
|---|---|---|
| API | Functional Spring Boot backend | Horizontally scalable stateless instances |
| Ingestion | Async RabbitMQ processing | Independently scalable workers |
| Retrieval | Hybrid retrieval + reranking | Indexed/tuned retrieval at larger scale |
| Reasoning | Full SRLM pipeline where required | Adaptive reasoning depth |
| Expensive stages | Pipeline-driven | Parallelize independent work |
| Caching | Not a core V1 dependency | Targeted caching of reusable computation |
| Database | PostgreSQL/PGVector | Pooling, indexes and query tuning |
| UX latency | End-to-end response | TTFT + streaming where appropriate |
| Protection | Basic application flow | Rate limiting + bounded concurrency/backpressure |
| Observability | Processing time/debug information | Distributed traces + latency percentiles |
| Capacity | Functional | Load-tested and measured |

---

# 24. V2 End-to-End Architecture

\`\`\`text
                              USERS
                                |
                                v
                         Load Balancer
                                |
              +-----------------+-----------------+
              |                 |                 |
              v                 v                 v
         Backend 1         Backend 2         Backend 3
              |                 |                 |
              +-----------------+-----------------+
                                |
                    +-----------+-----------+
                    |                       |
                    v                       v
               Query Path             Upload Path
                    |                       |
                    v                       v
              Agent / SRLM              RabbitMQ
                    |                       |
                    |                +------+------+
                    |                |             |
                    |                v             v
                    |             Worker 1      Worker 2
                    |                |             |
                    |                +------+------+
                    |                       |
                    |                       v
                    |              Extraction / Chunking
                    |                       |
                    |                       v
                    |                  Embeddings
                    |                       |
                    +-----------+-----------+
                                |
                                v
                       PostgreSQL + PGVector
                                |
                                v
                            MongoDB
                                |
                                v
                         External LLM/AI
                                |
                                v
                            Response

        +------------------------------------------------+
        | Observability: traces, metrics, p50/p95/p99   |
        +------------------------------------------------+
\`\`\`

---

# 25. Interview Summary

### V1

> "MediSureAI uses an Agent layer to classify and route queries, while SRLM provides deeper evidence-grounded reasoning. For policy questions, SRLM retrieves and validates relevant document chunks, reranks them, generates multiple reasoning candidates, reflects on them, checks contradictions, scores them, synthesizes the surviving candidates, and applies evidence-aware guardrails and citations. For patient-specific treatment queries, the Agent first retrieves patient context through the patient-data tool and passes that context into the SRLM treatment path."

### V2

> "For scale, I'd keep the query-serving layer stateless and horizontally scale it behind a load balancer, while scaling document-processing workers independently through RabbitMQ. For latency, I'd trace each stage of the Agent and SRLM pipeline, identify the actual bottleneck, parallelize independent work, use targeted caching, avoid full reasoning for simple queries through adaptive reasoning depth, and use streaming to improve time-to-first-token. I'd protect shared dependencies with bounded connection pools, rate limiting and backpressure, and validate the design through load tests using p50, p95 and p99 rather than making unmeasured capacity claims."

---

# 26. Core Mental Model

\`\`\`text
V1
                    MAKE IT WORK
                         |
                         v
              Agent + RAG + SRLM
                         |
                         v
                  Evidence-grounded
                     answers


V2
                   MAKE IT SCALE
                         |
             +-----------+-----------+
             |                       |
             v                       v
          SCALE                    LATENCY
             |                       |
      Stateless API          Measure every stage
      Async workers           Reduce unnecessary work
      DB protection           Parallelize
      Vector tuning           Cache
      Backpressure            Stream
             |                       |
             +-----------+-----------+
                         |
                         v
                    Load Test
\`\`\`

The main rule for both versions is:

> **Do not add a component just because it is popular. Add it when it solves a specific bottleneck in MediSureAI.**
