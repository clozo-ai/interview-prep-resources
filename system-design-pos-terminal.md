# Design a point-of-sale system for a retail chain: the system design interview breakdown

**The prompt:** "Design the point-of-sale (POS) system for a retail chain of 400 stores. Each store has several registers, card terminals and a receipt printer; the store must keep selling when the internet drops, and head office needs sales, inventory and cash figures across all stores."

The interview is about **an offline-tolerant store node, a sale that is a local transaction with money in it, and reconciliation of a store that may be hours behind**.

## 1. Clarify in one breath
- Actors: cashier (register UI), customer (card/cash/wallet), store server (local), card terminal, head office cloud (catalog, pricing, inventory, reporting), back-office staff (returns, price changes).
- Objects: `product`/SKU, `price book` (zone/store pricing, promos), `basket`, `sale`/`receipt`, `payment` (auth, capture, refund), `shift` (drawer open/close, cash count), `return`.
- Targets: scan-to-total <100ms locally; sale must complete offline; no oversell of a counted item at that store; end-of-day cash must reconcile; central reports within minutes of reconnect.

## 2. The store is the unit of authority
- A **store server** on the LAN owns local catalog cache, price book, local inventory counts and an append-only sale ledger. Registers talk to it (not straight to the cloud), so a dead WAN does not stop checkout.
- Each sale is one local ACID transaction: write the sale, its line items, its payments and decrement the local inventory, then print and commit. The register holds an **idempotent sale id** generated locally (store id + terminal id + sequence) so a retried submit never double-counts.
- Offline payments: card terminals batch and store-and-forward when the amount is under a floor limit (merchant risk setting); above it the terminal asks the network and fails closed if no network. Cash always works; the drawer is a local ledger tied to a shift.

## 3. Selling offline without corrupting prices
- Prices change at head office; the store server gets a versioned price book. Offline, the store keeps the last book it received and stamps the sale with that version, so head office can flag "sold at old price" rows after the fact instead of blocking the sale.
- Promotions that need a central decision (coupon check, loyalty balance) fail open with a rule: allow the discount if the store's book says it is valid and reconcile later. The interviewer wants to hear you choose fail-open for revenue and reconcile, not fail-closed and block the queue.
- Local inventory is a cache, not the truth for multi-store stock. Store counts are authoritative for that store's shelf; online orders reserve central stock; the store syncs deltas.

## 4. Sync, ordering and idempotency
- The store server pushes sale events to the cloud in order per terminal, with a monotonic sequence per terminal. The cloud ingests idempotently on `sale_id`, so re-sends after a flaky link are safe.
- Backlog after a long outage: events queue locally with retention (e.g., 7 days) and are pushed in batches with acks; the cloud can also poll "give me everything after seq N per terminal".
- Returns: a return references the original receipt (looked up locally if offline via the receipt's copy on the card or a receipt number search); refund is captured to card or cash and synced the same way. Refunds above a limit may require online approval - say so.

## 5. Cash, shifts and end-of-day
- A **shift** is opened by a cashier with a counted float and closed with a counted drawer; expected = float + cash sales - cash refunds - payouts. The difference is the over/short figure, stored per shift.
- Cash is the one thing with no network to tell you what happened, so the shift close is a signed local record and the drawer count is entered by hand. The cloud never recomputes the count; it reports the variance.
- Reporting: head office sums sales across stores. Late stores arrive after the daily close, so the report shows a `completeness` indicator (stores synced / total) rather than pretending the number is final at 00:05.

## 6. What the interview is really checking
- Store server as local authority; register as a thin client; WAN failure does not stop checkout.
- A sale as an atomic local transaction with locally generated idempotent ids.
- Versioned price book, fail-open rules for offline discounts, reconciliation afterwards.
- Per-terminal ordering, idempotent ingest, and a backlog policy.
- Cash and shift accounting that the cloud reports but does not invent.

**Trade-offs to name:** thin register vs store server (cheap clients, single point of failure - run it actively-passive on a second box); fail-open offline discounts (no queue, small leakage) vs fail-closed (no leakage, angry queue); store-level stock truth (fast, no oversell locally) vs global stock pool (fewer stockouts, needs online); real-time centralized reporting (nice) vs store-first with late arrival (correct under outage).

## 7. Follow-up that separates candidates
"The WAN is down for six hours, then comes back mid-afternoon. Two terminals were offline and one had a terminal crash that lost its last sale before printing." Answer: the crashed terminal's last sale is lost only if it had not committed locally - so commit before print and print a duplicate copy on recovery; on reconnect the store pushes its per-terminal sequences, the cloud sees the gap in terminal 2's sequence, asks for the missing seq, and the terminal re-sends from its local log if it committed, or the cloud marks the gap and the store flags a manual receipt entry.

## 8. The 60-second summary
Store server owns local catalog, inventory, ledger and shifts; a sale is one local transaction with a locally unique id; offline card rules are floored and cash always works; price books are versioned and offline discounts fail open and reconcile; events push in per-terminal order and ingest idempotently; cash turns into a counted shift with a variance; head office sums with a completeness flag.
