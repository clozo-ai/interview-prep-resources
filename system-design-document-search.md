# Design document search: the system design interview breakdown

**The prompt:** "Design search over a workspace of documents — millions of docs, full-text queries, permission-aware results, sub-second."

The trap is "throw everything into Elasticsearch". The interviewer wants to hear that **permissions and freshness** are the hard parts, not the indexing.

## 1. Clarify in one breath
- Document sizes: mostly small (a few KB–1MB), some large attachments.
- Query types: keyword, phrase, filters (author, date, type), and permission-filtered.
- Freshness: near-real-time is nice; **permission revocation must be immediate**.
- Scale: 50M documents, 10k searches/s peak, 500 edits/s.

## 2. Pipeline
1. **Write path:** document saved → change event on a queue (Kafka/SQS) → indexer worker → parse (text, title, tags), chunk large documents → write to the search index with `doc_id, tenant_id, acl_hash, version`.
2. **Delete/update:** write the new version with a higher `version`; a side-by-side index switch or version filter hides the old one. Deletes are tombstones, not row removals.
3. **Read path:** query → parse → retrieve **more candidates** than needed (e.g. 500) → filter by permission → rank → return top 20.

## 3. Permissions — the core of the answer
- Do **not** filter permissions after the top 20: you may end up with 3 results that the user can see.
- Two patterns, both worth naming:
  - **Pre-filter:** store the ACL (user/group ids) on each document and filter at query time. Correct, but large ACLs are expensive and index bloat grows.
  - **Post-filter over a wider candidate set** with a permission service that answers "can user U see doc D" in one batch call (cache it for the query lifetime). Works when ACLs are shared across many docs.
- **The revocation problem:** permissions change, the index does not. So either re-index on share/permission change (write amplification), or treat the permission check at query time as authoritative. Say: "the index is a ranking structure, not an authorization source; authorization is checked live."

## 4. Scale and the parts people forget
- **Sharding:** by `tenant_id` (a tenant is the natural unit; queries never cross tenants). Within a large tenant, hash `doc_id`.
- **Hot tenants:** one big customer can dominate a shard; give them a dedicated index.
- **Indexing lag:** a search right after a save may miss the doc. Mitigate: write-through for the user's own recent edits, or a small "recent changes" overlay merged into results.
- **Ranking:** BM25 on text plus a small learned re-ranker on the top 200; keep synonyms and stemming per language.
- **Caching:** cache only the *candidate* doc ids per (query, acl_hash) — never the final rendered list — because permissions can change.

## 5. Follow-ups you should expect
- *"How do you handle a document with 10,000 edits a day?"* Coalesce index writes per doc (debounce 5s), index only the latest version.
- *"How do you search inside PDFs and images?"* Extract text at parse time; OCR for scans, off the critical path, mark the doc "still indexing" so the UI can say so.
- *"What happens when the index goes down?"* Fall back to title-only search from the primary DB; degraded, not down.
- *"How do you handle deleted users' data?"* Tombstone in the index plus a hard-delete job; expiry by TTL.

The answer that lands: the index ranks, a live permission check authorizes, and the write path keeps both honest within seconds.

---
*More breakdowns like this: [interview.clozo.ai/q](https://interview.clozo.ai/q/?utm_source=github&utm_medium=repo&utm_campaign=repo-guides&utm_content=document-search)*
