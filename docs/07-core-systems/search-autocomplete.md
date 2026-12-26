# Search Engine + Autocomplete — HLD

[Module index](README.md) · [Handbook](../../README.md)

## Start here — problem, contracts, data and scale

### 1. Requirements and boundaries

- Search products/documents by query, filters and ranking; paginate stable results.
- Suggest completions by prefix and optionally locale/context; index updates asynchronously.
- The search projection is not the source of truth for price, inventory or permissions.

### 2. API and event contracts (illustrative)

| Interface | Input | Result |
|---|---|---|
| GET /search?q=phone&limit=20 | query, filters, cursor | ranked items, nextCursor and freshness metadata |
| GET /autocomplete?prefix=pho | prefix, locale, limit | ranked matching suggestions |
| ProductUpdated event | eventId, productId, version, searchable fields | update derived document if newer |
| ProductDeleted event | eventId, productId, version | tombstone/delete projection without stale resurrection |

### 3. Logical data model

- Product(product_id PK, name, description, category, price, version, updated_at) in source DB (illustrative).
- SearchDocument(doc_id=product_id, tokenized_text, filter_fields, source_version) in derived index; inverted postings map terms to document IDs.
- Suggestion(prefix or term, suggestion, locale, popularity_score, updated_at) stored/compiled as a prefix index or other suitable structure.
- Search and autocomplete indexes may rebuild independently from source snapshots and updated events.

### 4. Capacity example

- 5M users × 10 search or suggestion calls/day = 50M/day, ~579/s average; 5× peak ~2,894/s.
- 10M documents × 2 KB logical searchable fields = ~20 GB raw input; actual index footprint includes postings, replicas and metadata.
- Autocomplete can generate requests per typed character, so debounce, cache hot prefixes, and budget request rate separately.

---

## Original design and detailed working

The earlier architecture and design notes follow. Read the core flow before moving to the production engineering appendix.

## Architecture Diagram

```mermaid
flowchart LR
    C[Client] --> GW[API Gateway]
    GW --> S[Search Service]
    S --> R[(Redis / Query Cache)]
    S --> IDX[(Search Index)]
    IDX --> I[Inverted Index / Suggest Index]
    DB[(Product / Content DB)] --> OUT[Indexer]
    OUT --> K[Kafka]
    K --> IDX
    S --> C
```


## Two related problems
- Autocomplete asks what query the user might mean.
- Search asks which documents are relevant.
- They need different data structures and latency strategies.

## Source of truth vs index
The primary DB is the source of truth. The search index is a derived structure optimized for retrieval.

## Inverted index
Instead of document → words, store word → documents. Example: apple → D1,D3; iphone → D1; phone → D1,D2. This avoids scanning every document.

## Indexing pipeline
Source DB → event → Kafka → indexing workers → tokenization/analysis → sharded search index.

## Text analysis
Common stages include tokenization, case normalization, punctuation handling, stop-word strategy, stemming/lemmatization where appropriate, and synonyms.

## Ranking
- Search commonly performs query → candidate retrieval → ranking → top K.
- Classical signals include TF, IDF, BM25, and document length.
- Modern ranking may also use freshness, popularity, business signals, personalization, or ML.

## Sharding
- A large index is divided into shards.
- A coordinator scatters the query, each shard returns candidates, and the coordinator merges top results.
- This introduces network and tail-latency costs.

## Replication
Replicas provide availability and can scale reads.

## Search freshness
DB → Kafka → Indexer → Search Index is often eventually consistent. Define acceptable indexing lag.

## Autocomplete
- A Trie-like prefix index can provide fast prefix lookup.
- Store or compute top-K suggestions using popularity, recency, language, location, or personalization.

## Hot queries
Popular searches can be cached in Redis or local memory.

## Pagination
Deep offsets can become expensive. Cursor/search-after pagination is generally better for large distributed search results.

## Faceted search
Search can return aggregations such as brand, price range, rating, or category counts.

## Spell correction and synonyms
- Use dictionaries, edit distance, query statistics, or learned systems.
- Control synonym expansion because it can increase candidate counts and query cost.

## Rebuilding
When analyzers change or indexes become invalid: source data → build new index → validate → switch alias.

## Interview point
SOURCE OF TRUTH → EVENTS → INDEXING → DERIVED INDEX → FAST QUERY.

