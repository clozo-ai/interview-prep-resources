# Design a webhook delivery system: the system design interview breakdown

**The prompt:** "Stripe sends a webhook when a payment succeeds. Design the system that delivers it to 10,000 merchants reliably."

The trap is treating this as "a queue plus a POST". The interviewer is testing whether you know that the receiver is not yours - it can be down, slow, or returning 200 to garbage.

## 1. Clarify in one breath
- At-least-once or exactly-once? (At-least-once is the honest answer; exactly-once means idempotency keys on the receiver side.)
- Ordering per merchant? Only per endpoint, rarely global.
- Volume: 10k merchants, ~500 events/sec peak, 3 retries typical.
- SLAs: first attempt under 5s; retries for 24h.

## 2. Write path
1. The payment service writes the event to an **outbox table** in the same transaction as the payment row. No dual write, no lost events.
2. A relay drains the outbox into a log (Kafka) partitioned by `merchant_id` so one merchant's events stay ordered.
3. A dispatcher reads the log, signs the payload (HMAC-SHA256, timestamp + body, key per merchant), and enqueues a delivery job.

## 3. Delivery path
- Each merchant has a **per-endpoint queue** with a concurrency cap (say 10 in-flight). A slow merchant cannot starve the rest - this is the head-of-line blocking answer interviewers look for.
- Worker POSTs with a 5s timeout. 2xx = done. 4xx (except 429) = don't retry, the payload is wrong or the key is revoked. 5xx / timeout / 429 = retry.
- **Retry schedule with jitter:** 5s, 30s, 2m, 10m, 1h, 6h, 24h. Jitter stops a merchant's outage from turning into a thundering herd on recovery.
- After N failures, mark the endpoint **disabled** and email the merchant; keep the events in a dead-letter store for 7 days so they can replay.

## 4. The part candidates forget
- **Ordering under retry:** if event 2 succeeds while event 1 is still retrying, the merchant sees them out of order. Fixes: a sequence number per merchant, and pause the queue on a failed head item; or document that the receiver must sort by `created_at`. Pick one and say why.
- **Backpressure:** cap per-merchant in-flight requests; measure queue depth per merchant, not just globally.
- **Observability:** per-merchant delivery success rate, p99 latency, retry depth. Alert when a merchant's failure rate crosses 20% for 10 minutes - that's usually the merchant's problem, and telling them before they open a ticket is the product feature.

## 5. Follow-ups you should expect
- *"What if the merchant's endpoint is slow - 4s every time?"* Timeout + concurrency cap; a slow endpoint is a failing endpoint at scale.
- *"How do you guarantee the signature can't be replayed?"* Timestamp inside the signed payload, receiver rejects anything older than 5 minutes; include the event id.
- *"How would you do exactly-once?"* You can't end to end. You can make it effectively-once with an idempotency key the receiver dedupes on.

The answer that lands names the outbox, the per-merchant queue, the retry schedule with jitter, and the ordering trade-off - in that order.

---
*More breakdowns like this: [interview.clozo.ai/q](https://interview.clozo.ai/q/?utm_source=github&utm_medium=repo&utm_campaign=repo-guides&utm_content=webhook-delivery)*
