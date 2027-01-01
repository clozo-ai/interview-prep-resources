# Design a referral program: the system design interview breakdown

**The prompt:** "Existing users invite friends with a link. When a friend signs up and does something real, both get a reward. Design it so nobody farms it."

The interview is about **attribution that survives a week of clicks and cookies**, **fraud that is cheap for attackers and expensive for you**, and **reward issuance that is exactly-once**.

## 1. Clarify in one breath
- Each user has a referral code / link; clicking stores who referred the visitor (30-90 day window).
- The friend signs up → an `invite` record in `pending`.
- A qualifying event happens (first purchase, first order delivered, subscription after 14 days) → reward both sides.
- Rewards are credit or a coupon, with caps and expiry.
- Constraints: invites come from ads, blogs, shares; many clicks, few signups; attackers can make fake accounts.

## 2. Attribution: store it on the visitor, and on the account at signup
- The referral link is `/r/{code}` → set a cookie `ref={code}` (or a signed token) and redirect to the landing page. The cookie is not the source of truth: **server-side record `referral_clicks(code, ts, ip_hash, ua_hash)` and the cookie only carries the code**.
- At signup, read the cookie and write `referrals(id, referrer_id, referee_id, code, state='pending', created_at, qualify_by)`. **Once written it is immutable** — later clicks or a different code do not change it.
- **Attribution rules** (write them down; they are product decisions): last click wins within the window; a user who already has an account cannot be referred; self-referral (same email domain, same device, same payout account) is rejected; an existing customer's new signup is not a referral.
- The `qualify_by` deadline (e.g. 30 days) stops ancient pending invites from being rewarded later.

## 3. Qualification: the event that proves a real user
- The reward should fire on an event an attacker cannot fake for free: a first paid order that is not refunded, a subscription that survives its first renewal, a first payout to the seller. A signup alone is too cheap.
- A consumer listens to domain events (`order.paid`, `subscription.renewed`) and looks up the referral by referee: if `state='pending'` and inside the window and the order is not refunded → `qualified`.
- **Cool-off for refundable events**: for e-commerce, qualify after the refund window, not on the click. For subscriptions, qualify after the first successful renewal.
- State machine: `pending → qualified → rewarded`, plus `expired`, `rejected_fraud`. Each transition is a conditional update on the current state; a replayed event cannot reward twice.

## 4. Rewards: issued once, and visible
- `rewards(id, referral_id, beneficiary, kind, amount, state, expires_at)`, unique on `(referral_id, beneficiary)`. Issuing a coupon calls the coupon service with the reward id as its idempotency key.
- Delivery: immediate credit, a code by email, or a coupon in the wallet. **Show pending referrals to the referrer** ("Maya signed up — you get $10 when her first order ships") — it is the loop that drives more sharing.
- Caps: per referrer per month (e.g. 20 rewarded referrals), per code, global budget. A cap is checked at qualification time under the referrer's row lock.

## 5. Fraud: the part interviewers push on
- **Self-referral**: same device fingerprint, same IP + same card or bank account, email plus-addressing (`a+1@x.com`), disposable domains, same shipping address. Score, don't block on one signal.
- **Farms**: many accounts from one IP/ASN on a referral link spike → rate-limit clicks per IP, and hold rewards for manual or automated review when velocity is abnormal.
- **Recycled cards**: a card used by N accounts is a strong signal; check on the qualifying purchase, not at signup.
- **Clawback**: if the qualifying order is refunded within the window, reverse the reward (`reversed` state), which may take the balance negative — apply as a debit to future rewards.
- **Attribution conflict**: two open tabs with different codes → last click within 30 days wins; write it down so support can explain it.

## 6. Reporting and the rest
- Funnel per code: clicks → signups → qualified → rewarded, per day and per channel. Clicks are high-volume events, so count them in a rollup (per code per hour) rather than a row lookup at read time; sample clicks if needed.
- A referral detail page per user lists invites and states — that is the user-facing explanation for every reward.
- Emails: "your friend joined", "your reward is ready", "your referral didn't qualify because the order was refunded".

## 7. Failure and edge cases
- **Reward issued twice by two events** (`order.paid` replayed): conditional state transition, plus unique (referral_id, beneficiary).
- **Click comes after signup** (cookie lost, different browser): nothing to attribute; do not retro-match by name.
- **Referrer deleted their account**: reward still issues to the referee; the referrer's reward is forfeited.
- **Coupon service down at qualification**: keep the referral `qualified`, retry issuing with the same reward id; the state machine lets the retry be safe.
- **Huge viral spike** (an influencer posts a code): caps are per referrer; the global budget pause is a config flag checked before issuing.

## 8. What separates a strong answer
Immutable attribution written once at signup, qualification on an event that costs the attacker real money, a state machine whose transitions are conditional and idempotent, a reward issuance keyed on a reward id, and a fraud section that names specific signals (plus-addressing, shared devices/cards, velocity) with a clawback path. And a pending state the user can see, because referral programs grow on visible progress.
