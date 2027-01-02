# Design a public feature request board: the system design interview breakdown

**The prompt:** "Design a feature request board like a product feedback portal: customers post ideas, others upvote once each and comment, the product team merges duplicates and changes status (planned, shipped). Boards can be public or private per product. Thousands of boards, millions of votes."

The interview is about **vote integrity (one person, one vote per idea), duplicate merging that preserves votes, and sorting a ranked list that changes constantly**.

## 1. Clarify in one breath
- Actors: customer (post, vote, comment), product team (status, merge, reply), board admin.
- Objects: `board` (product, visibility), `post` (title, body, author, status, merged_into), `vote` (post, user), `comment`, `status_history`.
- Targets: a vote registers in <200ms; a post page shows count within seconds; ranking "top" is honest and stable enough not to flip constantly; search finds duplicates while typing a title.

## 2. Votes: the unique constraint is the design
- `vote` table with unique `(post_id, user_id)`; voting is an insert (duplicate → no-op) and unvoting a delete. The count is `COUNT(*)` cached on the post row updated transactionally with the vote (increment on insert-if-new, decrement on delete-if-existed).
- At millions of votes the counter row can be hot on viral posts: keep the authoritative `(post,user)` rows and let the cached count be eventually corrected by a reconcile job, or shard counter increments (a per-shard counter merged on read) — name the hot-row problem and pick one.
- Users can vote on private boards only if they are a member: authorisation check on board membership at vote time.

## 3. Ranking: top and trending
- "Top" = votes over all time, which is slow-changing and can be cached per board (refresh every few minutes) — that is fine for a board. "Trending" = votes in a recent window (e.g. 7 days) with decay: score = recent votes / age^gravity, recomputed periodically from a stream of vote events into a sorted set. Do not compute ranking on every page load.
- Tie-breakers matter: votes desc, then created_at, then id (deterministic pagination). Cursor pagination by `(score, id)` so infinite scroll doesn't duplicate or skip items when scores change.

## 4. Duplicate detection and merging
- While typing a title, suggest similar existing posts: full-text search on the board with trigram similarity; cheap and good enough. Comments also often reveal duplicates to moderators.
- Merging post B into A moves B's votes to A but **keep the uniqueness**: a user who voted on both must end up with exactly one vote on A. Merge is a transaction: insert `(A, user)` for users of B that don't exist on A, then delete B's votes, recompute A's count, set `B.merged_into = A`. B's page redirects to A and shows "merged". Undo (unmerge) stores the original voter list from the ledger of vote events.

## 5. Status changes and notifications
- Status transitions (open → under review → planned → shipped, or declined) write `status_history` with who/when and notify everyone who voted (batched). A public roadmap view reads posts whose status is planned/shipped per board.
- Comments are a simple flat thread per post with pagination and moderation flags; mention notifications.

## 6. What the interview is really checking
- Vote uniqueness enforced by the database and a counter kept consistent; hot-row problem named.
- Ranking precomputed (cached top, stream-computed trending) with stable cursor pagination.
- Merge that preserves one-vote-per-user and is reversible via an event log.
- Status notifications to voters, private board authorisation.

**Trade-offs to name:** cached count + reconcile (fast reads, temporary drift) vs live count (accurate, hot query); precomputed top lists (fast, stale) vs on-the-fly (fresh, expensive); auto-merge suggestions vs human merge (precision, labour); global uniqueness in DB (safe) vs app-level check (racy).

## 7. Follow-up that separates candidates
"A user votes for post B, B is merged into A where they already voted — the count on A must rise by 1 or 0?" Answer: by 0 — their vote already exists on A; the merge only inserts votes for users not present, so A's count increases by the number of *new* unique voters. Getting this wrong inflates counts and breaks "one person, one vote".

## 8. The 60-second summary
Votes as unique `(post,user)` rows with a cached counter → board-level top cache and stream-computed trending sorted set → cursor pagination on (score, id) → title-similarity suggestions and transactional merges that keep uniqueness and redirect → status history notifies voters → private board membership checks.
