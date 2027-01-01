# Design a notification digest: the system design interview breakdown

**The prompt:** "Users get too many notifications. Design a system that batches them into one digest email per hour, or one push per day if nothing urgent happened."

The shape is **a buffering problem with a deadline**: notifications arrive continuously from many services, and the system must hold them, group them, and deliver on time without losing one or sending it twice.

## 1. Clarify in one breath
- Sources: comments, follows, likes, mentions, order updates. Each has a priority: *urgent* (security alert, payment failed) goes out immediately; *normal* (someone liked your post) goes into the digest.
- Volume: suppose 50M users, 2M notification events per minute at peak. Most users get zero or one per hour; a popular creator might get thousands.
- Rules per user: channel (email / push / in-app), quiet hours, max frequency, which categories they muted.
- Delivery promise: a **digest per user per window** — at-least-once is fine for a feed item, but a duplicate email is a bug.

## 2. Do not batch in the request path
- The service that creates a notification should not decide "digest or immediate". It writes the event to a durable log (Kafka) keyed by user id, with priority and category, and returns.
- A **router** stream job reads the log: urgent and enabled categories go straight to the delivery service; everything else is appended to a per-user buffer.

## 3. The per-user buffer
- Store pending items in a time-bucketed table or a Redis structure keyed `(user_id, window)`. The window is derived from the event time — for hourly email, `floor(ts / 3600)`.
- Each buffer row holds a **collapsed summary**, not every raw event: "5 people liked your post", not five rows. Collapsing at write time keeps a viral post from creating a 10,000-line digest.
- The buffer is append/upsert only; TTL a little longer than the window (e.g. 2 hours) so a late retry still finds it.

## 4. Triggering the window
- A **scheduler** ticks each window: for every user with a non-empty buffer, it emits a `digest-ready(user, window)` message to a queue, then marks the buffer as claimed.
- Claiming matters: if the tick is retried or runs on two workers, only one may flush the buffer. Use a conditional update (`SET claimed=1 WHERE claimed=0`) or a per-user lock; the record stays until delivery confirms.
- Do not fan out "every user" per tick. Only users who have rows in the window are candidates — the buffer itself is the index (scan the window's partition, not the user table).

## 5. Rendering and delivery
- The digest worker loads the collapsed buffer, applies user preferences (quiet hours → hold to next allowed window; cap → truncate to top N and add "and 12 more"), renders the template, and hands it to the delivery service with an idempotency key `digest:{user}:{window}`.
- The delivery service deduplicates on that key, so a worker retry or a queue redelivery produces one email, not two.
- Unsubscribe/mute respect happens at render time, not at write time: a user who mutes a category after the event was buffered should not see it.

## 6. Follow-ups you should expect
- *"A celebrity gets 1M likes in an hour — what breaks?"* Collapse at write time (counter per `(user, window, type)`), so the digest renders from counters; cap the number of distinct types rendered; hot-key the counters by sharding per user.
- *"The worker crashes after sending but before marking done."* Idempotency key at the delivery service → resend is deduped; then the claim is cleared by TTL.
- *"How do you handle time zones for 'daily at 9am'?"* Store the user's timezone with the preference; the scheduler ticks per timezone bucket, not per UTC day.
- *"How do you test it?"* A shadow mode that renders digests for 1% of users without sending, compared against the raw events for the same window.
- *"Push instead of email for active users."* Same buffer, different renderer: push is truncated to one line plus a count, and the in-app list shows the full buffer.

## 7. What good sounds like
"Producers write to a log keyed by user; a router sends urgent events straight out and appends the rest to a per-user window buffer that collapses counts at write time; a per-timezone scheduler claims only non-empty buffers and emits digest-ready messages; a worker applies preferences and renders; and the delivery service dedupes on (user, window) so retries never double-send."
