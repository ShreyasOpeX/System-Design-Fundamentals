# Search Engine + Autocomplete — HLD

## Two related problems
Autocomplete asks what query the user might mean. Search asks which documents are relevant. They need different data structures and latency strategies.

## Source of truth vs index
The primary DB is the source of truth. The search index is a derived structure optimized for retrieval.

## Inverted index
Instead of document → words, store word → documents. Example: apple → D1,D3; iphone → D1; phone → D1,D2. This avoids scanning every document.

## Indexing pipeline
Source DB → event → Kafka → indexing workers → tokenization/analysis → sharded search index.

## Text analysis
Common stages include tokenization, case normalization, punctuation handling, stop-word strategy, stemming/lemmatization where appropriate, and synonyms.

## Ranking
Search commonly performs query → candidate retrieval → ranking → top K. Classical signals include TF, IDF, BM25, and document length. Modern ranking may also use freshness, popularity, business signals, personalization, or ML.

## Sharding
A large index is divided into shards. A coordinator scatters the query, each shard returns candidates, and the coordinator merges top results. This introduces network and tail-latency costs.

## Replication
Replicas provide availability and can scale reads.

## Search freshness
DB → Kafka → Indexer → Search Index is often eventually consistent. Define acceptable indexing lag.

## Autocomplete
A Trie-like prefix index can provide fast prefix lookup. Store or compute top-K suggestions using popularity, recency, language, location, or personalization.

## Hot queries
Popular searches can be cached in Redis or local memory.

## Pagination
Deep offsets can become expensive. Cursor/search-after pagination is generally better for large distributed search results.

## Faceted search
Search can return aggregations such as brand, price range, rating, or category counts.

## Spell correction and synonyms
Use dictionaries, edit distance, query statistics, or learned systems. Control synonym expansion because it can increase candidate counts and query cost.

## Rebuilding
When analyzers change or indexes become invalid: source data → build new index → validate → switch alias.

## Interview point
SOURCE OF TRUTH → EVENTS → INDEXING → DERIVED INDEX → FAST QUERY.

## Quick revision
**Search = inverted index + distributed retrieval + ranking. Autocomplete = prefix retrieval + top-K under a very small latency budget.**