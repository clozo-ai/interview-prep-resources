# Design a car repair shop booking and service tracking system: the system design interview breakdown

**The prompt:** "Design software for an auto repair chain: appointment booking for a car and a service, technicians working on several jobs at once, parts ordering, and a live status for the car owner."

The interview is about **scheduling a resource mix (bay, lift, technician, parts)**, **jobs that stretch unpredictably**, and **a customer-facing status that must be neither a guess nor a promise**.

## 1. Clarify in one breath
- Actors: car owner, service advisor (front desk), technician, parts desk, insurer (for accident work).
- Objects: `vehicle` (VIN, make, model, mileage), `service_request` (symptoms, service type), `work_order` (job lines, parts, labour), `bay`, `technician`, `appointment`, `part_order`, `status`.
- Targets: no double-booked bay or technician; parts availability is checked before promising a time; the vehicle's job status is visible to the owner without a phone call.

## 2. The booking unit is a service slot, not a person
- A service needs a **bay type** (standard, alignment, lift for heavy EVs), **a technician with the right certification**, and sometimes a **part in stock**. Book them as resource rows in one transaction, like any slot-based booking: `INSERT ... ON CONFLICT DO NOTHING` on each resource slot, and roll back on partial conflict.
- Duration estimates come from the vehicle's service history and model: the same oil change is 45 min or 90 min depending on model access panels. Keep the estimate as a distribution (median + tail) rather than one number, and let the advisor override it with a reason.

## 3. Jobs stretch, so booking and capacity are separate
- An appointment is a promise about when the car is looked at, not when it is finished. The shop floor is a **pull system**: technicians pull the next job from a queue ranked by promised-by time; jobs in progress can run over.
- Track `started`, `paused (waiting for parts)`, `finished` timestamps per job line. A running late job creates a `delay_risk` that the advisor can act on — move the next appointment to another bay, or warn the customer. That is the feature that makes the system useful on a bad day.
- Every job line has a state machine: `estimated -> approved (customer accepted quote) -> parts_ordered -> in_progress -> qc -> ready -> picked_up`. Customer approval of the quote before work starts is a gate, and the quote is a snapshot of prices and labour for that work order.

## 4. Parts: the dependency that ruins schedules
- A part requirement is checked against stock in this shop and the network's nearby shops. Reserve stock against the work order at quote approval (`UPDATE stock SET reserved = reserved + 1 WHERE sku = ? AND available >= 1`), never at booking, so abandoned quotes do not starve stock.
- If a part is not in stock, the job becomes `waiting_parts` and the promise moves; the system must compute a new earliest-finish from the supplier lead time and the conveyor-like queue of the bay.

## 5. The owner's view
- Status is a projection over the work order: received, inspection done, quote sent, work in progress, quality check, ready for pickup. It is pushed when the job's own transitions occur — never interpolated into "should be done at 3" unless there is evidence.
- Send photos from the inspection and the finished work as evidence; a repair dispute is much easier to close with a timestamped photo of a worn brake pad than with a technician's recollection.

## 6. Money
- The quote is an offer with line items and an expiry (parts prices move). Once approved, a variation that appears mid-job needs a new approval for the extra amount — the classic "we found more damage" conversation as a workflow, not a phone call.
- Insurance jobs have a separate payer: the ledger entry references the insurer and the claim number, and the customer's excess is its own line.

**Trade-offs to name:** slot rows per resource (robust) vs a solver (higher utilisation); reserve parts at quote approval (honest stock) vs at booking (guaranteed for the customer); status pushed from real transitions (trust) vs computed ETA (smoother but wrong).

## 7. Follow-up that separates candidates
"Customers book the first slot of the day because they think the car will be finished first, and then queue behind a timing belt job that overruns." Answer: state the promise model — appointment time is drop-off or inspection; completion is driven by queue position and parts. Show the queue position in the app and let the advisor re-sequence by promised-by time when a job overruns.

Full breakdown in the repo: `system-design-car-repair-booking.md`.
