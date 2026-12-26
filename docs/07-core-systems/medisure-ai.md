# MediSureAI - V1 and V2 System Design

[Module index](README.md) · [Handbook](../../README.md)

## Start here — problem, contracts, data and scale

### 1. Reading guide

- Two paths: document ingestion turns authorized policy documents into searchable evidence; query processing retrieves relevant evidence and produces a grounded response.
- The agent selects tools/routing; SRLM reasons over retrieved context. RAG means retrieval-augmented generation: find evidence before generating an answer.
- An embedding is a numeric representation for similarity search; a vector index accelerates nearest-neighbor retrieval; a chunk is a segment of extracted document text.
- Preserve the distinction between implemented V1 and V2 design directions. Scalability exercises below are hypothetical, not claimed benchmarks.

### 2. Existing API boundary preview

| Actual V1 path documented below | Role |
|---|---|
| POST /api/chat/ask | Legacy/simple RAG path |
| POST /api/query | Agent orchestration and routing |
| POST /api/srlm | Direct SRLM reasoning path |
| Document upload/processing | Store metadata, queue extraction/chunking/embedding (specific route not asserted here) |

- In a logical query contract, authorized query text/context produces answer, evidence references and appropriate uncertainty/status. This describes the boundary, not a new claim about exact DTO field names.
- Logical data entities: document metadata and state, extracted content, document/chunk IDs, embedding/vector records, authorized query/session context. The detailed persistence implementation and actual pathways remain below.

### 3. Capacity exercise

- Assume 10k queries/day and 1k document ingestions/day, then ~0.116 queries/s average plus separate ingest work; apply peak factor and measure model inference/token/provider limits, not just HTTP QPS.
- If each document yields 100 chunks, 100k embeddings/day. An illustrative 768-dimensional float32 vector is 3,072 bytes, so raw vectors alone are ~307 MB/day per index copy (before text, metadata, HNSW overhead and replication). Actual dimensions and workload depend on the deployed embedding model.
- Asynchronous ingest protects interactive query latency; document access controls, evidence validity and privacy must remain enforced.

---

## Original design and detailed working

The earlier architecture and design notes follow. Read the core flow before moving to the production engineering appendix.

MediSureAI is a Spring Boot + React healthcare insurance system that combines document-grounded retrieval, agent-based routing, and an SRLM reasoning pipeline.

This document separates:

- V1: the architecture and workflows implemented in the project.
- V2: the scaling and latency evolution we designed on top of V1.

The most important distinction is:

    Agent = decides what the query is and what information/tools are needed.
    SRLM  = reasons over the relevant evidence/context.

V2 items in this document are design directions. They must not be presented as already implemented in V1.

---

# 1. V1 - System Architecture

## 1.1 High-level architecture

    +----------------------+
    |       React UI       |
    +----------+-----------+
               |
               | HTTP
               v
    +----------------------+
    |    Spring Boot API   |
    +----------+-----------+
               |
               v
    +----------------------+
    | AgentOrchestrator    |
    +----+-------------+---+
         |             |
         |             |
         v             v
    Patient Data    Task Planning
       Tool              |
         |               v
         |          Tool Selection
         |               |
         +-------+-------+
                 |
                 v
            Context / Tools
                 |
        +--------+--------+
        |                 |
        v                 v
   Normal Agent      SRLM Orchestrator
      Path          (when routed to SRLM)
        |                 |
        |                 v
        |          Retrieval / Reasoning
        |                 |
        +--------+--------+
                 |
                 v
             LLM / Safety
                 |
                 v
            QueryResponse
                 |
                 v
              React UI


Document ingestion is a separate asynchronous path:

    React / Client
         |
         v
    Document Upload
         |
         v
    Store document metadata
         |
         v
    RabbitMQ
         |
         v
    Async document processing
         |
         +--> Apache Tika
         |
         +--> Chunking
         |
         +--> MongoDB document content
         |
         +--> Embedding / vector indexing
         |
         v
      PGVector
         |
         v
    Searchable evidence

The two important runtime paths are therefore:

1. Interactive query path: React -> Spring Boot -> Agent -> tools/SRLM -> answer.
2. Document ingestion path: upload -> RabbitMQ -> extraction/chunking/indexing -> searchable evidence.

---

# 2. V1 - Actual API Entry Points

The repository has three relevant controller paths.

## 2.1 Legacy chat path

    POST /api/chat/ask
          |
          v
      ChatController
          |
          v
       RAGService
          |
          v
    Simple RAG response

This is the older/simple retrieval path.

## 2.2 Agent path

    POST /api/query
          |
          v
    QueryController
          |
          v
    AgentOrchestrator
          |
          +--> normal agent path
          |
          +--> SRLM treatment path
          |
          v
      QueryResponse

