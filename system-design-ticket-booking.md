# Design a ticket-booking system (Ticketmaster-style): a system design interview breakdown

The heart of a ticket-booking interview is not search - it is making sure two people cannot buy the same seat. Lead with that, and the rest of the design follows. Say "no double sale" in the first minute and the interviewer will let you show how.

## 1. Requirements

- **Inventory**: a concert with 50k seats, thousands of shows per day.
- **Read**: search by date/city/artist, view a seat map. Mostly reads, read-heavy by 100:1.
- **Write**: reserve a seat for 5-10 minutes while the buyer pays (holds), then confirm or release. Throughput is low but correctness is strict.
- **Consistency**: a seat cannot be held by two people at once. A stale read that shows a seat as free is fine only if the hold attempt fails cleanly.
- **Scale spikes**: the minute tickets go on sale, a single event can see 100k concurrent users.

## 2. Data model

Three things, kept separate:

- `event_section` rows: per-section counts for the browse view (cheap, slightly stale).
- `seat` rows (or bitsets): one row per seat, the source of truth (id, event_id, status, hold_id, hold_expires_at), stored in a single shard per event so transactions are local.
- `hold` rows: hold_id, user_id, seat_ids, expires_at, state (held / confirmed / released).

Sharding by `event_id` is the decision to say out loud: every operation on a ticket sale for one event hits one shard, so a transaction never spans nodes.

## 3. Holding a seat without a distributed lock

The naive "SELECT then UPDATE" gets you a double sale under concurrency. Use a conditional update:

```sql
UPDATE seat
SET status = 'held', hold_id = :hold_id, hold_expires_at = :expires
WHERE event_id = :event AND seat_no = :seat AND status = 'free';
-- check affected rows == 1
```

Wrapping the hold of several seats in one transaction means either all succeed or none do. On a single shard that is a normal ACID transaction - no Redis lock, no saga. Mention that you would reach for a Redis lock only if the data were sharded across several stores.

## 4. Expiry without a scheduler per seat

A hold that expires is not a job per seat. Store `hold_expires_at` on the row and:

- the read path treats `held && hold_expires_at < now` as free;
- a background sweeper runs every few seconds and flips expired holds back to `free` in batches.

A late payment arriving after expiry is handled by a conditional confirm (`WHERE hold_id = :id AND hold_expires_at > now`), returning "seat released, refresh" if it loses. Say that sentence - it shows you thought about the race.

## 5. The on-sale spike

At on-sale time, loads concentrate on one event. Three defences:

1. **Queue in front** (virtual waiting room): issue a token per user, let a limited number of them hit the hold path per second. This is the answer to "100k concurrent users for 50k seats".
2. **Cache the seat map**: serve the browse/seat-map snapshot from CDN/Redis, with a version counter; only the hold attempt touches the database.
3. **Idempotency keys** on the hold and payment calls so a double-click or retry does not create two holds.

## 6. Reading the seat map

The seat map is 50k seats - too big to render as individual rows per request. Encode it as a per-section bitmap or bitset (free/held/sold) sorted by row, versioned; the client fetches the bitmap once and patches it from a small delta stream (or polls every couple of seconds). That keeps reads at a handful of KB instead of 50k rows.

## 7. Payments and confirmation

- Payment happens against a `hold_id`. The payment provider's webhook confirms the hold with the conditional update above.
- Confirmation writes a booking record and emits an event for email/QR ticket generation - outside the critical path.
- If the payment fails, release the hold immediately rather than waiting for expiry.

## 8. What can go wrong, and what you say

- **Two buyers, one seat**: handled by the conditional UPDATE - one gets 1 affected row, the other 0.
- **Payment arrives after the hold expired**: conditional confirm fails; refund or re-hold. Never confirm without checking the hold is still alive.
- **Sweeper crashes**: seats stay held until it returns; TTL check on read covers the gap.
- **Database failover mid-sale**: idempotency keys make retries safe; the client re-fetches the seat state.

## 9. Trade-offs to name before you are asked

Strong consistency for one event's seats (single-shard transaction) is worth more than global scalability - tickets are inherently per-event. You accept a slightly stale seat map to protect the hold path. You accept a waiting room unfairness for stability. The wrong answer is a distributed lock across services for a 50k-row inventory: that is how you get a queue and a deadlock on the same day.

If you are rehearsing this for a live interview, the question library at [interview.clozo.ai/q](https://interview.clozo.ai/q?utm_source=github&utm_medium=organic&utm_campaign=50ch) has the follow-up variants interviewers actually push on. Interview Clozo is a real-time AI interview copilot for Mac and Windows, and it maintains this repository.
