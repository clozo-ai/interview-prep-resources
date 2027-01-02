# Design a language-learning app: the system design interview breakdown

**The prompt:** "A language-learning app has 60 million learners. Lessons are bite-sized, progress is tracked per skill, and a spaced-repetition scheduler decides what to review each day. Users practise offline on the subway. Design it."

The interview is about **a scheduler that is really a queue of due items**, **progress that must merge across offline devices**, and **content versioning**.

## 1. Clarify in one breath
- Content: courses -> units -> lessons -> exercises, authored by staff and reviewed.
- Learner state: per-skill mastery, streak, XP, and a review schedule per item (word/sentence).
- Two write-heavy paths: finishing a lesson (batch of exercise results) and answering reviews.

## 2. Model the learner's memory as a schedule table
- `review_item(user_id, item_id, due_at, interval_days, ease, reps, lapses, last_result)` with primary key `(user_id, item_id)` and an index on `(user_id, due_at)`.
- The daily session is one range query: `WHERE user_id = ? AND due_at <= now() ORDER BY due_at LIMIT 30`. No cron job is needed to "assign" reviews - due-ness is computed by the query.
- On each answer, update `interval/ease` with the spaced-repetition formula in the same transaction that appends the answer to an append-only `review_log(user_id, item_id, answered_at, correct, latency_ms)`. The log lets you recompute schedules if the algorithm changes.

## 3. Progress merges by event, not by counter
- The phone keeps an offline queue of `(lesson_id, exercise_id, result, answered_at, client_id)` events. Syncing posts the batch; the server dedupes by `client_id` and applies them in order.
- Streaks and XP are derived from the event log per local day (using the user's stored timezone), so an offline day still counts and a replayed batch never double-counts.
- Completed lessons are a set (`user_id, lesson_id` unique), so "done" is idempotent across devices.

## 4. Mastery per skill is a decayed score, not a boolean
- Each skill (e.g. "past tense", "ordering food") keeps `mastery = score * decay(now - last_seen)`. The course map reads this to unlock or highlight units.
- Recompute on read from a small per-user cache rather than writing on every answer; nothing about unlocking is irreversible except explicit completion records.

## 5. Content delivery and versioning
- Course content is versioned bundles stored in object storage and served via CDN; the app downloads a unit bundle for offline use with a content version.
- Each exercise result references `content_version`, so changing a lesson later does not corrupt old logs. New versions ship as new lesson ids or a migration note.

## 6. Scale and the trade-off
- Shard by `user_id`: a learner's schedule, log and progress all live on one shard, and the daily query is local.
- The trade-off to name: **scheduling on write vs on read**. Precomputing tomorrow's queue is fast to serve but stale if the user studies at night on a plane; computing due items on read is always correct but costs a query per session. The query is cheap with the `(user_id, due_at)` index, so choose on-read.

Full breakdown in the repo: `system-design-language-learning-app.md`.

**A learner does 40 reviews offline in another timezone and syncs at midnight. Which day does the streak count, and which field in the event decides it?**