## 2.3 Direct SRLM path

    POST /api/srlm
          |
          v
    SRLMQueryController
          |
          v
    SRLMOrchestrator
          |
          v
    SRLMResponse

- The React client also exposes the SRLM endpoint through its query helper.
- The patient chat flow calls the patient chat API, while the general chat interface uses the SRLM query helper.

---

# 3. V1 - Document Ingestion Workflow

The purpose of ingestion is to turn uploaded policy documents into searchable evidence.

## 3.1 Exact workflow

    Document Upload
          |
          v
    Validate client MIME type
          |
          v
    Store uploaded file
          |
          v
    Create Document metadata
    status = UPLOADED
          |
          v
    After transaction commit
          |
          v
    Publish document ID to RabbitMQ
          |
          v
    Async document processor
          |
          v
    Apache Tika
    text extraction
          |
          v
    Store extracted document content
          |
          v
    ChunkingService
          |
          v
    Save chunks
          |
          +----------------------+
          |                      |
          v                      v
    Embedding generation     Chunk metadata
          |                      |
          v                      |
    Vector representation         |
          |                      |
          +----------+-----------+
                     |
                     v
                  PGVector
                     |
                     v
             Document searchable
                     |
                     v
             Document COMPLETED

- The exact persistence/indexing implementation has separate services for document content, chunks, embeddings, and vector-store operations.
- The important system-design point is that the upload request does not perform all expensive processing synchronously.

## 3.2 Why RabbitMQ is used

Without asynchronous processing:

    Upload request
         |
         +--> Tika
         +--> Chunk
         +--> Embed
         +--> Store vectors
         |
         v
    Response only after all work

With RabbitMQ:

    Upload request
         |
         v
    Persist metadata
         |
         v
    Publish document ID
         |
         v
    Return / continue
         |
         v
    Worker performs expensive processing

This isolates interactive API traffic from document-processing workload.

---

# 4. V1 - Chunking Strategy

The current ChunkingService is not token-based semantic chunking.

It uses:

- maximum character size
- configurable character overlap
- sentence/newline boundary snapping

Conceptually:

    Extracted text
         |
         v
    Maximum character window
         |
         v
    Try to move the end backward
    to a period or newline
         |
         v
    Save chunk
         |
         v
    Move start forward while
    retaining configured overlap
         |
         v
    Next chunk

Example:

    +---------------------------+
    | Chunk 1                   |
    |                           |
    +---------------------------+
                     overlap
                         +---------------------------+
                         | Chunk 2                   |
                         |                           |
                         +---------------------------+

The overlap reduces the chance that information near a chunk boundary is completely separated.

- For a future document-quality improvement, structure-aware clause/table chunking could be considered.
- That is not part of the current V1 implementation.

---

# 5. V1 - AgentOrchestrator Workflow

The AgentOrchestrator is the central routing layer.

Its main dependencies include:

- IntentDetectionService
- TaskPlanningService
- ToolOrchestrator
- LLMService
- PromptTemplateService
- ConfidenceCalibrationService
- GuardrailService
- SessionMemoryService
- SRLMOrchestrator
- DrugKnowledgeService
- MedicalResponseSafetyService

## 5.1 Exact high-level flow

    User Query
        |
        v
    AgentOrchestrator
        |
        v
    Intent Detection
        |
        +-------------------------------+
        |                               |
        v                               v
    Treatment / Medical             Other intents
    interpretation
        |                               |
        v                               v
    SRLM treatment path          Task Planning
                                        |
                                        v
                                  Tool selection
                                        |
                                        v
                                  Execute tools
                                        |
                                        v
                                Combine context
                                        |
                         +--------------+--------------+
                         |                             |
                         v                             v
                   No useful context             Useful context
                         |                             |
                         v                             v
                  No-context response             LLM answer
                                                       |
                                                       v
                                                   Guardrails
                                                       |
                                                       v
                                                   Memory
                                                       |
                                                       v
                                                  QueryResponse

The current implementation explicitly routes:

- TREATMENT_EXPLANATION
- MEDICAL_INTERPRETATION

to the SRLM treatment path.

---

# 6. V1 - Intent Detection

IntentDetectionService uses an LLM-based classifier to classify the query.

Important intents include:

- TREATMENT_EXPLANATION
- MEDICAL_INTERPRETATION
- COVERAGE_QUESTION
- POLICY_DETAILS
- CLAIM_STATUS
- BILLING_INQUIRY
- GENERAL_INFO

