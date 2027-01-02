# Design an email marketing platform: the system design interview breakdown

**The prompt:** "Design a platform where 10,000 businesses send bulk campaigns: upload a list, write a template, schedule a send to 200k subscribers, track opens and clicks, and respect unsubscribes and bounces. Sending to Gmail/Yahoo must land in the inbox."

The interview is about **fan-out to millions of recipients with per-domain throttling, a suppression list that is never wrong, and webhook-driven engagement tracking**.

## 1. Clarify in one breath
- Actors: marketer, ESP platform, recipient mail servers (Gmail, Yahoo, Outlook), webhook sources (opens/clicks via CDN, bounces), subscriber.
- Objects: `list`, `subscriber` (email, status, consent), `campaign` (template, segment, schedule), `send_job` (recipient, message id), `suppression` (hard bounce, complaint, unsubscribe), `event` (open, click, bounce).
- Targets: 50M emails/day; campaign of 200k sends completes in <30 min; unsubscribe takes effect immediately for in-flight sends; bounce rate low (clean lists).

## 2. Recipient list and suppression
- Before anything, every send checks the **suppression list** (global hard-bounce + complaint + unsubscribe per account or global across accounts of the same sender domain). A suppressed address is never sent again, no matter which list it's in. Dedupe recipients per campaign (same email in two lists counts once).
- Unsubscribe must be one-click (`List-Unsubscribe` / `List-Unsubscribe-Post` headers, RFC 8058) enforced by Gmail/Yahoo since 2024 — the platform must add headers and handle the POST without a page. The unsubscribe write is synchronous and the in-flight batch must check a fast local filter or re-read suppression before each chunk.

## 3. Sending pipeline: queue, throttle, warm-up
- Campaign submit expands the segment into `send_job`s in a queue partitioned by **sender domain** (and further by recipient domain). Sender reputation is per sending domain/IP: new domains send slowly and ramp up (warm-up), 100k/day steady, and seasonal spikes trigger throttling.
- Workers pull batches and deliver via SMTP to each recipient domain's MX. Gmail limits: ~50 concurrent connections per sender domain, and delivery rate is reputation-driven — so per-`(sender_domain, recipient_domain)` rate/connection caps live in config. Retry 4xx (deferral) with exponential backoff, don't retry 5xx hard bounces.
- Message id: generate one per recipient, store it with the job; that id appears in tracking links and Return-Path/headers so events can be joined back to the campaign.

## 4. Tracking and events
- Opens: a 1×1 pixel URL; clicks: wrapped links through a redirect host. Both carry signed opaque tokens (message id + recipient) so you can track without exposing emails in URLs (privacy: avoid raw email in query string, and don't rely on opens — Apple privacy relay/fetching bots inflate opens).
- Bounces/complaints: a webhook or IMAP processing loop on the return-path mailbox; parse DSN (status code) → hard bounce (5xx, mailbox unknown) or soft bounce (4xx, full). Hard bounce, complaint, and unsubscribe all write to suppression **once**; repeated bounces are idempotent by `(message_id, type)`.
- Analytics per campaign are aggregated from an event stream: counts per minute, open/click rates per recipient domain (Gmail vs others) to spot deliverability trouble.

## 5. In-flight consistency and cancellation
- Scheduling a send sets `scheduled_at` and a worker starts expanding at that time. Cancel/pause updates the campaign status; workers check status per chunk so a cancelled blast stops within seconds. A chunk already delivered can't be recalled — say so.
- Segment snapshot: freeze the recipient list at send time (store the expanded set) so an edited list doesn't change a running campaign, and so billing counts the exact recipients.

## 6. What the interview is really checking
- Suppression as the source of truth checked before send, unsubscribe headers and instant effect.
- Per-domain throttling and reputation warm-up; retry semantics 4xx vs 5xx.
- Signed tracking tokens and webhook event ingestion with idempotency.
- Campaign snapshot and cancellation.

**Trade-offs to name:** expand-at-send (simple, big memory) vs stream-over-segment (scales, snapshot harder); shared IP pool (cheap, shared reputation) vs dedicated IP (control, warm-up cost); embed message id in signed token (no PII, unguessable) vs lookup table (short URLs, extra query); tracking pixel (opens data, privacy noise) vs no opens.

## 7. Follow-up that separates candidates
"A recipient unsubscribes at 10:00:30 and another chunk of the same campaign sends to them at 10:00:45." Answer: unsubscribe writes suppression synchronously and the send worker checks suppression again just before handing each chunk to SMTP (or keeps a per-campaign bloom/in-memory set refreshed on suppression events). It's a race with a 15s window, so the check has to happen per chunk not per campaign.

## 8. The 60-second summary
Segment → suppress + dedupe → queue per sender domain with per-recipient-domain rate caps → SMTP workers with 4xx retry → signed tracking redirect and pixel → idempotent bounce/complaint webhook into suppression → aggregated analytics.
