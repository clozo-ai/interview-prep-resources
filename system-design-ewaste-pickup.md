# Design an e-waste pickup and recycling service: the system design interview breakdown

**The prompt:** "Design a service that collects old electronics from homes: pickup booking, pricing by item, collection routes, and certified recycling certificates."

The interview is about **irregular physical items with a valuation**, **route optimization for vans on a deadline**, and **a compliance certificate chain**.

## 1. Clarify in one breath
- Actors: household or business customer, pickup driver, recycling facility, compliance auditor.
- Objects: `item` (category, condition, estimated value), `pickup_request`, `route`, `vehicle`, `weight_ticket` (weighing at facility), `certificate`.
- Targets: a customer picks a slot in minutes; routes respect legal and time limits; every kilogram that enters a van is accounted for at a facility.

## 2. Booking with items, not just addresses
- A pickup request quotes items: category (laptop, phone, TV, fridge), condition, quantity. Large items (fridges, TVs) change vehicle requirement and need a two-person crew; the request captures that up front.
- Pricing is a rule set by category and condition (some items are free, some carry a fee, some earn a voucher). Rules are effective-dated and the request stores the rule version.

## 3. Slots, capacity and routing
- Slots are per geographic zone and per vehicle: a van's day is a set of waves (morning/afternoon), each with a stop budget (stops, driving time, load capacity). Book a stop against a wave with a conditional update, the same way any capacity slot is held.
- Route planning runs the evening before and re-optimises in the morning: an insertion heuristic for the morning of, and a proper VRP solver for the night plan. Travel times come from a routing provider with a fallback to zone-to-zone averages.
- A driver app receives the route and updates stop status offline (collected, nobody home, more items than expected). A "more items than booked" event changes the load and triggers a re-route.

## 4. Weighing and the compliance chain
- The van weighs a load at the facility; tickets are matched to the vehicle's run, not to the individual item (items are aggregated in bags). The chain is vehicle run -> facility ticket -> certificate per batch, and it must reconcile by weight with a tolerance.
- The certificate is a document with a unique number, item categories, weight and the facility's licence reference. It is stored immutable and linked to a public verification page — that is what the business customer needs for audit.

## 5. Customers who do not answer the door
- No-show handling is a state on the stop with a photo timestamp; rescheduling is a new slot at no fee within one attempt, then a fee. Missed stops count against the wave's stop budget only if the driver reached the address.

## 6. Reports and accounting
- Daily reports per zone: stops completed, weight collected by category, diversion rate (% recycled vs landfill), and cost per stop. Weighing data arrives late, so the report is a projection reconciled nightly against facility tickets.

**Trade-offs to name:** booking stops against waves (simple, robust) vs dynamic routing on demand (efficient, unpredictable for customers); per-vehicle weight matching (simple, coarse per item) vs per-item tagging (accurate, slow at the curb); certificate immutability (audit) vs easy correction of a weigh error.

## 7. Follow-up that separates candidates
"A driver collects three extra batteries that were not booked, and weight at the facility exceeds the manifest." Answer: the extra-collection event adjusts the load and creates a discrepancy entry with a weight tolerance; within tolerance the manifest auto-adjusts, above tolerance it goes to a review queue before the certificate is issued — the certificate is never edited after issuing, an amendment is issued instead.

Full breakdown in the repo: `system-design-ewaste-pickup.md`.