Examples:

    "Explain the medicines my doctor prescribed."
              |
              v
    TREATMENT_EXPLANATION

    "Does my insurance cover hospitalization?"
              |
              v
    COVERAGE_QUESTION

    "What does my policy say about room rent?"
              |
              v
    POLICY_DETAILS

If intent detection fails, the current service falls back to GENERAL_INFO with a lower confidence value.

---

# 7. V1 - Patient Treatment Workflow

This is one of the most important flows to explain in an interview.

Example:

    "Explain my treatment plan and the medicines I was prescribed."

## 7.1 Exact workflow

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
    PATIENT_DATA tool
        |
        v
    Patient context
        |
        +--> Extract mentioned drugs
        |
        +--> Retrieve verified drug knowledge
        |
        v
    Enriched patient context
        |
        v
    SRLM processTreatmentQuery()
        |
        v
    Treatment reasoning paths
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
    Medical safety checks
        |
        v
    Confidence mapping
        |
        v
    QueryResponse
        |
        v
    React UI

Important implementation detail:

The treatment path receives patient context directly. It does not run the normal hybrid policy-vector retrieval pipeline.

That distinction is important:

    Patient treatment query
          |
          v
    PATIENT_DATA
          |
          v
    Patient context
          |
          v
    SRLM treatment reasoning

rather than:

    Patient treatment query
          |
          v
    Policy vector search
          |
          v
    Policy chunks

---

# 8. V1 - Normal Agent Tool Routing

For non-treatment queries, AgentOrchestrator uses task planning and tool selection.

The current tool mapping includes:

    BILLING_INQUIRY
          |
          +--> PATIENT_DATA
          +--> VECTOR_SEARCH

    COVERAGE_QUESTION
          |
          +--> PATIENT_DATA
          +--> VECTOR_SEARCH

    POLICY_DETAILS
          |
          +--> VECTOR_SEARCH

The medical interpretation intent is intercepted earlier and sent through the SRLM treatment path.

The exact tool set can also be influenced by TaskPlanningService for default cases.

---

# 9. V1 - Coverage Question Workflow

Example:

    "Does my insurance cover hospitalization?"

The conceptual runtime flow is:

    User Query
        |
        v
    AgentOrchestrator
        |
        v
    Intent Detection
        |
        v
    COVERAGE_QUESTION
        |
        v
    Task / Tool Selection
        |
        +-------------------+
        |                   |
        v                   v
    PATIENT_DATA       VECTOR_SEARCH
        |                   |
        +---------+---------+
                  |
                  v
          Combined Context
                  |
                  v
          Confidence Check
                  |
                  v
          LLM Answer Prompt
                  |
                  v
             Guardrails
                  |
                  v
              Memory
                  |
                  v
              Response

This is different from the direct SRLM endpoint.

---

# 10. V1 - Policy Details Workflow

Example:

    "What does my policy say about room-rent limits?"

The Agent can route this to vector search:

    User Query
        |
        v
    Intent Detection
        |
        v
    POLICY_DETAILS
        |
        v
    VECTOR_SEARCH
        |
        v
    Policy context
        |
        v
    Answer generation
        |
        v
    Guardrails
        |
        v
    Response

For deeper evidence-grounded reasoning, the direct SRLM path can be used.

---

# 11. V1 - SRLM Architecture

SRLM is the deeper evidence-grounded reasoning engine.

The direct SRLM pipeline is:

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
      +---- insufficient ----> Query refinement
      |                              |
      |                              v
      |                        Retry retrieval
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
    Candidate Scoring
      |
      +---- rejected candidates removed
      |
      v
    Synthesis
      |
      v
    Evidence-aware Guardrail
      |
      +---- retry required ----> Retry within configured limit
      |
      v
    Citation Extraction
      |
      v
    Constraint Reasoning
      |
      v
    Financial Calculation Validation
      |
      v
    Structured Answer Assembly
      |
      v
    Session Memory
      |
      v
    SRLMResponse

Current SRLM configuration:

    default top K = 8
    retry top K   = 14
    max attempts  = 2

These values are configuration values, not performance benchmarks.

---

# 12. V1 - Retrieval Pipeline

The current HybridRetrievalService combines vector and keyword signals.

    User Query
        |
        +------------------------+
        |                        |
        v                        v
    Vector retrieval       Keyword matching
        |                        |
        |                        |
        +-----------+------------+
                    |
                    v
              Hybrid score
                    |
                    v
              Candidate chunks
                    |
                    v
             Validation
                    |
                    v
              Reranking
                    |
                    v
          Evidence for SRLM

The configured weighting is:

    embedding/vector signal = 0.70
    keyword signal           = 0.30

The implementation also handles available vector-store metadata such as distance, score, or similarity.

If a distance is supplied, the current implementation converts cosine distance using:

    similarity = 1 - distance / 2

