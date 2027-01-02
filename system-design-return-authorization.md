# Design a returns system (RMA): the system design interview breakdown

**The prompt:** "Design returns: a customer says they want to send something back, we approve it, they ship it, a warehouse inspects it, and we refund or replace."

The interview is about **a long-running workflow with physical objects**, **stock that is neither sellable nor gone**, and **refunds that must never exceed the amount paid**.

## 1. Clarify in one breath
- Input: an order line, a reason, an item condition claim, and photos.
- Output: an approved **RMA** with a return label, and after receipt: a disposition (restock, refurbish, scrap) and a refund or replacement.
- The process is days long and spans customer, carrier, warehouse and payments. It must be resumable.

## 2. State machine, one per returned item
- `requested -> approved | rejected -> label_issued -> in_transit -> received -> inspected -> {restocked | refurbished | scrapped} -> refunded | replaced -> closed`.
- Every transition is an event with a timestamp and actor; the current state is a projection. A stuck return is visible only if the state machine is explicit.
- Returns have an authorisation window (e.g. 30 days) enforced from the delivery date, not the order date.

## 3. Eligibility and fraud
- Eligibility rules are a versioned policy: window, item type (final sale, hazardous), quantity, customer history, reason.
- Repeat-returners and high-value returns go to a second check; approval is automatic below a value threshold.
- Photos and reason codes are stored with the claim so the warehouse knows what to look for.

## 4. Receipt and disposition
- Scanned RMA barcode at the dock creates the receipt event; if the carrier says delivered but no scan in N days, a reconciliation job raises an exception.
- Inspection records condition and disposition per item; **restock is a stock movement into a specific bin**, not an edit to a number.
- The original order line's quantities are tracked along three counters: returned, refundable, already refunded. This is what stops over-refunds.

## 5. Refunds and money
- A refund is computed from the return line against the original payment lines (including tax per line, discounts pro-rated) and never exceeds what was paid for that line.
- Refund record has an idempotency key derived from the RMA line; retries from the payment webhook cannot double-pay.
- If the original payment method is expired or a gift card was used, the refund path falls back to store credit, with the rule declared up front.

## 6. Integrations and failure
- Carrier label creation is a call to a provider behind an adapter; store the label id and the tracking number together, and tolerate a label created without a scan.
- Warehouse scan events arrive from handhelds and can be duplicated; dedupe on `(rma_id, item_id, event_type)`.
- If the warehouse system is down, the dock buffers scans and replays; the state machine is idempotent so replay is safe.

## 7. Trade-offs to name
- **Approve on claim vs on inspection:** approving first is friendlier and faster, but you carry the risk; inspecting first returns no shipping cost.
- **Refund at receipt vs at inspection:** at receipt is fast and can be abused; at inspection is accurate and slower.
- **Return to stock vs refurb pipeline:** restocking immediately keeps inventory "available" but can sell a broken item twice.

**The one line to land:** returns are a day-long state machine over a physical object, with per-line counters guarding the money and an append-only event log guarding the truth.
