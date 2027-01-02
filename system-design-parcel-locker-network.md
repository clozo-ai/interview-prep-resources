# Design a parcel locker network: the system design interview breakdown

**The prompt:** "There are 5,000 parcel lockers in supermarkets and train stations. Couriers drop packages into a free compartment, the recipient gets a code, and opens their locker within 48 hours. Design it."

The interview is about **physical resource allocation under contention: reserving a slot, capacity across a site, one-time codes, and what happens when the door does not close**.

## 1. Clarify in one breath
- Actors: courier (drops off, drives a route), recipient (opens with code/app), site host (the shop that owns floor space and power), operations (monitors offline lockers), sender (booked the delivery).
- Objects: `site` (address, geo, opening hours), `locker` (site, size: small/medium/large, door sensor, connectivity), `compartment` (locker, state: free / reserved / occupied / fault), `parcel` (barcode, recipient, size, reserved_compartment, deposited_at, pickup_deadline), `access code`.
- Targets: courier deposit under 30 seconds; recipient pickup under 20 seconds; no two parcels in one compartment; an offline locker still opens for a known code; expired parcels are returned.

## 2. Reserve before arrival, deposit on the spot
- When a courier plans a route, the network reserves a compartment of the right size at each site for each parcel. The reservation has a TTL (say two hours) and is idempotent on (parcel, site). A courier who arrives finds the reserved door already assigned and unlocks it with their app.
- Assignment rules: match size (a large parcel never takes a small door), prefer compartments already on the courier's stop list, and spread across doors so a locker does not become a single point of failure for one site.
- If no compartment is free, either the reservation is refused early (courier re-plans) or a "overflow" rule allows a larger door. Capacity per size class at each site is the number the operations team actually watches.

## 3. Compartment state machine and the door sensor
- Each compartment: `free` -> `reserved` -> `occupied` (door closed with a parcel inside) -> `free` after pickup, or `fault` if the door sensor does not report closed within N seconds after deposit.
- The locker controller reads door sensors and reports events. "Courier opened door, closed door" is not enough: the deposit is confirmed by the door-close event plus the courier marking "placed" in the app. If the door never closes, the compartment stays `reserved` for a while (grace), the courier sees "please push the door", and the controller flags it.
- Never trust the client's claim that the door is closed - the sensor is the truth. A compartment stuck open is marked `fault` and excluded from reservation until ops clears it.

## 4. Codes, identity and offline opening
- Recipient access is a one-time code for that compartment plus a deep link in the app. The code is bound to the parcel, not to the door, and invalidated on pickup. A wrong code five times locks the keypad for a minute.
- The locker controller holds a local copy of grants (code hashes and valid windows) so a network outage does not trap parcels. Codes synced to the controller expire with the pickup deadline; after the deadline they stop opening unless ops extends them.
- Offline pickup events are buffered on the controller with sequence numbers and uploaded when the connection returns - the same durable, idempotent event log you would use on any edge device.

## 5. Pickup deadline and returns
- Every parcel has a deadline (48h, or 72h over a weekend). Reminders at day 1 and a few hours before deadline, then the locker becomes overdue; after a grace period, a courier collects it for return.
- The return trip reuses the same reservation machinery with an "outbound from locker" task, and the locker sends the compartment back to `free` when the courier door event is confirmed.
- Ops can extend a deadline manually; that creates an event and updates the local grant on the next sync.

## 6. Fleet health and capacity planning
- Each locker is an IoT device: heartbeat every few minutes, firmware version, door sensor health, temperature (useful for locker sites outside). A locker silent for more than N heartbeats is shown as offline, and the site's capacity drops accordingly.
- Capacity trend per site and size class: reservations refused, average occupancy, parcels overdue. That drives adding lockers to hot sites and removing the size that is never used.
- Firmware updates are staged canary by site; a bad build halts rollout. Diagnostics are an ops screen, not a support ticket queue.

## 7. What the interview is really checking
- Reservation with TTL and idempotence on (parcel, site), size-class matching, refusal when full.
- Compartment state machine driven by the door sensor, with fault handling and grace for a door that does not close.
- One-time parcel-bound codes, offline grants on the controller, buffered signed events.
- Deadline, reminders and returns reusing the reservation flow.
- Fleet heartbeats, site capacity dashboards, staged firmware.

**Trade-offs to name:** reserve at route planning (courier never finds a full locker) vs reserve on arrival (simpler, failed stops); sensor as truth (accurate) vs app confirms (faster, wrong when door bounces); offline codes with deadlines (no trap, stale access possible) vs online-only (fresh, fragile); larger-than-needed door overflow (fewer failures) vs strict size (predictable capacity).

## 8. Follow-up that separates candidates
"A courier drops a parcel but the door bounces and stays ajar; the sensor reports open. What does the system do in the next 60 seconds?" Answer: the compartment stays reserved (not occupied), the app tells the courier to push the door, the controller re-checks the sensor and after the grace window flags the compartment `fault`; the parcel is still linked to that compartment so the recipient's code works only after ops confirms the door state, and the reservation is not released until someone physically checks it, so another parcel is never assigned to the same door.

## 9. The 60-second summary
A courier reservation (TTL, idempotent, sized, refused if full) assigns a compartment before arrival; the compartment state machine is driven by door sensors with fault handling; the recipient gets a parcel-bound one-time code synced to the controller so pickup works offline and events buffer until reconnect; deadlines trigger reminders, returns and release; heartbeats, capacity metrics and staged firmware keep the fleet healthy.
