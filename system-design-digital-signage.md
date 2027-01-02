# Design a digital signage platform: the system design interview breakdown

**The prompt:** "Design a system that runs screens in 5,000 shops: content scheduling, playlists per store, and proof that the right ad actually played."

The interview is about **many unreliable edge players**, **content pushed over poor connections**, and **playback proof that is verifiable after the fact**.

## 1. Clarify in one breath
- Actors: marketing team (content), store manager (local overrides), signage player (a small computer behind the screen), ops engineer.
- Objects: `asset` (video/image), `playlist` (ordered items with durations), `campaign` (date range, targeting), `screen` (device + location), `schedule`, `play_log` (what actually played).
- Targets: the right playlist plays on the right screen at the right minute; content downloads happen ahead of time; a proof-of-play report survives an audit.

## 2. Player is an edge device with a desired-state loop
- Configuration is declarative: the server holds each screen's **desired state** (playlist version, schedule, overrides) and the player reconciles a local **reported state** against it on every heartbeat. A screen offline for a week keeps playing its cached playlist and the last known schedule.
- Content is pushed before the schedule needs it: the server diffs the assets required by a schedule against the player's inventory and pushes the new assets with a content hash and priority (tomorrow's menu before today's promo ends).
- Asset distribution is a CDN, not the control plane: the desired state carries hashes and URLs; the player downloads the missing blobs and verifies hash then reports inventory.

## 3. Scheduling and overrides
- A schedule is a rule: screens in group G get playlist P during time range R in the store's local timezone. Store managers can add a local override (e.g. "closed for a day"), but overrides have a priority and TTL so a forgotten override does not block the national campaign for a month.
- Timezones matter: playlists roll over at local midnight, not UTC. The player holds its location's timezone and evaluates locally; the server sends the schedule and trusts the player for the wall clock but alarms if a player's clock drifts past a threshold.

## 4. Proof of play
- The player writes a `play_log` line per item: item id, asset hash, start and end wall-clock time, and a monotonic sequence. It batches and uploads logs when online; sequence numbers let the server detect gaps and ask for a re-upload.
- Logs are the ground truth for billing and audits: append-only, stored per screen per day, and deduplicated on `(device_id, sequence)`. A daily aggregate is the report's source; the raw log is the evidence behind a disputed spot.

## 5. Operations at 5,000 screens
- Health is a projection of the heartbeat: last seen, playlist version, free disk, current item. Alarm on "no heartbeat", "asset download failing", "clock drift", not on every metric.
- Rolling out a new playlist should support staged rollout by store group: a bad video file discovered in 50 stores is not a national problem. The control plane supports "apply to 5% of screens, then all", and each stage is a state the reported states can be counted against.

## 6. Failure modes to name
- Player crashed mid-loop: a watchdog restarts it and it resumes from the desired state, never from a corrupted local cache (verify hashes).
- Disk fills: the player evicts assets not referenced by current or upcoming schedules, and reports low disk before it fails.

**Trade-offs to name:** desired-state polling (simple, resilient) vs server-push commands (faster, fragile); player-evaluated schedule (works offline, trusts the device clock) vs server-computed (single point of time truth, breaks offline); CDN asset delivery (cheap at scale) vs peer-to-peer in-store (saves bandwidth, complexity).

## 7. Follow-up that separates candidates
"An advertiser claims their ad was missed in all stores on a campaign's first day, while the dashboard showed the playlist as deployed." Answer: deployment is not playback. Proof of play comes from the play_log, and the gap analysis (which screens have no log lines for the spot, and why — no heartbeat, wrong timezone, missing asset) is what closes the claim.

Full breakdown in the repo: `system-design-digital-signage.md`.
