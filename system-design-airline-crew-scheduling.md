# Design an airline crew scheduling system: the system design interview breakdown

**The prompt:** "An airline has thousands of pilots and cabin crew and tens of thousands of flights a month. Build the system that builds legal crew schedules and adjusts them when things break. Design it."

The interview is about **constraint-heavy planning, a published roster that becomes contractual, and a live disruption path that must stay legal**.

## 1. Clarify in one breath
- Actors: crew member, crew scheduler (planner), operations controller (day-of), crew tracking (rostering), payroll/HR.
- Objects: `crew member` (base airport, rank, qualifications/type ratings, seniority), `flight leg` (route, times, aircraft type), `pairing` (a sequence of legs a crew works with rests between), `roster line` (what one crew member does in a bid period), `constraint` (duty limits, rest rules, legality).
- Targets: legal schedules (authority-set limits), cost (hotels, overtime), crew satisfaction (bid preferences), and day-of recovery that is still legal. Say that "legal" is a rules engine you cannot hard-code into a hundred `if`s.

## 2. The two horizons are two systems
- Planning (weeks ahead): create `pairings` from the schedule of flights, then assign pairings into `roster lines`, then let crew bid for lines by seniority. This is a batch optimizer.
- Day-of operations: every leg has a crew assigned; delays, sick calls and diversions require re-crewing. This is a low-latency constraint solver that must propose fixes in minutes and let a controller accept them.
- The boundary between the two is the published roster, which is contractual: after publishing, a change must be recorded as an exception with a reason (and often a pay consequence), never a silent edit.

## 3. Rules as data, not code
- Duty limits are country-specific and change (max flight hours in 28 days, minimum rest at station, max sectors per duty, cumulative limits, type qualifications). Model them as a versioned rule set per jurisdiction and crew category, evaluated by a shared engine both on planning and on day-of changes.
- A schedule's legality is a function `check(roster_line, ruleset) -> violations`. Store the ruleset version on every published line so a later rule change does not retroactively make past rosters "illegal".
- Fast pre-checks (qualifications, duty window) are indexed filters. The full legality check runs only for the shortlist of candidates. Saying that distinction is half the design.

## 4. Building pairings and lines
- Pairing generation starts from flight legs grouped by base: connect leg A to leg B if the gap is long enough for a legal turnaround and short enough that it does not exceed the duty limit. This is a graph search (path/cycle cover) with pruning on time and cost. The output is a set of pairings and their cost (hotel, per diem, deadhead).
- Roster lines cover every pairing exactly once with the right headcount per aircraft type. That is a covering problem: too slow to solve optimally every time, so solve a strong heuristic and score the result by (open coverage, cost, preference satisfaction) - then state the trade-off.
- Bidding: crew submit bids on lines, seniority resolves ties. The bid result is a single assignment transaction; publish is an immutable snapshot with a version. Unfilled lines go to a reserve pool (standby crew) with published standby patterns.

## 5. Day-of recovery
- Inputs: a delay or cancellation event (from flight ops), current crew positions, and the live legality state. Output: options - swap a crew, extend a duty (if rules allow and pay is acceptable), call a reserve, or cancel.
- This is a search over a local graph, not a global re-optimization. Concretely: find crews qualified for the open leg who are legal to fly it and reachable; rank options by cost and downstream breakage; show the top 3 to the controller to pick. A human in the loop is part of the design - say so.
- Keep a live "legality clock" per crew member: each crew has remaining duty hours, next rest end, and cumulative limits computed from their log. Recompute from the ledger of actual legs when uncertain, never trust a cached number after a change.
- Every actual leg flown is appended to the crew's log (the legal record). The projection of duty used so far derives from the ledger; corrections are new entries.

## 6. Data, scale and the boring parts
- The planning store is batch-friendly (columnar or relational with bulk loads); the day-of store is small (today's operation in memory) and reads the roster snapshot. Do not join the optimizer database to the live ops query path.
- Notifications: roster publish, change, standby call. Each is a message with the roster version; delivery is idempotent so a resent text does not double-book.
- Audit: who changed what, when, under which ruleset version, and why. This is a regulated domain, so an audit trail you can hand to an authority is a first-class requirement.

## 7. What the interview is really checking
- The split between batch planning (pairings, lines, bids) and minute-level day-of recovery, with the published roster as the immutable contract between them.
- Legality as a versioned rules engine, with cheap indexed pre-filters before the full check.
- Recovery as a human-in-the-loop ranked shortlist, not an unattended global solve.
- A per-crew live legality state derived from an append-only flown-leg log.
- Naming the scale, the optimization trade-off, and the audit requirement without burying it.