- When an explicit similarity signal is unavailable, the service can fall back to a rank-decayed score.
- That fallback should not be described as actual cosine similarity.

---

# 13. V1 - Retrieval Validation and Retry

Retrieval is not automatically trusted.

The pipeline first validates whether the retrieved context is sufficient.

    Query
      |
      v
    Retrieve top K
      |
      v
    Validate context
      |
      +---- valid ----> Continue
      |
      +---- invalid
              |
              v
        Refine query
              |
              v
        Increase top K
              |
              v
        Retrieve again
              |
              v
        Validate again

The retry logic can also add missing entities or policy-coverage cues to the refined query.

The configured retry increases the candidate set from top K = 8 to top K = 14.

---

# 14. V1 - Retrieval Reranking

The current RetrievalRerankerService is deterministic and rule-based.

It is not a neural cross-encoder.

It considers signals such as:

- direct query/group matches
- coverage cues
- exclusion cues
- content length
- short-content penalty

It then clamps the score and sorts candidates.

    Retrieved candidates
            |
            v
      Rule-based reranker
            |
            v
      Ordered candidates
            |
            v
       SRLM reasoning

This distinction matters in an interview:

    Current V1 = deterministic reranking
    Future option = learned/neural reranker if evidence shows it is needed

---

# 15. V1 - Reasoning Pipeline

After retrieval and reranking:

    Evidence
       |
       v
    Multiple reasoning paths
       |
       +--> Candidate A
       +--> Candidate B
       +--> Candidate C
       |
       v
    Reflection
       |
       v
    Contradiction detection
       |
       v
    Candidate scoring
       |
       +--> weak/rejected candidates removed
       |
       v
    Synthesis
       |
       v
    One final answer candidate

## 15.1 Multiple reasoning paths

The system creates more than one candidate interpretation.

Purpose:

- avoid relying on one generated conclusion
- give later evaluation stages multiple candidates to inspect

## 15.2 Reflection

Reflection critiques the generated candidates for issues such as:

- missing evidence
- unsupported conclusions
- weak reasoning

## 15.3 Contradiction detection

Insurance policies can contain:

- exclusions
- limits
- exceptions
- conditions
- clauses that modify other clauses

Contradiction detection checks the candidate reasoning against retrieved evidence for conflicts.

Important implementation detail:

- The current SRLM code executes reflection and contradiction detection sequentially.
- A comment may describe them as parallel, but the current runtime code should not be presented as parallel execution.

## 15.4 Scoring

The scoring stage evaluates the candidates using the reasoning, reflection, and contradiction information available to the pipeline.

Rejected candidates are removed before synthesis.

## 15.5 Synthesis

Surviving candidates are combined into a single structured answer.

---

# 16. V1 - Guardrails and Safety

There are two related safety responsibilities.

## 16.1 Evidence-aware guardrails

The SRLM path checks the synthesized answer against retrieved evidence.

    Synthesized answer
           |
           v
    Evidence guardrail
           |
           +---- acceptable ----> Continue
           |
           +---- retry needed --> Retry reasoning/retrieval
           |
           +---- blocked -------> Safe blocked response

## 16.2 Medical safety for treatment flow

The Agent treatment path performs additional medical safety handling.

The current flow includes:

- prescribing-directive redirection
- pharmacological claim validation/sanitization
- confidence mapping from SRLM score to HIGH/MEDIUM/LOW

The system is therefore not simply:

    LLM -> answer

It is:

    LLM/reasoning
         |
         v
    evidence checks
         |
         v
    medical safety checks
         |
         v
    response

---

# 17. V1 - Citations and Structured Answer

After synthesis and guardrails:

    Evidence
       |
       v
    Citation extraction
       |
       v
    Constraint reasoning
       |
       v
    Financial calculation validation
       |
       v
    Structured answer assembly
       |
       v
    Response

The goal is to keep the answer traceable to retrieved evidence and structured enough for the frontend to display fields such as:

- answer
- confidence
- intent
- processing time
- citations/evidence where available

---

# 18. V1 - Session Memory

The current query paths use SessionMemoryService.

Conceptually:

    Request
      |
      v
    Process query
      |
      v
    Generate response
      |
      v
    Store relevant session memory
      |
      v
    Future query can use session context

- This is part of the application-level conversation flow.
- It should not be confused with the vector database, which stores document evidence.

---

# 19. V1 - Legacy RAG Path

The repository also contains an older RAGService.

Conceptually:

    Query
      |
      v
    Retrieve context
      |
      v
    LLM
      |
      v
    Answer

The architectural evolution is:

    Simple RAG
        |
        v
    Agent routing
        |
        v
    SRLM evidence-grounded reasoning

