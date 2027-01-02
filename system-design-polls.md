# Design polls and voting: the system design interview breakdown

**The prompt:** "A social product lets anyone post a poll, and a newsroom embeds live polls during debates. Tens of millions of people vote, results update live, and a poll must not be stuffed by one person refreshing. Design it."

The interview is about **one vote per eligible voter**, **read-heavy results**, and **how much accuracy the product actually needs**.

## 1. Clarify in one breath
- A **poll** has 2-N **options** and a **close time**; a **vote** is one choice per voter per poll (unless the product allows changing a vote).
- Two shapes: **small, embedded, read-heavy** (most polls) and **live/tied to an event** (newsroom).
- Results are read **far more often** than votes are cast — the read path is the design.
- "One person one vote" needs **identity**, not just a client token.

## 2. Where the truth lives
- Votes are **append-only**: `(poll_id, voter_id, option_id, created_at)` with a **unique constraint on (poll_id, voter_id)**. That constraint is the whole anti-stuffing mechanism — the DB, not the app, decides who already voted.
- Counters per option (`poll_option_counts`) are a **derived read model**, updated in the same transaction as the vote insert or via a stream from the vote log. Never trust a counter as the source of truth.
- Allowing **vote changes**: update the row and move the count from old to new option in one transaction; if the product does not allow it, the unique constraint rejects with "already voted".

## 3. Anti-stuffing without killing the experience
- Identity: signed-in voter id is the primary key for the vote. For anonymous embedding, a **signed cookie/token** plus **rate limit per IP/device** — and say clearly that anonymous polls are approximate.
- Rate limits per (poll, voter): one write per second per voter is plenty. Token-bucket at the edge keyed by voter id stops loops and bots before they hit the DB.
- Don't reach for CAPTCHA on every vote — it kills conversion. Escalate only when a poll's vote rate spikes unexpectedly.

## 4. Results: the read path
- Results are a **small set of counters per poll**. Cache the counts for 2-5 seconds; a poll viewed 100k times/s costs almost nothing.
- **Live results** over SSE/WebSocket: the poll channel pushes `{poll_id, counts, total, version}` on a throttle (e.g. every 1-2 s), never per vote. Clients render the last version.
- A **version number on the counts** lets clients drop stale updates and reconnect with "since version N" if supported.
- If a huge debate drives a poll hot, separate the **hot polls** from the long-tail in cache — one viral poll should never evict the rest of the cache.

## 5. Sharding and scale
- Shard votes by `poll_id`; a single poll is small and lives on one shard, so the unique constraint stays local.
- Counters for hot polls take a burst at once: batch increments (flush mini-batches every 100 ms per poll) to turn thousands of row updates into tens.
- Closed polls become **read-only**: `closed_at` is checked in the write path (`WHERE poll.closed_at > now()` in the same transaction as the insert) so late votes fail cleanly, not silently.

## 6. Edges and honesty
- **Deleted options** keep their votes but are hidden; the total still adds up.
- **Weighted or ranked polls** are a different problem — say you're modelling the simple choice poll and note the extension.
- Show **"results hidden until you vote"** as a product flag, not a schema change.
- Say out loud: anonymous polls are approximate and that is acceptable; signed-in polls are exact.

## 7. What separates a strong answer
A unique `(poll_id, voter_id)` constraint as the arbiter, counts as a derived model updated in transaction or from a log, the result read path cached and pushed on a throttle with a version, a burst-friendly batched counter, and an explicit accuracy stance for anonymous votes.
