# Design gift cards: the system design interview breakdown

**The prompt:** "People buy gift cards, send them by email, and the recipient spends them over several orders. Balances must never go negative, a card must never work twice, and the issuer must be able to say exactly what is outstanding. Design it."

The interview is about **a stored-value ledger with a redemption race**, **a code that is both secret and handed around**, and **liability reporting** — money you owe but have not been spent yet.

## 1. Clarify in one breath
- Buy: pick an amount/design, pay, get a code (or a scheduled delivery to a recipient email).
- Redeem: at checkout, apply a card (fully or partially), sometimes several cards on one order.
- Balance: the recipient can check it; merchants can refund back to the card.
- Constraints: one card can be redeemed concurrently from two devices; partial balances are common; cards expire (or not, by law in many places); the code is a bearer instrument — whoever has it can spend it.

## 2. The card is a ledger account, not a number that gets edited
- `gift_cards(id, code_hash, currency, initial_cents, state, expires_at, order_id)` and `gift_card_entries(id, card_id, amount_cents, ref_type, ref_id, created_at)`.
- Balance = `SUM(entries)`; redeem is a negative entry, refund-to-card a positive one, expiry a separate state not a zeroing entry (auditors want to see the balance that was forfeited).
- **Never `UPDATE balance = balance - 50`.** Under concurrency you lose updates or go negative. Either a serializable transaction with a row lock on the card, or an `available_cents` column with `UPDATE ... SET available_cents = available_cents - :amt WHERE id=:id AND available_cents >= :amt` — the `WHERE` is the no-negative guarantee and the row count tells you if it failed.
- Entries reference `(ref_type='order', ref_id)` with a **unique index** `(card_id, ref_type, ref_id)` so a retried checkout cannot redeem the same order twice.

## 3. The code: secret, hashed, and rate-limited
- Generate 16-20 chars from a CSPRNG with a check character (avoid ambiguous chars 0/O, 1/I). Store only a hash (`code_hash`), display the plaintext once (in the email) — the code is a password.
- **Brute force**: a 16-char base32 code is ~80 bits, fine; the real risk is credential stuffing against the balance endpoint. Rate-limit lookup per IP and per session, and require a login for balance checks.
- Cards can be forwarded, so "ownership" is whoever holds the code: do not bind a card to an account permanently; optionally attach it to the purchaser for support lookups only.
- The email/PDF must be one-time-viewable if you want to hide the code from inbox previews — a signed link that shows the code once.

## 4. Checkout: apply, reserve, then capture or release
- Applying a card is a **reservation**, not a redemption: on checkout start, insert a hold entry `pending` for the amount used, with a 15-minute expiry. Balance shown as `available = sum(posted) − sum(pending holds)`.
- Payment flow: reserve cards, charge the remainder to the card on file, then on successful charge **post** the holds (convert to entries); on failure or timeout **release** them (delete/mark expired). The user sees "gift card applied" immediately; the money does not actually leave until the charge succeeds.
- **Partial use**: an order of $70 with a $50 card charges $50 gift + $20 card. The remaining $0 on the card is `state='redeemed'`; if the order is refunded, refund to the original gift card (entries +$70 split back to gift card and payment method proportionally — policy, but state it).
- **Multiple cards on one order**: apply in the order the user picks, each as its own reservation; the payment for the remainder happens once.

## 5. Liability: the number finance cares about
- Outstanding liability = `SUM(posted entries)` across all active cards, reported daily as a rollup (`gift_card_liability_daily(date, currency, outstanding_cents, redeemed_cents, expired_cents)`). Never a live full-table sum for reporting.
- Breakage (unredeemed, expired) is revenue recognised per policy, with jurisdiction rules: in many US states gift cards cannot expire within 5 years, and unclaimed balances escheat to the state. Say that expiry is a per-country policy flag, not an `if` in the checkout.
- **Card-level events** (issued, redeemed, refunded, expired, adjusted by support) go to an audit log with actor — support adjustments are where fraud lives.

## 6. Failure and edge cases
- **Same card redeemed on two devices at once**: the conditional `UPDATE ... WHERE available >= amt` lets one through, the second retries or fails with "insufficient balance".
- **Charge succeeds, hold post fails**: the hold is durable and expires; a reconciliation worker posts any hold whose payment captured (using the unique (card_id, ref) index) — never re-charge.
- **Code guessed or leaked**: support can freeze (`state='frozen'`), re-issue a new code for the remaining balance (new card, old entries transferred), and void the old one — every step logged.
- **Order refunded after expiry**: refund-to-card reopens the state or issues a store credit — decide and write it in the policy.
- **Double-click on "Redeem"**: idempotency key on the checkout, and the unique (card_id, ref_type, ref_id) index.

## 7. What separates a strong answer
A ledger with a conditional update (or row lock) instead of a mutable balance, entries unique per order so retries are safe, checkout as reserve → capture/release rather than immediate redemption, hashed codes with rate limiting, and a liability rollup with expiry-as-policy. The reserve step and the refund-to-original-card rule are the two details that show you have actually shipped a wallet.
