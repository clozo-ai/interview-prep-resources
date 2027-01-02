# Design a wishlist service: the system design interview breakdown

**The prompt:** "Shoppers save products to a wishlist - sometimes thousands of items - share it with friends, and get an alert when a saved item drops in price. Design it."

The interview is about **a write-light, read-heavy list that fans out into price alerts**, plus privacy controls on a shared object.

## 1. Clarify in one breath
- Actors: shopper (add, remove, reorder, share), friend (view shared list), price watcher (raises alerts), catalog (product updates, deletions).
- Objects: `wishlist` (owner, name, visibility, share token, created_at), `item` (list, product_id, added_at, note, price_at_add, priority), `alert subscription` (user, product, threshold).
- Targets: add/remove under 200ms; list read under 300ms for 500 items; price alerts within minutes of a price change; private lists never leak through a share link that was revoked.

## 2. Storage choice: a relational table, not a blob
- One row per `(wishlist_id, product_id)` with a unique key. That gives idempotent adds ("tap twice, one item"), easy removal, and cheap counts. A JSON blob per wishlist is tempting but breaks pagination, concurrent edits and per-item notes.
- Keep a `added_at` (and a manual `position` if reordering matters) indexed by `(wishlist_id, added_at desc)` for the default view. Cap list size per user (say 5,000 items) and cap add rate to stop scraping bots.
- Product details (name, price, image) are not copied into the wishlist row except a cached snapshot: the page joins against the catalog service or a product cache. Snapshots are useful for "price when you saved it" - a single number per item.

## 3. Reading a list fast
- The common read is "show my list, newest first, with current price and stock". Fetch item rows by user page (50 at a time), then batch-fetch product cards from the catalog cache by ids. Two round trips, no N+1.
- Cache the rendered first page per user for a short TTL and invalidate on write. Because lists change rarely, hit rates are high, and the cold path is still fast.
- Price and stock are read live from the product card cache, so a list never shows a stale price that contradicts the product page.

## 4. Sharing with privacy that holds
- A share is a token on the wishlist: `visibility=shared` plus a random high-entropy token, and a read endpoint that only looks up by token. No enumeration of ids, and revoking sets visibility back to private and rotates the token.
- Friends see product names and prices but not the owner's notes by default; notes can be toggled to visible. The owner is notified or not by preference.
- Optional: collaborators can add items to a shared list (baby registry, wedding list). Then writes need a membership check on every mutation and an `added_by` column - a one-line change now that is painful to retrofit later.

## 5. Price-drop alerts without a storm
- Rather than each user polling every saved product, subscribe to catalog price events. On a price change for product P, look up the interested subscribers (an index on `product_id` for alert rows, or an inverted index if you need scale), and publish an alert job per user.
- Store the price at add time and a threshold; by default alert when the new price is lower than `min(price_at_add, last_alerted_price)`. That prevents alerting again on a 1-cent wobble after the first drop.
- Debounce per user: at most one alert email or push per user per day, batched across products. A big sale would otherwise send a hundred notifications.
- Unsubscribe and "remove item" both unsubscribe from that product - delete the alert row with the item, or keep an orphan cleanup that removes alerts with no matching item.

## 6. Catalog churn and edge cases
- A product can be deleted or go out of stock. Deleted: mark the item as unavailable, show it greyed at the bottom, never crash the page. Out of stock: show "back in stock" subscription, which is the same alert machinery with a different trigger.
- When a shopper opens a shared link while logged in, a one-tap "copy to my list" writes a new list of their own - the shared list is read-only for viewers.
- Analytics: count adds, removes and conversions (item bought within 7 days of adding). That feeds the recommendation and marketing teams; keep events separate from the operational table.

## 7. What the interview is really checking
- Row-per-item schema with a unique key, not a JSON blob, and paginated reads joined to a product cache.
- Share via high-entropy token and revocable visibility; collaborator membership check.
- Price alerts driven by catalog change events, per-user debounce and a monotonic threshold.
- Edge cases: deleted products, out-of-stock subscriptions, copy-to-own-list for viewers.
- Rate limits and size caps against bots.

**Trade-offs to name:** per-item rows (flexible, more rows) vs blob (compact, no concurrent edit); join product cache on read (fresh) vs snapshot only (cheap, stale); event-driven alerts (scalable, more moving parts) vs nightly price diff (simple, slow); private-by-default share (safe) vs public links (social, leaks if guessed).

## 8. Follow-up that separates candidates
"A product's price changes 40 times in a flash sale and 250,000 people have it on a wishlist." Answer: the catalog emits one change event per price update, the alert service debounces per user-per-day and batches across products, and the threshold only fires when the new price is below the lowest alert price so far - a queue drains ids in chunks with backpressure, and an alert explosion becomes at most one batched notification per user.

## 9. The 60-second summary
A wishlist is a table of (list, product, added_at, note) with a unique key, read in pages and enriched from the product cache; sharing is a high-entropy token with revocable visibility and optional collaborator membership checks; price alerts subscribe to catalog change events, throttle per user and use a monotonic lowest-price threshold; deleted and out-of-stock products are displayed gracefully with back-in-stock subscriptions; caps and rate limits protect against bots.
