# Design a URL shortener: a 10-part system design interview breakdown

"Design a URL shortener" looks like the easiest system design question there is. That is exactly why it gets asked: the basics take two minutes, and the remaining forty are about whether you can find the hard parts yourself. Here is the breakdown in the order an interviewer expects them.

## 1. Requirements

Functional:

- Given a long URL, return a short URL.
- Visiting the short URL redirects to the original.
- Links optionally expire after a date, or after N reads.
- Optionally: custom aliases, click analytics.

Non-functional:

- **Read-heavy.** Assume 100 million new links a day and 10 reads per link over its life: roughly 1,200 writes/sec and 12,000 reads/sec at peak, 100:1 read-to-write.
- Low latency: the redirect should be under 50 ms, because it sits in front of every page load.
- Short codes must not collide and must not be guessable if links are private.
- The service must not go down when it is the thing linking to everything else.

## 2. Back-of-the-envelope

- 100M links/day x 365 x 5 years = ~180 billion links.
- At 7 bytes per code + 500 bytes for the row (URL, owner, created_at, expiry) that is ~90 TB over five years. One sharded relational store or a key-value store handles this; no exotic storage is needed.
- 12,000 reads/sec is comfortable for a cache in front of the store; the cache hit rate is the whole ballgame because most reads go to a small set of links.

## 3. API

    POST /links            {"url": "...", "expires_at": "...", "alias": "..."} -> {"code": "aB3xK9"}
    GET  /{code}           -> 302 Location: <long url>
    DELETE /links/{code}   -> 204
    GET  /links/{code}/stats -> {"clicks": 1234, "last_seen": "..."}

Use **302** rather than 301 for the redirect: browsers cache 301s permanently, which makes expiry, analytics and deletion impossible to honour. If you do not care about those, 301 is the cheaper answer and worth saying out loud.

## 4. Key generation

Three options, and you should be able to say why you picked one:

- **Hash the URL** (e.g. first 7 chars of base62(SHA-256(url))). Deterministic, so the same URL maps to the same code, and no coordination is needed to generate it. The cost: collisions, and you cannot have two links to the same URL with different owners expiring differently.
- **Counter + base62.** A global or per-shard sequence (or a Snowflake-style ID) encoded in base62. No collisions, codes are short, and the code leaks nothing about the volume if you offset or scramble the counter. The catch: sequential codes are guessable, so private links need a random suffix.
- **Random 7 characters from 62.** 62^7 is about 3.5 trillion, so collisions are rare but possible at 180 billion links: you must check-and-retry or use a bloom filter to avoid a round trip on every write.

Whichever you choose, reserve the code in the store with a unique constraint (or an insert-if-absent) before returning it. "Check then insert" without a unique index is how you get two owners for one code under concurrency.

## 5. Storage schema

A single table, sharded by code:

    links(code PK, long_url, owner_id, created_at, expires_at, deleted_at)
    clicks(code, ts, country, referrer)   -- written asynchronously

Shard by a hash of the code so that reads and writes for one code always land on the same shard (needed for expiry and deletion).

## 6. The read path

    client -> CDN/edge cache -> redirect service -> Redis -> store

- Cache `code -> long_url` in Redis with a TTL. A 90-95% hit rate means the store sees ~1,000 reads/sec.
- Negative-cache misses for a few seconds so a flood of bad codes does not hammer the store.
- Some links go viral (a link in a newsletter or on Hacker News): the hot key problem. Replicate hot keys across cache nodes or serve them from the edge with a short TTL.

## 7. Expiry and deletion

Do not delete on read. Two workable options:

- **Lazy expiry:** on read, if `expires_at < now`, return 404 (or 410 Gone) and let a background job clean up later. This is the simplest correct design.
- **Scheduled cleanup:** a job (or TTL in the store itself, if the store supports it) sweeps expired rows in batches, old-shard-first, so a mass expiry does not blow up write throughput.

Whichever you pick, the read path must check expiry regardless - the cleanup job is an optimization, not a correctness guarantee.

## 8. Analytics without slowing the redirect

The redirect must not wait for a click log. Emit a message to a queue (Kafka, SQS) or buffer events in memory and flush in batches; a consumer aggregates into hourly buckets. Losing a few analytics events is acceptable; losing a redirect is not. This "fail-open analytics" point is usually what separates a good answer from a great one.

## 9. Failure modes

- **Store shard down:** the cache still answers for hot links; degrade to read-only.
- **Cache down:** the store may not take 12k reads/sec; rate-limit per client and keep the service up for the majority.
- **Code exhaustion:** with a random 7-char space, at 180 billion links the space is ~5% used - fine, but the retry loop must have a bounded number of attempts and fall back to 8 characters.
- **Abuse:** an open shortener is a phishing magnet. Rate-limit per owner, check against a blocklist, and allow deletion.

## 10. Follow-ups you should have ready

- **Custom aliases:** reserve the alias in the same namespace as generated codes with a unique constraint; this is why the code column must be globally unique.
- **Multiple regions:** redirects are read-heavy, so put a read replica or cache in each region; writes can stay single-region and the code space is global.
- **"Make links unguessable":** you cannot have short sequential codes and unguessable codes at the same time; pick one for public links and use a random suffix for private ones, and say that trade-off out loud.
- **How do you count unique visitors?** Hash (IP + user agent + day) at the edge, not the raw IP.

---

*This guide is part of the [Interview Clozo](https://interview.clozo.ai/?utm_source=github&utm_medium=organic&utm_campaign=50ch&utm_content=IC-2026-12-31-17) interview-prep resources. For 2,500+ interview questions with worked answers, see the free library: https://interview.clozo.ai/q/?utm_source=github&utm_medium=organic&utm_campaign=50ch&utm_content=IC-2026-12-31-17*
