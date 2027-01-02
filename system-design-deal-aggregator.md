# Design a deal aggregator: the system design interview breakdown

**The prompt:** "Users paste a product link and see the current price at 15 retailers, plus a price history chart and an alert when it drops. 40 million products tracked, 2 million alert subscriptions. Design it."

The interview is about **a crawler with a budget**, a **time-series of prices**, and **alerts that must fire once and only once**.

## 1. Clarify in one breath
- Product space: 40M SKUs. Price checks wanted daily for popular items, hourly for items with active alerts, weekly for the long tail.
- Writes are bursty (crawler batches), reads are steady, alerts are the only latency-sensitive path (minutes, not seconds).
- We are not the seller - we have no API contract, so the crawler is the source of truth and it will be blocked, broken and slow.

## 2. Three separate stores
- **Catalog:** `product(id, title, brand, gtin, canonical_url, attributes_hash)`. Matching the same item across retailers is the hard part: normalise on GTIN/EAN when present, otherwise fuzzy title + brand + spec fingerprints.
- **Offers:** `offer(product_id, retailer_id, url, last_price, currency, in_stock, last_checked_at, check_interval)`. One row per retailer per product - this is the scheduler's work queue.
- **Price history:** append-only `price_point(product_id, retailer_id, price, captured_at)` in a columnar store (or Postgres partitioned by month for the first year). Never update in place: the chart is the product.

## 3. The crawler is a scheduler, not a loop
- Work is pulled from a priority queue keyed by `next_check_at`, so hot items get checked hourly and the tail weekly. The priority is a function of (active alerts, page views, price volatility).
- Per-retailer concurrency limits and polite delays live in a rate-limiter bucket per domain. Use conditional requests (`If-None-Match`, `If-Modified-Since`) so an unchanged page costs a 304 instead of a full body.
- A retailer adapter is a small module that returns `{price, currency, in_stock, title}` or a typed failure (`BLOCKED`, `PARSED_NOTHING`, `CHALLENGE_PAGE`, `OUT_OF_STOCK`). Failures do not overwrite `last_price`; they lower that offer's trust score and back off the interval.
- Robots.txt and ToS are part of the design, not an afterthought: cache robots per host, respect crawl-delay, and prefer official feed/API when a retailer offers one.

## 4. Bad parses are worse than no data
- Sanity gates before any price is written: price within 0.2x-5x of the 30-day median, currency unchanged, title match score above a threshold. A selector break that returns the shipping cost or the list price gets caught here instead of on a chart.
- Keep the raw HTML hash and parsed JSON per sample so a selector regression can be replayed against stored pages.

## 5. Alerts: fire once, against the user's target
- `alert(id, user_id, product_id, target_price, created_at, state, last_fired_at)`. On each new price point, look up alerts for that product (index on `product_id`), evaluate `price <= target`, and write an `alert_event` row.
- Exactly-once is done with a conditional update: `UPDATE alert SET state='firing', fired_for_price=... WHERE id=? AND state='armed'`. Only the worker that wins the row enqueues the notification. Re-arm explicitly when the user raises the target.
- Debounce: a price that oscillates around the target should not fire daily. Require either a new low or N minutes below target, whichever the user chose.

## 6. Matching and de-duplication
- New offers arrive continuously. Match on GTIN first; then a blocking key (brand + first token of title + spec such as size or capacity) and a similarity score. Store the match confidence and leave low-confidence matches out of the comparison table.

## 7. Caching and serving
- Product pages are read-heavy and stale-tolerant for minutes: cache the assembled offer table at the CDN for 60-300 s keyed by product id.
- The history chart is served from a downsampled rollup (daily min/max/avg) and only the last 7 days come from raw points.

## 8. Trade-offs to name
- **Freshness vs politeness:** hourly checks on every alert item is 24x the traffic of daily - cap per retailer and per user.
- **Crawl vs official APIs:** APIs are reliable but limited and sometimes lag; crawl is fresher but brittle. Hybrid: feed when available, crawl as fallback.
- **Exactness of matching vs recall:** more products matched means more comparison value but more wrong charts.

## What the interviewer listens for
- That the crawler has a priority scheduler and per-domain limits, not a cron loop.
- That price history is append-only.
- That alerts are idempotent per user and re-arm deliberately.
- That bad parses are gated, so the data is trustworthy enough to base a purchase on.

**The notification is about to fire, the retailer's page just returned a challenge screen: what gets written to the price history, and what happens to the alert?**
