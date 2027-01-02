# Design a dating app: the system design interview breakdown

**The prompt:** "Design a dating app with 20 million daily users. People swipe on profiles near them, match when both swipe right, chat after matching, and should not see the same profile twice. Design it."

The interview is about **a recommendation feed with exclusion rules**, **a mutual decision written once**, and **a chat that only exists after a match**.

## 1. Clarify in one breath
- **Profile** is per user: photos, age, distance preference, interests, and a location that is refreshed while the app is open.
- **Swipe** is a directed decision (left/right) on a profile; a **match** is when both directions are right.
- The feed ("who do I see next") is the core read path: nearby, filtered, ranked, and **never repeating**.
- Chat exists only inside a match.

## 2. Profiles and location
- `profile(user_id, age, gender, seeking, bio, interests[], photos[], location (geohash), last_active_at, preferences)`.
- Location updates are frequent while active (every few minutes), so write them to a fast store (Redis or a geo-indexed table) with a TTL; persist to the main profile on a slower cadence. A stale location is worse than no location — expire it and fall back to the last known city.
- Photos live in object storage with CDN URLs; the first photo is the one ranked/indexed.

## 3. The feed: filters, ranking, and no repeats
- Candidate set by **geohash prefix** (radius from the user's preference) plus hard filters (age range, gender, distance), excluding people already swiped and people who blocked the user.
- **Swiped list**: a per-user set of seen `user_id`s (a compact bitmap or a Bloom filter plus a table). At a few thousand swipes a user, this is a small set; the feed query excludes it. Bloom filters are acceptable here because a false positive only hides a candidate, never shows a repeat.
- Ranking: distance, activity recency, profile completeness, and a learned score. The score can be precomputed per (user, candidate) in a nightly batch for a shortlist of a few hundred candidates per user — then the feed serves the shortlist and excludes the swiped. That avoids running a model on every request; say that you precompute and refresh, not score live.
- The feed is **paginated with a cursor** and the server may return fewer than requested — the app prefetches the next page while the user swipes.

## 4. Swipes and matches: write once, decide once
- `swipe(swiper_id, target_id, direction, created_at)` with a unique key on `(swiper_id, target_id)`. A retry is idempotent; a repeat swipe is ignored.
- On a right swipe, check whether the target already swiped right: a single lookup on the reverse key. If yes, create a `match` row with a unique key on the **ordered pair** `(min_id, max_id)` so two simultaneous right swipes produce exactly one match, not two.
- That unique key is the whole concurrency answer: the second writer's insert conflicts, and the conflict means the match already exists — read it and return it.
- Matches notify both users and unlock a conversation: `conversation(match_id, ...)` created lazily on first message or on match creation (lazily is cheaper; say why).

## 5. Chat after a match
- Messages are append-only rows keyed by `conversation_id` with a sequence number; the sender must be a participant in the match (checked once per send).
- Delivery: a websocket while the app is open; push notification otherwise. Unread counts are a per-conversation counter updated in the same transaction as the message.
- Ordering is by server time; a client timestamp is only shown. Media messages upload to object storage first and send the URL.
- Moderation hooks: text filter and photo check on send; an unmatch hides the conversation for both sides without deleting the rows immediately.

## 6. Scale and sharding
- Swipes are the highest write volume: shard the swipe and match tables by `user_id` (the swiper), and keep the reverse lookup (`who swiped right on me`) as a per-user index written in the same event. Both directions need a home, so a swipe writes to the swiper's shard and emits an event that updates the target's inbound set.
- Feed reads are served from Redis for active users (a shortlist per user, refreshed when a swipe or location change invalidates it), with the datastore as the fallback.

## 7. Safety and edges
- **Blocks** are a hard filter both ways: blocked users never appear in each other's feed and cannot message.
- **Reports** go to a moderation queue; a profile with enough reports drops out of ranking until reviewed.
- **Inactive users** are filtered: `last_active_at` older than N days is excluded, which is the cheapest quality win in the product.
- **New user boost**: showing new profiles more often is a ranking input, not a special code path.
- **Deleted accounts**: soft delete, removed from feed and search immediately; matches stay readable but the profile is a tombstone.

## 8. What the interviewer is listening for
- "The feed excludes the swiped set; a Bloom filter here only costs false positives, which is safe."
- "A match is a unique key on the ordered pair — the race resolves itself."
- "Swipe idempotency by `(swiper, target)`; matches unlock chat, created lazily."
- "Ranking is precomputed per user and refreshed, not computed on every request."
