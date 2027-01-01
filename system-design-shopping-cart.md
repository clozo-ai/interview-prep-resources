# Design a shopping cart: the system design interview breakdown

**The prompt:** "Design the cart for an e-commerce site. Users add items on phone and laptop, come back days later, and check out."

It looks like CRUD. The interview is really about guest carts merging on login, price and stock changing under the cart, and not letting a cart reserve inventory you don't hold.

## 1. Clarify in one breath
- 50M users, ~1M active carts at any time, peak 10k adds/sec on a sale day.
- Guest cart (before login) and logged-in cart; the same cart across devices once logged in; merging on login.
- Items are unique SKUs, quantity per SKU, some with options (size, colour). Cart lives ~30 days.
- Prices are display-time; stock is confirmed at checkout, not when added to cart (say this out loud — it's the key decision).

## 2. The core model and flow
- **Cart row**: `cart_id`, `user_id` (nullable for guest), `created_at`, `updated_at`, `currency`, `status` (active / converted / merged). One active cart per user.
- **Cart line**: `(cart_id, sku, options_key)` unique, `qty`, `unit_price_snapshot`, `added_at`. The `options_key` (a hash of the chosen options) is the uniqueness key so the same SKU in two sizes are two lines.
- **Add to cart**: upsert by `(cart_id, sku, options_key)` — increment qty with a cap (e.g. ≤ 10, ≤ stock-on-hand at display). Return the line, not the whole cart.
- **Guest**: cart id stored in a cookie/localStorage and sent with each request; server-held cart with `user_id = NULL`. No account needed.
- **Login merge**: move the guest cart lines into the user's cart. For each SKU present in both: `qty = min(sum, cap)`; the rest are appended; the guest cart is marked `merged` and the cookie is cleared. Merging must be **idempotent** — a retried request must not double quantities.
- **Checkout**: convert the cart to an order — take a snapshot of lines + prices at that moment, and only then reserve stock in the order flow.

## 3. The hard parts the interviewer is looking for
- **Price changes while in the cart**: the cart stores the price *as of when it was added* for display, but the order is priced at checkout time from the catalogue. Say whether the user is shown "price changed" when it moved — that's a product decision, and the design must support it (compare snapshot vs current on cart render).
- **Stock is not reserved by the cart**: reserving at "add" means abandoned carts hold inventory and a sale day sells out with zero orders. Reserve at checkout (with a short TTL hold on the order, e.g. 10–15 minutes). The cart can still show "2 left" from a cached availability figure.
- **Merging guest and user carts**: the classic follow-up. Rules: sum quantities, cap at limit, keep the most recent price snapshot, delete or tombstone the guest cart; make it idempotent with a merge token.
- **Concurrency**: two devices add the same SKU at once → the upsert's `ON CONFLICT ... DO UPDATE SET qty = qty + excluded.qty` (bounded under the cap) is atomic; no read-modify-write race.
- **Idempotency of "add"**: a flaky mobile network retries the request — a client-generated request id or `+1` semantics with a debounce; at minimum, the click handler disables and the API is a single upsert.
- **Abandoned carts**: don't scan the whole cart table for reminders — an index on `(status, updated_at)` or a scheduled event per cart; expire after 30 days with a TTL/lifecycle job.
- **Hot SKUs on a sale day**: one popular item's cart lines become hot rows. Spread by keeping only the cart-id row hot rarely — the write is per (cart, sku), so it's per user; the hot read is product page availability, not the cart.

## 4. Storage and scale
- Cart is a small document by nature: a Redis hash (`cart:{id}` → field per line) gives O(1) add and cheap reads; persist to the DB asynchronously (write-behind) or on checkout.
- If Redis is the source of truth, make it a replica with AOF, a 30-day TTL, and DB write-through on every change so a flush loses at most seconds. Or keep it in the DB with Redis as cache — either is defensible if you name the trade-off.
- Read path: the cart page is one `HGETALL`/query by `cart_id`; line count is bounded (a few dozen), so no pagination needed.
- Indexes: `carts(user_id) WHERE status='active'`; `cart_lines(cart_id)`.

## 5. Failure modes worth naming
- **Merge race**: user logs in on two tabs and both trigger merge → one merge wins (a lock on `user_id` or a merge token in the guest cart), the other is a no-op.
- **Cart points at a deleted SKU**: render it as unavailable, let it be removed at checkout; don't crash the cart render on a missing product.
- **Currency change** (user travels): cart currency is fixed at creation; show a note or re-price at checkout — pick one and say it.
- **Cookie lost**: guest cart is lost; that's why the "sign in to save your cart" nudge exists once there are ≥1 lines.

## 6. What a strong answer sounds like in 60 seconds
"Cart is keyed by cart_id, lines keyed by (sku, options) with an atomic upsert and a qty cap. Guests get a server cart tied to a cookie; on login we merge lines idempotently — sum with a cap. Price is snapshotted for display but the order is priced at checkout, and stock is only reserved at checkout with a short hold. 30-day expiry, one active cart per user, Redis for speed with durability behind it."

**Follow-ups to expect:** merge rules when quantities exceed the cap; how you show "price changed since you added it"; how you make checkout safe when two users have the same last item in their carts (first to reserve wins; the other sees sold out at checkout); how you handle a cart with 500 lines (pagination + a line cap).
