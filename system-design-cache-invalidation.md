# Design cache invalidation for a product catalog: the system design interview breakdown

**The prompt:** "Product pages are read 50,000 times a second and the catalog changes all day. You cache the pages. How do you stop serving stale prices after a seller edits them?"

"Cache invalidation is hard" is the quote everyone says and the interview is asking why. The answer has four parts: what you key, how long a value lives, what deletes it, and what happens on a miss.

## 1. Clarify in one breath
- Read-heavy: reads outnumber writes ~1000:1. Price and stock must be right; a description or an image can be minutes stale.
- The source of truth is a catalog database; the cache is Redis (or CDN + Redis).
- TTL alone means "eventually right"; the business question is how wrong you can afford to be, for how long, on which fields.
- Multiple app servers in front of the same cache — no in-process-only cache.

## 2. The shape that survives the follow-ups
1. **Versioned keys.** TTL + write-time delete is the baseline: on `UpdateProduct(id)`, `DEL product:{id}` after the DB commit. To close the read-modify-write race (a reader recomputes and caches the *old* value after your delete), use a **version**: `product:{id}:v{version}` where the row carries a monotonic `version` or `updated_at`; every write bumps it, so the new key is a fresh miss and the old one dies by TTL.
2. **Cache-aside on read, delete on write.** Read: get; on miss, load from DB, set with TTL. Write: update DB, delete cache key (after commit). Never write-through on every field; delete is simpler and safer than updating the cache with a value that may already be stale.
3. **Two levels, two invalidation stories.** CDN in front of the page or the API (short `s-maxage`, e.g. 30–60 s, plus purge by tag on price changes), Redis for the object. The CDN TTL is the *budget for staleness you promised the business*; the Redis key is the fast path.
4. **Stock is different from description.** Stock is decremented in the order service; cache it with a very short TTL (1–5 s) or not at all, and treat it as "advisory" on the page — the source of truth is checked at add-to-cart. Price is invalidated immediately because the seller edit path knows the key.
5. **Invalidate from everywhere the data changes.** Writes arrive through the seller API, bulk imports, cron jobs and admin tools. Rather than sprinkling `DEL` calls in four codebases, publish a change event from the DB change stream (CDC, e.g. Debezium → Kafka topic) and have a small invalidator delete keys (or bump version → purge CDN tag).

## 3. The hard parts the interviewer is looking for
- **The classic race, named.** Thread A reads DB (old), thread B writes DB + deletes key, thread A sets the cache (old). Fixes: versioned keys; or delayed double-delete; or per-key lease (`SETNX lock` so only one recompute runs). Versioned keys is the cleanest to say out loud.
- **Stampede / thundering herd.** A hot key expires and 5,000 requests hit the DB at once. Single-flight per key (`SET NX` lock or an in-process semaphore keyed by product id); the losers wait for the winner or get the stale value briefly (`stale-while-revalidate`). Jitter TTLs so a bulk invalidation doesn't expire together.
- **Negative caching.** "No such product" cached briefly avoids a DB hammering for ids that don't exist; keep the TTL short (30 s) so a newly created product appears.
- **Consistency request comes from self-reads.** If a seller edits a price and immediately opens the page, they must see their edit: read from the DB (or the primary) for the writer's own session, or return the new object from the write API response.
- **What to cache when you can't invalidate.** Never cache per-user data in a shared key; vary by the keys that matter (currency, locale, A/B bucket) or the CDN serves the wrong locale.
- **Bounded blast radius.** If the invalidator dies, TTLs keep staleness bounded. If Redis dies, the DB must not die: rate-limited cache miss path, and `stale-while-revalidate` best-effort.

## 4. Failure modes worth naming
- Cache down → DB gets 50k reads/s → protect with request coalescing, and a short-lived in-process cache, and circuit break into serving static PDP shells.
- Invalidator lag → price stale by a second or two; alert if the lag exceeds the business SLA.
- A seller bulk import of 100k rows → don't delete 100k keys one by one in a loop on the request thread; emit change events and batch the invalidation.

## 5. The 60-second version
"Cache-aside with delete-on-write, applied to versioned keys so a concurrent reader can never re-cache the old value. A short CDN TTL plus tag purge covers the edge; the seller edit path deletes the Redis key and purges the CDN tag. Stock isn't cached long and is re-checked at checkout; price is invalidated immediately. Stampedes are handled with single-flight per key plus TTL jitter. If the invalidator falls behind, TTLs cap the staleness; if the cache goes away, coalescing protects the database."
