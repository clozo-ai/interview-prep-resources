# Design a GraphQL API for a social feed: the system design interview breakdown

**The prompt:** "Design the GraphQL API behind a social app's home screen. It shows a feed of posts, each with an author, a like count and the first two comments. Clients are iOS, Android and web, and each renders slightly different fields."

The interview is not about writing a schema. It is about what GraphQL lets a client ask for, and what that costs you on the server.

## 1. Clarify in one breath
- Read-heavy: ~95% queries, ~5% mutations. A screen needs posts + author + counts + a few comments.
- Mobile clients on bad networks; payload size matters.
- Tens of millions of users, so a single expensive query must not be able to take down the API.
- Auth: a logged-in user, with per-object visibility (private accounts, blocked users).

## 2. The shape that survives the follow-ups
**Schema first, with connections for lists.** Every list is a cursor connection (`first`, `after`, `edges { node }`, `pageInfo`). No offsets — feeds shift under you.

```graphql
type Query { feed(first: Int!, after: String): PostConnection! }
type Post { id: ID!, author: User!, body: String!, likeCount: Int!,
            comments(first: Int!): CommentConnection! }
```

**One resolver per field, and a DataLoader per request.** The classic failure is `feed` returns 50 posts and then `author` fires 50 separate `SELECT * FROM users` queries. Solution: resolvers call `loader.user.load(post.authorId)`; the loader batches all ids requested in the same tick into one `WHERE id = ANY($1)` query (and caches within the request). That is the N+1 answer the interviewer is waiting for — say the words "per-request batching, not per-request caching across users".

**Counts are denormalised, not counted.** `likeCount` is a stored counter updated by the like service (or read from a counter cache), never `SELECT COUNT(*)` per post on a viral post.

**Comments: a bounded preview, not the whole thread.** The feed returns a `commentsPreview` of 2; the thread screen asks for the connection.

## 3. The hard parts the interviewer is looking for
- **Query cost limits.** Clients can nest `posts → comments → author → posts → …`. Two defences: a max depth (e.g. 8) and, better, a static cost score per field computed from the schema at deploy time; reject queries above a budget, and charge the client's rate-limit bucket by cost, not by request count.
- **Persisted queries.** In production the app should not send arbitrary GraphQL text. Ship queries at build time, send `sha256` + variables over GET, whitelist them. You get CDN caching (cache key = query hash + auth-scoped fields), smaller payloads, and no accidental deep queries — arbitrary queries stay enabled only for an allowlisted explorer.
- **Caching.** Per-object HTTP caching is weak in GraphQL; lean on a normalised client cache and on CDN for persisted GET queries. Separate public fields from viewer-specific ones (`isLiked`) so public responses can be cached — or return the public part from one query and viewer state from another.
- **Auth per field, not per endpoint.** A `viewerCanSee` check in `Post` and `User` resolvers; block lists and private accounts checked in one place. Returning a field the viewer should not see is a data leak, not a UI bug.
- **Mutations.** Each mutation takes a client-generated `requestId` (idempotency key) so a retried "like" does not double-count; return the mutated object so the client cache updates without a refetch. Optimistic UI on the client; the server is the source of truth.
- **Subscriptions** for live like counts / new comments: WebSocket with a topic per post, backed by pub/sub; the client refetches the connection on reconnect.
- **Rate limiting that survives batching.** One HTTP request can carry many operations (batch mode) — limit by operations and by cost, not by HTTP calls.

## 4. REST vs GraphQL — say why you chose it
GraphQL wins when many clients need different shapes of the same graph and you want to stop shipping `/posts`, `/posts/:id`, `/users/:id/posts` variants. REST wins for simple resources and strong HTTP caching. A common answer: a thin GraphQL gateway over existing REST/gRPC services, with GraphQL only doing aggregation — your resolvers call those services, and the gateway holds the DataLoaders.

## 5. Follow-ups to be ready for
- *"How do you stop a hacker from sending a 20-level query?"* — Depth + cost limit, persisted-query allowlist in production, timeouts per request.
- *"How does the client render instantly when it comes back online?"* — Normalised cache keyed by `id`, refetch the feed connection on reconnect with `after` cursor.
- *"How do you paginate a feed that changes while scrolling?"* — Opaque cursor encodes the ranking score and last id; new posts appear on pull-to-refresh, not mid-scroll (it's a feature).
- *"One client is on an old app version."* — Add fields, never remove; `@deprecated` and migrate. Versioning in GraphQL is a schema change discipline, not `/v2`.
- *"How do you monitor it?"* — Per-field latency and error rate; alert on the slowest resolver by p95 and on queries hitting the depth limit.

## 6. What to say first
"A GraphQL gateway over the feed services: cursor connections everywhere, a DataLoader per request to kill the N+1, stored counters instead of counting rows, and a depth + cost budget charged to the client's rate limit. Production clients send persisted queries, so the query shape is fixed at build time and the CDN can cache the public part."
