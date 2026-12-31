# Design a news feed (Twitter / Instagram style): a system design interview breakdown

A news feed question is a lesson in making one expensive decision repeatedly: what does "the feed for this user, right now" mean? Everything else - storage, fan-out, ranking, caching - follows from that.

## 1. Clarify the requirements

Ask, and write the answers on the board:

- **Scale:** daily active users, posts per day, average follows per user.
- **Latency:** the feed should load in under ~200 ms for the first page.
- **Freshness:** how stale can the feed be? A few seconds for celebrity posts is usually fine; a just-posted item by a friend should appear quickly.
- **Content mix:** reverse-chronological or ranked? Ads? Recommended posts from outside your follow graph?
- **Read vs write:** feeds are read far more than written; optimise for the read path.

Assume: 500M DAU, 50M posts/day, average user follows 200 accounts and has 200 followers, and the median account has far fewer. A few accounts have 100M+ followers - the celebrity problem.

## 2. Back-of-the-envelope

- Posts: 50M/day ≈ 600 posts/s average, maybe 5,000/s at peak.
- Feed reads: 500M users × 10 opens/day = 5B reads/day ≈ 60,000/s average, higher at peak.
- Precomputed feed per user: say 200 entries × ~100 bytes = 20 KB per user; 500M users × 20 KB ≈ 10 TB. Feasible in a cache cluster; not feasible to recompute from scratch on every open.
- Fan-out on write: a post by a user with 1,000 followers writes 1,000 feed entries. 50M posts × 1,000 = 50B writes/day ≈ 580,000/s. That is the number that decides the architecture.

## 3. The core design decision: fan-out on write vs on read

**Fan-out on write (push).** When someone posts, insert the post id into every follower's feed list. Reads become a single lookup of a pre-built list - fast, predictable. Writes become expensive and skewed: one celebrity post with 100M followers is 100M inserts.

**Fan-out on read (pull).** On feed open, fetch the recent posts of everyone the user follows and merge them. Writes are cheap; reads get expensive for users who follow 5,000 accounts, and the merge happens on every open.

**Hybrid (the answer interviewers want).** Push for normal accounts; pull for accounts with more than a threshold of followers (say 100,000). The feed request reads the pre-built list and merges in the recent posts of followed celebrities at request time. This keeps the write path bounded and the read path fast.

## 4. Data model

- `posts(post_id, author_id, text, media, created_at)` - partitioned by `created_at` (time-series) or by `author_id`.
- `follows(follower_id, followee_id, created_at)` - the graph; both directions indexed.
- `feed(user_id, entries)` - a per-user list of post ids, stored in Redis (sorted set keyed by timestamp or score) or a wide-column store (Cassandra) for persistence. Keep the last N entries; older pages are rebuilt from the pull path.
- `user_meta` - last-seen timestamp (so "new posts" can be counted cheaply), followed-celebrity list.

## 5. Write path

1. Post is created, written to `posts`, and the author's own feed is updated immediately (so the author sees it first).
2. A fan-out worker consumes the post event from a queue (Kafka), looks up followers in chunks (100-1,000 at a time), and writes the post id into each follower's feed list.
3. If the author is a celebrity, skip the fan-out and mark the post for the pull path (or write only for active followers).

Make fan-out idempotent - retries are certain - by using the post id as the entry id in the feed list.

## 6. Read path

1. Fetch the pre-built feed list for the user (one lookup, limited to the first page).
2. If the user follows any celebrities, fetch their recent posts (batch multi-get on `posts` by author, limited to posts newer than the oldest entry you already have) and merge.
3. Filter: deleted posts, blocked users, muted words. Apply a per-author cap (no more than two posts from the same account in the top 20) so one loud follow doesn't drown the feed.
4. Fetch post bodies in one batched call, hydrate author info and counters from cache, and return the page with a cursor.
5. Ranking, if any, runs over the candidate set (say 500-1,000 ids), not the whole timeline - a light model at first, and keep the rank as a separate service so the feed path stays simple.

## 7. Caching

- Feed lists in Redis with a TTL; the cache *is* the feed for active users. On a cache miss, rebuild from the pull path and warm it.
- Hot posts and user objects in an in-process or distributed cache.
- Last-seen timestamps to show "N new posts" without re-sorting the whole feed.
- Cache the celebrity list (small, and read on every request).

## 8. Failure modes to raise before you're asked

- **Celebrity post storms.** Fan-out workers back up. Use a priority queue (or a separate celebrity path) and let "new posts from big accounts" be slightly delayed - users will not notice.
- **Hot key.** A single very active user's feed key can saturate one Redis shard; shard by user id and keep entry lists small.
- **Queue lag.** If fan-out lags by minutes, the user still sees their own post plus pulled recent posts; show a "refreshing" state rather than blocking.
- **Duplicates and missed entries.** Idempotent writes, monotonic cursors, and a periodic reconciliation job that rebuilds a sample of feeds from the source of truth.

## 9. What the interviewer is evaluating

Whether you make the push/pull trade-off explicit and justify the threshold with numbers; whether you distinguish the read path from the ranking path; whether you handle the celebrity skew instead of being surprised by it; and whether you can talk about failure without hand-waving.

## 10. Further practice

- Add "stories" (24-hour ephemeral posts) to the same feed.
- Make the feed ranked rather than chronological, and explain what you would change about precomputation.
- Support "mute this topic for a week" without rebuilding the feed.
- Design the notification path for the same events ("someone you follow posted").
