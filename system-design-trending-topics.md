# Design a trending topics service: the system design interview breakdown

**The prompt:** "Design the 'Trending' module for a news or social app: show the top 20 topics people are talking about right now, refreshed every few minutes, per region."

The interview is about **counting an unbounded stream without counting every event twice**, and **deciding what 'trending' means as a formula you can defend**.

## 1. Clarify in one breath
- Actors: reader (sees the list), publisher/poster (creates topics via hashtags or entity extraction), moderator (suppresses topics).
- Objects: `post` → `topic` (many-to-many via `post_topic`), `topic_window_count`, `trend_score`, `region`.
- Targets: list refreshed within 5 minutes; top 20 per region; a viral burst should appear within one window; a topic that is only popular because of bots should not.

## 2. Define trending before designing anything
- Raw volume favours topics that are always big (a perennial team name); the score needs **velocity relative to a baseline**: `score = (count_now - expected) / sqrt(expected)` where `expected` comes from the same topic over the last 7 days at this hour. Say that formula out loud; interviewers want to see you reject "top count".
- Deduplicate: trending is about **people**, not posts. Cap each user's contribution (e.g. one post counts once per topic per window) so one account posting 200 times cannot move the list.

## 3. Counting at scale
- Events (post published, like, comment) go to a stream keyed by `topic_id`. A streaming job keeps **per-minute rolling counts** in a sliding window per topic; windows are emitted as `(topic_id, minute, unique_users, weight)`.
- Exactly-once is unnecessary; **idempotent aggregation** is enough: window keys include the minute, and re-processing a minute overwrites the same bucket. Late events arriving after a topic's window was emitted update the bucket and the recompute job at the next tick picks them up.
- For "unique users per topic per window" use HyperLogLog per bucket (mergeable, ~1% error) or a set with TTL for topics under a size cap; a topic going viral explodes the exact-set memory, so give the algorithm a memory ceiling.

## 4. The ranking job
- A small scheduler runs every 60s per region: read the last N minute buckets (plus the 7-day baseline), compute the score, take top K, store into a read-optimised table/key with a `computed_at`.
- The API reads only the precomputed top list — never scans the event store on the read path. Cache it at the edge for 60s; a slightly stale list is fine, a slow page is not.
- Apply **diversity and safety filters** at this step: at most 2 topics from the same category, banned/moderated topics suppressed, and a minimum age so brand-new topics with a single post do not flicker in.

## 5. Suppression, pins and explanations
- Moderation writes a `topic_suppression(topic_id, region, reason, until)`; the ranking job respects it without touching counts, so lifting a suppression needs no recompute.
- Show `why is this trending` by keeping the top contributing posts at compute time; that is also your answer for appeals.

**Trade-offs to name:** exact counts (correct, memory) vs sketches (cheap, approximate); recompute on each event (fresh, expensive) vs periodic batch (stale by the window); global list (simple) vs per-region (mirrors traffic, needs per-region baselines).

## 6. Follow-up that separates candidates
"A celebrity dies and 50k posts a minute arrive mentioning one topic." Answer: the per-user cap collapses the contribution, the HLL set is capped, the stream consumer is partitioned by `topic_id` so one hot key hits one partition — add local pre-aggregation (combine per-shard counts before the final sum) so the single partition does not become the bottleneck.

Full breakdown in the repo: `system-design-trending-topics.md`.
