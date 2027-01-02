# Design a print-on-demand system: the system design interview breakdown

**The prompt:** "Design print-on-demand for a marketplace: a customer orders a t-shirt with a design, we route the job to the nearest print lab that has the blank in stock, the lab prints and ships it, and the customer tracks it. Thousands of orders a day, 20 designs uploaded per second."

The interview is about **routing an order to a physical fulfilment node with stock and capacity, and keeping money correct when a print fails**.

## 1. Clarify in one breath
- Actors: buyer, designer (uploads artwork), print lab (multiple, each with printers and blank inventory), shipper.
- Objects: `artwork` (file, print area, colour profile), `sku` (blank + colour + size), `order_line`, `print_job`, `shipment`, `lab` (location, capacity, stock).
- Targets: order accepted instantly; routing decision in seconds; a failed print re-routed without charging twice; artwork upload 20/s.

## 2. Artwork intake
- Upload goes straight to object storage via pre-signed URL; the backend records metadata and kicks off async validation: resolution vs print size, DPI, colour space conversion, transparency flattening, and a preview render. Validation failures notify the designer before any order uses the design.
- Store the original and a print-ready derivative content-addressed by hash. The same design ordered 500 times is rendered once.

## 3. Routing: where to print
- On order, split into `print_job`s per line item. Candidate labs are filtered by: has blank SKU in stock (soft reservation), supports the print method (DTG, DTF, sublimation), can hit the promised delivery date given its queue.
- Score candidates by **estimated delivery date** = queue drain time + print time + shipping time to address. That naturally prefers a closer lab when queues are equal and a faster lab when the closest is backed up.
- Reserve inventory optimistically at the chosen lab with a TTL; if the lab rejects or the TTL expires, release and pick the next candidate. This is a distributed transaction across order and inventory — keep it as a saga with compensation rather than 2PC.

## 4. Lab side: queue, capacity, failure
- Each lab exposes a pull queue of jobs with priority (express first) and a capacity knob (printers × shift). The lab acknowledges a job, prints, uploads a photo/barcode of the finished item, marks it printed.
- If a print fails (misprint, out of ink, damaged blank), the lab reports `failed` with a reason; the router re-assigns the job to the next candidate. The customer is never told about an internal re-route unless it changes the promised date — then notify proactively.
- Timeouts: a job acknowledged but not finished within expected print time is escalated. This is at-least-once with idempotent `print_job` state transitions.

## 5. Money and events
- Charge the customer when the order is placed (auth + capture), pay the lab when the shipment is confirmed. If the order is cancelled before printing, refund; if re-routed, the payment is untouched.
- Keep an append-only event log per order (`order_placed → job_assigned → printed → shipped → delivered`) so support can see exactly what happened and the customer tracking page reads from it.

## 6. What the interview is really checking
- Routing objective is delivery date, not distance alone; includes lab queue and stock.
- Inventory reservation across labs as a saga with TTL and compensation.
- Idempotent job state machine with retries and re-route on failure.
- Async artwork validation and content-addressed derivatives.

**Trade-offs to name:** single lab with all stock (simple, slow/risky) vs multi-lab routing (fast, complex inventory); optimistic reservation (fast, needs expiry) vs strict lock (safe, contended); charge-at-order (simple) vs charge-at-print (lower refund churn); pre-render all sizes (fast, storage) vs render on demand.

## 7. Follow-up that separates candidates
"Two labs both show 1 blank left in stock and two orders route to both; each order reserves the same unit." Answer: inventory per lab is a single row with a conditional decrement (`UPDATE ... SET qty=qty-1 WHERE qty>0`) or a reservation table with a unique key per unit; soft reservation writes a row with expiry, and stock available = qty − active reservations. The decrement is atomic, so the second order fails the condition and the router moves to the next lab.

## 8. The 60-second summary
Artwork to object storage + async validation and hash-keyed print derivatives → order split into jobs → router scores labs by delivery date with stock + queue → soft inventory reservation with TTL (saga) → lab pulls job, reports failure for re-route → payments captured once, event log drives tracking.
