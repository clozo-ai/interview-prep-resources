# Design a spaced-repetition flashcard app: the system design interview breakdown

**The prompt:** "A flashcard app has 20 million learners and schedules roughly 500 million reviews a day. Every card gets a due date from a spacing algorithm; reviews must work offline and sync later without double-counting, and streaks must not break because of a timezone. Design it."

The interview is about **per-user state that is tiny but numerous**, **an algorithm that must be a pure function**, and **a due queue that is per-user, not global**.

## 1. Clarify in one breath
- A **deck** belongs to one user; a **card** belongs to a deck; a **review** is one grade on one card at one moment.
- The scheduler decides the next due date from the card's current state and the grade — that is the product.
- Reviews happen offline (phone on a plane) and sync later; the same review must never be applied twice.
- "Due today" is the user's day, not UTC's day.

## 2. Card state is the whole model
- A card row holds: `card_id, user_id, deck_id, front, back, due_at, interval_days, ease, reps, lapses, last_reviewed_at, version`.
- Reviews are an append-only log: `(review_id, card_id, user_id, grade, reviewed_at_client, reviewed_at_server, interval_before, interval_after)`.
- The card row is the fast path; the log is the truth you replay when a sync conflict needs resolving. Never update a card without writing the log entry in the same transaction.

## 3. The scheduler is a pure function — say that out loud
- `next_state(state, grade, now) -> (due_at, interval, ease)`; no I/O, no clock inside, the caller passes `now`.
- Because it is pure, the server can re-run it for a synced offline review exactly as the phone did, and both sides agree on the new due date.
- Keep the algorithm version on the card (`scheduler_version`). When the formula changes, old cards stay on the old version until their next review — a migration that would otherwise rewrite 500 million rows.

## 4. The due queue lives with the user
- There is no global "due" queue. The query is always `WHERE user_id = ? AND due_at <= ? ORDER BY due_at LIMIT 50`, served by an index on `(user_id, due_at)`.
- Shard by `user_id`. A single user's entire collection — a few thousand cards — sits on one shard, so the review write is a point update plus an insert, no cross-shard anything.
- The daily peak is a morning burst: users open the app, the first 50 due cards come from the index, the rest are prefetched in pages. Cache the deck metadata, not the due list (the due list is a short index range and changes on every review).

## 5. Offline reviews and idempotency
- The phone generates a `review_id` (UUID) per grade and queues it. Sync sends the batch; the server accepts a review only if that `review_id` is new — a unique index on `review_id` makes retries harmless.
- Out-of-order sync: a card reviewed twice offline (two grades) arrives as two events; apply them ordered by `reviewed_at_client`, and reject an event whose timestamp is older than the card's `last_reviewed_at` (it has been superseded).
- If two devices review the same card offline, one wins: the one with the later client timestamp. The loser's review stays in the log with `applied=false` so history is not silently lost.

## 6. Streaks and the day boundary
- A streak is computed per user per **local day**: store the user's IANA timezone and define "today" as the date in that zone at the moment of the review.
- The server can derive the local date from `(server_now, timezone)`, so the client never sends a date to be trusted.
- The streak counter is a small row `(user_id, current, longest, last_active_local_date)` updated with a conditional write: if `last_active_local_date` is yesterday, increment; if today, leave it; anything older, reset to 1. One statement, idempotent per day.
- Do not build a global midnight job per timezone; the streak updates lazily when the user reviews or opens the app.

## 7. Edges worth naming
- **Bulk import** (2,000 cards from a CSV): a queued job, not a request, with a progress record the client polls.
- **Shared decks**: a read-only copy-on-subscribe, so the subscriber's scheduling state is theirs alone; updates to the source deck are a diff the subscriber can accept.
- **Media on cards**: images and audio go to object storage with a CDN URL; only the URL lives in the card.
- **Analytics** (retention by deck, answer accuracy) is a stream off the review log into a warehouse; it must never be a query on the hot card table.

## 8. What the interviewer is listening for
- "The scheduler is a pure function of state and grade" — this is the answer that unlocks offline, versioning and testing.
- "Due is an index on `(user_id, due_at)`, not a queue" — the moment you say global queue, you have invented a bottleneck that does not need to exist.
- "Reviews are idempotent by client-generated id, and the losing review is kept, not dropped."
- "Today is the user's date derived on the server from their timezone."
