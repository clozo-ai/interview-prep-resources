# Design a bike-share system: the system design interview breakdown

**The prompt:** "Design a city bike-share: 5,000 bikes, 500 docks, users unlock with the app, ride for 20 minutes, dock at another station. Show available bikes per station in real time, and charge for rides."

The interview is about **a fleet of intermittently connected mobile devices, dock state that must be exact for billing, and rebalancing supply across stations**.

## 1. Clarify in one breath
- Actors: rider app, bike lock/telemetry unit (LTE-M, intermittent), dock (holds and charges bikes), backend, ops vans.
- Objects: `station` (location, capacity), `dock` (station, state: empty|occupied|fault), `bike` (id, state: docked|riding|maintenance), `ride` (start/end station and time), `user`.
- Targets: unlock in <5s; station availability accurate within seconds for app; no ride billed twice; battery/solar constraints on devices.

## 2. Unlock: two actors, one must win
- Rider scans QR on bike. The lock unit wakes from low-power mode, connects over LTE-M (may take 2–4s), asks the backend: is this bike docked and no active ride? If yes, backend creates a `ride` with an idempotency key from the app request, marks bike `riding`, and tells the lock to open.
- If the lock has no signal, the app can't just "open anyway" — bikes are offline devices. The dock, which is powered, can act as the gateway for bikes in it: unlock via dock when possible, fall back to bike cellular. State it explicitly: the source of truth for "is locked at station X" is the last event received, so reconciliation runs continuously.

## 3. Dock and bike state reconciliation
- Every dock reports its slots (each: empty or bike id) and every bike reports its state on events: docked, unlocked, riding heartbeat every minute (GPS + battery), docked again. The backend keeps a `bike_state` and `dock_state` and applies events with timestamps, ignoring out-of-order older events.
- End of ride is the hard part: the bike must be **physically locked in a dock** to stop billing. The dock sends `bike_docked(bike, station, ts)`; the backend closes the active ride with `ended_at = ts` and bills. If the rider's app says "ended" but no dock event arrives, ride stays open with a "pending dock" flag and a reconciliation job resolves it (or support does). Billing starts from the last confirmed unlock.
- Station availability is derived from dock_state: `free_docks = slots - occupied - fault`. Push changes to the app's station map over WebSocket for the visible stations, or poll every 10–15s — the map needs to be near-real-time but not perfectly live.

## 4. Charging
- Billing: base unlock fee + per-minute after free 30 min + overage for out-of-station dock. A ride is a line item on a monthly invoice (or a wallet debit). Charge exactly once: ride closure is idempotent on `ride_id`, and a re-delivered dock event sees `ended_at` already set and is a no-op.
- Disputes: keep a ride event log (unlock request, lock ack, dock event, each with timestamp and source) — support can reconstruct who docked what and when.

## 5. Rebalancing
- Batteries and docks both run out: some stations go empty, others full ("dock full" riders can't end ride). Use demand history per station (hour × weekday) + current stock to trigger a rebalance task: "move 6 bikes from station A to B, van route". Ops app shows tasks with map; prioritize stations where dock-full causes failed returns.
- Incentives: nudge riders with a small credit if they return to an empty station — cheaper than a van.

## 6. What the interview is really checking
- Two-sided locking reality: physical lock event, not app intent, closes the ride.
- Event ordering and reconciliation with intermittent connectivity.
- Availability derived from dock state, pushed/polled appropriately.
- Rebalancing from demand forecast and failure avoidance.

**Trade-offs to name:** bike cellular (works anywhere, battery cost, slow wake) vs dock gateway (fast, only at dock); push map updates (live, connections) vs polling (simple, stale); open ride until dock event (accurate billing, orphan rides) vs trust app end (fast, disputes); gifting incentives vs vans for rebalancing.

## 7. Follow-up that separates candidates
"A rider docks the bike but the dock is full and the bike is left beside it unlocked — the ride keeps running." Answer: the dock has a sensor that marks the slot, but the bike isn't locked, so no `bike_docked`; the app should warn "return to a station with a free dock" using live availability, and the ride auto-closes on the next reconciliation with a "left unlocked" flag and small fee, or support closes it.

## 8. The 60-second summary
App scans QR → backend creates idempotent ride, lock opens → bike heartbeat + dock events update dock/bike state with timestamp ordering → dock event closes ride and bills once → station availability derived from dock state and pushed to map → rebalancing from demand forecast.
