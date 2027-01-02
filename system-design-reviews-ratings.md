# Design a product reviews and ratings service: the system design interview breakdown

**The prompt:** "Design reviews and ratings for a large marketplace. Buyers rate products from 1 to 5 stars and write reviews with photos. Product pages show an average, a histogram and sorted reviews; sellers want to reply, and some reviews are faked."

The interview is about **an aggregate that must stay consistent with its source rows, a read path that is 99% per-product, and moderation and fraud on the write path**.

## 1. Clarify in one breath
- Actors: buyer (write review, upload photos, edit), seller (reply), moderator (approve/hide), other buyers (read, mark helpful, report).
- Objects: `review` (product, buyer, order ref, rating, title, body, photos, status, version), `reply`, `helpful vote`, `aggregate` (product: count, sum, histogram 1-5, average), `abuse report`.
- Targets: product page review list p99 <200ms; aggregate accurate within seconds; only verified purchasers label; one review per order item; fake-review defenses.

## 2. Verified purchase and one review per item
- A review references the `order_item` it came from. Enforce "one review per order item" with a unique key on the item id - retries and double taps cannot create two. Reviews without an order item can be allowed but are marked `unverified`.
- Editing a review updates it in place with a version and an edit history (at least the previous value and time), because "the seller changed the review after the reply" is a real dispute. Deleting is soft (hidden) so aggregates and history survive audits.

## 3. The aggregate problem
- The average and histogram on the product page are a projection over reviews; recomputing from 50k rows per view is too slow. Keep an `aggregate` row per product, updated on review create/update/change-status.
- Doing that update inside the same transaction as the review row is the simplest correct way: both live in the same shard/partition keyed by product_id, and the aggregate update is `count = count + 1, sum = sum + rating` etc. Under high write traffic on one hot product, a row lock serializes - acceptable, or shard the aggregate in N delta rows and sum on read.
- Status changes (approved, hidden, photo removed) must adjust the aggregate by the delta of the old and new state, not by recounting. Store the previous rating/status on the event so the delta is explicit.
- Evening out drift: a nightly job reconciles the aggregate against `SELECT count(*), sum(rating), ... FROM reviews WHERE status='visible' GROUP BY product` and logs/corrects differences. That catches bugs without recomputing on every read.

## 4. Read path and sorting
- 99% of reads are "reviews for one product, sorted by newest / most helpful / rating". Keep the review list indexed by `(product_id, status, created_at)` in the relational DB for newest, and a secondary index for helpful votes; for "most helpful", maintain a computed sort key updated on vote (or a materialized ranking refreshed periodically, with the caveat that it lags).
- Photos are in object storage with CDN URLs; review rows reference keys. Full-text search inside reviews is a separate search index, scoped by product.
- Cache the first page of reviews and the aggregate per product at the edge with a short TTL (30-60s); invalidation is by TTL rather than purge, which is fine for reviews.

## 5. Moderation and fraud
- Moderation: auto-check text against profanity/PII patterns, then queue for human review or auto-publish with report-based takedown. Status: `pending`, `visible`, `hidden`, `rejected`. Only `visible` counts toward the aggregate.
- Fake reviews: signals like burst of 5-star reviews on a new product from new accounts, same IP/device, review text duplicated, verified-purchase ratio. Compute per product and per reviewer; a fraud score can demote rather than delete, and the UI can show "verified purchase" badges.
- Rate limits per buyer and per account; one review per order item is the strongest anti-spam primitive a marketplace has.

## 6. Seller replies and helpful votes
- Seller reply is one per review (editable), stored with the seller id and timestamp, shown under the review. Only the seller of the product can reply, verified by the product's seller id.
- Helpful votes: one per user per review (unique key), counter on the review updated in the same shard; vote toggles decrement. Because counters are approximate under contention, the vote table is the truth and the counter can be reconciled.

## 7. What the interview is really checking
- Aggregate as a projection updated by delta in the same transaction as the source row, with drift reconciliation.
- One-review-per-order-item uniqueness and verified purchase labeling.
- Hot-key handling (aggregate sharding) and read caching.
- Moderation status gates the aggregate; fraud signals and rate limits.
- Reviews as immutable-ish with edit history; seller reply constraints.

**Trade-offs to name:** aggregate in the review transaction (consistent; hot row) vs async stream aggregation (cheap; lag) vs sharded deltas (scales; read cost); compute helpful ranking on write (fresh; contention) vs periodic materialization (cheap; staleness); pre-moderation (safe; slow publishing) vs post-moderation (fast; takedown risk); hard delete vs hide (audit vs privacy requests).

## 8. Follow-up that separates candidates
"A seller gets 2,000 five-star reviews in an hour on a new product and the product page aggregate jumps to 4.9; an hour later moderation hides 1,500 of them." Answer: hiding is a status change with a delta to the aggregate (count and sum and histogram bucket) done in the transaction; the nightly reconcile confirms; the fraud score demotes the remaining suspicious ones for review; and the UI shows the verified-purchase share so buyers see the mix.

## 9. The 60-second summary
Reviews are keyed to order items with a unique constraint; the product aggregate is a projection updated by delta in the same transaction (or sharded deltas for hot products) and reconciled nightly; reads are per-product cached at the edge with an index per sort order; moderation status gates the aggregate and fraud scores demote suspect reviews; seller replies and helpful votes have uniqueness constraints; photos live in object storage behind CDN.
