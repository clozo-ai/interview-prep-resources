# Design shipping rates at checkout: the system design interview breakdown

**The prompt:** "At checkout, given a cart (items, weights, destination), show the shipping options and their prices — standard, express, free over $50 — before the user pays. Design it."

The interview is about **external carrier APIs**, **caching a combinatorial space**, and **the price you show must be the price you charge**.

## 1. Clarify in one breath
- Input: cart (SKU, quantity, weight, dimensions), destination (country, postcode), maybe service level.
- Output: a handful of options (carrier, service, price, ETA in days), or "pickup only".
- Rules: free shipping above a threshold, flat-rate boxes, carrier rate tables, negotiated discounts, dimensional weight.
- Constraints: carriers are slow (100-500 ms), rate-limited, and flaky. Checkout must show rates in well under a second.
- The quote must be **reproducible at label purchase** — the price shown must be the price charged.

## 2. The shape: quote, cache, and re-price at purchase
- **Quote endpoint**: `POST /shipping/quotes {cart, destination}` fans out to carriers in parallel with a short timeout (e.g., 800 ms) and returns the options, tagged with a `quote_id` that encodes the inputs, the carrier, the service and the expiry.
- **Cache the combinatorial space**: rates depend on weight bucket, dimensions bucket, zone and carrier. Round weights up to the carrier's billing increment (e.g., 0.5 kg) and store a table keyed by `(carrier, service, zone, weight_bucket, dim_bucket)`. Most carts hit a cached cell. TTL hours-to-a-day; a carrier rate change is a cache-version bump.
- **Zone lookup**: postcodes to zones from a carrier's zone file; load it at boot and refresh daily. Do not call the carrier for a zone.
- **Parallel with a deadline**: `asyncio.gather` (or Promise.all) with `return_exceptions=True`, and drop the slowest after the deadline — a partial list of options is fine, an empty page is not.

## 3. Free shipping and rules are yours, not the carrier's
- Evaluate promotions server-side against the cart subtotal (after discounts, before tax — pick one and document it): free standard shipping over $50, flat rate, free pickup. Those are line items you compute, then merge with the carrier quotes.
- **The cheapest option wins the default selection** but never silently — show the paid express option so the user can choose.

## 4. The quote must hold until the label
- Store the quote: `quotes(id, cart_hash, destination, carrier, service, price_cents, expires_at)`. The order keeps `quote_id`.
- At purchase, the label service re-quotes that carrier+service; if the price moved within a tolerance, absorb it (that was the promise); if it moved beyond tolerance, flag for review rather than surprise the customer. Say "the carrier's rate can change between quote and label — we cap the customer at what we showed".
- **Idempotent label purchase**: the order id as idempotency key so a retry does not buy two labels.

## 5. Failure and degradation
- **Carrier timeout / 5xx**: skip it, show the rest; if all fail, fall back to the cached table estimate and mark the option "price may change". Never block checkout on a carrier.
- **Partial address**: quote against the postcode only for estimates; re-quote once the full address is entered.
- **Rate limits**: a per-carrier token bucket and a circuit breaker; if a carrier trips, quote from cache only for a few minutes.
- **Precision**: money in integer cents, never float; round once, at the end.

## 6. Follow-ups to be ready for
- *"How do you handle 10,000 checkouts a minute at peak?"* — Cache hit rate is the answer: rounded buckets + zone + service; a background job pre-warms the popular cells and carrier quotes are per-cell, not per-user.
- *"How do you avoid showing a price you then can't honour?"* — The quote is stored with an expiry and the purchase re-price compares against it with a tolerance; the customer never sees a surprise.
- *"Multiple packages?"* — A cart can split into shipments (hazmat, oversize, different warehouses); quote per shipment and sum, and show "arrives in 2 shipments".
- *"International?"* — Duties and taxes are a separate line (DDP vs DDU), computed by a tax service on the landed cost; do not fold them into shipping.
- *"How do you test it?"* — Contract tests against recorded carrier responses (sandbox), plus promos as table-driven cases and a cache-hit assertion in load tests.

## 7. What to say first
"Quote endpoint fans out to carriers in parallel with a deadline, caching rate lookups in tables keyed by carrier, service, zone and rounded weight/dimension buckets, so most checkouts are cache hits. Promotions like free shipping are computed server-side and merged with the carrier options. The chosen quote is stored with an expiry and the order references it; label purchase re-quotes and absorbs small changes, with the order id as idempotency key. If a carrier times out it is skipped, and a cached estimate is the fallback — checkout never blocks on a carrier."
