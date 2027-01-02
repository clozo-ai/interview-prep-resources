# Design a community forum: the system design interview breakdown

**The prompt:** "A forum has 5 million members, thousands of threads a day, nested replies, votes, and a hot feed. Reads outnumber writes 100:1. Design it."

The interview is about **read-heavy content with mixed freshness**, **nesting without recursive queries**, and **rankings that are not queries**.

## 1. Clarify in one breath
- A **thread** starts with a post; **replies** nest to unlimited depth; each post has votes and flags.
- The hot feed is "what is worth reading now", the front page of a category is "newest with activity", a thread page is "all replies in tree order".
- Voting is per user per post, and can be changed.
- Search must find threads by title and body text.

## 2. Reads are the product, so design the read paths first
- Thread page: thread row + a page of posts ordered by the **materialised path** `(thread_id, path, created_at)` where `path` is a sortable string like `0001.0004.0002`. One index range returns replies already in tree order; no recursion, no N+1.
- The path is assigned on insert as `parent.path || '.' || zero_padded_child_count`. Two concurrent replies to the same parent collide on the unique `(thread_id, path)` and one retries - a single retry, not a lock.
- Feed pages are precomputed lists, not queries: a ranking job writes `(category_id, rank_epoch, thread_id, score)` rows; the page read is one index range on `(category_id, score DESC)`.

## 3. Rank by a materialised score, decay in the query
- `score = log10(1 + upvotes - downvotes + 2*comments) + created_at / 45000` (the classic time-plus-engagement shape). State the shape, not the magic numbers, and note the numbers are tunable.
- Store the engagement part in a column maintained on write; the time part is computed at read as `engagement + unix_seconds / 45000`. That way the ranking decays without a job touching every row.
- Rebuild the ranked list every few minutes per category; at 100:1 reads, a slightly stale front page is the correct trade.
- Votes: one row per `(post_id, user_id)` with the vote value; the counter on the post is updated in the same transaction, and a re-vote is a conditional update, so `upvotes` is always `COUNT`-consistent.

## 4. Nesting depth is a UI decision that leaks into the model
- Deep trees break on the phone. Cap visual indentation at 4 levels and flatten beyond that with a "reply to @user" prefix. The stored path still allows unlimited depth; only the renderer flattens.
- A reply to a reply of a reply is still a child of its parent in the model, so moving a subtree is one `UPDATE ... LIKE 'path%'` on a small number of rows.

## 5. Moderation is a state machine on the post
- `visible -> flagged -> hidden | removed`, with an audit row per transition. Removal is a soft delete so the tree stays intact and the tombstone renders as "[removed]".
- Shadow-banned or new accounts' posts are visible to the author and nobody else: a boolean on the post, filtered in the read index.
- Rate limits per user per minute per action type, enforced by incrementing a counter key; the limit table is config, not code.

## 6. Search and notifications are derived views
- Search: a feed off the post-created event into an inverted index; the index holds title + body + tags, refreshed within seconds. Search never touches the primary database.
- Subscriptions: `(user_id, thread_id, last_seen_path)`. A new post fans out to subscribers in batches, collapsed to one notification per thread per hour.

## 7. Sharding
- Shard threads by `thread_id` (hash), and co-locate posts with their thread: a thread page is one shard. Hot threads are a few thousand rows, so a viral thread is a hot key on one shard - cache the first two pages at the edge with a short TTL.
- Category feeds are small, replicated, and served from cache; they do not need to hit the primary at all.

## 8. What the interviewer is listening for
- "Materialised path so a thread page is one index range in tree order" - this replaces recursion and is the answer most candidates miss.
- "Ranking is a stored engagement score plus a time term computed at read" - decaying without a write storm.
- "Votes are one row per user with a counter updated in the same transaction."
- "Moderation is a state machine with tombstones; shadow-ban is a filter on the read index."
