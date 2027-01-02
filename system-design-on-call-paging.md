# Design an on-call paging system: the system design interview breakdown

**The prompt:** "An alerting system watches 50 million metrics for 20,000 services. When something breaks, it finds the right on-call engineer within 30 seconds, pages them, escalates if they do not answer, and dedupes the alert storm. Design it."

The interview is about **a time-critical pipeline**, **deduplication as a first-class object**, and **schedules that are data with timezones**.

## 1. Clarify in one breath
- A metric breach produces an **alert**; alerts with the same service and cause are grouped into an **incident** for a dedupe window.
- A **schedule** maps a service to whoever is on call at a moment; an **escalation policy** says page person 1, wait 5 minutes, page person 2, then the manager.
- Paging channels are push, SMS, phone call, email - with delivery receipts.
- An acknowledgement (ack) stops escalation; a resolve closes the incident.

## 2. The pipeline is a queue with stages, not a request path
- Detect: the evaluator runs rules over metric streams and emits `alert_events` to a log/queue.
- Group: a dedupe stage keys by `(service_id, rule_id, grouping_key)` for a window (e.g. 10 min) and emits at most one `incident` per key per window; repeats increment `occurrences` on the open incident.
- Route: the incident resolver finds the current on-call from the schedule and writes `page` rows with a `due_at`.
- Notify: a worker delivers each page and records the provider receipt.

## 3. Time is the product, so state the numbers
- Target p99 from breach to push under 30 seconds: the detection window can be 10-15s, grouping is in-memory, and the queue hop must be near-zero.
- Every stage is idempotent on the event id; a replayed alert event must not create a second page.
- The escalation timer is a durable row `(page_id, escalate_at, next_step)`, not an in-memory sleep - a restart must not lose an escalation. A scheduler scans `WHERE escalate_at <= now() AND acked_at IS NULL` on an index.

## 4. Schedules are overrides on a rotation
- A rotation is a sequence of participants with a length and a start; a **layer** (override) sits on top with a handoff time - the on-call at time T is the topmost active override, else the rotation computed from `(start, period, index)`.
- Timezones: store the schedule's IANA zone; "Mon 09:00 local" is computed in that zone, including DST transitions - which is why a rotation is computed, not pre-expanded into rows.
- Who is on call at T must be O(1): cache the resolved schedule per service for a minute, and recompute on any schedule edit. The paging path never does a multi-table join under time pressure.

## 5. Ack, resolve, and the state machine
- `incident`: open -> acked -> resolved; `page`: sent -> delivered -> acked | escalated | failed.
- Ack is a conditional update `UPDATE incident SET acked_at=now(), acked_by=? WHERE id=? AND acked_at IS NULL`; who acked first is then deterministic. Ack stops all pending escalations for that incident.
- A resolve arriving before an ack still closes the incident and cancels escalation.

## 6. Delivery, retries and the noisy edge
- Each channel has a provider with its own timeout and receipt; a failed send retries once on a second provider (SMS fallback) before waiting for the escalation timer.
- Push delivery to a phone that is offline is not a delivery - the app acknowledges receipt; if no receipt within 15 seconds, escalate or fall back to SMS.
- Maintenance windows and silences are rows that suppress paging for a scope until a time; the suppression is checked in the route stage and logged so a silent alert is explainable.
- Storm control: a per-service rate cap on pages (e.g. one page per engineer per 2 minutes) merges the rest into the open incident.

## 7. Storage and sharding
- Shard incidents by `service_id`; the dedupe key includes it, so grouping is local.
- The pages table is small and time-ordered; the ack/escalation index is `(state, escalate_at)` partial on unacked.
- Historical analytics (MTTA, MTTR per service) stream off the incident log into a warehouse; they never query the live tables.

## 8. What the interviewer is listening for
- "Dedupe is an explicit stage that groups alerts into incidents by key and window."
- "Escalation timers are durable rows scanned by index, not sleeps in a process."
- "On-call is computed from rotation + overrides in the schedule timezone, cached, O(1) on the paging path."
- "Ack is a conditional update; delivery receipts drive fallback; silences are logged suppressions."
