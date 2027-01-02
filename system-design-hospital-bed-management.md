# Design hospital bed management: the system design interview breakdown

**The prompt:** "Design the system hospitals use to track beds: each ward has beds, patients occupy them, admissions need an open bed (ideally with the right specialty and isolation), discharges free them, and housekeeping has to clean before the next patient."

The interview is about **inventory with three states (occupied, cleaning, free) and a unit of capacity that is physical and cannot be double-assigned while a patient is in transit**.

## 1. Clarify in one breath
- Actors: admitting clerk, nurse/ward staff, housekeeping, bed manager (across wards), transport (porter moving patient).
- Objects: `bed` (ward, room, type, isolation flag, status), `patient_stay` (patient, bed, admitted_at, discharged_at), `cleaning_task`, `transfer`.
- Targets: a bed is assigned to at most one patient; status changes are visible in seconds across the hospital; admit → bed in minutes; no patient sent to a dirty or occupied bed.

## 2. The bed state machine is the whole model
- States: `free → assigned (reserved for an incoming patient) → occupied → dirty (after discharge) → cleaning → free`. `blocked` for maintenance/out-of-service. Every transition is an event with who/when, and the current status is a single row updated with a conditional update (`WHERE status = expected`).
- The gap most candidates miss is `assigned` vs `occupied`: a patient admitted in ED may be **in transit** for 20 minutes. Reserving the bed (`assigned`) prevents it being offered to someone else; transport completion moves it to `occupied`. Without this state, two admissions pick the same bed.
- Discharge sets `dirty`; the bed is not offerable until housekeeping marks it clean → `free`.

## 3. Finding the right bed
- Requirements on bed: ward/specialty, gender (room sharing rules), isolation needs, equipment (oxygen, telemetry). Availability query filters `status='free'` by ward and attributes; a bed manager view shows counts per ward by status (a dashboard, updated from events).
- Allocation policy: prefer same specialty, then same ward to keep nursing ratios intact; isolation patients get a single room even if a shared room has a free bed. Overrides are allowed but logged with a reason — staff know exceptions happen.
- Concurrency: two clerks (or auto-suggest plus clerk) clicking the same free bed. Assignment is a conditional update on `status='free'`, one winner; the loser gets the next candidate.

## 4. Cleaning as a task queue
- On discharge, create a `cleaning_task` for the bed and push to housekeeping's worklist (mobile). Housekeeping claims (lease + timeout), finishes, marks the bed clean. Unclaimed tasks escalate after N minutes to the cleaning supervisor. Cleaning duration is tracked per bed type for capacity forecasting.
- A discharge at 3pm predicts a free bed by 3:30pm; bed managers work with **expected** availability ("3 beds pending cleaning") so admissions can plan, but assignment only on actually-free beds.

## 5. Transfers and occupancy reporting
- Bed-side transfer (ward move) is discharge + assign in one transaction-like flow: assign the target bed first (or reserve it), then release the old one, so there is never a window with 0 beds for the patient. Keep `patient_stay` history for length-of-stay analytics and occupancy rate per ward-hour.
- Occupancy reports read from an event log (bed status transitions) via a nightly rollup; live dashboards read the status table, not the log.

## 6. What the interview is really checking
- Three-plus state bed lifecycle including `assigned` and `dirty`, enforced with conditional transitions.
- Conditional assignment so two clerks can't take one bed.
- Cleaning task queue with lease/escalation.
- Transfers as assign-then-release; analytics from events.

**Trade-offs to name:** reserve bed on admission decision (safe, holds empty bed during transport) vs on arrival (flexible, double-booking risk); strict specialty matching (quality) vs manual override (flex when crowded); auto-suggest vs clerk-only (accountability, fairness); cleaning push tasks vs pull list (latency, accountability).

## 7. Follow-up that separates candidates
"A patient is discharged at 2:00pm, the bed is cleaned at 2:20pm, and at 1:55pm two admissions were each shown '1 bed free' in the same ward." Answer: the count shown is a read; both clerks assign against `status='free'` with a conditional update, one wins; the second sees the ward count drop and picks the next ward. Dashboards must show free vs pending-clean separately so nobody counts a dirty bed as available.

## 8. The 60-second summary
Bed rows with explicit `free/assigned/occupied/dirty/cleaning/blocked` states → assignment on conditional update → cleaning tasks with leases after discharge → transfer as assign-then-release → dashboards on current status, occupancy analytics from the event log.
