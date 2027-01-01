# Design price-drop alerts: the system design interview breakdown

**The prompt:** "Users watch products. When the price drops below what they'd pay — or below the last price they saw — send them an alert. Design it."

The interview is about **a write-heavy watcher list turned into a fan-out**, **storing price history**, and **not waking people up at 3am for a 1% dip**.

## 1. Clarify in one breath
- Input: `watch(user_id, product_id, target_price?, created_at)` and a stream of price updates per product from scrapers or feeds.
- Rules: alert when the current price <= target, or when it drops by at least X% from the last alerted price; only when the product is in stock; not too frequently (at most one alert per product per day).
- Output: a notification (email/push) with the old price, new price, link.
- Scale: 50M watches on 5M products; prices change for thousands of products per minute (sales, flash drops).

## 2. Two separate problems: watch list and price stream
- Do **not** scan all watches on every price change. Invert the relationship: index watches **by product_id**. When product P's price changes, look up the watchers of P and test only them.
- Product → watchers: a list per product in Redis (`watchers:{product_id}` set) for the hot path, backed by a table `watches(product_id, user_id, target_price, last_alerted_price, last_alerted_at)` with an index on `product_id`.
- The price change event (`product_id, new_price, in_stock, ts`) goes to a queue keyed by `product_id` so consecutive changes for the same product stay ordered.

## 3. Testing a watcher is arithmetic, not a query
- For each watcher: `if in_stock and new_price <= target and (last_alerted_at is null or now - last_alerted_at > 24h) and new_price < last_alerted_price` → enqueue alert. Everything is on the watch row; no extra reads besides the batch fetch of watchers for P.
- **Dedupe and cooldown**: `alerted:{user_id}:{product_id}` key with TTL 24 h prevents a second alert while the price flaps; per-user rate limit (e.g., 20 alerts/day, aggregated into a digest beyond that).
- **Digest for heavy watchers**: more than N alerts in a window collapse into one email ("3 of your watched items dropped").

## 4. Keep the price history, not just now
- `price_history(product_id, ts, price)` append-only, partitioned by month; or a time-series store. Needed for sparklines, for "lowest price in 30 days", and for "drop from what the user last saw".
- **Lowest-price window**: store `min_price_30d` per product, updated on write with a sliding window computed by a job. A "price drop" claim must be relative to a stored baseline, not to a number the alert service invented.

## 5. Fan-out and delivery
- Alert events (`user_id, product_id, old_price, new_price`) land on a queue, then group by user so one user's 12 alerts become one email.
- **Workers are stateless**; delivery state (`queued`, `sent`, `bounced`) is on a row so retries do not double-send: the send worker takes a conditional claim on the alert row and uses the alert id as the email provider's idempotency key.
- **Unsubscribes and channel preference** are checked at send time, not at enqueue time — a user who unsubscribed between the drop and the send should not get the mail.
- **Suppress stale prices**: if the alert sits in the queue and the price has moved up by the time it would send, re-check the current price (one cache read) and drop the alert if it no longer qualifies.

## 6. Failure and edge cases
- **Price crawler hiccup** gives a bogus 1-cent price: require two consecutive confirmations or a "sanity band" (reject a price more than 70% below the 30-day median) before alerting.
- **Out of stock** when the price drops: common for flash sales — alert on in-stock only, or offer a "back in stock + price" alert explicitly.
- **Back-to-back drops**: the cooldown means the user sees the first drop and then the next day's; `last_alerted_price` keeps lowering the bar instead of re-alerting the same price.
- **Large fan-out on a popular product** (100k watchers): the change event fans out to a batch consumer that reads watchers in pages of 1000 and filters in memory; do not call an alert API per watcher.

## 7. Follow-ups to be ready for
- *"A product is at its lowest price in 30 days — how do you know?"* — A precomputed `min_price_30d` per product from the history table; the alert compares against that instead of trusting a single scraper reading.
- *"How do you handle a sale that ends in two hours?"* — Add urgency: the alert carries `expires_at` from the promo feed; the digest sorts by time left.
- *"How do you keep email costs down?"* — Per-user daily cap with digesting, and the cooldown dedupe; the cap is on the watch row's `last_alerted_at` plus a Redis counter per user per day.
- *"How do you test it?"* — Replay a day of price events through the filter; assert one alert per watch per cooldown, and that a flap (100 → 101 → 99 → 100 in a minute) alerts once.
