# Design a DNS resolver: the system design interview breakdown

**The prompt:** "Design a recursive DNS resolver like 1.1.1.1 or 8.8.8.8 that answers hundreds of thousands of queries per second."

The interview is about **caching with TTLs**, **the recursion algorithm against the DNS hierarchy**, and **latency budgets measured in single-digit milliseconds**.

## 1. Clarify in one breath
- Actors: stub resolver (client), recursive resolver (us), authoritative servers (root, TLD, domain), attackers.
- Objects: `query (name, type)`, `cache entry (name, type, value, ttl)`.
- Targets: p50 latency a few milliseconds, cache hit rate high (80%+ of popular names), correctness under TTLs and negative answers, resilience to poisoning.

## 2. The hot path is a cache lookup
- Query arrives over UDP (or DoH/DoT). Normalise the name (lowercase, no trailing dot issues), reject malformed packets, look up `(qname, qtype)` in the cache. If hit and not expired, answer immediately — this is 90% of traffic.
- The cache stores an **RRset per (name, type)** with the expiry computed at insertion (`now + min(ttl across records, cap)`) and prefers the smallest TTL when merging. Negative answers (NXDOMAIN/NODATA) are cached too, with TTL from the SOA minimum — otherwise a lookup for a non-existent name recurses the internet on every retry.
- Use a compact concurrent map sharded by name hash, with TTL reaper and lazy expiry; bounded size with LRU/LFU eviction. Cache key includes qtype and the DNSSEC DO bit (an answer with DNSSEC records is bigger and different).

## 3. Recursion: walk the tree, don't poll it
- On a miss, start at the root (or a cached referral for the closest delegation). Ask a server for the name; a **referral** returns NS records for a deeper zone; a hit returns the answer. Follow referrals down through TLD to the authoritative server. Cache both the referrals and the NS records so the next query skips the top of the tree.
- Choosers pick among NS records using measured RTT (highest success, lowest latency), penalise failing servers, and retry a different server on timeout. Do **parallel queries only where it pays** (e.g. racing a lagging server), because doubling traffic to authorities is rude and expensive.
- Bailiwick checking: trust only records in or below the zone that was asked — a referral from `evil.com` should not be able to inject a record for `bank.com`. This, with random source ports and query ids, is the poisoning defence.

## 4. Latency engineering
- Resolver nodes sit at many anycast points of presence; a query lands in the nearest one, and any node can answer from its cache. Prefetch popular names before their TTL expires (query early when hit count is high) so users never see the cold miss.
- Connection reuse and request pipelining toward authoritative servers (over TCP/TLS for DNSSEC and large responses) turns slow handshakes into amortised costs.
- Separate worker pools or event loops per CPU core; the resolver is mostly I/O-bound and lock-free cache reads, so scale by processes.

## 5. DNSSEC validation
- A validating resolver must fetch DNSKEY/DS records along the chain and verify signatures before trusting an answer; results (validated/insecure/bogus) are cached. Bogus answers return SERVFAIL, never a forged NXDOMAIN. Validation is the expensive path — cache it alongside the answer.

## 6. Privacy, abuse and observability
- No per-user logs, or only sampled/aggregated logging, is the privacy promise. Track cache hit rate, timeout rate per TLD/server, response-size anomalies, and query rate per source with limits.
- Rate-limit per client subnet to blunt amplification attacks (DNS is a DDoS reflection tool): responses must not be much larger than the query, and EDNS buffer sizes are capped.

**Trade-offs to name:** cache TTL compliance vs lower latency (prefetching); UDP vs DoH/DoT (fast vs private, more CPU); single cache per node vs a shared distributed cache (simple local vs fewer misses).

## 7. Follow-up that separates candidates
"Someone queries random subdomains of your domain at 100k qps." Answer: unique names defeat the cache, so each is a recursion — add a per-qname random-subdomain heuristic (cache NXDOMAIN wildcard answers for the zone), negative TTL caching, and rate limits per client subnet; the resolver stays available but that client gets throttled.

Full breakdown in the repo: `system-design-dns-resolver.md`.
