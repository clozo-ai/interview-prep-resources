# Design a game matchmaking service: the system design interview breakdown

**The prompt:** "Millions of players queue for ranked matches in a team game. Put them in fair, low-latency matches quickly. Design it."

The interview is about **a real-time search problem where the objective is soft, the arrival rate is bursty, and waiting is the failure mode**.

## 1. Clarify in one breath
- Actors: player client, matchmaker, game server pool (regions), rating service.
- Objects: `player` (id, region, rating, history), `queue ticket` (player or party, entered at, region preference, rating, ping estimates), `match` (id, region, server, two teams, state), `rating update`.
- Targets: fair teams (rating gap small), low latency (ping under a threshold), quick (seconds to a couple of minutes), and no match starts with a party split across teams.
- Say out loud the trade-off lever: tightening the rating tolerance makes fairer matches and longer queues. The design must expose that lever.

## 2. Queue state is short-lived and in memory, not a table
- A queue ticket lives seconds to minutes, so it belongs in a fast in-memory store per region, not a relational table with row locks. On restart the worst case is players requeue - acceptable, and you say so.
- Parties are the queue unit: a party of 5 enters the team queue together and cannot be split. Tickets carry a list of members with individual ratings; party rating is a weighted aggregate, and the ticket's size matters (a 5-stack cannot fill a 2-slot).
- Each region has its own matchmaker instance, sharded by skill bucket or by a ring. A global queue shows the illusion of one line; physically it is N regional pools.

## 3. The expanding search window
- Every tick (say 1s), the matchmaker looks for each waiting ticket at tolerance `w`. If no match is found within `T` seconds, `w` widens (e.g. +25 rating per second waited). This is the classic "expand to keep latency bounded" loop.
- Match quality is a score, not a boolean: combine `|rating difference|`, estimated ping, party-size fit and wait time. Pick the best candidate set above a score floor; if nothing clears the floor and the ticket is old enough, relax the floor.
- A greedy algorithm (take oldest ticket, find the cheapest acceptable opponents) is simpler than an optimal one and is fine if you explain that optimal pairing across a 60-second window is a matching problem (bipartite / set packing) that is too slow to solve exactly every tick. Prefer explainability over optimality.

## 4. Building teams, not just pairs
- For a 5v5, the matcher needs 10 players, or parties whose sizes sum to 5 per side. This is a bin-packing subproblem: fill each team to exact size while keeping sums of ratings close. Sort candidate parties by size, largest first, to avoid a lone player left with no slot.
- Lane/role preference is a soft constraint: prefer a team with all roles covered, allow duplicates if the wait is long. Keep it a score term, never a hard filter that starves the queue.
- Reject the temptation to pair by average rating only: five 2000-rated players vs one 3000 and four 1750 are the same team rating but very different matches. Use spread as a score term.

## 5. Bringing players in and locking them
- When a candidate is chosen, mark the ticket as `reserved` (optimistically in memory) so the next tick cannot reuse it. Accept with a short deadline (~10s); a player who does not accept returns to the queue with priority (old entered-at), not at the back. This is a classic "ready check" state, and it exists because dropping a match at load time is expensive.
- Only when all 10 accept does the matcher reserve a game server, create the `match` row, and tell clients. If a server cannot be allocated in time, the match is cancelled and everyone requeues with priority.
- Idempotency: match creation keyed by the set of accepted tickets so a retried "start" does not spin up two servers.

## 6. Ratings and smurfs
- Results feed a rating update asynchronously (Elo/Glicko-style). The next queue ticket reads the latest rating, so a player cannot queue with a stale high rating for long.
- New accounts are volatile: widen their initial tolerance faster and track a confidence value. Smurf detection is a separate signal (win streaks at low level) that can feed matchmaking a `suspected_smurf` flag - but keep it a score input, and be careful about claiming anything about the cause in the interview.
- Dodging and AFK penalties belong to a small reputation state checked before a ticket is admitted; a single row of "cooldown until" is enough.

## 7. What the interview is really checking
- Queues are ephemeral memory structures per region, sharded, restart-tolerant by requeue.
- Expanding tolerance over wait time; quality is a scored combination of skill, ping, party fit and role coverage.
- Party sizes turn pairing into a constrained packing problem; role preference is soft.
- A ready-check state with priority requeue protects against abandons.
- Both the fairness-vs-time lever and the greedy-vs-optimal trade-off are stated plainly.
