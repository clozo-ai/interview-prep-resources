# Design a notification service (push, email, SMS): a system design interview breakdown

The interview question is not "how do you send an email". It is "how do you reliably deliver millions of messages a day, in the right order, without spamming anyone, and tell the user whether it arrived". Answer in the order an interviewer asks.

## 1. Clarify the requirements

- **Scale:** notifications per day, peak rate, number of applications that can send them.
- **Channels:** push (iOS/Android/web), email, SMS, in-app.
- **Priorities:** transactional (order shipped, password reset) must beat marketing.
- **Preferences and rules:** per-user opt-outs, quiet hours, rate limits per user per day.
- **Delivery guarantees:** at-least-once is normal; dedupe by idempotency key. What is the acceptable delay for a password reset? Seconds, not minutes.
- **Observability:** per-message status (queued, sent, delivered, opened, bounced).

Assume: 10M users, 50M notifications/day, peaks of 5-10x average, five sending services.

## 2. Back-of-the-envelope

- 50M/day ≈ 580/s average; peaks of 5,000/s.
- Store per message: ~500 bytes payload + status → 50M × 500 B = 25 GB/day, ~9 TB/year before compression. Cheap and easy to partition by day.
- Email provider limits will be the real bottleneck (bursts, per-domain throttles) - call that out early.

## 3. Components

1. **Ingest API** - services POST a notification request with a key, user id, channel, template id, priority and data.
2. **Template + preference service** - resolves the template, checks opt-outs, quiet hours and per-user rate limits.
3. **Priority queues** - one queue per channel, or one per channel × priority. Transactional messages jump ahead of marketing.
4. **Workers** - render, call the provider or the APNs/FCM endpoint, retry with backoff.
5. **Providers/adapters** - one interface per channel, so adding a channel is a new adapter, not a new pipeline.
6. **Status store + receipts consumer** - provider webhooks update statuses; bounced addresses become suppressions.
7. **Scheduler** - delayed and batched sends ("send the digest at 9am local time").

## 4. Data model

- `messages(id, app_id, user_id, channel, template_id, priority, status, created_at, sent_at, provider_id, error)`
- `preferences(user_id, channel, category, opted_in, quiet_hours_start, quiet_hours_end)`
- `suppressions(channel, address, reason, since)` - bounces, complaints, unsubscribes
- `idempotency(app_id, key)` → message id - prevents duplicate sends on retries

## 5. Write path

1. Caller sends `POST /notifications` with an idempotency key. Return `202` with a message id as soon as it is durably queued.
2. Ingest checks the key (a unique index or a small cache of recent keys), applies a per-app rate limit, and writes the row plus a queue item in one transaction or with a transactional outbox.
3. Worker picks the message, renders the template, re-checks preferences at send time (the user may have opted out in the last few seconds), calls the provider.
4. On a transient error (timeout, 429, 5xx) retry with exponential backoff and jitter; on a permanent one (bad address, invalid token) mark failed and suppress.

## 6. The hard parts (say these before the interviewer asks)

- **Ordering.** Password-reset before "your password changed" matters. Keep order per user × channel by hashing `user_id` to a single worker, or by using a per-user sequence number that consumers wait on.
- **At-least-once delivery.** Every send carries the idempotency key downstream; receivers dedupe on it. You will occasionally send twice - make it harmless.
- **Priority.** Separate queues for transactional vs marketing so a marketing batch never delays a reset link. Cap marketing throughput per worker.
- **Rate limiting per user.** A daily digest plus a notification storm is a support ticket. Use a per-user token bucket and a "max N per day per category" rule before it leaves the queue.
- **Quiet hours and time zones.** Hold and schedule instead of dropping; store the user's timezone and compute the next allowed time.
- **Feedback loop.** Provider receipts (delivered, opened, bounced) drive the suppression list, so a bad address gets asked for once, not fifty times.

## 7. Reliability

- **Retry storms.** Backoff with jitter; a dead provider should drain slowly, not hammer. Circuit-break per provider and fail over to a secondary provider for email/SMS.
- **Queue depth as a signal.** Alert on oldest-message age, not just queue length: a backlog of 200k old marketing messages is fine; 500 old password resets is an incident.
- **Poison messages.** Move to a dead-letter queue after N failed attempts with the error attached.
- **Duplicates after crash.** The worker may have called the provider and died before recording it - the idempotency key on the provider call makes the retry safe where the provider supports it.

## 8. What the interviewer is evaluating

Whether you separate transactional from marketing, state the delivery guarantee and design for duplicate safety, handle ordering per user, think about the feedback loop (bounces, suppressions) and know your bottleneck is upstream provider limits, not your own queue.

## 9. Further practice

- Add a "read receipt" for in-app notifications and a badge count per user.
- Design the fan-out for a notification that targets 1M users at once (e.g. a security advisory).
- Prevent a single tenant from starving everyone else's email.
- Cost: estimate the monthly bill for 50M notifications/day across channels.
