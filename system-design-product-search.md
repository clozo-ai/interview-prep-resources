# Design product search for an e-commerce site: the system design interview breakdown

**The prompt:** "Design search for an online store with 50 million products: a shopper types 'running shoes' and gets results in under 200ms."

The trap is treating this as a generic full-text search problem. The interviewer wants **catalog freshness** (a price change must show up fast), **ranking with business signals**, and **facets/filters** that don't blow the latency budget.

## 1. Clarify in one breath
- 50M products, ~10k searches/sec peak, 200ms p95 end-to-end including ranking.
- Shoppers type short queries with typos, plural/singular, synonyms ("sneakers" vs "running shoes").
- Results must respect stock, price, category, seller status; one sold-out item in 20 is fine, a page of them is not.
- Product data changes constantly (price, stock, title) and must be searchable within seconds to a minute.

## 2. Write path: catalog to index
1. **Source of truth**: product DB (per seller) → CDC stream (outbox/binlog) publishes `product.updated` events.
2. **Enrichment**: a stream job joins catalog, inventory, seller score, and ratings, producing a **search document** (title, tokens, synonyms, category path, price, stock flag, popularity).
3. **Indexer**: bulk-upserts documents into the search cluster, partitioned by category or a hash shard; version field so an older event cannot overwrite a newer one (out-of-order CDC).
4. **Freshness**: hot updates (price, stock) can go to a small "fresh" index or a per-product overlay cache so "in stock" is near-real-time; full re-index of a title runs on the slower path.
5. **Reindex without downtime**: build the new index under an alias, then flip the alias.

## 3. Read path, under 200ms
1. **Query understanding** at the edge: lowercase, normalize, typo correction, synonym expansion ("laptop bag" → "laptop" + "bag"), intent (brand? category?).
2. **Retrieval**: query the inverted index, get top ~1,000 candidate ids by BM25/lexical score. If the query is a known brand/category, also pull a curated set.
3. **Ranking**: re-rank candidates in a separate service with learning-to-rank features — popularity, CTR, conversion, margin, delivery speed, seller quality — plus a personalisation signal. Keep it cheap: rank 1,000 → 50 in a few ms.
4. **Filters/facets**: category, price bucket, brand, rating, in-stock. Facet counts come from the index (aggregations), not from application code.
5. **Merge** with a small sponsored/business-rules layer and return the first page. Pagination is cursor-based (search_after), not deep offset.

## 4. What makes product search different from text search
- **Business signals dominate relevance**: shopper CTR and conversion feed back into the ranking model; a nightly retrain on the click log is expected.
- **Zero-result queries are the KPI**: log them, feed them back into synonym dictionaries and catalog gaps ("Did you mean…").
- **Stock and price must be consistent**: showing a stale price is a legal problem in some markets; serve the authoritative price at render time if the device grid is cached.
- **Filters change ranking, not just results**: "in stock" and "under $50" should be pushed down to retrieval when selective.

## 5. Failures and follow-ups
- *Search cluster down?* Fall back to a cached "top queries" index and category browse; never an error page.
- *A seller floods the index with variants?* Dedupe on normalized title + brand per seller, and cap listings per query.
- *How do you measure quality?* Offline: NDCG on labelled queries; online: CTR, conversion, zero-result rate, A/B at query level.
- *Multi-region?* Regional read replicas of the index; writes go to one region and replicate; query path is regional.
- *How big is the index?* 50M docs × ~2KB ≈ 100GB raw, ~2x with index and replicas → tens of nodes, sharded by category hash.

## 6. The 60-second answer
"CDC from the catalog feeds an enrichment job that writes search documents into a sharded index with versioning; price/stock go to a fresher overlay. At query time, normalize and expand the query, retrieve ~1,000 lexical candidates, re-rank 1,000 → 50 in a ranking service with LTR features, apply facets and filters from the index, then merge a small business-rules layer. Cursor pagination, zero-result logging feeding synonym tuning, alias swap for reindexing, cached fallback when the cluster is down."
