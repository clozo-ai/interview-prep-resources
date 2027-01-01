# Design a search engine: the system design interview breakdown

"Design a search engine" sounds like a research problem. In an interview it is a pipeline question: crawl, parse, index, rank, serve. Say the pipeline first and the interviewer knows you have the shape right.

## 1. Clarify the job

- **What corpus?** The web (billions of pages, adversarial) or a product catalogue (millions of rows you own, well-formed)? The second one is what most companies actually ask about; confirm which.
- **Freshness:** should a page that changed an hour ago be findable?
- **Features:** keyword search only, or typo tolerance, ranking by popularity/freshness, filters, snippets?
- **Latency target:** 200 ms for a page of 10 results.

## 2. The pipeline, said in one breath

Crawler → fetcher (dedupe by content hash) → parser (HTML to text + links) → indexer → index shards and replicas → query service → ranking → snippet + results page. Say that each stage is a queue, not a call, so a slow stage slows freshness rather than taking search down.

## 3. The index: inverted, sharded by document

- **Inverted index**: term → sorted list of (doc id, position). Positions are what let you answer phrase queries.
- **Shard by document id** (not by term): a query fans out to every shard, each returns its top-50, and a broker merges. Sharding by term would put `the` on one machine.
- **Replicas per shard** for throughput and failover; a query goes to one replica per shard, and if one is slow the broker can hedge to the next.
- **Index build is offline**: documents are immutable segments; merging segments is the background job; a new segment is swapped in atomically. This is the answer to "how do you update the index without downtime".

## 4. Query path

1. Tokenise, lowercase, drop stop words, stem (or keep stemming off if exact matches matter - say which).
2. Look up each term's posting list, intersect for AND, union for OR.
3. Score: BM25 (term frequency, inverse document frequency, length normalisation) beats raw TF-IDF; say you would use BM25 and why.
4. Rank top 1,000 by BM25, then apply machine-learned re-ranking on the head.
5. Return title, URL and a snippet: best sentence containing the most query terms within a window.

## 5. Ranking signals to name

- **Query-dependent**: BM25, phrase proximity, exact-match bonus.
- **Document quality**: inbound link count and weight (the PageRank idea: a link from a trusted page counts more), page authority, spam score.
- **User signals**: click-through rate per query, dwell time, with a cold-start fallback to BM25.
- **Freshness boost** for news-like queries.

Say that ranking is a separate service that takes a feature vector and returns a score, so the ranking model can change without touching the index.

## 6. Crawling and freshness

- **Frontier**: a priority queue ordered by last-visit time and estimated change frequency; robots.txt respected per host.
- **Politeness**: one request per host per second by default; a per-host queue with backoff.
- **Dedupe**: content hash for exact duplicates, shingled simhash for near-duplicates.
- **Delta indexing**: re-crawl by change rate; a page unchanged three times in a row moves to the slow queue.

## 7. Failure modes

- **A shard is down**: serve partial results and say "showing results from 90% of the index" rather than failing.
- **Indexer backlog**: search stays on the old index; freshness lags; alert on lag, not on CPU.
- **Crawler stuck on a host**: per-host queues and a global timeout prevent the frontier from starving.
- **Index swap fails half-way**: segments are immutable, so you either point at the new generation or keep the old one.

## 8. Numbers and close

A single shard holds a few hundred million documents; a query hits every shard, so shard count is your fan-out cost - mention hedging beyond ~50 shards. BM25 over 1,000 candidates takes milliseconds; the ML re-ranker runs only on the head.

Close on trade-offs: "I took a small staleness budget (minutes), exact keyword matching over vector search, and BM25 for recall then a learned re-ranker for precision."

Follow-ups: "add spelling correction" (edit-distance on the term dictionary, only when a lookup misses), "add type-ahead" (a separate prefix index, see the autocomplete guide), "add filters" (posting lists with doc attribute columns, filtered before scoring).

Practise this one out loud with a timer. If you want to check your answer against the follow-ups an interviewer actually asks, the free question library at [interview.clozo.ai/q](https://interview.clozo.ai/q?utm_source=github&utm_medium=organic&utm_campaign=50ch) has the breakdowns, and Interview Clozo is the real-time AI interview copilot for Mac and Windows that maintains this repository.
