# Design push notifications: the system design interview breakdown

**The prompt:** "Send a push notification to 10 million users when something happens — a message, a delivery, a sale. Some are urgent, some can wait. Apple and Google rate limit you per device. Design it."

The interview is about **fan-out**, **prioritization/queues**, and **delivery bookkeeping** (tokens, receipts, retries) across two hostile third parties.

## 1. Clarify in one breath
- Triggers: 1:1 events (new message), broadcast (sale to 10M), scheduled (reminders).
- Channels: APNs (iOS), FCM (Android/web), plus email/SMS as fallback.
- Tokens: a device registers a device token; tokens rotate, users uninstall, one user may have many devices.
- Delivery: best-effort for marketing, \"should arrive in seconds\" for chat, dedupe so the user does not get the same notification twice.
- Third parties: APNs/FCM give per-token rate limits and async receipts; the token is invalid after an uninstall.

## 2. Ingest and fan-out
- **Notification service API** receives a request (`user_ids` or a segment, title, body, priority, collapse key) and writes it to Kafka.
- **Personalization is async**: for a broadcast, a fan-out worker expands the audience (segment query → chunks of 1,000) and produces per-device sends. Never expand 10M recipients in the API request.
- **Priority lanes**: separate topics/queues for `urgent` (chat, OTP) and `bulk` (marketing). Urgent workers are not stuck behind a 10M broadcast.
- **Quiet hours and throttling**: a per-user rule ("no marketing after 22:00 local") evaluated at fan-out; a per-user cap (max 3 marketing pushes/day) via a Redis counter.
- **Collapse key**: for chat, a \"Alice: 3 new messages\" grouping key so APNs/FCM collapse instead of stacking 10 banners.

## 3. Sending: the provider adapters
- Workers batch per provider: APNs (HTTP/2, JWT auth, per-device request but multiplexed), FCM (up to 500 tokens per request).
- **Per-token rate limits are real**: keep a per-token (or per-app) token bucket in Redis; on 429/`Retry-After` back off and requeue with jitter. Do not retry in a tight loop.
- **Payload limits**: APNs ~4 KB, FCM ~4 KB — keep the payload a deep link + short text, not the message body.

## 4. Tokens and receipts: the unglamorous half
- **Token table**: `device_id, user_id, platform, token, last_seen, status`. A token can move to another user (a shared or resold device) — on register, reassign it to the new user.
- **Invalid tokens**: APNs/FCM return `Unregistered`/`NotRegistered` or an error in the async receipt. Mark the token dead, remove it from future sends, and notify the app on next open to re-register.
- **Receipts are async**: APNs and FCM return a send id immediately; the actual delivery result arrives later on a receipt feed. A receipt consumer updates `delivered_at`/`failed_reason`. This is why \"sent\" ≠ \"delivered\" and why the dashboard shows both.
- **Dedupe**: a `notification_id` per logical notification per device; a unique key in the send log makes a retried worker a no-op.

## 5. When the third party is down or rate limiting
- **Buffer per provider**: a queue per provider with a bounded depth; when it backs up, shed bulk first, protect urgent.
- **Fallback**: if APNs is unavailable for a user's device beyond N seconds, optionally send an email/SMS for urgent notifications, once.
- **Idempotent retries**: retry only on transient errors (5xx, 429, timeout); a 4xx on a token is permanent → mark dead.
- **Backlog recovery**: bulk notifications have a TTL (\"don't deliver a 3-hour-old sale push\") — drop expired messages instead of replaying them.

## 6. Number the parts that usually get skipped
- **Scheduling**: a timer service (or a delay queue) for \"remind me in 1 hour\"; scheduled jobs are keyed by time bucket (minute buckets in Redis or a sorted set) and survive restarts.
- **Observability**: per-provider send rate, error rate, receipt rate, dead-token rate; alert on a spike in `Unregistered` (usually a bad app release).
- **Privacy**: tokens are personal data; encrypt at rest, and delete tokens for deleted accounts.
- **Analytics**: \"opened\" events come back from the app via the deep link — store open rate per campaign; do not trust the provider for opens.

## 7. Follow-ups to be ready for
- *\"How would you send to 10 million users in under a minute?\"* — Fan-out in parallel chunks, FCM batch of 500, hundreds of worker shards; the bottleneck is the provider's rate limit, so the answer is \"what the provider allows, per app and per token\". Say you would know the limit.
- *\"How do you avoid duplicate notifications after a retry?\"* — Dedupe key in the send log + collapse key at the provider; retries check the log first.
- *\"What breaks first at 10× scale?\"* — The token table writes (re-registers on every app open) — cache in Redis with write-behind, or only write on change.
- *\"How do you handle a user with five devices?\"* — One send per device token; \"read on one device\" is a client-side sync problem, not a push problem (except for badge counts).

## 8. What to say first
\"The API writes a notification to Kafka; fan-out workers expand the audience into per-device sends into a priority queue (urgent vs bulk). Provider workers send to APNs/FCM with a per-token rate limiter and batch size 500 for FCM, honour Retry-After with jitter, and drop expired bulk messages. A receipt consumer marks tokens dead on Unregistered, and the send log keyed by notification+device makes retries idempotent. Scheduling is a minute-bucket delay queue; quiet hours, per-user caps and collapse keys are applied at fan-out.\"
