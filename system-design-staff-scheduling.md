# Design staff scheduling for hourly workers: the system design interview breakdown

**The prompt:** "A retail chain with 500 stores needs a system that builds weekly shift schedules for hourly staff, lets them swap shifts, and respects labour rules. Design it."

The interview is about **a constraint problem people can negotiate**, **published schedules that then change**, and **rules that differ by location**.

## 1. Clarify in one breath
- Coverage: each store has demand per hour (from footfall/sales forecast), translated into required headcount per role per shift.
- Workers: availability, skills/certifications, contracted hours (min/max), preferences, seniority rules.
- Output: a published weekly schedule per store, visible in an app, with swaps, time-off, and compliance checks.

## 2. Demand and requirements
- Forecast demand per store per hour; convert to role requirements with configurable rules (one cashier per X transactions, a manager on every shift). Overlay store hours, truck deliveries, promotions.
- Requirements are a versioned table `shift_requirement(store_id, start, end, role, count)`; a manual override is stored with who made it and why.

## 3. Building the schedule
- Pre-assign fixed constraints: approved time off, contracted shifts, availability windows, max hours per week, minimum rest between shifts (e.g. 11 hours) and location-specific rules (minor work-hour limits, union clauses).
- Solve per store: assign workers to shift slots minimising under/over-staffing, then cost (overtime, agency), then preference violations (desired days off, preferred shifts), with fairness across weeks.
- Start from last week's schedule to keep stability; cost of change is part of the objective. Exact optimisers may time out on large stores - fall back to a good heuristic and flag residual gaps.
- Show gaps explicitly: uncovered shifts are listed for a manager to fill, not hidden.

## 4. Publishing and changes
- Draft → manager review → published. Publishing is an event: each worker is notified, and their view freezes a snapshot version of the schedule.
- Changes after publish are versioned; workers see what changed and their rights (notice period, predictability pay where required by law).
- **Swaps:** worker offers shift → eligible colleague claims → manager approves if rules still hold (skills, rest, overtime). A swap is a transaction that re-checks constraints at claim time, because the rules may have changed since publish.
- Time clock punches compare against the scheduled shift; exceptions (late, no-show, long break) go to a review queue for payroll.

## 5. Notifications and adoption
- Push plus SMS/email for publish and changes; delivery tracked, because a missed schedule notification becomes a no-show.
- Worker app is mobile-first, low bandwidth; managers get a coverage dashboard and a drag-and-drop board for manual fixes that writes through the same validation rules.

## 6. Data and compliance
- Every schedule version is kept for labour audits and disputes; worked hours come from the time clock, not from the schedule.
- Rules are data per store/jurisdiction (max weekly hours, minor limits, rest periods, predictability pay), versioned with effective dates, and evaluated both when building and when swapping.

## 7. Trade-offs to name
- **Optimise for cost vs preference:** a cheap schedule that ignores preferences causes turnover, which costs more; weight preference violations.
- **Central auto-schedule vs manager edits:** managers know local context; give them a fast edit board that still enforces rules.
- **Open shifts vs fixed scheduling:** open-shift pools suit variable demand but reduce predictability, which some laws now mandate.

## What the interviewer listens for
- Requirements derived from demand and stored as versioned data.
- Constraint solving per store with stability and fairness in the objective, gaps shown not hidden.
- Published schedules versioned, swaps re-validated at claim time.
- Labour rules as data evaluated at build and at every change.

**On Tuesday a store loses power and closes for the afternoon. Three workers were already clocked in. What does the system do with the schedule, the shifts and the pay?**
