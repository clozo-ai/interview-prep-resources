# Design a social graph service: the system design interview breakdown

**The prompt:** "Design the service behind follow relationships in a social network: users follow and unfollow each other, the app shows follower counts, a follower list, and 'people you may know'. Needs to answer 'is A following B' millions of times per second."

The interview is about **a graph with one edge type queried in both directions at high read volume, where the hard parts are hot accounts and fan-out-time lookups**.

## 1. Clarify in one breath
- Actors: user, feed/ranking services (consumers), the graph storage.
- Objects: `edge` (follower → followee, created_at), optional `status` for pending (private accounts), `count_cache` per user.
- Targets: 1B users, ~100B edges if avg 100 follows; read "is A following B" at 100k+/s; follower counts and paginated lists for any account; follow/unfollow writes in tens of thousands per second.

## 2. Storage: an adjacency edge table, sharded by follower
- The primitive is the edge `(follower_id, followee_id, created_at)`. Store it in a sharded store partitioned by **follower_id** (hash) so both directions are two local queries: "who do I follow" (shard by follower = me) and "who follows X" (needs a secondary lookup: shard by followee in a second index, or a wide-column table with followee as partition key).
- In practice this is two tables (or a bidirectional wide column): `following(by follower)` and `followers(by followee)`, written in the same operation. Each is a sorted list by `created_at` (paginated by cursor, not offset) and supports `is_following(A,B)` as a point get.
- For "is A following B" at massive read rate with strong locality (ranking checks many pairs for a feed), an in-memory/set cache per heavy reader works better than per-edge DB gets; or the feed service carries the recent following set of the viewer.

## 3. Counts and hot accounts
- Follower/following counts are cached counters on the user row; increment on insert of a new edge, decrement on delete, both conditional on the edge actually changing (unique constraint on (follower, followee) prevents double-follow). A periodic recount reconciles counters from the edge table.
- Celebrities with tens of millions of followers are the write hotspot: one row updated on every follow. Options: counter shards per user (e.g. 64 rows, read = sum, write = increment random shard) or approximate cached counts; pick one and say how the read path merges it.
- Reads of a celebrity's follower list: copy the first few pages to a cache or read from replicas; cursor pagination by `(created_at, follower_id)` so a giant list streams without OFFSET.

## 4. Follow semantics: private accounts, blocks, spam
- Private accounts: follow creates a `pending` request edge; the edge is "not yet visible", independent lookup `is_following` returns false until accepted. Blocks have precedence: blocked users can't follow, and an existing follow is hidden from lists and `is_following` checks — so the lookup is `edge exists AND not blocked`, which is why blocks need a separate small per-user set consulted (or denormalised onto the edge).
- Spam and limits: per-account rate limit on follows (e.g. 200/day), unfollow spam check (follow/unfollow loops inflate counts) and new-account caps.

## 5. "People you may know" and other queries
- Suggestions are a batch job, not an online graph query: mutual-follow counts (2-hop within 2nd degree) computed offline from a graph processing job (Spark/GraphX style) and written to a per-user suggestions table, with already-followed/dismissed filtered online. Online queries for suggestions are the trap: the algorithm reads like an online 2-hop join and should be precomputed.
- Common queries to serve cheaply: mutual friends count (offline or cached), following-of-following not-followed (suggestions), follower count by window (cache).

## 6. What the interview is really checking
- Edge table with both directions indexed; point lookups for `is_following`; cursor pagination.
- Hot-account counter handling and list reads from replicas/cache.
- Private-account pending state and block precedence in the lookup.
- Suggestions as a precomputed batch job.

**Trade-offs to name:** two indexes on write (fast reads, double write) vs single index + secondary scan (cheap write, slow reverse query); counter row (simple, hotspot) vs sharded counter (write-scalable, read sums); strong consistency on follow (user sees their follow immediately) vs async graph propagation (fast, lag); precomputed suggestions (fast, stale) vs online 2-hop (fresh, expensive).

## 7. Follow-up that separates candidates
"Account A tries to follow celebrity B at exactly the moment B's counter hits a shard boundary; A reads their following list right after and B isn't there." Answer: the follow write should be synchronous on the viewer's own `following` edge (so "I see my own follow") while counts propagate async via the sharded counter. Reads of *other people's* lists can be eventually consistent; your own action shouldn't be (read-your-writes).

## 8. The 60-second summary
Edge rows written to both a follower-indexed and a followee-indexed table → point lookup for is_following, cursor-paginated lists → counts cached with sharded counters for hot accounts and a recount job → pending edges for private accounts, blocks overlaid on lookup → suggestions from offline 2-hop batch jobs.
