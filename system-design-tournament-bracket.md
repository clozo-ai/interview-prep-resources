# Design a tournament bracket system: the system design interview breakdown

**The prompt:** "Thousands of amateur teams register for knockout tournaments. You seed them, generate the bracket, record scores as matches finish, and show the bracket live to players and spectators. Design it."

The interview is about **a tree structure with strict progression rules, concurrent score reports from volunteers, and a public read path that must be fast and always consistent with itself**.

## 1. Clarify in one breath
- Actors: organiser (creates tournament, seeds, resolves disputes), team captain (registers, reports score), referee or volunteer (enters score on court), spectator (views bracket live).
- Objects: `tournament` (format: single/double elimination, group + knockout, size: 8/16/32/64/128), `team` (roster, seed), `match` (round, position in bracket, home/away team, score, status: scheduled/live/completed/forfeit, winner), `slot` (a position in the bracket that a winner feeds into), `score report`.
- Targets: bracket readable on a phone for 128 teams; a score update visible to spectators in seconds; no match can start before its feeder matches are done; disputes can be corrected without corrupting the bracket.

## 2. The bracket is a tree, model it that way
- A bracket of size N has N-1 matches arranged in rounds; each match has two slots, each slot is either a team or a pointer to the winner of another match. Seeding maps registered teams into first-round slots (standard 1-vs-N, 2-vs-N-1 pairing, with byes).
- Store `match` rows with `(tournament, round, position)` unique; the slot's `source_match_id` gives the progression. When a match completes, you do not "move" a team row - you set the winner on the feeder and the next match's slot resolves to that winner. The tree is derived from completed statuses, so a correction only touches one match and everything downstream can be recomputed.
- Double elimination is the same structure with a losers' bracket and a final that can reset; a group stage is a mini league (points table) feeding the knockout tree. Model formats as configuration, not as separate tables per format.

## 3. Score entry, concurrency and disputes
- Scores are entered by a volunteer at the court on a phone with poor connectivity, often by several people at once. Each score report is an append-only row by (match, reporter, timestamp) with a client id; the match's official score is decided by a rule (first report from the assigned referee wins, or the organiser confirms).
- Concurrent reports on one match resolve by a deterministic rule, and conflicting reports raise a dispute flag for the organiser rather than silently overwriting. Completed matches are not editable by volunteers; a correction is a new version by the organiser with a reason, logged.
- When a match completes, the winner propagates to the next slot only if that next match has not started. If it has, the organiser must resolve - the system refuses to swap a team into a live match without confirmation.

## 4. Live bracket reads for spectators
- The bracket view is a document per tournament (matches with teams, scores, status) rebuilt on each completed match. Cache it at the edge with a version number, and push updates over websockets/SSE for the live page; a spectator reconnect asks for "version N" and receives either the delta or the whole document if too far behind.
- The read is small enough to serve from cache: a 128-team bracket is 127 matches, a few KB. Polling every 10 seconds is also acceptable for a first version - say the number and the trade-off.
- Public pages are read-only and do not expose contact details; team pages show roster names as entered.

## 5. Registration, seeding and schedule
- Registration is a list of teams with a capacity and a waitlist; when a team withdraws before the draw, the waitlist fills in order. The draw is a single event: seed teams (by rating or random with constraints so teammates do not meet early), generate matches, and freeze the bracket version.
- Scheduling assigns matches to courts and time slots respecting round dependencies (a match cannot start before its feeders finish) and team rest between rounds. For an interview, a greedy scheduler that orders by round and court availability is fine - mention the constraint.
- Late registration after the draw is a "bye" or a replacement only if it lands in an empty slot; changing a completed round is not allowed.

## 6. Reporting, standings and edge cases
- Standings for group stages are computed from completed matches (points, tiebreakers like head-to-head, set difference); recompute per group when a match completes - it is tiny.
- Forfeits, walkovers and byes are match statuses with an implied winner, and they propagate like a normal completion. A team that withdraws mid-tournament forfeits its current and future matches (its opponent gets a walkover) - the tree still resolves to a champion.
- History: a completed tournament is archived with its final bracket and all corrections; it is read-only.

## 7. What the interview is really checking
- Bracket as a tree of matches and slots with derived progression, so corrections are local and downstream is recomputable.
- Append-only score reports with a deterministic resolution rule, dispute flags and organiser-only corrections.
- A cached, versioned bracket document plus push or polling for spectators; reconnect by version.
- Registration with waitlist, a frozen draw, and a dependency-aware scheduler.
- Forfeits/byes as first-class statuses, group standings recomputation, archived tournaments.

**Trade-offs to name:** winner stored on the feeder (single source, derived view) vs copied into the next match (fast reads, copy drift); first-report-wins (fast) vs organiser-confirms (accurate, slower); push updates (instant) vs 10s polling (simpler, slight lag); greedy scheduler (simple) vs constraint solver (better rest, complex).

## 8. Follow-up that separates candidates
"The referee's phone submits 21-19 as the final score, a spectator's friend submits 19-21 from the stands, and the next round has already been created with the wrong winner." Answer: both reports are stored with reporter identity; the assigned referee's report is official, the other is flagged as a conflicting report for the organiser. Because the next round's slot points at the feeder match's winner rather than copying a team, the correction is one update to the feeder match; the next match, if not yet started, re-resolves automatically, and the bracket document version increments so every spectator's page refreshes to the correct team.

## 9. The 60-second summary
The bracket is a tree of matches with slots that point to feeder matches, so winners propagate and corrections recompute locally; score reports are append-only with a deterministic official rule, dispute flags and organiser corrections; the public bracket is a small cached document with a version, pushed or polled; registration has a waitlist and a frozen draw; forfeits and byes are statuses; group standings recompute on completion and finished tournaments are archived read-only.
