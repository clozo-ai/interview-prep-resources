# Design a virtual waiting room: the system design interview breakdown

**The prompt:** "A ticket sale opens at 10:00 and 2 million people hit the page at once. Only 50,000 can shop at a time. Everyone else waits in a queue and gets let through in order. Design it."

The interview is about **admission control as a separate system from the shop**, **a queue that is cheap to serve to millions of idle clients**, and **fairness that survives restarts**.

## 1. Clarify in one breath
- Arrival: everyone who lands before the doors open gets a position; late arrivals join the back.
- Admission: the shop can hold N concurrent shoppers; as one leaves, the next in line is let in.
- Token: once admitted, the user gets a token that the shop checks on every request — the queue is not in the shop's request path.
- Constraints: 2M waiting clients polling; the queue must not be the bottleneck; positions must look fair (no one jumps); the shop must stay up even if the queue is down.

## 2. Split the two systems
- **Waiting room** (our system): hands out a place in line, shows position, lets people in.
- **Shop** (existing): trusts an admission token, enforces concurrency itself as a backstop.
- The queue never proxies product traffic. It answers three things: "what is my position?", "am I through?", "here is my signed token".
- That separation is the whole answer. If the queue sits in front of every product request, a queue outage takes the shop down too.

## 3. Positions without a global counter per person
- On arrival, insert into a **segment-based queue**: assign the user to a time bucket (or a pre-generated segment of ids) and a monotonically increasing sequence within it. Position = (number of people ahead in earlier segments) + (sequence inside my segment) − (number admitted so far).
- **Ticket / pre-queue batch**: everyone who arrives before 10:00 gets a random ticket drawn at door-open time. That is the fair way to do a land rush — first-come across a 2M-request thundering herd is really a race of network latency, a lottery is fairer and is what "randomised queue" means in practice.
- Store the queue as an **append-only log or a sorted set in Redis** (score = sequence), sharded by segment. Never one giant sorted set for 2M entries in one key.
- Admit by moving a cursor: `admitted_through = <sequence>`. Everyone below the cursor is in. That is one integer, not 50,000 deletes.

## 4. Serving 2M idle clients cheaply
- Polling every 1-2 s from 2M clients is the real load. Answer from **edges/cache**: position and cursor are read-only, so the same answer serves thousands of users.
- **Coarse positions**: return a range ("you are around 412,000th") or a batch number, not an exact integer. Precise positions invite refreshing and look wrong when they move.
- **Long polling or SSE** where available, with jitter, so 2M clients do not synchronise on the same second. Backoff when nothing changed.
- The client poll is a single tiny JSON endpoint: `{state: waiting|admitted, position_range, token?}`. No database read on the hot path — cached cursor + the user's segment sequence.

## 5. Admission and the token
- The admission worker reads the cursor and issues tokens. A **token is a signed, short-lived JWT-ish blob** (user id, session, issued-at, expiry) — the shop verifies it with a public key and needs no call back to the queue.
- The shop enforces its own concurrency limit (e.g. a counter or a leaky bucket of active sessions). If the shop is at capacity, it can **shed**: lower the admission rate. The queue is told the rate, never the shop's internals.
- **Heartbeat**: if the shop reports active shoppers below N, the admission worker speeds up; if above, it slows down or pauses. A closed-loop controller, not a fixed timer.
- A token is valid for a session window (say 10 minutes of shopping) and carries a `jti` so the shop can revoke.

## 6. Failure modes worth naming
- **Queue service restarts**: the cursor and segments are in durable storage (Redis with AOF, or a DB row for the cursor) — restart means re-reading the cursor, not re-queuing 2M people. State what you persist.
- **A user refreshes or opens three tabs**: same session id → same place in line. Key the position by session, not by connection.
- **A user is admitted but never shops**: token expires and the slot is released after the session window; otherwise the shop's slot is lost forever.
- **Everyone arrives at 10:00:00**: jitter the door-open by a couple of seconds, or draw the lottery from all pre-registered tickets.
- **Bots and multiple tabs**: cap positions per IP/device and per account; a captcha before the queue for suspicious traffic.
- **One segment hot**: shard sequences so a single key is not hammered; the cursor is read from cache.

## 7. What separates a strong answer
A waiting room that is **not in the product path**, positions computed from a cursor plus per-user sequence instead of moving 2M rows, a lottery for the land rush instead of pretending first-come is fair, tokens the shop verifies offline with an expiry and a slot release, and a closed-loop admission rate driven by the shop's actual concurrency. That is the difference between "a queue" and a system that keeps a shop alive on launch day.
