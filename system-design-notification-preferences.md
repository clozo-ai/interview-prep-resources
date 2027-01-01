# Design notification preferences: the system design interview breakdown

**The prompt:** "Users get too many notifications. Design a system that lets each user choose which notifications they get, on which channel (push, email, SMS, in-app), and how often — and make sure a 'mute' actually mutes."

This question is less about fan-out and more about **policy**: the hard part is answering "should this user get this message on this channel right now?" correctly and cheaply, for millions of users.

## 1. Clarify in one breath
- Many notification **types** (comment, mention, order shipped, weekly digest) × several **channels** (push, email, SMS, in-app) × per-user **preferences** (on/off per type per channel) + **frequency limits** (at most 3 pushes a day, quiet hours 22:00–08:00 local).
- Preference checks are read on **every** notification — millions per minute — while preferences change rarely. That is a cache-shaped problem.
- Some messages are **transactional and cannot be muted** (password reset, payment failure). Say so, then exclude them.

## 2. Model the preferences
- Store a per-user document: `{type: {channel: on/off}}` plus global rules (`quiet_hours`, `daily_cap`, `timezone`). Missing key = sensible default from the notification type's template.
- Keep the **type registry** in code/service config: each type declares its default channels and whether it is transactional.
- Preferences are versioned (an append-only log of changes or a versioned row) so you can answer "why did she get this?" after the fact.

## 3. The decision service
- Split the pipeline: producers emit **events** ("order 123 shipped") to a log; a **policy service** decides recipients and channels; a **sender** per channel actually delivers.
- Policy evaluation is pure and cached: preferences (read-through cache keyed by user id), registries, and the user's recent send counts. No network call to another service in the request path.
- Evaluate in order: (1) is this type transactional? send. (2) is the channel enabled? (3) inside quiet hours? defer to the next local morning for non-urgent, drop for time-sensitive. (4) under the daily cap? (5) dedupe — same user, same type, same entity within a window → collapse.

## 4. Rate limits and quiet hours
- Per-user counters (Redis INCR with TTL to midnight in the user's timezone). Timezone from the profile, not from the device IP.
- **Digesting** is the release valve: instead of dropping the 4th like-notification, roll low-priority ones into one digest. Store the pending items and flush on a schedule or when the count crosses a threshold.
- Quiet hours: defer, do not drop, unless the type is marked time-sensitive. Track "next allowed send time" per user per channel.

## 5. Delivery, retries and idempotency
- Each send carries a **dedupe key** `(user_id, type, entity_id, channel, window)`; the sender is idempotent on it, so a replayed event does not send twice.
- Retries with backoff for transient provider errors; a hard bounce (bad address, uninstalled app) updates a per-channel **deliverability state** that the policy service reads — do not keep emailing a bouncing address.
- Fan-out for a broadcast ("all users") goes through the same policy service in batches, so limits and mutes are respected; never a separate code path.

## 6. Follow-ups you should expect
- *"How do 50 downstream services not each call the policy service?"* They all publish events to the log; the policy service is the only consumer that decides. One place to change the rules.
- *"100M users, preference read per notification."* Cache with a short TTL plus write-through invalidation when a user changes a setting; misses are rare and cheap (read from the primary store).
- *"A user mutes a type — how fast does it take effect?"* Invalidate the cache entry on write, so the next notification sees the new value; a stale read for a few seconds is acceptable, and say so.
- *"Audit — prove a user was opted in."* The append-only change log plus the decision log (which rule fired) answers it.
- *"How do you A/B test a new default?"* Defaults live in the type registry keyed by cohort; the decision log records which default applied.

## 7. What good sounds like
"Producers publish events to a log; a single policy service decides channel by channel using cached preferences, a type registry, quiet hours and per-user caps; low-priority messages are digested rather than dropped; every send is idempotent on a dedupe key; deliverability state feeds back into the decision; and an append-only log explains every choice."
