# Design a subscription box: the system design interview breakdown

**The prompt:** "Design a subscription box service: customers sign up for recurring boxes, we pick items per plan and preferences, and ship on a monthly schedule."

The interview is about **billing and fulfilment agreeing on the same period**, **inventory reserved before a cut-off**, and **changes that arrive at the worst possible moment** (a pause two days before the box ships).

## 1. Clarify in one breath
- A subscriber has a plan (monthly/quarterly), a shipping address, preferences and a status (`active`, `paused`, `cancelled`).
- Each period has a **cut-off time**; after it, the contents are frozen.
- Output: one order per active subscriber per period, with a bill and a shipment.
- Targets: no double charge, no double shipment, correct stock reservations, quick skip/pause.

## 2. The period is the unit of work
- Generate a **billing-period job** per plan: at cut-off, snapshot everything that affects the box (plan, preferences, address, payment method token) into an immutable **box order**.
- Everything downstream (invoice, pick list, shipment) reads the snapshot, never the live profile. That is what makes the process reproducible and auditable.
- Idempotency key `(subscription_id, period)` on the order and on the charge makes a re-run safe.

## 3. Picking items and stock
- Box composition is a rules step: required items by plan, plus preference-driven choices, plus an inventory constraint per warehouse.
- Reserve stock **per box** with a short lease at cut-off; a partial fill is either back-ordered (with a promise date) or substituted by an explicit rule, not silently.
- When stock is short across subscribers, allocation needs a declared policy (first-come, tenure, or value) and the result is stored per box so support can explain it.

## 4. Billing
- Charge attempts are their own state machine (`pending -> succeeded | failed -> retrying -> escalated`). A failed charge does not block the physical box if the business decides to ship and retry; that decision is configuration.
- Billing gateway webhooks update charges by idempotent key; a webhook may arrive twice or late, so the charge state is derived from the event log.
- Refunds and credits are adjustment entries, never edits to the original charge.

## 5. Pause, skip and cancel
- A subscriber action is valid only **before cut-off**; after cut-off the answer is "the next box", and the UI must say which date that is.
- Pause is a scheduled state change (`paused_from`, `resumed_at`), so the period job simply skips paused subscriptions without any special case in the generator.
- Every change writes an event with the effective period so a dispute can be reconstructed.

## 6. Shipment and tracking
- Box orders turn into warehouse pick lists in batches; shipments carry tracking events from the carrier webhook into the same append-only timeline as billing.
- Address changes after cut-off go to a separate "reroute" request, because the label is already being printed.

## 7. Trade-offs to name
- **Snapshot early vs change late:** early cut-off is simple and auditable; late cut-off is friendlier but needs compensating actions.
- **Charge before pick vs after:** before risks charging for a box that cannot be filled; after risks shipping to a card that will fail.
- **One warehouse vs many:** many warehouses shorten delivery but make short-stock allocation and the rules engine harder.

**The one line to land:** a subscription box is a periodic batch job that freezes state at cut-off and then only replays it — billing and fulfilment both read the same snapshot.
