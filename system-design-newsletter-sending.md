# Design a newsletter sending system: the system design interview breakdown

**The prompt:** "You have 2M newsletter subscribers. One campaign goes out tomorrow at 9am. Design the system that sends it - each person gets it once, and the site stays up."

The shape is **a fan-out with a deadline and an idempotency promise**. The content is the same for everyone; the hard parts are scale at the send moment, per-recipient state, and deliverability.

## 1. Clarify in one breath
- 2M subscribers, list chosen by segments at send time, content rendered per recipient (name, unsubscribe token, tracking pixel).
- One send per campaign. Duplicates are a trust bug ("you emailed me twice"); a missing recipient is a support ticket.
- 9am deadline is soft: the whole list in 30-60 minutes is fine, but it must not end early.
- Providers (SES, Postmark) rate-limit per second and bounce/complaint handling changes who gets future mail.

## 2. Freeze the audience before sending
- At send time, resolve the segment into an **immutable snapshot**: a list of recipient ids written once (`campaign_id -> recipient_ids` in object storage or a table shard). Later signups or unsubscribes do not change this campaign.
- Store the snapshot before any email goes out. If the send has to be resumed at 60%, you resume from the same list, not a re-run of the query.
- A per-campaign `status` row: `draft -> snapshot_ready -> sending -> done`. Only one worker transitions `snapshot_ready -> sending` (conditional update).

## 3. Split the snapshot into batches and queue them
- Chunk the snapshot into batches of ~1,000 recipients and push `send-batch(campaign, batch_no)` messages to a queue. The API request that triggers the send only writes the snapshot and enqueues jobs; it never sends mail itself.
- Workers pull batches and send at a **controlled rate** per provider account - a token bucket per sending domain, so a provider rate limit slows the queue instead of failing it.
- Scale workers to the provider limit; the queue is the shock absorber. A common failure is a thousand workers each sending as fast as possible and tripping the provider's per-second cap.

## 4. Idempotency per recipient
- The per-recipient key is `campaign_id:user_id`. The worker writes a `sent` row (unique key) before handing off to the provider, then updates with the provider message id after.
- If a worker crashes after sending but before marking, retry with the same key: check `sent` first - if the row exists as `sent` skip, if `pending` and older than a minute, re-check the provider by message id or accept a rare duplicate. At-least-once with a unique key is the honest design; say it out loud.
- Suppression checks at send time too: unsubscribed, bounced, complained, or in a cooldown window (don't send two campaigns in the same hour).

## 5. Rendering and deliverability
- Workers render from a template with per-user merge fields (name, unsubscribe link with a signed token, not a raw user id).
- Contextual links carry UTM tags so click-through lands in analytics; the tracking pixel is a separate click-service so the email body is cacheable per template version.
- Bounces and complaints come back on a webhook, update recipient state asynchronously, and remove hard bounces from future snapshots. Complaints (spam button) go into a global suppression list checked before every send.

## 6. Follow-ups you should expect
- *"The send is 70% done and the provider goes down."* Batches stay in the queue; workers back off and retry with the same per-recipient key. Resume does not redo the first 70%.
- *"How do you send to 2M people in 30 minutes?"* 2M / 1800s = 1,100 emails/second; with 4 provider accounts at 300/s that is one queue and a few dozen workers. State the number rather than saying "scale horizontally".
- *"A user unsubscribes after the snapshot was taken."* Unsubscribe updates recipient state immediately, and the worker checks suppression at send time - so the snapshot never overrides an unsubscribe.
- *"How do you test it?"* Send a 1% holdout first (canary batch), watch bounce rate and provider errors for 5 minutes, then release the queue.
- *"Time zones?"* The campaign is scheduled per timezone bucket; the same snapshot is partitioned by the recipient's timezone and each partition gets its own send-window.

## 7. What good sounds like
"Freeze the audience into an immutable snapshot and write a campaign state row; chunk it into batches on a queue; workers send at a provider-limited rate with a unique key per (campaign, user) so retries never double-send; suppression is checked at send time, not at snapshot time; bounces and complaints flow back on webhooks and prune the list; and a 1% canary goes first before the rest of the queue is released."