The legacy RAGService should not be presented as the main V1 reasoning architecture when discussing the newer Agent/SRLM flow.

---

# 20. V1 - Complete Policy Query Workflow

For a policy/evidence question handled through SRLM, the complete pipeline is:

    User
      |
      v
    React UI
      |
      v
    POST /api/srlm
      |
      v
    SRLMQueryController
      |
      v
    SRLMOrchestrator
      |
      v
    Intent Detection
      |
      v
    Hybrid Retrieval
      |
      +--> optional document filter
      |
      v
    Context Validation
      |
      +--> refine + retry if insufficient
      |
      v
    Reranking
      |
      v
    Policy Clause Classification
      |
      v
    Generate Multiple Reasoning Paths
      |
      v
    Reflection
      |
      v
    Contradiction Detection
      |
      v
    Scoring
      |
      v
    Remove rejected paths
      |
      v
    Synthesis
      |
      v
    Evidence-aware Guardrail
      |
      +--> retry if required
      |
      v
    Citation Extraction
      |
      v
    Constraint / Financial Validation
      |
      v
    Structured Answer Assembly
      |
      v
    Session Memory
      |
      v
    SRLMResponse
      |
      v
    React UI

This is the core V1 workflow to remember for interviews.

---

# 21. V2 - Design Goal

V2 is not "add more technologies."

The goal is:

    V1:
    Make the system work correctly.

    V2:
    Make the system handle more traffic,
    control latency, and remain observable.

The six main areas are:

1. Horizontal scaling
2. Independent async worker scaling
3. Database/vector-store protection
4. Latency optimization
5. Targeted caching and streaming
6. Observability and load testing

---

# 22. V2 - Stateless Query Layer

The query-serving Spring Boot layer should be stateless so requests can be distributed across multiple instances.

    Users
      |
      v
    Load Balancer
      |
      +----------------+----------------+
      |                |                |
      v                v                v
    API 1            API 2            API 3
      |                |                |
      +----------------+----------------+
                       |
                       v
              Shared dependencies

Shared state remains outside individual API instances:

- PostgreSQL
- PGVector
- MongoDB
- RabbitMQ
- Redis if introduced
- external LLM/AI services

This allows instances to be added or removed without moving user state between JVMs.

---

# 23. V2 - Independent Document Workers

Query traffic and document ingestion have different workload characteristics.

The V2 design keeps RabbitMQ between upload requests and document workers.

    Upload API
        |
        v
    RabbitMQ
        |
        +--------> Worker 1
        |
        +--------> Worker 2
        |
        +--------> Worker 3
        |
        v
    Extraction
        |
        v
    Chunking
        |
        v
    Embeddings
        |
        v
    Vector storage

If document uploads increase, worker count can increase independently from query-serving API instances.

This prevents a document-processing spike from consuming all resources needed for interactive queries.

---

# 24. V2 - Database Protection

Horizontal API scaling increases pressure on shared databases.

The V2 principles are:

- bounded DB connection pools
- indexes based on real query patterns
- query-plan analysis
- avoid unbounded concurrent database work
- tune vector retrieval/indexing for corpus size

The important relationship is:

    More API instances
          |
          v
    More concurrent requests
          |
          v
    More DB demand
          |
          v
    Protect shared DB resources

Do not simply keep increasing the connection pool.

A large pool can create a connection storm and move the bottleneck from the application to the database.

---

# 25. V2 - Vector Retrieval Scaling

The current V1 retrieval pipeline is:

    Query
      |
      v
    Vector search + keyword signal
      |
      v
    Candidate chunks
      |
      v
    Rule-based reranking

For a larger corpus, the V2 direction is:

    Query
      |
      v
    Query embedding
      |
      v
    Indexed / approximate vector search
      |
      v
    Small candidate set
      |
      v
    Application reranking
      |
      v
    SRLM

The important scaling idea is to avoid expensive processing over the entire corpus.

Do not claim a specific vector index or capacity number unless it has actually been configured and benchmarked.

---

# 26. V2 - Latency Decomposition

Do not treat "SRLM takes X seconds" as one undifferentiated number.

Break the request into stages:

    Total latency
        |
        +--> API/network
        +--> Intent detection
        +--> Query embedding
        +--> Retrieval
        +--> Validation
        +--> Reranking
        +--> Reasoning
        +--> Reflection
        +--> Contradiction checks
        +--> Scoring
        +--> Synthesis
        +--> Guardrails
        +--> Response serialization

Measure each stage.

Example only:

    Intent detection       300 ms
    Retrieval               80 ms
    Reranking               20 ms
    Reasoning             1700 ms
    Reflection             900 ms
    Scoring                 30 ms
    Synthesis              900 ms
    Guardrail              400 ms
    Other                  670 ms
    -----------------------------
    Total                 5000 ms

