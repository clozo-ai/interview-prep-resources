# Design a fantasy sports league: the system design interview breakdown

**The prompt:** "Millions of users draft teams, score them live from real match events, and play head-to-head each week. Design it."

The interview is about **scoring derived from an event stream**, **locking rules that decide who is allowed to change what, and when**, and **a leaderboard that is live during matches**.

## 1. Clarify in one breath
- Real matches produce a stream of play-by-play events. Each event maps to points for the players involved via a scoring ruleset per sport.
- Users have rosters (a lineup) per contest, with starters and bench, and lock times when real matches start.
- Contest types: head-to-head (one opponent), and large tournaments (thousands of entrants, leaderboard ranked).

## 2. The event stream is the source of truth
- Ingest a provider's play-by-play feed into `match_event(match_id, seq, kind, player_id, team_id, payload, occurred_at, received_at)`.
- Ingestion is idempotent on `(match_id, seq)`: providers replay and correct events, so a correction is a new version of the same event, not an update in place.
- Keep a raw archive of the feed; a scoring bug found on Monday must be recomputable.

## 3. Scoring is a pure function of events and a ruleset version
- `ruleset(sport, version, points_by_event_kind)` is data, pinned per contest at creation time so mid-season rule changes do not retroactively rewrite scores.
- A stat projector consumes events, updates per-player live totals and writes `player_score(match_id, player_id, ruleset_version, points, computed_at)`.
- Recompute periodically from the event log rather than trusting incremental accumulation alone - a missed event in a stream is invisible until the score is wrong.

## 4. Lineups, locks and the deadline problem
- `lineup(contest_entry_id, player_id, slot, is_starter)` with a `locked_at` timestamp per player set from the real match start.
- A swap is allowed only if the outgoing and incoming players' matches have not started. Enforce in the write path with a conditional update against the stored lock time, and also reject if the client's clock says otherwise.
- Contest entry closes at the first lock of the contest's earliest match. After that, changes are rejected, not queued.

## 5. Live scoring and leaderboards
- Per contest, the entry score is the sum of starting players' live points. Maintain it as a running total updated from the score events.
- For head-to-head the fan-out is one comparison. For tournaments with tens of thousands of entries, a sorted set per contest in Redis gives rank in O(log n) and pages of the leaderboard; recompute the set from the database after any scoring correction.
- Push live score updates to clients over websocket at a bounded rate (once every few seconds per contest), never one message per play.

## 6. Corrections and stat changes
- Providers issue stat corrections after the match. A correction event re-runs scoring for the affected players; affected entries are recalculated, the leaderboard set is repaired, and results are only marked final after the correction window closes.
- Results have states: `provisional -> final -> paid`. Payouts read from the final state only.

## 7. Load pattern
- Draft night: many concurrent writes to one draft room, turn order is strict - a sequencer per draft with a lock so two picks cannot take the same slot.
- Match windows: heavy read fan-out and leaderboard updates; this is where cache the standings per contest and rate-limit the pushes.

## 8. Trade-offs to name
- **Incremental vs recompute:** increments are fast but drift; scheduled recompute from events is slower but heals.
- **Push every event vs batched updates:** batching keeps clients and sockets alive under load.
- **Strict locks vs grace periods:** a strict lock is fair and explainable; a few seconds of grace causes disputes.

## What the interviewer listens for
- Events as an append-only log with corrections as new versions.
- Scoring as a pure function of events and a pinned ruleset.
- Locks enforced in the write path, not the UI.
- Leaderboards as sorted sets, repaired after corrections; payouts only after final.

**A receiver's touchdown is reversed 20 minutes after the match. Walk me from the correction event to a paid-out contest.**
