# Design a customer support ticket system (helpdesk): the system design interview breakdown

**The prompt:** "Design a helpdesk for 500 companies. Customers email or chat in; tickets are routed to the right team, agents reply, and each company has an SLA (first response in 4 hours). Supervisors watch queues live. Design it."

The interview is about **inbound email into tickets**, **routing as rules**, **SLA timers as a sweep**, and **a live queue view per team**.

## 1. Clarify in one breath
- A **ticket** belongs to a **tenant** (the company) and a requester (the customer). It has a status, assignee or team, priority, and a thread of messages.
- Channels: email (the main one), web form, chat. All of them **create or append to a ticket**.
- **SLA** is a per-tenant policy: first response within X business hours, resolution within Y. Business hours are per tenant and timezone-aware.
- Supervisors see queues live; agents see their own queue and the ticket thread.

## 2. Inbound email: parse, dedupe, route
- Each tenant gets an inbound address (plus a per-ticket reply address such as `ticket+<id>@…`) so replies land on the right thread without guessing.
- An inbound email worker parses headers (`Message-ID`, `In-Reply-To`, `References`) and appends to the matching ticket; if nothing matches, it creates a new ticket and runs the routing rules.
- **Idempotency**: a unique key on `Message-ID` per tenant, so a provider redelivery does not create a duplicate message.
- Attachments go to object storage; the message stores URLs. Large attachments are a size cap with a bounce.
- Spam scoring happens at ingest; obvious spam is filed, not dispatched.

## 3. The ticket and its thread
- `ticket(ticket_id, tenant_id, requester_email, subject, status, priority, team_id, assignee_id, created_at, updated_at, first_responded_at, sla_due_at, version)`.
- `message(message_id, ticket_id, direction (in|out), author, body, created_at)` — the thread is append-only and is what the agent reads.
- Status transitions (new → open → pending → solved → closed) are a small state machine; "pending" means waiting on the customer and pauses the resolution clock.
- The tenant is the shard key: `tenant_id` → shard, so a tenant's tickets, messages and rules live together. A single tenant's peaks (product launch) are absorbed by that shard; large tenants can get a dedicated shard.

## 4. Routing: rules, not a queue of ifs
- Routing config per tenant: ordered rules on conditions (incoming address, form field, keywords, customer tier, language) → action (assign team, set priority, add tag).
- Evaluate rules on ticket creation (and on re-open), in order; first match per action or all matches — pick and say it.
- Round-robin or load-based assignment inside a team is a small counter per team updated atomically; agent capacity is a setting.
- Routing is cached per tenant with a version; changes are audited.

## 5. SLA: a deadline and a sweeper
- On creation, compute `first_response_due_at` from the tenant's policy and business-hours calendar (a table of working intervals per weekday plus holidays). Store the deadline on the ticket.
- **A sweep every minute** finds tickets where `first_response_due_at < now()` and `first_responded_at IS NULL`, marks them breached, and notifies the team. The sweep runs over an index on `(sla_due_at)` and processes only the delta (last seen watermark), not the whole table.
- Business hours matter: a ticket created Friday 5pm with a 4-hour first-response SLA is due Monday 11am. Put the calendar arithmetic in one function and test it — this is where interviews are won or lost.
- "Pending on customer" pauses the clock: store accumulated paused seconds or a `clock_paused_at`; when resumed, shift the due date by the paused interval.

## 6. Agent and supervisor views
- Agent's queue: `WHERE tenant_id = ? AND assignee_id = ? AND status IN ('open','pending') ORDER BY priority, sla_due_at` — an index on `(tenant_id, assignee_id, status, sla_due_at)`.
- Supervisor live view: per-team counts by status and breaches, plus the oldest waiting tickets. Serve counts from a small per-team counter row updated on transitions (or a short-lived cache), not from `COUNT(*)` on the tickets table.
- Live updates over a websocket per team: the same ticket change event that updates counters. On reconnect, the client reloads the visible list (lists here are small enough that a full reload beats a delta protocol).

## 7. Replies out
- An agent reply is stored as a `message(direction=out)` and queued for sending through the tenant's email provider. Send includes the ticket reply address and threading headers, so the customer's reply returns to the same ticket.
- Send failures retry and show a banner on the ticket; the message is not "sent" until the provider accepts it. Delivery status (bounced) is a later event on the message.
- First response time is stamped when the first outbound message is actually sent — not when the agent clicks send.

## 8. Reporting and edges
- Reporting (volume by tag, response time, SLA attainment) reads a daily rollup table fed by ticket events; never queries the ticket table directly.
- Merging duplicate tickets moves messages and records a merge event.
- Data export per tenant is a job that streams tickets to object storage and sends a link.
- Retention and deletion per tenant policy: deleting a tenant's data is a partition drop, which is why the tenant is the shard key.

## 9. What the interviewer is listening for
- "Inbound email maps to a ticket by reply address, and Message-ID makes it idempotent."
- "SLA deadlines are computed once with a business-hours calendar and enforced by a watermark sweep."
- "Pending pauses the clock; the first-response stamp happens on send."
- "Counters for the live queue are updated from events, not computed with COUNT(*)."
