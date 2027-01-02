# Design delivery route optimisation: the system design interview breakdown

**The prompt:** "A delivery company has thousands of drivers and tens of thousands of stops a day. Design the system that assigns stops to drivers and orders each driver's route, updating as things change during the day."

The interview is about **a slow optimisation wrapped in a fast operational loop**, **re-planning without thrashing drivers**, and **honest handling of constraints**.

## 1. Clarify in one breath
- Input: stops with addresses, time windows, service time, package size/weight; a fleet with capacities, shift start/end, skills, and current positions.
- Output: routes per driver (ordered list of stops with estimated arrival times), published to drivers' apps and updated during the day.
- Objective: minimise cost (distance/time) while meeting time windows and fairness across drivers; some stops are urgent.

## 2. The pipeline
- **Geocode and cluster:** addresses become points; cluster by geography and time window to form route-sized chunks. Geographic indexing (geohash or grid) makes neighbourhood queries cheap.
- **Build initial routes** overnight or at wave release: vehicle routing with time windows (insertion heuristics plus local search: relocate, swap, 2-opt). Real solvers beat hand-rolled greedy, but name the constraints you feed them.
- **Score and assign:** each candidate route has cost; assignment respects driver capacity, skills and shift length. Save the assignment so a re-plan starts from a stable base.
- **Publish to drivers:** routes are versioned; the app shows the current version, and every change carries a reason (new stop, cancellation, driver running late).

## 3. Live operations
- Driver events stream in: arrived, completed, failed (customer absent), location pings. A live state machine per stop: assigned → en route → arrived → delivered/failed/rescheduled.
- **Re-planning:** triggered when a new urgent stop arrives, a driver falls far behind ETA, or a vehicle breaks down. Keep changes minimal: only re-sequence the affected driver's remaining stops or move a few stops to a nearby driver. Every moved stop notifies the customer and the driver.
- ETA per stop from a routing/matrix service plus current traffic; recompute on a throttle (every few minutes), not on every ping.
- Idempotent commands to the driver app: the app applies route versions in order and acks; a missed push is repaired on next sync.

## 4. Constraints that bite
- Time windows are hard for some customers and soft for others; model soft windows as a penalty and report when a commitment can't be met.
- Capacity in three dimensions (count, weight, volume) and special items (cold chain, fragile, age-restricted) which need compatible vehicles.
- Driver fairness and labour rules: max driving time, breaks, overtime. These are constraints in the model, not an afterthought.

## 5. Failures and edge cases
- Address geocoding fails or is imprecise: flag for manual pin, let the driver correct it, and learn from corrections.
- Optimisation service down: fall back to the last published route and manual dispatch; never block drivers on it.
- Sudden demand (flash sale, storm): add a wave, allow overflow to third-party carriers, and show dispatchers where the plan is infeasible instead of silently missing windows.

## 6. Trade-offs to name
- **Optimal routes vs stable routes:** drivers hate re-ordering; re-optimisation costs are part of the objective (a churn penalty per changed stop).
- **Central solve vs each driver re-solving:** central gives global optimum but is a bottleneck; per-driver local repair is fast and keeps the rest stable.
- **Fast ETA vs accurate ETA:** update at a rate that doesn't flood the app, and show uncertainty to customers.

## What the interviewer listens for
- Clear split between batch optimisation and the live operational loop.
- Versioned routes, idempotent pushes, and minimal-change re-planning.
- Constraints (windows, capacity, labour) treated as first-class.
- Graceful fallback when the optimiser is down.

**Halfway through the day a driver calls in sick with 20 stops still assigned. Walk me through the re-plan and what the customers see.**
