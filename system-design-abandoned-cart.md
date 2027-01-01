# Design abandoned cart recovery: the system design interview breakdown

**The prompt:** "A shopper adds items to a cart, leaves, and does not check out. The store wants to bring them back — an email, a push, maybe a discount. Design the system."

The interview is about **detecting intent cheaply**, **a scheduler that wakes at the right moment without sending duplicates**, and **measuring whether any of it worked**.

## 1. Clarify in one breath
- Cart exists client-side and server-side; a shopper is identified only when logged in or when they give an email.
- Abandon = a cart with items, no order, no activity for N minutes (say 2 hours), still valid (items in stock, price not wildly changed).
- Recover = send at most one reminder per abandonment (maybe 2 in a sequence: 2h, 24h), maybe with a small incentive, with a link back to the exact cart.
- Measure = did the shopper return and order within the attribution window, and how many orders would have happened anyway (holdout).

## 2. Cart identity is the hard part — decide it first
- A logged-in user has a `cart_id` on the server, updated on every add/update. An anonymous user has a cookie/device `cart_key`.
- On login, **merge** the anonymous cart into the user's cart (union items, adjust quantities). This is where subtle bugs live: the merge must be idempotent and keep the newest quantity per line.
- **Email capture** is what makes recovery possible: an email field at cart, a "notify me" opt-in, or an email from a previous order matched by cookie/device. If there is no email and no push token, you cannot recover that cart — say so and move on.

## 3. Detecting abandonment without a cron per cart
- Write `cart_activity(cart_id, last_event_at, item_count, email, state)` on every cart mutation (add, qty, remove, checkout start). Redis with a TTL or a table with an index `(last_event_at)`.
- A **sweeper** runs every minute: find carts where `last_event_at < now() - 2h` and `state='active'` and `item_count>0`. Do not scan the whole table — query by `last_event_at` window, and set `state='candidate'` in the same step so a cart is picked exactly once.
- Better: a **delayed job per cart mutation** — on add, schedule a wake at `now()+2h` keyed by `cart_id` with the latest `version`; when it fires, compare the cart's last activity to the scheduled time; if it moved, drop (a newer job exists). This is "debounce on a queue" and it is O(1) per active cart instead of a scan.

## 4. Eligibility: the rules that stop annoying people
A candidate becomes a send only if all hold:
- No order placed since the cart was last touched (`orders` lookup by cart id).
- Not in an active checkout (a payment attempt in the last 15 min).
- **Frequency cap**: no recovery message in the last 48 h (or 7 days for the second nudge), regardless of which cart.
- **Sequence rule**: first reminder at 2h, second at 24h only if still abandoned and eligible; never more.
- **Consent and opt-out**: marketing consent on file, suppression list honoured, unsubscribe link in every email.
- **Inventory and price sanity**: items still in stock; if the price dropped, say it; if it went up more than X%, re-check the message text so you do not promise a price you no longer honour.

## 5. The send and the link back
- The message carries a **recovery token** (`/r/{token}` → resolves to the cart, restores it into the shopper's session, redirects to cart page). The token is signed and expires in ~7 days; it must not be guessable (it is the cart id, signed).
- Sending goes through the email/push provider with a template containing the cart contents and product images. **Queue it**; a slow provider should not block the sweeper. Track message id per cart so a duplicate can be suppressed.
- If items changed or sold out between detection and send, either recompute the message from the live cart or skip — never send a list of products that are gone.

## 6. Measuring it, and the experiment that makes it credible
- Attribution: an order placed within 72 h of a message that includes the recovery token (or touches the linked cart) counts. Store `message_id` on the order at checkout for a clean join.
- **The counterfactual**: some shoppers would have come back anyway. Randomise a small holdout (say 5%) of eligible carts receive no message; the lift is conversion(sent) − conversion(holdout). Without a holdout you are reporting correlation as revenue.
- Incrementality by discount: the "15% off" nudge lifts the recovery but may just discount orders that would have happened. Holdout per treatment arm answers it.
- Keep dashboards per step: candidates per hour, eligible after caps, sent, opened, clicked, recovered order value, recovered margin.

## 7. Failure and edge cases
- Shopper abandons twice with two carts: the frequency cap and a "latest cart wins" rule keep it to one message.
- Email bounced or invalid: mark the address `hard_bounce`, suppress future sends to it.
- Shopper checks out between the sweeper writing `candidate` and the send: the pre-send check of `orders` catches it (this is the duplicate-order-after-cancel bug in reverse).
- The cart is from a rare device with no email: skip; do not invent identity by IP.
- Clock skew between app servers and the sweeper: compare server-side timestamps only.

## 8. What separates a strong answer
Cart identity and merge (and the honest "no email, no recovery"), debounce on a delayed queue instead of a scan, an explicit eligibility rule set with a frequency cap that is checked at send time, a signed recovery token that restores the cart, and a holdout so the recovery number is real lift and not a headline. Mentioning that the discount is a treatment you should test separately is the senior touch.
