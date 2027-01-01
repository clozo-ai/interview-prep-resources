# Design subscription billing: the system design interview breakdown

**The prompt:** "Users subscribe to plans monthly or yearly. You charge them automatically, retry failed cards, prorate upgrades, and never double-charge. Design the billing system."

The interview is about **idempotency**, **time** (billing periods, time zones, proration), and **the ledger being the truth**.

## 1. Clarify in one breath
- Plans: monthly/annual, maybe usage-based add-ons. Price changes over time — a subscription keeps the price it signed up at unless migrated.
- Charge cycle: every subscription has `current_period_start/end`; a job charges when a period ends (or starts, per your model — pick one and say it).
- Failures: card declined → retry with a schedule (day 1, 3, 5, 7) → dunning emails → cancel after N failures.
- Events: upgrade/downgrade mid-period (proration), cancel at period end, refunds, credits, tax.
- Money: amounts in integer minor units, a currency per subscription; the payment provider (Stripe-like) does the actual charge.

## 2. The ledger is the source of truth
- Every money movement is a **double-entry ledger row**: `(id, subscription_id, type, amount, currency, idempotency_key, created_at, invoice_id)`. Balance is derived, never stored as a single mutable number.
- An **invoice** is the document the customer sees: line items (base plan, prorations, discounts, tax) and a total. Payments reference invoices.
- States: invoice `draft → open → paid | void | uncollectible`; subscription `trialing | active | past_due | canceled`.

## 3. The billing clock
- A scheduler ticks (every minute, or daily) and picks subscriptions whose `current_period_end <= now()` and not yet billed for that period: `UNIQUE(subscription_id, period_start)` on invoices makes the tick idempotent — the same period can never be invoiced twice, even if the job runs twice or the process crashes after charging.
- **Advance the period on success, not before**: create invoice → charge → on success set `current_period_start = old end`, `current_period_end += 1 month/year`, `status = active`; on failure set `status = past_due` and schedule the retry. Never leave a subscription billed for a period it did not pay for.
- **Monthly arithmetic** is calendar-aware: Jan 31 + 1 month = Feb 28 (clamping), not +30 days. Store the anchor day.
- **Time zones**: bill in the subscription's timezone, or in UTC and state it; graceful handling of DST (anchor at a fixed local hour).

## 4. Charging and retries — never double-charge
- **Idempotency key** on every charge: `invoice_id` (or `invoice_id + attempt` for retries of the same invoice). The provider dedupes a repeated key; your DB stores the charge id before you act on the result, and a \"pending\" charge is reconciled before a retry is issued.
- Retry on **soft declines** (insufficient funds, timeout) with backoff and a schedule; do **not** retry hard declines (stolen card, invalid number) blindly — mark and ask the user.
- **Webhooks** from the provider (`invoice.paid`, `charge.failed`) are the async truth; verify signatures, dedupe by event id, and make the handler idempotent. The synchronous API response is a hint; the webhook is the record.
- **Reconciliation job**: every hour, compare invoices in `pending` older than X minutes against the provider — settle or retry.

## 5. Plan changes and proration
- **Upgrade mid-period**: charge the prorated difference now (remaining days of the new plan minus unused old plan) and switch the plan immediately; **downgrade**: schedule for period end, no charge now (or credit the difference to next invoice).
- Proration is just line items on the next invoice: `-(old_price × remaining/total) + (new_price × remaining/total)`, in minor units, rounded once.
- **Pause/resume, trials, coupons**: trials = zero-amount invoice created at signup; coupons = a discount line or an applied balance; pause = skip a period without resetting the anchor (say which).

## 6. Dunning and cancellation
- `past_due` subscriptions enter dunning: retries at day 1/3/5/7, emails each time, access policy decided by product (usually keep access during dunning).
- After the final failure → `canceled`, final invoice voided, feature access off.
- **Cancel at period end** = set `cancel_at_period_end = true`; the scheduler does not renew. Immediate cancel = void the unused portion or credit it.
- A **webhook out** to the product on `subscription.updated/canceled` so entitlements follow billing, not the other way around.

## 7. Follow-ups to be ready for
- *"How do you avoid charging twice when the job reruns?"* — Unique invoice per (subscription, period) + idempotency key on the charge + reconcile pending charges against the provider.
- *"What if the provider times out but the charge succeeded?"* — The next reconcile/webhook finds the charge by idempotency key; the key is stored on the invoice before the request.
- *"How do you handle a price change for existing subscribers?"* — Grandfather: the subscription keeps its `price_id`; a migration job moves cohorts explicitly, and the invoice uses the subscription's price, not the plan's current price.
- *"Multi-currency and tax?"* — Store currency on the subscription, amount in minor units, tax as a line item computed by a tax engine; never mix currencies in a ledger.
- *"How do you test the clock?"* — Inject the clock; run a 30-day billing calendar in a test in milliseconds by advancing it.

## 8. What to say first
\"A per-minute scheduler finds subscriptions due for renewal and creates an invoice unique per (subscription, period) so a rerun cannot double-bill. The charge goes to the provider with the invoice id as idempotency key; the response is stored, but the webhook is the truth and a reconciler settles anything pending. On success the period advances; on a soft failure the subscription goes past_due and enters a retry schedule with dunning emails. Upgrades are prorated line items charged immediately; downgrades and cancellations apply at period end. All money lives in an append-only double-entry ledger in minor units, so the balance is always derivable.\"
