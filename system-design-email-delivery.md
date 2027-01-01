# Design an email delivery system: the system design interview breakdown

**The prompt:** "Design the service your product uses to send transactional email (receipts, password resets, alerts) at scale."

The trap is "call SendGrid and you're done". The interviewer wants **queues, provider failover, deliverability, idempotency and bounces**.

## 1. Clarify in one breath
- Transactional email: password reset, receipt, price alert. Not marketing blasts (mention how it differs: separate IP pools and reputation).
- Scale: 500 emails/sec at peak, 20M/month. Latency target: password reset delivered in < 10s.
- Requirements: never send the same email twice on a retry that was actually delivered; never send to a hard-bounced address; respect unsubscribe for marketing.

## 2. The pipeline
1. **API** accepts a send request with a template id, recipient, variables and an **idempotency key**. Persist the request (status = queued) before returning 202.
2. **Queue** (priority: transactional-high for password reset, normal for receipts). Producers are the product services, consumers are workers.
3. **Renderer** fills the template (HTML + text alternative), checks suppression list, and builds the message.
4. **Sender workers** hand off to one of several ESPs (SendGrid / SES / Postmark) through an adapter interface.
5. **Webhook receiver** consumes delivery events: delivered, bounced, complained, opened. Updates the message status and the suppression list.

## 3. Provider failover and rate control
- **Multiple providers behind one interface**, with health checks and per-provider error-rate tracking. On a 5xx spike or a timeout, shift traffic to the next provider (circuit breaker).
- A per-provider queue and **per-domain rate limits** — providers throttle per domain and per IP. Backoff on 429, don't spin.
- **Retry policy** belongs to the worker: 3 retries with exponential backoff for transient failures; no retry for 4xx "bad address".
- Idempotency: store the provider's message id per attempt; if the job is retried, check the delivered status first so a retried send does not double-deliver.

## 4. Deliverability — the part most candidates skip
- **SPF, DKIM, DMARC** on the sending domain; a subdomain for transactional so a marketing mistake cannot hurt password resets.
- **Suppression list**: hard bounces and complaints block future sends; soft bounces retry three times then suppress.
- **Warm-up** on new IPs: volume ramped per day; providers rotate IPs for you if you let them choose.
- Link per-provider webhooks with signed tokens; verify signatures on receipt.

## 5. Follow-ups you should expect
- *"How do you know an email was delivered?"* Webhook events plus a per-template dashboard of send → delivered → bounced → clicked. Never report "sent" as "delivered".
- *"The user clicks resend on a password reset"* — the idempotency key includes (user, template, minute bucket) so we don't send five resets for five clicks.
- *"What if the provider is down for 10 minutes?"* Queue backs up; failover provider takes over; password resets skip the queue and go to the hot path.
- *"How do you stop one tenant from flooding the queue?"* Per-tenant rate limit at the API and per-tenant priority in the queue.
- *"How do you handle replies?"* For transactional mail, set a Reply-To that lands in support; don't parse replies with the product.

The answer that lands: an idempotent queue in front of multiple adapters, a webhook-driven state machine per message, a suppression list updated from bounces/complaints, and deliverability hygiene on a dedicated subdomain.

---
*More breakdowns like this: [interview.clozo.ai/q](https://interview.clozo.ai/q/?utm_source=github&utm_medium=repo&utm_campaign=repo-guides&utm_content=email-delivery)*