The numbers above are illustrative and are not MediSureAI benchmark results.

The engineering question is:

    Which stage is consuming the latency budget?

---

# 27. V2 - Adaptive Reasoning Depth

Not every query needs the full SRLM pipeline.

Conceptually:

                         Query
                           |
                           v
                  Complexity / risk
                      assessment
                    /             \
                   /               \
                  v                 v
             Simple query     Complex/high-risk
                  |                 |
                  v                 v
          Lightweight path       Full SRLM

Example:

    "What is my policy number?"

does not need the same reasoning depth as:

    "Does this treatment qualify under my policy
     given these exclusions and conditions?"

The V2 goal is to avoid expensive reasoning when it does not improve the answer.

This is a design direction, not a V1 feature claim.

---

# 28. V2 - Parallel Independent Work

Some reasoning stages can potentially run concurrently if they do not depend on each other's output.

For example:

    Reasoning candidates
           |
           +----------------------+
           |                      |
           v                      v
       Reflection          Contradiction check
           |                      |
           +----------+-----------+
                      |
                      v
                   Scoring

If both operations are independent, parallel execution can reduce wall-clock latency.

Important:

The current V1 implementation should not be described as doing this. V2 is where this optimization belongs.

---

# 29. V2 - Targeted Caching

Caching should target expensive and repeatable work.

## 29.1 Embedding cache

    Text
      |
      v
    Cache lookup
      |
      +---- hit ----> Existing embedding
      |
      +---- miss ---> Generate embedding
                          |
                          v
                        Cache

## 29.2 Retrieval cache

For suitable repeated queries:

    Query + relevant policy/document version
                 |
                 v
             Cache lookup
                 |
          +------+------+
          |             |
         hit           miss
          |             |
          v             v
    Cached evidence   Retrieval
                          |
                          v
                       Cache

Cache keys should include relevant document/policy version information so old evidence is not reused after the source changes.

Do not cache every answer blindly. Medical and insurance data can become stale or user-specific.

---

# 30. V2 - Streaming

Total response time and perceived response time are different.

    Request
       |
       v
    Model generation
       |
       v
    Time To First Token
       |
       v
    Stream tokens
       |
       v
    Complete response

Streaming can improve perceived responsiveness even when total model computation remains similar.

This is a UX/latency optimization, not a replacement for fixing the actual slow stage.

---

# 31. V2 - Rate Limiting and Backpressure

AI requests are expensive and shared dependencies have finite capacity.

Query path:

    Users
      |
      v
    Rate limiting
      |
      v
    Admission control
      |
      v
    Backend
      |
      v
    Bounded AI workload
      |
      v
    Shared dependencies

Document path:

    Uploads
      |
      v
    RabbitMQ
      |
      v
    Bounded worker concurrency
      |
      v
    Extraction / embeddings / storage

The purpose is to prevent traffic spikes from overwhelming:

- Spring Boot instances
- PostgreSQL
- PGVector
- MongoDB
- RabbitMQ consumers
- external AI services

---

# 32. V2 - Observability

Latency optimization starts with measurement.

A distributed trace should conceptually show:

    Trace ID
      |
      +--> Agent
      |      |
      |      +--> Intent Detection
      |
      +--> SRLM
             |
             +--> Retrieval
             +--> Validation
             +--> Reranking
             +--> Reasoning
             +--> Reflection
             +--> Scoring
             +--> Synthesis
             +--> Guardrails

Important metrics:

- request throughput / RPS
- error rate
- p50 latency
- p95 latency
- p99 latency
- intent detection latency
- retrieval latency
- LLM latency
- token usage
- database latency
- queue depth
- worker processing time
- CPU and memory usage
- DB connection pool usage

Why p95 and p99 matter:

    p50 = typical request
    p95 = slow tail
    p99 = extreme tail

Average latency can hide the requests that users experience as very slow.

---

# 33. V2 - Load Testing

Do not claim:

    "MediSureAI can handle 10,000 requests/sec"

unless it has actually been measured.

Instead, load test the system.

    Increase concurrency
          |
          +--> 10
          +--> 50
          +--> 100
          +--> 200
          +--> ...
          |
          v
    Record:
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

Use a realistic query mix:

- simple policy lookup
- coverage question
- patient treatment question
- complex policy reasoning
- document upload workload

This makes the capacity result meaningful.

---

# 34. V2 - End-to-End Architecture

