# Design a habit tracker: the system design interview breakdown

**The prompt:** "Millions of people track habits — drink water, read 20 minutes, go to the gym. They tick a habit each day, see streaks, and get reminders at a chosen time in their own timezone. Design it."

The interview is about **a tiny write per user per day that must be exactly-once**, **streaks as a derived-but-stored value**, and **scheduling millions of personalised reminders without a per-user cron**.

## 1. Clarify in one breath
- A **habit** belongs to one user: name, cadence (daily, or N times a week), target, reminder time, timezone.
- A **check-in** is one completion: `(habit_id, local_date, value, completed_at)`.
- **Streaks** are shown everywhere, so they need to be cheap to read.
- Reminders are the only part with a time dimension that runs without the user present.

## 2. The data model: one row per habit per day
- `habit(habit_id, user_id, name, cadence, target, reminder_local_time, timezone, created_at, archived_at)`.
- `check_in(habit_id, user_id, local_date, value, completed_at, source)` with a **unique key on `(habit_id, local_date)`**. Ticking twice is then an upsert, not a duplicate: idempotent by construction, which matters because the client retries on flaky networks.
- `streak(habit_id, current, longest, last_completed_local_date)` updated in the same transaction as the check-in.
- Shard by `user_id`: a user's habits and all their check-ins live on one shard, so nothing here is a distributed transaction.

## 3. Today is the user's date, computed on the server
- The client sends a completion timestamp (UTC) and the server derives `local_date` from `(completed_at, habit.timezone)`; if the device sends its own date, validate it is within ±1 day of the server's view and reject otherwise.
- "Day" boundaries matter for streaks: a user in Auckland ticking at 09:00 local is on a different date from a user in Los Angeles at the same instant. Never compute "today" with the server's UTC date.
- Timezone changes (travel): the habit stores the timezone it was created with; offer a "use device timezone" setting that updates it. Old check-ins keep the local date they were recorded with — rewriting history on a flight is worse than a slightly odd boundary.

## 4. Streaks: stored, but rebuildable
- Updating a streak on check-in: if `last_completed_local_date == yesterday(local_date)` then `current = current + 1`; if `== local_date` (already counted) leave it; else `current = 1`. One conditional update in the same transaction.
- **Backfilling yesterday** (user forgot to tick and fixes it the next morning) is the case that breaks naive counters: allow check-ins up to N days back, and recompute the streak from the last 60 days of check-ins when a backfill lands inside the current streak. Bounded recompute, not a full history scan.
- Weekly cadence ("3 times a week") is a different measure: count completions in the ISO week and show "2 of 3", a streak of weeks that met the target. Keep it as a separate column, not a clever generalisation of the daily one.

## 5. Reminders without a per-user cron
- Storing "09:00 in Asia/Kolkata" and creating a row per user per day is a million-row table that is mostly idle.
- Instead bucket users by **(timezone, reminder minute)**: one scheduled job per bucket fires every minute, pulls the users whose reminder is due now (`SELECT user_id FROM reminders WHERE tz = ? AND minute = ?`), and enqueues push notifications to a queue.
- The bucketed job is a handful of workers; the queue absorbs the fan-out. A missed minute (worker restart) is caught by widening the query to the last two minutes and deduplicating by `(habit_id, local_date)` in a `sent_reminders` table — reminders are at-least-once with a dedupe key.
- Quiet hours, skip-if-already-done, and "remind me 30 minutes later" are all conditions checked when the notification is built, not new schedules.

## 6. Reading the screen
- The home screen is "today for this user": one query for habits, one for today's check-ins, one for streak values — a few rows, all on the user's shard.
- History/heatmap is a range query on `(habit_id, local_date)` for the last year: at most 365 rows per habit, cacheable per user for a minute.
- Daily active users all open the app in the morning local time, so the load follows the sun: the shard key spreads users across the day, and there is no global morning spike.

## 7. Edges worth naming
- **Archiving** a habit keeps history and stops reminders; deleting it is a soft delete with a 30-day undo.
- **Shared challenges** (a group streak) are a read model fed by check-in events; never make the check-in path wait on the group.
- **Cheating**: don't over-engineer — one check per local date is all the product promises.
- **Push token churn** lives in its own table and is refreshed on every app start.

## 8. What the interviewer is listening for
- "One row per habit per day with a unique key — the check-in is an upsert."
- "Local date is derived server-side from the stored timezone."
- "Streak is updated in the same transaction, and a backfill triggers a bounded recompute."
- "Reminders are bucketed by timezone and minute, fanned out through a queue with a dedupe key."
