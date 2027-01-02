# Design a vector search engine (semantic search for RAG): the system design interview breakdown

**The prompt:** "An AI product has 500 million document chunks embedded as 768-dimension vectors. Users ask questions in natural language and you return the 10 nearest chunks in under 100ms. Documents change constantly. Design it."

The interview is about **approximate nearest-neighbour search**, **an index that must be rebuilt as data changes**, and **filtering that does not destroy recall**.

## 1. Clarify in one breath
- A **document** is chunked, each chunk embedded into a fixed-length vector, and stored with its metadata (`doc_id, tenant_id, source, created_at`).
- Query: embed the question with the same model, find the k nearest chunk vectors, optionally filtered by tenant or source.
- Recall matters more than exactness close to the top: 95% of the true top-10 is fine, missing 40% is not.
- "Under 100ms" includes the embedding call or not - ask, and say which you assume.

## 2. Exact search is a scan, so say why it fails
- Brute force is `n` dot products: 500M vectors × 768 dims ≈ 384 billion multiply-adds per query - fine for a million, hopeless for 500 million at 20 QPS.
- ANN structures trade a little recall for orders of magnitude: **HNSW** (a navigable small-world graph - best latency and recall, memory-hungry), **IVF-PQ** (cluster into lists, search the nearest lists, compress vectors - memory-efficient, needs training), or a managed index.
- State the trade explicitly: HNSW for latency and quality at ~10 bytes/vector memory overhead; IVF-PQ when memory is the constraint. Then pick.

## 3. Memory maths you should do out loud
- 500M × 768 floats × 4 bytes = ~1.5 TB raw. With HNSW graph links, add roughly 30-50% → ~2 TB RAM for one replica.
- Shard the index: 10 shards of 50M vectors each (~200 GB per shard, fits a large instance). A query fans out to all shards, each returns its top-k, and a merge step keeps the global top-k. Scatter-gather, with a timeout on the slowest shard.

## 4. Filtering is where naive designs break
- Post-filtering (search top-100, then filter by tenant) returns nothing when the filter is selective - the top-100 may contain zero of that tenant's chunks.
- Pre-filtering with an HNSW graph is hard: you cannot skip nodes freely without breaking navigation. The practical answers: (a) **partition the index by tenant** when tenants are big, (b) use a structure that supports filtered search (in-graph filtering with a fallback to brute force when the filter is very selective), or (c) over-fetch generously (top 10×k) and filter, with a brute-force fallback for tiny candidate sets.
- Say the fallback out loud: if the filtered candidate set is small, a scan over just that set is exact and fast. That is the answer most candidates miss.

## 5. Keeping the index fresh
- Embeddings are immutable per `(model_version, chunk_hash)`: a chunk that has not changed is never re-embedded. That is the cost control in the whole system.
- An **upsert** into the index is a delete + insert; deletes in an HNSW graph leave tombstones that a compaction job cleans. A batch of 10,000 chunk updates is a background job, not a request.
- Two indices, one live and one building, with an atomic swap per collection or per shard - so a full re-embed after a model upgrade does not take the search down. Keep both `old_model` and `new_model` vectors during the transition.
- The document store (source of truth) and the vector index (derived) are separate: the index can always be rebuilt from the store.

## 6. The query path
- Embed the query (cache identical queries), fan out to shards in parallel, merge, then optionally **rerank** the top 50 with a cross-encoder or a scoring model - reranking is cheap and lifts quality a lot.
- Return chunks with `doc_id` and offsets so the app can fetch the surrounding text from the document store, never store full text in the vector row.
- A per-tenant rate limit and a query cache keyed by `(tenant, normalised_query, filter)` are the two cheap wins.

## 7. Evaluation and drift
- Maintain a fixed eval set of (query, relevant chunk ids) and measure recall@10 after every index change or model upgrade; a daily sample of 200 queries with human-judged relevance is enough to catch drift.
- Embedding model version is a column on every vector; a query is always run against the index built with the same version as the query embedding.

## 8. What the interviewer is listening for
- "ANN index with a stated recall/latency/memory trade, sharded by hash, scatter-gather with a merge."
- "Filtering: partition by big tenant, over-fetch + fallback to brute force on small candidate sets."
- "Chunk embeddings immutable per (model version, hash); two indexes with atomic swap for re-embedding."
- "Rerank the top 50 and always fetch text from the document store, not the vector store."
