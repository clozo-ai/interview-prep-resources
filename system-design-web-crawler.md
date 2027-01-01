# Design a web crawler (Google-style): the system design interview breakdown

A web crawler question is really three questions in a trench coat: how do you not crawl the same URL twice, how do you stay polite to each site, and how do you keep the index fresh. Interviewers want the frontier, not the fetcher.

## 1. Clarify the job

- **Scope:** the whole web, or one site, or news? The whole web means the frontier is the hard part; one site means politeness is.
- **Freshness:** how stale can a page be? A daily crawl is a different system from a near-real-time news crawl.
- **Volume:** pages per month and average page size. Ask for numbers, then derive bandwidth and storage in one line.
- **What the output is used for:** a search index (text), or something else like a price monitor. Say it changes retention.

## 2. The first sentence that earns points

Say out loud: "The crawler is a loop of frontier, fetcher and parser; the frontier is a URL-priority queue partitioned by host so one slow host cannot starve the crawl, and deduplication happens by canonical URL hash and content hash."

## 3. The URL frontier

- **Priority:** priority = f(page rank of the linking pages, change frequency, freshness tier). Two queues: a priority queue for what to crawl, a FIFO per host for what to fetch now.
- **Politeness:** one in-flight request per host, plus a minimum gap (crawl-delay, robots.txt). A per-host queue with a "next allowed time" stamp does this cleanly.
- **Partitioning:** hash the host to a frontier shard, so politeness state is local to one worker and there is no cross-shard locking.
- **Deduplication:** canonicalise first (strip fragments, session IDs, sort query params, lowercase host), then a Bloom filter in front of a URL store for "already seen". Name the false-positive trade-off: a Bloom filter may skip a new URL, which is acceptable because crawls are repeated.

## 4. Fetching and parsing

- Fetchers are stateless and horizontal; they take a URL + host slot, respect robots.txt (cached per host), set a timeout and a size cap, and store raw HTML in object storage keyed by content hash.
- Parsers extract links and text. New links go to the frontier with an inherited score; the content hash goes to a dedup store so mirrored pages are not indexed twice.
- Use a separate pool for each MIME type; a PDF fetcher that blocks the HTML pool is a classic outage.

## 5. Re-crawl scheduling

- Do not re-crawl on a fixed clock. Estimate change frequency (how often the content hash changed per visit) and schedule next visit at a multiple of the observed interval.
- News and home pages get short intervals, static docs get long ones, high-priority hosts get more slots.
- Poison pages trap crawlers: calendar pages that generate infinite URLs. Cap URL depth and query-string permutations per host.

## 6. Failure modes to name unprompted

- **Crawler traps and infinite spaces:** depth cap, per-host URL budget.
- **Host starvation:** a huge host fills the queue. Per-host in-flight limit plus weighted fair queuing across hosts.
- **DNS and TLS failures:** cache DNS, retry with exponential backoff, give up after N failures and lower the host's crawl rate.
- **Spam and content farms:** score by link graph, not just freshness; a site that links to itself 1000 times should not outrank a real one.

## 7. Numbers to carry in

One fetcher handles roughly 1–10 pages per second depending on latency; 1 billion pages a month is about 400 pages a second average, so plan for 2–3x peak. Keep storage per page around 100 KB raw, 10 KB compressed text; say "roughly" and show the arithmetic.

## 8. Trade-offs to close with

Freshness versus politeness versus coverage: you cannot crawl everything often, so you rank what to crawl again and accept stale long-tail pages. Say that the frontier design is the system, the fetcher is just the part that fails.

Follow-ups to expect: "how do you avoid crawling the same URL from two workers" (claim a URL with a lease in the URL store, TTL longer than the fetch timeout), "how do you crawl only what matters for a news index" (seed from sitemaps and high-ranked hubs, time-decay the priority), and "how do you measure it" (pages per second per host, 4xx/5xx rate, duplicate ratio, freshness lag).

Practise this one out loud with a timer. If you want to check your answer against the follow-ups an interviewer actually asks, the free question library at [interview.clozo.ai/q](https://interview.clozo.ai/q?utm_source=github&utm_medium=organic&utm_campaign=50ch) has the breakdowns, and Interview Clozo is the real-time AI interview copilot for Mac and Windows that maintains this repository.
