# Design a parking garage: the system design interview breakdown

**The prompt:** "A garage has 2,000 bays across 6 floors. Drivers see how many spaces are free, drive in, a barrier lets them through, they park, pay and leave. No bay is sold twice. Design it."

The interview is about **counting state that is global but changes in seconds**, **a hardware-adjacent entry flow that must work when the network is slow**, and **the bay-level truth versus the floor-level display**.

## 1. Clarify in one breath
- Inbound: vehicle arrives at the barrier → a ticket or a plate read → barrier opens → the bay is reserved for them.
- Occupancy: every bay has a state free / occupied / reserved / closed; displays show free counts per floor and in total.
- Outbound: pay (app, machine) → exit barrier opens → bay becomes free.
- Constraints: the barrier has a lip of a few seconds; the network can be down; a double-assigned bay is a car circling a full floor; an open barrier is lost revenue.

## 2. The state is a bay table plus a counter, and one is derived
- Source of truth: `bays(id, floor, zone, type, state, session_id)` — 2,000 rows, tiny. `state` transitions are conditional updates (`UPDATE bays SET state='occupied', session_id=? WHERE id=? AND state='free'`) — that is the no-double-assign guarantee, the same exclusion idea as a booking system.
- The **count** shown on displays is `COUNT(*) WHERE state='free'` per floor, cached for 2-5 s. Do not maintain a separate counter in application code without a transaction — the count drifts and never comes back. If you must have a hot counter, derive it from the bay table in a periodic job and treat the cache as approximate.
- **Sessions** (`entry_id, plate, entered_at, bay_id, ticket_hash, status`) are the unit that billing and exit work on; the bay is where the session is pointing right now.

## 3. Entry: the barrier is a physical retry loop
- The barrier controller calls a local API: `POST /entry {garage, lane, ticket}` → response `open` or `deny`. If the network is dead the controller must still work: **a local fallback policy** in the controller (e.g. allow if the local count says there is room, buffering the event for later upload) — the alternative is a queue of cars at an open garage.
- Ticket issuance: a paper ticket with a signed id (HMAC of entry id + time), or a plate read. **The signed ticket id is your recovery key at exit** — a lost plate read is a common outage, the printed code is the fallback.
- On entry you do **not** assign the specific bay (the driver chooses); you decrement the "free" pool by creating a session with `bay_id = NULL`, then the bay is claimed when the driver parks (sensor) or the driver scans the bay code. Say which model you picked: pool-level (simple, what real garages do) or bay-level (enables guidance screens).

## 4. Knowing a bay is occupied without trusting the driver
- **Sensors per bay** (ultrasonic/IR) report `occupied/free` over a low-power gateway. A sensor is an untrusted, occasionally-wrong input: debounce, and treat the bay state as the sensor's report reconciled with reservations every N seconds.
- **Reservation without a sensor**: the driver taps the bay's QR or the app scans it — state `reserved` → `occupied`. If neither happens, a "held" bay expires after 5 minutes and returns to free, so a broken sensor does not shrink the garage.
- **Discrepancy loop**: a background reconciler flags bays where the sensor says occupied and no session exists (or the reverse). Those are the cars without tickets and the expired holds — a report for an attendant, not an automatic write-off.

## 5. Pricing and exit
- Tariff is a function of **duration and zone** (`pricing(tariff_id, first_hour, per_hour, daily_cap, lost_ticket_fee)`), computed on exit, not stored per minute. The session keeps `entered_at` and the tariff version in force at entry — say it, because prices change and disputes need the version.
- **Pay-before-exit**: the app or machine marks the session `paid_until = now + 15 min` and the exit barrier checks `paid_until > now` and opens. The bar just needs one condition to be true.
- **Lost ticket**: the plate lookup with a lost-ticket flat fee; attendants can override — a manual-override audit row with a reason.
- **Grace period** and overnight caps are policy rows, not code branches.
- Payment idempotency: one charge per session id, a retry with the same key returns the same result.

## 6. Scale, failure and the details they ask about
- **Displays** poll every 5-10 s a tiny cached endpoint `GET /garages/{id}/counts`; the expiry is what keeps 6 floors of signs and an app from hammering the database.
- **A full floor**: the entry gate can deny entry to a full *zone* but must not deny because of a stale count — one car in a queue is worse than one full bay. State the policy: allow entry while the cached free count > 0.
- **Barrier out of service**: physical spike, and a phone-based check-in at exit; the session still exists.
- **Two cars claim the same bay** (driver ignores guidance): the sensor reports occupied, the second session has no bay — that is an "unparked" flag and the reconciler picks it up. Bay-level assignment is advisory, not enforced by the driver.
- **Power or network loss in the garage**: the controller buffers events locally (a small store-and-forward queue) and uploads on reconnect with original timestamps; reconciliation is by event time, not arrival time.

## 7. What separates a strong answer
Bay state as conditional transitions on a small table (no double-assign), the display count derived and cached rather than hand-maintained, the entry barrier designed as a **local loop that degrades gracefully when the network is down**, sensors as untrusted input reconciled against sessions, and pricing fixed at the tariff version in force. That is the difference between "a counter in Redis" and a garage that keeps taking cars when the internet blinks.