## Quick revision
**Search = inverted index + distributed retrieval + ranking. Autocomplete = prefix retrieval + top-K under a very small latency budget.**

## Why an inverted index exists

Scanning every document for every query is too expensive.

- An inverted index changes the lookup model from document-to-terms into term-to-documents.
- A query can therefore start from matching terms instead of scanning every document.

## Indexing is a derived-data pipeline

The source database remains authoritative. Changes can flow through Kafka to indexing workers and then into the search index.

If the search index is lost, it can be rebuilt from source data.

This is a major architectural property: the index is optimized for reads, not the authoritative business record.

## Ranking

Retrieval finds candidates. Ranking decides their order.

A practical ranking function can combine text relevance, freshness, popularity, business constraints, and personalization.

## Scatter-gather and tail latency

A query sent to many shards depends on responses from those shards. One slow shard can dominate P99 latency.

This is why shard sizing, replica selection, timeouts, query limits, and top-K reduction matter.

## Autocomplete is different

- Autocomplete has a very small input and a strict latency budget.
- A prefix structure can directly map a prefix to top suggestions.

It should not necessarily execute the full search ranking pipeline for every keystroke.

## Search consistency

- A product may appear in the primary DB before it appears in the search index.
- Define acceptable indexing lag instead of pretending the derived index is immediately consistent.

## Interview takeaway

> Search is not “query the DB faster.” It is a separate derived data model optimized around retrieval, ranking, and query latency.

---

## Part 2 — Advanced production engineering appendix: Search, ranking, and index recovery

### What, why and where

- Search returns ranked matching documents; autocomplete suggests completions from prefixes and context.
- Both are derived views, not authoritative product/inventory state.
- Use inverted indexes for text search, prefix data structures for suggestions and source DB for final checkout validation.

### Internal working and architecture

- Source database emits committed updates via CDC/outbox.
- Indexer normalizes/tokenizes text, writes document with version to index shard; refresh makes changes searchable.
- Query coordinator parses query, fans out to relevant shards, each computes local candidates; merge global top K with stable tie-break, optionally rerank.
- Autocomplete may use trie/FST plus top suggestions per prefix, popularity and locale/context scores.

```mermaid
flowchart LR
 D[(Catalog DB)] -->|CDC or outbox| Q[(Event log)]
 Q --> I[Indexer: analysis + versions]
 I --> S1[(Search shard A)]
 I --> S2[(Search shard B)]
 U[Query client] --> C[Search coordinator]
 C --> S1
 C --> S2
 S1 --> M[Merge top K and rerank]
 S2 --> M
 M --> U
```

### Algorithms, design choices and worked example

- Inverted index maps term→posting list (document IDs and optional positions/frequencies); intersect sorted postings in O(m+n) for two lists, use skip/optimized structures in engines.
- BM25-like scoring balances term frequency saturation, rarity and document length; actual implementation varies.
- Prefix trie insert/search O(prefix length) to locate node plus output cost; storing precomputed top-K reduces per-query traversal but adds memory/update complexity.
- Query each shard top K then k-way merge using max heap; deep offset requires large candidate sets, use search_after with stable sort and point-in-time where supported.
- Reindex: build new index from snapshot, replay updates to catch up, validate counts/search relevance, atomically switch alias, keep old for rollback.

### Production failures and recovery

| Failure | Response |
|---|---|
| Index lag / stale price | Measure event-to-search freshness, scale indexer; checkout revalidates source DB. |
| One shard slow | Per-shard timing, cap fan-out, timeout, replica route; partial responses clearly labeled if allowed. |
| Out-of-order events | Document version check; tombstones for deletes, don't resurrect older records. |
| Mapping change breaks index | Build versioned index and alias cutover; replay stream and verify before switch. |
| Hot prefix or expensive wildcard | Prefix cache, minimum prefix length, query complexity/timeout limit, rate limits. |

### Interview questions and answers

**Q: Why not LIKE '%term%' on SQL?** May scan many rows, limited ranking/analyzers; purpose-built index accelerates relevant query patterns.

**Q: Why search eventual?** Async projection scales independently; source remains authoritative.

**Q: Trie vs inverted index?** Trie finds prefixes; inverted index finds documents containing analyzed terms.

### Related concepts and further reading

[Indexes](../03-databases/indexing.md) · [Kafka](../05-messaging/kafka.md) · [Caching](../04-performance/caching.md)
