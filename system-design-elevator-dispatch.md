# Design an elevator dispatch system: the system design interview breakdown

**The prompt:** "Design the control software for a bank of 8 elevators in a 40-floor office tower: people press up/down buttons on each floor, cars carry up to 15 people, and the system should minimise average wait."

The interview is about **real-time scheduling under hard safety constraints, with a physical state machine that must never be violated**.

## 1. Clarify in one breath
- Actors: passenger (hall call: floor + direction), elevator car (position, direction, door state, load), hall button, dispatcher.
- Objects: `hall_call` (floor, dir, created_at), `car_state` (floor/position, velocity, dir, doors, load, destination list), `assignment`.
- Targets: hall call answered in seconds; a car never reverses with doors open; fail-safe on sensor/network loss; dispatch decision in <100ms.

## 2. The car is a state machine, dispatch is a separate concern
- Each car reports its own state machine: `IDLE → MOVING → ARRIVING → DOORS_OPENING → DOORS_OPEN → DOORS_CLOSING → MOVING`. Door sensors (infrared edge, motor current) are safety-critical and local — the dispatcher never commands "close anyway"; it only asks.
- The dispatcher is a separate process that sees hall calls and car states and picks *which car serves which call*. Keeping safety local and optimisation central is the first design decision to state.

## 3. Scheduling policy
- A real building uses variants of **SCAN / LOOK**: each car sweeps in one direction, serving requests along the way, then reverses. The classic single-car algorithm generalises to a bank: assign a hall call to the car that minimises estimated **time to serve** (ETA), not just distance — a car 3 floors away going up is worse for a down call than a car 6 floors away heading down.
- ETA = travel time + expected stops (each stop costs door open/close ~8–10s) + current queue of assigned stops. Batch: if 4 people press down on floor 12, that is one stop, not four.
- Traffic patterns flip the cost function: morning up-peak (everyone to the lobby) favours parking cars near the lobby; lunch two-way traffic favours zoning (cars 1–3 low floors, 4–6 mid, 7–8 high). The dispatcher can detect the pattern from call distribution over a sliding window and switch profiles.

## 4. Communication and failure
- Controller Area Network or an industrial bus links cars to the dispatcher; if the link drops, the car **falls back to local mode** (serve its own car calls, return to lobby when idle) and the dispatcher marks it unavailable. Never block a car on a network round-trip for a door decision.
- Hall calls are retried and timestamped; duplicate presses within the same second collapse into one call. If the dispatcher restarts it rebuilds state from the cars' last reported state and the outstanding hall-call set — state is small enough to gossip.
- Power loss: cars move to the nearest floor and open doors on battery; on restore, the dispatcher boots into a safe IDLE and re-polls all cars before accepting calls.

## 5. Capacity and load
- Load cell per car: if load > 80% of rated, skip intermediate hall calls (passenger waiting sees "full"). If overloaded alarm, don't move.
- Fire alarm / emergency recall is a hardware override that takes priority over all scheduling: cars land at the exit floor and park. The dispatcher must have an explicit priority ladder: emergency > attendant mode > car calls > hall calls.

## 6. What the interview is really checking
- Separation of safety-critical local control from central optimisation.
- Scheduling objective is ETA including stop cost, not raw distance.
- Graceful degradation: local mode on network loss, safe boot on restart.
- Priority levels for emergency overrides; capacity handling.

**Trade-offs to name:** centralised dispatcher (globally good, single point of failure) vs distributed car autonomy (resilient, worse average wait); elevator algorithm SCAN (simple, predictable) vs ETA-minimising assignment (better, needs accurate travel model); zoning (faster in peaks, unfair off-peak).

## 7. Follow-up that separates candidates
"All 8 cars are idle at the lobby, and calls arrive at floors 3, 4, 5, 6 going up at the same second. What happens?" Answer: one car takes the whole cluster (nearest-floor assignment with cluster batching) rather than sending four cars to four adjacent floors — moving four cars for four stops that one car can do in one sweep wastes energy and elevators. The dispatcher clusters calls within a few floors and assigns greedily by marginal delay.

## 8. The 60-second summary
Hall calls and car state machines; dispatcher assigns by estimated time-to-serve with stop-cost; cars degrade to local mode when the link drops; emergencies override; learn traffic profile to switch parking/zoning.
