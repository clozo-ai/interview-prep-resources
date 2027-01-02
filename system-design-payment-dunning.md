# Design a payment dunning and retry system: the system design interview breakdown

**The prompt:** "Your monthly subscriptions are paid by card. Around 4% of charges fail, most of them recoverable. Build the system that retries, notifies the customer and decides when to cancel the subscription."

The interview is about **a state machine per invoice, retry timing, idempotency with a money-moving gateway, and knowing when to stop**.

## 1. Clarify in one breath
- Actors: customer (updates card, pays), billing engine (creates invoice), payment gateway (charges, throttles), the dunning scheduler (retries, notifies), support (sees the whole history).
- Objects: `invoice` (id, subscription, amount, due_at, status), `attempt` (invoice, gateway, idempotency_key, amount, outcome, decline_code, at), `retry_plan` (attempt number, scheduled_at, template), `card`.
- Targets: no double charge ever; most recoveries within the first three attempts; customer is never charged twice in a day for one invoice; cancellation only after the plan is exhausted.

## 2. Distinct decline classes drive everything
- **Soft declines** (insufficient funds, processing error, network timeout) deserve retries. **Hard declines** (stolen card, closed account) are pointless to retry - the only fix is a new card, so go straight to "please update your card".
- The gateway returns a code and often a category. Map codes to classes with a table you can update without deploying code, and store the raw code on the attempt. Declines you don't recognise default to soft with a low retry count.
- This one decision cuts wasted retries by a large margin: retrying a stolen card is noise for the customer and cost for you.

## 3. The invoice state machine
- `open` -> `paid`, or `open` -> `retrying` -> `paid` / `failed`; `failed` -> `paid` (late payment) -> `refunded`. Illegal transitions are rejected in code, not by convention, and every transition writes an event.
- The subscription's status is derived: `active`, `past_due`, `canceled` (after the plan ends), `recovered`. Side effects (feature access, emails) subscribe to transitions rather than being triggered inline in the charge call.
- Every attempt is keyed by `(invoice_id, attempt_number)` and sits on a unique index, so a scanner that runs twice cannot create attempt 4 twice.

## 4. Scheduling retries without a pile-up
- A retry plan is a fixed table per invoice: day 1, day 3, day 5, day 7, then final attempt on day 10. Store `scheduled_at` on the next attempt row; a poller (or delayed job with a visibility timeout) picks rows where `scheduled_at <= now()` and `status='pending'`.
- Claim the row atomically (compare-and-set on status to `in_progress` with a lease) so two workers never charge the same invoice. If the worker dies mid-call, the lease expires and the attempt is re-checked via the gateway's idempotency key rather than blindly re-charged.
- Deliver the idempotency key to the gateway on every retry of an in-flight charge. A timeout does not mean failure; it means "unknown", and the gateway is the one who knows.

## 5. Notifications and the customer experience
- Each failed attempt schedules a message with a template chosen by attempt number and decline class: "your card on file was declined" at attempt 1, "last chance" at the final attempt. One message per failure, deduplicated by `(invoice, attempt)`.
- When a new card is added, charge immediately instead of waiting for the next scheduled retry, and cancel the pending ones. The customer just did the hard part - reward it fast.
- A billing portal shows the invoice, the attempts with dates and decline reasons, and the retry date. When support gets a call, the whole history is one screen.

## 6. Money-safety and reconciliation
- The ledger records the payment only after the gateway confirms, keyed by gateway charge id (unique). A nightly reconciliation pulls gateway settlements and matches them to attempts; anything unmatched is flagged, not silently fixed.
- Refunds and partial payments are new rows referencing the invoice, never edits to the original attempt. Amounts are integers in the minor unit, currency stored with them.
- Timeouts are the dangerous case: an attempt in `unknown` blocks a new retry until the gateway's lookup confirms the outcome, so a slow response never turns into a double charge.

## 7. What the interview is really checking
- Decline classification into soft and hard, with a data-driven code table.
- Idempotency keys on every charge attempt and an explicit `unknown` state for timeouts.
- Atomic claiming of scheduled retries so two workers never charge twice.
- Notifications deduplicated per attempt, and immediate charge when the card is updated.
- When to stop: retry plan exhausted, subscription marked past_due then canceled, no endless retries.

**Trade-offs to name:** fixed retry schedule (predictable, simpler support) vs adaptive timing by decline class (better recovery, harder to explain); charging on card update (fast recovery) vs waiting for the next slot (less gateway load); auto-cancel after the plan (clear) vs grace period (customer-friendly, more revenue at risk); synchronous reconciliation (immediate truth) vs nightly batch (simpler, delayed detection).

## 8. Follow-up that separates candidates
"The gateway times out on attempt 2 and the customer's card is charged, but we do not hear back for 40 seconds." Answer: keep the attempt in `unknown` with its idempotency key; do not schedule attempt 3 until the gateway lookup resolves it; the lookup either shows success (mark paid, cancel retries) or no charge (reuse the same key for the next try so the gateway cannot double-charge either way).

## 9. The 60-second summary
Every invoice is a state machine with one row per attempt unique on (invoice, attempt); declines are classified soft or hard from a configurable code table; pending attempts are claimed atomically and carry gateway idempotency keys so timeouts are resolved, not retried blindly; notifications are templated and deduplicated per attempt; a card update triggers an immediate charge and cancels future attempts; the plan ends after a fixed window, moving the subscription to past_due and then canceled; a ledger keyed by gateway charge id is reconciled nightly.