The V2 target architecture is:

    +----------------------+
    |        Users         |
    +----------+-----------+
               |
               v
    +----------------------+
    |    Load Balancer     |
    +----------+-----------+
               |
       +-------+-------+-------+
       |               |       |
       v               v       v
    API 1            API 2   API 3
       |               |       |
       +-------+-------+-------+
               |
       +-------+----------------------+
       |                              |
       v                              v
    Query Path                    Upload Path
       |                              |
       v                              v
    Agent / SRLM                  RabbitMQ
       |                              |
       |                    +---------+---------+
       |                    |                   |
       |                    v                   v
       |                 Worker 1            Worker 2
       |                    |                   |
       |                    +---------+---------+
       |                              |
       |                              v
       |                     Tika / Chunking
       |                              |
       |                              v
       |                         Embeddings
       |                              |
       +----------------------+-------+
                              |
                              v
                    +----------------------+
                    | PostgreSQL + PGVector|
                    +----------------------+
                              |
                    +---------+---------+
                    |                   |
                    v                   v
                 MongoDB          External LLM/AI

    +--------------------------------------------------+
    | Observability: traces, metrics, logs, p50/p95/p99|
    +--------------------------------------------------+

The V2 design adds scale and protection around the V1 core rather than replacing the Agent/SRLM architecture.

---

# 35. V1 vs V2

| Area | V1 | V2 |
|---|---|---|
| Query API | Spring Boot backend | Stateless horizontally scaled instances |
| Routing | AgentOrchestrator | Same routing, optimized for scale |
| Treatment | Patient data -> SRLM treatment path | Same flow with controlled resource usage |
| Policy reasoning | SRLM pipeline | Same pipeline with latency optimization |
| Ingestion | RabbitMQ async workers | Independently scalable workers |
| Retrieval | Hybrid retrieval + rule-based reranking | Indexed/tuned retrieval at larger scale |
| Database | PostgreSQL / PGVector / MongoDB | Pooling, indexes, query tuning |
| Reasoning depth | Fixed flow where SRLM is used | Adaptive depth for suitable queries |
| Parallelism | Sequential current implementation | Parallelize independent stages |
| Cache | Not a core dependency | Targeted caching where safe |
| Response UX | Normal response | Streaming / TTFT optimization |
| Protection | Application flow | Rate limiting, bounded concurrency, backpressure |
| Observability | Existing processing information | Distributed traces and latency percentiles |
| Capacity | Functional | Measured through load testing |

---

# 36. What Is Actually V1 vs V2?

This section is intentionally explicit so there is no interview ambiguity.

## Implemented / present in V1

- React frontend
- Spring Boot backend
- AgentOrchestrator
- LLM-based intent detection
- task planning
- tool orchestration
- patient data retrieval
- hybrid retrieval
- vector search
- keyword relevance signal
- context validation and retry
- deterministic reranking
- policy clause classification
- multiple reasoning paths
- reflection
- contradiction detection
- candidate scoring
- synthesis
- evidence-aware guardrails
- citation extraction
- constraint reasoning
- financial calculation validation
- structured answer assembly
- session memory
- RabbitMQ document-processing workflow
- Apache Tika extraction
- character-based chunking with overlap and boundary snapping
- MongoDB document/content storage
- PGVector-backed retrieval
- medical safety checks for treatment responses
- legacy RAGService path

## V2 design directions

- multiple stateless API instances behind a load balancer
- independently scaled document workers
- bounded and tuned database access
- vector indexing/retrieval optimization for larger scale
- latency decomposition and tracing
- adaptive reasoning depth
- parallel execution of independent reasoning stages
- targeted Redis or equivalent caching where justified
- streaming responses
- rate limiting
- backpressure
- distributed tracing
- p50/p95/p99 monitoring
- realistic load testing

---

# 37. Interview Explanation - V1

A clean answer is:

> "MediSureAI has two important layers in the query path. The Agent layer understands the intent and decides what information or tools are needed. The SRLM layer is used when deeper evidence-grounded reasoning is required. For a policy question, SRLM retrieves relevant document chunks using hybrid retrieval, validates the context, reranks the candidates, generates multiple reasoning paths, reflects on them, checks contradictions, scores the candidates, synthesizes the survivors, and applies evidence-aware guardrails and citations. For a patient-specific treatment question, the Agent first retrieves patient context through the patient-data tool and passes that context into the SRLM treatment path."

---

# 38. Interview Explanation - V2

A clean answer is:

> "For V2, I would keep the query-serving layer stateless and horizontally scale it behind a load balancer. Document processing can scale independently through RabbitMQ workers because ingestion and interactive queries have different workloads. For latency, I would trace every stage of the Agent and SRLM pipeline, identify the real bottleneck, parallelize independent work, use targeted caching where safe, avoid full reasoning for simple queries through adaptive reasoning depth, and use streaming to improve time-to-first-token. I would protect shared dependencies with bounded connection pools, rate limiting and backpressure, and validate the design using realistic load tests and p50, p95 and p99 latency rather than guessing capacity."

