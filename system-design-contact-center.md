# Design a contact centre: the system design interview breakdown

**The prompt:** "Design the system that routes inbound customer calls, messages and emails to the right agent, with queues, skills and reporting."

The interview is about **real-time queueing with skills**, **routing that respects state (who is free, who is on a call)**, and **reporting that survives a day of dropped connections**.

## 1. Clarify in one breath
- Channels: voice calls, chat, email, social messages. Start with voice + chat.
- Input: an inbound contact (caller number or chat session) with a topic/skill needed.
- Output: the contact is queued, matched to an agent, connected, and recorded in a timeline.
- Targets: answer within a service-level target (e.g. 80% of calls under 20 s), no contact lost, fair wait times.

## 2. Queues and routing
- A contact lands in a **skill queue**; each queue has a priority and a service-level target.
- Agents have a set of skills with proficiency levels and a capacity (one voice call, or up to N concurrent chats).
- Routing is a **match between contact requirements and agent availability**: longest-idle first within the best skill match, with an affinity rule so a returning caller gets the agent they spoke to last.
- Overflows: if a queue breaches its target for too long, spill to a secondary queue or a callback offer rather than leaving the caller hanging.

## 3. State and presence
- Agent state machine: `offline -> available -> reserved -> talking -> wrap_up -> available`. Only `available` agents can be matched.
- Presence is ephemeral, so store it with a TTL and refresh it from the agent's client every few seconds; a missed heartbeat releases a `reserved` agent after a short timeout.
- Matching runs off an in-memory index per queue, not a database query per call: a sorted set of idle agents keyed by idle time, filtered by skill.

## 4. Call flow and failure
- The voice leg uses a telephony provider: the platform tells it which agent to bridge to, and watches for the answer event.
- If the agent does not answer within a ring timeout, the reservation is released and the contact returns to the head of the queue (not the back).
- Reservations are **single-owner** via a conditional update or lease, so a contact is never offered to two agents.
- Idempotency on the contact id makes retries from the telephony webhook safe.

## 5. Timeline and reporting
- Append-only contact events (`queued`, `offered`, `connected`, `transferred`, `ended` with reason) are the source of truth; reports are built from them.
- Live dashboards read a stream; historical reports read the warehouse. Never compute both from the same hot table.
- Wrap-up codes, disposition and notes are stored with the contact, not in the agent session, so a dropped browser does not lose them.

## 6. Scaling and multi-region
- Queues are partitioned by tenant (or by skill set for a large tenant); a busy tenant cannot starve another.
- Agents connect to the nearest region; routing state is replicated with a short lease holder per queue so two routers cannot match the same agent.
- Telephony providers stay behind an adapter, because carrier webhooks and call control differ.

## 7. Trade-offs to name
- **Central state vs per-region:** central gives global fairness, per-region gives lower latency and survives a region loss.
- **Longest-idle vs skill-first:** skill-first protects quality, longest-idle protects fairness; usually skill-first with idle time as tie-break.
- **Callback vs hold:** callbacks free the trunk line and cost nothing to the caller, but you now owe a scheduled outbound call.

**The one line to land:** a contact centre is a real-time matching engine over ephemeral agent state, with an append-only event log as its memory.
