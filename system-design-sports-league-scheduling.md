# Design an amateur sports league scheduling system: the system design interview breakdown

**The prompt:** "Design scheduling for a city's amateur football leagues: 40 divisions, 500 teams, pitches shared between leagues, and every round must respect rest days and referee availability."

The interview is about **constrained scheduling at a scale too big for brute force**, **shared resources (pitches and referees)**, and **publishing a schedule whose changes are painful for everyone**.

## 1. Clarify in one breath
- Actors: league admin, team captain, referee assignor, pitch (venue) operator.
- Objects: `division`, `team`, `match` (home, away, round, deadline), `pitch_slot` (venue, date, time, surface), `referee_availability`, `constraint` (rest days, travel, blackouts), `schedule_version`.
- Targets: no team plays twice at once; no pitch is double-booked; a round is published with all conflicts resolved; a change after publication is rare and is announced to everyone affected.

## 2. Constraints are data, hard ones are hard
- Hard constraints: pitch free, referee qualified for the age group and available, team plays once per round, minimum rest between matches (e.g. 48 h), blackout dates per venue. Encode them as checkable predicates over a candidate assignment.
- Soft constraints: avoid late kick-offs for youth teams, keep travel short, balance home/away across the season, avoid three away games in a row. These become the objective function, with weights the admin can tune.

## 3. The algorithm that a candidate should describe
- The classic approach: generate the pairings first (a round-robin or league's fixture pattern), then assign dates, times and pitches as a constraint-satisfaction problem; when no assignment exists, relax soft constraints by priority, never hard ones.
- At this scale a generic solver works per division per round, but shared pitches and referees couple the divisions: so assign pitches and refs globally per matchday, treating each division's matches as demands with time windows. A greedy CP/ILP per matchday with a repair loop (rerun the day, swap hard fixtures) is the practical answer.
- Do not solve the whole season at once: publish firm dates for next matchday and provisional dates for later ones, re-enforce constraints on rolling horizons. It keeps the search small and the published schedule honest.

## 4. Publishing, changes and the human layer
- A schedule version is immutable: publish version N to all teams, keep the previous version. A change creates version N+1 with a diff, and notifications go only to affected teams, referees and venues, with a reason (weather, cup replay, pitch closed).
- Cancellations due to weather reopen the pitch slot and enqueue the match for a reschedule pool; the admin resolves from a list of feasible slots computed against the current constraints.

## 5. Who sees what
- Captains see their team's fixtures, their division's table and public schedules; refs see their assignments with the phone numbers of the venue contact; venue operators see what is booked for the day. Pitch operators booking outside the league must appear as blackout slots so the solver cannot use them.

## 6. Results and standings
- Results are events: score submitted by both captains (or the referee), confirmed when they agree; disagreements are a dispute flag for the admin. Standings are a projection recomputed from confirmed results, never edited directly.

**Trade-offs to name:** whole-season optimisation (good schedules, huge search, brittle to change) vs rolling matchday optimisation (fast, small, needs firm provisional dates); fixed fixtures (fair, no flexibility) vs flexible slots (handles weather, harder to communicate).

## 7. Follow-up that separates candidates
"Half the pitches are waterlogged on Friday and eight matches must be rescheduled before Sunday." Answer: slots from cancelled matches return to the pool; the repair job finds new slots respecting rest and referee rules for the next matchday and the following weekend, ranked; the admin picks, publishing version N+1 and notifying only affected teams.

Full breakdown in the repo: `system-design-sports-league-scheduling.md`.