---

# 39. Core Mental Model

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
             +--------+--------+
             |                 |
             v                 v
           SCALE            LATENCY
             |                 |
      Stateless API      Measure every stage
      Async workers      Reduce unnecessary work
      DB protection      Parallelize
      Vector tuning      Cache
      Backpressure       Stream
             |                 |
             +--------+--------+
                      |
                      v
                  Load test

The main rule is:

> Add a component only when it solves a specific MediSureAI bottleneck.

Do not describe a V2 optimization as an existing V1 feature, and do not claim a performance number that has not been benchmarked.

---

## Part 2 — Advanced production engineering appendix: Operational hardening and RAG failure drills

### What, why and where

- The V1/V2 architecture and implementation-versus-roadmap distinction above remain unchanged.
- This appendix describes recommended resilience tests and design considerations, not extra implemented functionality.
- In healthcare-adjacent retrieval, correctness includes authorized source access, grounded evidence, clear uncertainty and auditability rather than merely returning an answer.

### Internal working and architecture

- Document ingest validates permissions, type/size and extracted text, chunks with stable document/version IDs, embeds and indexes with metadata.
- Queries enforce authorization and tenant/patient scope before retrieval, retrieve candidate chunks, validate/rerank and synthesize with citations.
- If dependency unavailable or evidence insufficient, return explicit degraded/insufficient-evidence state, not hallucinated treatment or coverage assertions.
- Index is derived; source documents and permissions authoritative.
- Async queue consumers should ACK after durable progress to allow recovery.

```mermaid
flowchart TD
 U[Authorized request] --> A[Identity and scope check]
 A --> R[Metadata + vector retrieval]
 R --> V{Relevant authorized evidence?}
 V -->|no| F[Insufficient evidence / safe fallback]
 V -->|yes| C[Validation and reranking]
 C --> S[Reasoning and synthesis]
 S --> G[Guardrails and citation verification]
 G -->|pass| O[Grounded response]
 G -->|fail| F
```

### Algorithms, design choices and worked example

**Retrieval:** exact cosine similarity scans all candidate vectors O(Nd) for N vectors dimension d; approximate HNSW navigates a multilayer proximity graph, trading memory/build cost and recall for latency. Compare recall@K against exact baseline under same filters; tune index search effort based on measured latency/recall, not guaranteed complexity. Filter by authorization as early as feasible and enforce it again before synthesis; ANN filtering can affect result count/recall, test. Chunk size/overlap balances context coherence vs retrieval noise/duplicate context; track semantic boundaries, citations and source versions. Embedding version/dimension changes need compatible separate index/reindex rather than mixing incomparable vectors. Prompt-injection defense treats retrieved text as data, not instructions, limits tools and validates outputs; no single filter guarantees security. Track per-query retrieval latency, empty result ratio, citation validity, provider errors and queue age without logging sensitive patient content.

### Production failures and recovery

| Failure | Recovery and test |
|---|---|
| Embedding service down | Persist ingest state, retry bounded and isolate queue; don't claim new document indexed before completion. |
| Vector/metadata mismatch | Reconcile document version and chunk IDs, reindex from authoritative source, prevent stale revoked documents from retrieval. |
| No relevant evidence or conflicting evidence | Explicit insufficiency/conflict, citations and review path; never fabricate supporting document. |
| Unauthorized retrieval test | Reject before synthesis, audit safe metadata, tighten source permissions and filter boundaries. |
| LLM timeout/provider outage | Deadline, breaker, bounded fallback only if policy allowed; distinguish unavailable inference from evidence result. |
| Replay ingestion | Stable document/chunk/version IDs and idempotent upserts; verify no duplicate variants or stale indexes. |

### Interview questions and answers

**Q: HNSW vs cosine?** Cosine is similarity metric; HNSW is approximate nearest-neighbor index structure that can use a compatible metric.

**Q: Why hybrid retrieval?** Lexical exact terms/codes complement semantic similarity; merge/rerank with measured quality.

**Q: Why evidence validation?** Retrieval may return irrelevant/stale/unauthorized content; grounded response requires verified source and uncertainty handling.

**Q: Why asynchronous ingest?** Parsing/embedding may be expensive and fail; durable jobs allow recovery and independent scaling.

### Related concepts and further reading

[RabbitMQ](../05-messaging/rabbitmq.md) · [Search](search-autocomplete.md) · [Observability](../08-infrastructure/observability.md) · [Idempotency](../06-reliability/idempotency.md)
