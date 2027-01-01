# Design a food delivery platform: the system design interview breakdown

**The prompt:** "Design a system like DoorDash: a customer orders, a restaurant accepts, a courier delivers. Design it."

The trap is stopping at "order service + matching service". The interviewer is testing whether you can see the **three-sided, live-tracking** system: the hard part is not the order, it is the state machine and the map.

## 1. Clarify in one breath
- Three actors: customer, restaurant, courier. Each sees a different slice of the same order.
- Volume: 200k orders/hour at dinner peak in a city; 100k couriers online.
- Latency: order placement <1s; courier location updates every 3–5s; order status visible within 1s.
- Consistency: an order must not be assigned twice; tracking can be a few seconds stale.

## 2. State machine first (say this explicitly)
`CREATED → PAYMENT_AUTHORISED → RESTAURANT_ACCEPTED → COURIER_ASSIGNED → PICKED_UP → DELIVERED`, with `CANCELLED` and `REFUNDED` as branch nodes.

- The **order service owns the state**; every other service (payments, matching, tracking, notifications) reacts to transitions via events.
- Each transition is a conditional write with an expected previous state (`UPDATE orders SET state='PICKED_UP' WHERE id=? AND state='ASSIGNED'`), so duplicate or out-of-order events cannot skip a state.
- Put the order id in the log partition key → all events for an order are processed in order by one consumer.

## 3. Matching a courier
- On `RESTAURANT_ACCEPTED`, the matching service gets a candidate set: couriers within a radius of the restaurant who are idle, with the right vehicle type.
- Score candidates: ETA to restaurant + ETA restaurant→customer + courier's current order load + fairness/loyalty. **Speed is not the only term** — say you weight fairness, or the same couriers get everything.
- Offer the top candidate with a **TTL (e.g. 15s)**; on reject or timeout, offer to the next. The offer is a Redis key with expiry so two dispatchers cannot offer the same order to the same courier.
- Use a **geospatial index** (Redis GEO, or a cell grid on S2/geohash) for "couriers within 3km". Cells are the sharding unit, so a city maps to a handful of shards.
- If nobody accepts in N rounds: widen the radius, raise the incentive (bump pay), then notify the customer of a delay. That escalation ladder is the answer interviewers remember.

## 4. Live tracking
- Courier app posts `(courier_id, lat, lng, ts, order_id)` every 3–5s. That is 100k/5s = 20k writes/sec at peak.
- **Don't put positions in Postgres.** Write to Redis (latest position per courier, TTL 30s) and append to a time-series/log for history.
- Customer app subscribes over **WebSocket** to their order's channel; the tracking service pushes updates with interpolation on the client. Do not poll.
- The ETA is recomputed server-side from the last position + a routing estimate; never trust the client to draw whatever it wants for the promise you make.

## 5. Scale, failure, and the parts people forget
- **Geo sharding:** shard by city/cell grid; one city's dinner rush doesn't touch another city's dispatch. Cross-shard is rare (border deliveries).
- **Idempotency:** payment capture and courier assignment carry idempotency keys; a retry must not double-charge or double-assign.
- **Restaurant side:** if the restaurant never accepts, auto-cancel at a deadline and refund — a timeout state machine, not a cron someone has to remember.
- **Courier offline mid-order:** a watchdog sees no heartbeat for 60s, reassigns, and keeps the order's history for dispute.
- **Observability:** per-city order funnel (created → accepted → delivered), median assignment time, % orders auto-cancelled, courier supply/demand ratio per cell. Alert when assignment time crosses a threshold in a cell.

## 6. Follow-ups you should expect
- *"How do you know the ETA is right?"* Prediction from historical travel time by cell and hour, not a straight-line speed; monitor prediction error.
- *"How do you split a batch order?"* A courier can hold multiple orders; model it as a list per courier with a capacity, and matching scores the whole route.
- *"What if a courier accepts and never shows up?"* Heartbeat + pickup deadline → reassign, penalise the courier's reliability score.
- *"How would you design the map?"* Off-the-shelf routing with a cache of routes per (cell, cell) pair at peak, and a fallback to haversine ETA if the provider is down.

The answer that lands: an explicit order state machine with conditional transitions, cell-based geo matching with offer TTLs and an escalation ladder, and a WebSocket tracking path that never touches the relational database.

---
*More breakdowns like this: [interview.clozo.ai/q](https://interview.clozo.ai/q/?utm_source=github&utm_medium=repo&utm_campaign=repo-guides&utm_content=food-delivery)*
