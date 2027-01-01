# Design a price tracker: the system design interview breakdown

**The prompt:** "Users add product URLs and get alerted when the price drops. Design it."

The trap is "a cron job that scrapes every hour". The interviewer wants **crawl scheduling by change rate, polite fetching, dedupe, and a reliable alerting pipeline with idempotency**.

## 1. Clarify in one breath
- Input: a product URL on a supported site (or 30 sites to start). Output: a price history per product and an alert when the price hits the user's threshold.
- Scale: 10M tracked URLs, most unchanged for days, some flash-sale items changing every few minutes.
- Freshness: popular/flash-sale items every 5–15 minutes; long-tail every few hours; anything can be pushed to "check now" by a user action.
- Alerts: email/push, at most one per (user, product, price) per day unless it's a new low.

## 2. Fetching politely (the part that gets you marks)
- **Per-domain rate limits and concurrency caps** tracked in a token bucket; robots.txt respected; an identifying User-Agent with a contact URL.
- **Scheduling by change rate:** each URL has a next_check_at = last_check + interval, where the interval adapts — halve it after a price change, double it (up to e.g. 12h) after N unchanged checks. Store in a priority queue (a Redis sorted set keyed by next_check_at).
- Workers pull due URLs in batches, fetch through a queue, and write results back. Failed fetches get exponential backoff plus a few retries, then a flag on the product.
- Rendering: static HTML for most sites; a headless browser only when the price is rendered by JS — a separate, heavier worker pool for those.
- **Extraction:** per-site parser configs (CSS selector or JSON path to price), with a sanity check — if the parsed number is 0 or moved by >80% in one step, treat as parse error and alert, not as a price drop.

## 3. Storage and dedupe
- **Product table** keyed by canonical URL (normalize query params, strip tracking). Two users tracking the same URL share one product row and one crawl — this is the biggest cost lever.
- **Price history** is append-only: (product_id, ts, price, currency). Write only when the price *changes* — plus a heartbeat column for last_checked.
- Dedupe alerts: an alert key of (user_id, product_id, price_cents, day) with an idempotent upsert so a retried job never double-sends.

## 4. Alerting pipeline
- On a price change: compare against each follower's threshold / target → enqueue alert events on a queue.
- A notification worker formats and sends, with a **quiet-hours** rule and a per-user rate cap (e.g. 10 alerts/day), and records delivery status.
- **At-least-once delivery** on the queue + idempotency key in the sender = effectively exactly-once.
- Fan-out: a hot product with 100k followers should not produce 100k synchronous sends — batch by template and hand to the mail provider in chunks.

## 5. Follow-ups you should expect
- *"The site changes its HTML."* Parser configs are versioned per site; a canary subset is parsed on deploy and a mismatch rate over threshold pauses that site's alerts rather than sending wrong prices.
- *"How do you handle flash sales?"* Detect: if a product's price changed in the last hour, its interval drops to 5 minutes and it moves to a hot queue with higher fetch concurrency.
- *"How do you keep crawl cost down?"* Share crawls across users (dedupe by URL), adapt interval per product, and skip sites that return "no price" repeatedly.
- *"What about currency and locale?"* Store price in minor units with currency code; convert only for display, at alert time, with the rate recorded.
- *"How would you page a user who is asleep at 3am?"* Quiet hours: queue the alert to the user's morning window unless it's a "new all-time low" they opted into.

The answer that lands: a priority queue over deduplicated products with adaptive intervals and per-domain politeness, change-only price history, an idempotent alert pipeline, and a parser that fails loudly rather than sending false drops.

---
*More breakdowns like this: [interview.clozo.ai/q](https://interview.clozo.ai/q/?utm_source=github&utm_medium=repo&utm_campaign=repo-guides&utm_content=price-tracker)*
