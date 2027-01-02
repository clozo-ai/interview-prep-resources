# Design a blood bank inventory system: the system design interview breakdown

**The prompt:** "A regional blood bank collects donations at centers and mobile drives, tests and types every unit, stores it under controlled conditions, and ships units to hospitals that request them. Design it."

The interview is about **inventory whose units expire, expire in different ways, and cannot be substituted freely**.

## 1. Clarify in one breath
- Actors: donor, collection staff, lab technician (testing), storage site staff, hospital transfusion service, courier.
- Objects: `donation` (donor, collection event, bag barcode), `unit` (a single bag: blood group, component, volume, collected at, expires at, state), `component` (whole blood, red cells, platelets, plasma - each split from one donation with its own shelf life), `test result` (ABO/Rh, antibody screen, infection markers), `transfer` (unit, from site, to site, sealed box temperature), `request` (hospital, component, group, quantity, urgency).
- Targets: nothing shipped before its tests clear; no unit shipped past expiry; a unit is traceable from donor to recipient bag; urgent requests found in seconds.

## 2. A donation is one bag, components are many units
- One whole-blood donation becomes several units: red cells (35-42 days), platelets (5-7 days), plasma (frozen, a year). Model the `donation` and its child `unit` rows separately. If you model the bag as one row you cannot split it and you cannot expire the parts at different times.
- Every unit carries its own barcode identity from the start: `unit_id` is what gets scanned at the bedside, so it must never be reused or re-printed. A voided unit stays in the table with a reason.
- Shelf life is computed from the collection timestamp and the component's rules, stored as `expires_at` at creation - not recomputed on read - so a change to the rules tomorrow does not move the expiry of a unit already in a fridge.

## 3. Tests gate release, not arrival
- A fresh unit exists in state `quarantine` and is not visible to hospital allocation. Only when the ABO/Rh, antibody screen and infection panel are all recorded as non-reactive (or reactive with a release rule) does it move to `available`.
- A reactive infection marker takes the whole donation's sibling units out of stock together - the recall is by donation, not by unit. This is the one place the usually-unique unit is not independent, and interviewers probe it.
- Results arrive asynchronously from lab instruments (HL7 or file drops). Each result is an append-only event keyed by (unit, test, run id); the state projection only advances when the required set is complete. A corrected result never edits history - it appends a correction and the projection recomputes.

## 4. Storage is part of the inventory record
- Cold chain is a first-class attribute: a unit in a fridge that went out of range is suspected and blocked. Temperature loggers report into the system; a range breach opens an incident and flags every unit stored in that unit of equipment during the window.
- A site holds inventory by `(site, component, group)`. Hospital allocation queries across sites and picks the nearest site with stock, respecting shipping windows: platelets at 5 days cannot travel across the country.
- Reserve vs available: when a request is accepted, units are reserved for that request (a time-boxed hold). Unused reservations release automatically. Without a hold two hospitals chase the same rare O-negative unit.

## 5. Matching and urgency
- Compatibility is not just equality: O-negative red cells go to anyone in an emergency, plasma is group-compatible in the opposite direction. Encode the compatibility matrix as configuration, not sprinkled `if`s, and have the allocator rank by (compatibility, expiry date - oldest first, distance).
- Requests are triaged: emergency (uncrossmatched, oldest compatible unit now), urgent, routine. Ranking expires-soonest-first is how stock is rotated naturally instead of scrapped.
- Substitution for a short-dated unit is a business decision the system surfaces (a "use by" nudge at 3 days remaining), not something the allocator hides.

## 6. Traceability and recall
- Every move of a unit (collected, tested, shipped, received, transfused, discarded) is an append-only `unit_event`. The current state is a projection; the ledger is the truth. Regulators ask "where did this unit go", and that question must be a single indexed read, not a join across mutable rows.
- A donor recall (new information about a past donor) walks `donor -> donations -> units -> shipments -> recipients` and finds any unit still in stock to quarantine.
- Idempotent scanning: a double-scanned barcode at the bedside or on a truck must not create two transfusions or two shipments. Use the unit's current state as the guard, and the scan id as the idempotency key.

## 7. What the interview is really checking
- One donation fans out into several units with independent types, qualities and expiry dates.
- Release is an event-driven state machine driven by asynchronous lab results, with correction-by-append.
- Cold-chain incidents quarantine by equipment and time window, not one row at a time.
- Allocation ranks by compatibility, expiry-soonest-first, then distance, with time-boxed reservations.
- Full donor-to-recipient lineage lives in an append-only ledger; the inventory table is a rebuildable projection.
