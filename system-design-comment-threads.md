# Design nested comment threads: the system design interview breakdown

**The prompt:** "Design comments for a social app: replies to replies, sorted by new or best, hide/delete, and a post that goes viral with 50,000 comments."

The flat list is easy. The interview is about reading a tree without loading the whole tree, pagination that doesn't repeat or skip, and moderation under a viral post.

## 1. Clarify in one breath
- 500M comments total; a typical post has <100; a viral post can have 50,000+ comments and 5,000 replies under one thread.
- Nesting is unlimited for display but the UI collapses after depth ~3 ("view more replies").
- Sort: top-level by "best" (score + age) or "new"; replies by new. Voting, edit window, soft delete ("[deleted]") that keeps children intact.
- 2k comment writes/sec peak, 50k reads/sec on a viral post.

## 2. The core model
- **One comments table**: `id`, `post_id`, `parent_id` (null for top-level), `root_id` (the top-level ancestor), `path` (materialized path), `depth`, `author_id`, `body`, `score`, `created_at`, `updated_at`, `deleted_at`, `reply_count`.
- **Materialized path** as text (e.g. `/1234/5678/9012/`): fetching a whole subtree is `WHERE path LIKE '/1234/%' ORDER BY path` — one index range scan, no recursion. Depth is the slash count. For top-level only: `WHERE post_id = ? AND parent_id IS NULL`.
- **Alternatively** an adjacency list (`parent_id`) + a `root_id`; the whole thread for a top-level comment is `WHERE root_id = ?` (one index) and assembled in memory — fine because a thread is bounded (a few thousand).
- **Counters** on the parent (`reply_count`) and on the post (`comment_count`) updated atomically; for viral posts, eventually consistent counters (increment in Redis, flush) and a "load more (N)" button that's approximate.

## 3. Pagination that doesn't break
- Top-level: keyset pagination on the sort key `(score DESC, id DESC)` for best, `(created_at DESC, id DESC)` for new — **never OFFSET**, because new comments shift the list and you repeat or skip.
- Replies: also keyset on `(created_at, id)` within the thread; "view more replies" is a cursor into that thread.
- A cursor is an opaque base64 of the last row's sort key; it's stable under concurrent inserts.

## 4. The hard parts the interviewer is looking for
- **The viral post**: 50k comments on one `post_id` is a hot partition. Cache the first page of top-level comments in Redis (per post, short TTL), serve the rest from the DB read replica. Precompute the top-N "best" list asynchronously (a background job recomputes the top 20 for active posts every few minutes) instead of an `ORDER BY score` over 50k rows per request.
- **Deep threads**: rendering 5,000 nested replies in one page is the bug. Collapse below depth 3 in the UI and fetch the subtree lazily; the API returns top-level + the first N replies per top-level, with counts for the rest.
- **Deletes**: soft delete — set `deleted_at`, blank the body in the API but keep the row so children still render ("[deleted] · 3 replies"). Hard delete is a background purge when the subtree is empty.
- **Edits**: keep an `edited_at` and, for moderation, an edit history table (append-only) rather than overwriting.
- **Moderation under load**: reports queue → a classifier (spam/abuse) with auto-hide above a confidence threshold; a per-post `hidden_count`; shadow-ban (hide globally without telling the author) is a product feature designed as a flag on the user, filtered at read.
- **Ordering by best**: score = votes with time decay (`(up - down) / (age + 2)^1.5`, the Hacker News formula) — say the formula and where it's computed (on vote, written to a ranking field / recomputed in a batch).
- **Race on counters**: `UPDATE posts SET comment_count = comment_count + 1` is atomic in the DB; for viral posts, moves to Redis counters flushed every few seconds; the number shown can lag — that's fine.
- **Idempotency / double-submit**: a client-generated comment id (UUID) as the primary key plus `ON CONFLICT DO NOTHING`.

## 5. Storage and scale
- Partition `comments` by `post_id` hash (or by time) so one viral post's writes don't hammer a single partition beyond its size; index `(post_id, parent_id, created_at)`, `(root_id, created_at)`, `(parent_id, score)`.
- Hot cache: Redis for top-level page 1 per post (`comments:top:{post_id}`, TTL 30–60s) and a zset for the top-N best.
- Fan-out: no need to push comments into every follower's feed at write time — the post's comment count updates and the feed shows "N comments"; follow-up mentions/notifications are a separate queue.

## 6. Failure modes worth naming
- **Counters drift** (crashes between comment insert and counter increment) → a nightly reconciliation or derive "N replies" from a `COUNT(*)` on the indexed `root_id` when the counter is missing.
- **Spam wave** → rate limit per user (e.g. 10 comments/min), a new-account flag that routes to a slower moderation lane, and the classifier auto-hide.
- **Deleted parent with live children** → covered by soft delete; the API never returns a null parent.
- **Toxic edit** → keep edit history; show "edited" to reviewers.

## 7. What a strong answer sounds like in 60 seconds
"One comments table with parent_id plus root_id and a path for subtree fetch; keyset pagination on (created_at, id) or (score, id); top-level cached per post for the viral case with a precomputed top-N; soft delete so children survive; counters atomic in the DB with Redis-flushed counters for hot posts; depth collapsed in the UI and replies fetched lazily. Rate limit per user and a classifier for moderation, shadow-ban as a user flag."

**Follow-ups to expect:** how do you show "best" for a 50k-comment post without sorting 50k rows per request (cached top-N, recomputed async); how do you paginate a thread that is being written to; how do you delete a user and keep threads intact (blank author, keep row).
