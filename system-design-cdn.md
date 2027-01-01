# Design a CDN: the system design interview breakdown

**The prompt:** "Design a CDN that serves static assets and video for a site with users on every continent. Make it fast, make purge work, and don't serve one customer's private file to another."

The shape is **a caching layer with a lookup that resolves to the nearest copy, a cache key you can reason about, and an invalidation path that is honest about its delay**.

## 1. Clarify in one breath
- What is cached: static assets (small, immutable, content-hashed) and video segments (large, many, sequential).
- Read/write mix: almost all reads; writes are origin uploads and **purges**.
- Correctness rules: a purge must take effect within seconds everywhere; a signed URL must expire; cache must not mix tenants.
- Scale: thousands of edge POPs, millions of requests per second total, origin sees only misses.

## 2. Request path: DNS + anycast to the nearest POP
- A user's DNS resolver returns the IP of a nearby edge, chosen by geo/latency (GeoDNS or anycast). Anycast is simpler: the network routes to the closest POP and the IP is the same everywhere.
- The POP has a two-tier cache: a small **L1 in-memory/SSD** for hot objects and a large **L2 disk** tier per region, then the origin. Misses go up the tiers, not straight to origin.
- An **origin shield** - one POP per region that all other POPs in the region fall back to - collapses N misses for the same object into one origin request.

## 3. The cache key is the design
- Key = `(tenant_id, host, path, normalised query, Accept-Encoding, variant)`. Anything you forget to include is a correctness bug (serving gzip to a client that asked for br), anything you include unnecessarily destroys hit rate (ignoring `utm_*` params).
- Immutable assets get a long TTL and a content hash in the filename (`app.9f3c2.js`); HTML gets a short TTL (30-60s) and `stale-while-revalidate` so a purge or deploy never leaves users on a blank page.
- **Cache-Control is a contract**: `public, max-age`, `s-maxage`, `private`, `no-store`. Private responses are never stored in a shared POP cache, or one user's account page leaks to the next.

## 4. Purge: a broadcast with a version floor
- A purge API takes `(host, path-or-tag)` and publishes it to a fan-out topic (Kafka/SNS) that every POP consumes. Each POP deletes the key locally and records a **purge timestamp**; any object that was written to cache before that timestamp is treated as stale on next read (so a miss in flight during the purge is not re-cached with old data).
- Tag-based purge (`Cache-Tag: product-123`) avoids listing thousands of hashed filenames.
- Say the honest part: purge is eventually consistent for a few seconds. Versioned URLs (hash in the filename) are the only thing that is immediately consistent, which is why the HTML should reference them.

## 5. Cache fills: request coalescing and range requests
- If 500 requests miss on the same object at once, collapse them into **one** origin fetch with a per-key lock; the others wait on the same promise. Without this, a cold object gets you a thundering herd on the origin.
- Video: support HTTP **range requests** and cache segments independently (HLS/DASH = 2-10s chunks), so users can seek without re-fetching the whole file. Pre-fetch the first few segments on manifest load.
- Origin fetches carry a **timeout and a cap on concurrent fills per origin**, so a slow origin degrades gracefully instead of locking up every POP.

## 6. Security and abuse
- Signed URLs: `?expires=<ts>&sig=HMAC(secret, path+expires)`, checked at the edge. Short TTLs for video, and key rotation with a grace period.
- TLS: certificates per tenant host, provisioned via a control plane and replicated to POPs; terminate TLS at the edge.
- Rate-limit per IP and per token at the edge; block obvious hotlink patterns (referer checks are advisory only, never a security boundary).

## 7. Follow-ups you should expect
- *"How does a POP know it has expired an object?"* TTL + the purge timestamp floor. Both are metadata you can store in the same tier as the object.
- *"What happens when an origin goes down?"* Serve stale (`stale-if-error`), and alert on origin-fill error rate per POP.
- *"How do you measure it?"* Ping (hit rate), p95 TTFB by POP and continent, origin requests per second, purge propagation time (p50/p95), 5xx rate at the edge.
- *"How do you deploy a new POP?"* Control plane config (cert, routes, cache rules) is versioned and pushed; POP joins a region's shield; traffic is shifted by anycast weight once health checks pass.
- *"One tenant is 90% of traffic."* Capacity isolation: per-tenant request limits and separate POPs in the busiest regions, so a single viral video does not evict everyone else's assets.

## 8. What good sounds like
"DNS or anycast picks the nearest POP; inside it, L1 memory then L2 disk, then a regional origin shield, then the origin. The cache key includes tenant, normalised path, encoding and variant; immutable assets carry a content hash and long TTL, HTML is short TTL with stale-while-revalidate. Purges fan out to every POP and leave a purge timestamp floor, so a fill in flight cannot re-cache old data. Request coalescing keeps a cold object from hitting the origin 500 times, and signed URLs protect private files."
