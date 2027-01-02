# Design grocery delivery slots: the system design interview breakdown

**The prompt:** "Design the delivery slot booking for an online grocery: customers pick a 1-hour slot at checkout, we must not oversell the pickers' capacity or the vans', and slots for tomorrow should be full-but-not-overbooked by tonight."

The interview is about **capacity modelled as two constraints (warehouse picking and last-mile driving) and slot inventory that has to be reserved and released cleanly**.

## 1. Clarify in one breath
- Actors: customer, warehouse (pickers, packing), courier/van, slot manager.
- Objects: `slot` (date, hour, zone, capacity), `reservation` (order, slot, expires_at), `capacity_plan` (per warehouse, per zone, per hour).
- Targets: 200 stores × 30 slots/day; show available slots in <200ms; no more than capacity booked; cart reservation holds the slot for 15 minutes while paying.

## 2. Capacity is not one number
- Each slot's capacity = min(picking capacity, driving capacity) in that zone and hour. Picking capacity: number of pickers × items/hour. Driving capacity: vans × drops per route within the window. Both are planned per warehouse per hour from a forecast (historical orders + day-of-week + promotions).
- Zones matter: a slot is per delivery zone, not per store — capacity of the 6–7pm van route to zone B may be 40 orders while zone A is 60. Precompute `capacity_plan` nightly and let ops adjust.

## 3. Slot inventory with temporary holds
- Remaining capacity is a counter per `(store, zone, hour)`. When the customer picks a slot, create a **reservation** with a 15-minute TTL and decrement the counter atomically (conditional update `remaining > 0`). If payment succeeds, the reservation becomes permanent (`order_id` bound); if it expires or payment fails, a sweeper releases it.
- Use a dedicated `slot_inventory` row locked or updated atomically — never `SELECT count(*)` of orders and compare, that races under load. A Redis counter with Lua check-and-decrement plus a durable DB write, or just a DB row with `UPDATE ... SET remaining = remaining - 1 WHERE remaining > 0`, both work; state which you'd use and why.
- Show availability with a small cache (5–10s) so the browsing page is fast, but always re-check at reservation time; "slot gone at payment" is a real UX case and needs a fallback suggestion ("next available: 8–9pm").

## 4. Cutoffs and changes
- A slot closes for booking at a cutoff (e.g. 4 hours before), after which capacity is committed to the routing plan. After cutoff, orders can still be added only if ops opens overflow capacity.
- Customers can change slots; the change releases the old slot and reserves the new one in a single transaction, or it can leave a ghost reservation. Make the swap explicit: reserve new first, then release old, and a timeout returns the new one if the old release fails.

## 5. Picking scheduling (the other half)
- When slots fill, pickers' work must be ordered by slot time, not order time: an order for 6pm is picked at 4:30, one for 8pm at 6:30. Build a wave plan: each wave covers a set of slots and must fit picker-hours = items / pick-rate. If a wave is over capacity, the slot manager shouldn't have sold it — that's why planning and booking share one capacity model.

## 6. What the interview is really checking
- Capacity modelled as two constraints and per zone/hour, planned from forecast.
- Atomic reservation with TTL, not count-then-insert.
- Browsing cache vs booking re-check.
- Cutoffs, swaps, and wave picking tied to slot times.

**Trade-offs to name:** hold slot before payment (better conversion, ghosts on abandon) vs reserve after (no ghosts, angry customer if gone); strict capacity (no late deliveries, fewer sales) vs soft overbooking with buffers (more sales, risk); cached availability (fast UI, stale) vs live query (accurate, slow); per-store vs per-zone slots.

## 7. Follow-up that separates candidates
"At 5:59pm a customer says the slot was available at checkout but disappears on confirm — what happened?" Answer: the browsing cache is up to 10s stale and another order took the last unit in between; the reservation uses the atomic decrement and failed, so the UI must catch that failure and immediately offer the next available slot rather than a generic error. Metrics should count these "lost at confirm" events to size the cache TTL.

## 8. The 60-second summary
Nightly capacity plan per store/zone/hour from picking + van constraints → atomic slot counter with TTL reservations and sweeper → cutoff commits capacity to route and picking waves → slot changes as reserve-new-then-release-old.
