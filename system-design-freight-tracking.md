# Design freight tracking: the system design interview breakdown

**The prompt:** "A shipment moves across three carriers and four depots. Customers want a live status and an ETA, and every scan from every carrier has to show up once, in order, with its original timestamp. Design it."

The interview is about **many unreliable external event sources**, **a timeline that must not lie**, and **a status that is derived, not stored by hand**.

## 1. Clarify in one breath
- A **shipment** is one or more **legs**, each assigned to a carrier; **events** arrive from carrier APIs, carrier webhooks, EDI/AS2 feeds, and our own depot scanners.
- Events are **facts at a time and place** (`picked_up`, `in_transit`, `out_for_delivery`, `delivered`, `exception`) — they are not a status.
- **Status is derived** from the event history by a state machine; store the events, compute the status.
- Customers see a **public tracking page**; internal ops see everything.

## 2. Ingestion: assume every source is rude
- Each carrier gets an **adapter** that normalises its event codes to ours and reports in its **own time zone and precision** — store `occurred_at` UTC plus `occurred_at_local` and the source's raw payload.
- Three intake paths: **push webhook** (preferred), **pull polling** (for carriers without webhooks, every N minutes per tracking number), and **bulk EDI file drop** (parse, split into events).
- **Idempotency**: every event carries a `(source, source_event_id)` key; a unique constraint makes redelivery a no-op. Webhooks *will* be redelivered and pollers *will* re-read.
- **Out-of-order arrival is normal.** A depot scan can land before the carrier webhook. Never apply "latest wins" to ingestion order — keep the event log and sort by `occurred_at` when building the timeline, and flag events that arrive more than X hours late as suspicious rather than silently reordering the customer's past.
- Raw payload kept in object storage; the normalised event row is small and indexed by `shipment_id`.

## 3. The state machine is the product
- States: `label_created → picked_up → in_transit → out_for_delivery → delivered`, with `exception`, `returned`, `cancelled` as branches.
- **Transitions are validated**: `delivered` is terminal, a scan after delivery is recorded but doesn't un-deliver. Unknown codes map to `in_transit_unmapped` and raise an ops alert instead of dropping.
- Late events that would rewind the status are stored but **don't repaint the headline** unless they come from a higher-trust source (our own scanner beats a carrier's delayed batch file).
- **Source trust ranking** resolves conflicts (two carriers claim different delivery times).

## 4. ETA: a model, not a constant
- Baseline ETA comes from the carrier's promised date at booking; then adjust with **observed leg progress** and **historical transit time for that lane**.
- ETA is a **range** ("Tue 2–6 pm") with a confidence; show the range narrowing as the shipment advances.
- Recompute on every terminal event; store `eta_updated_at` so support can see why the ETA moved.

## 5. The public tracking page
- Tracking number → shipment lookup behind a **rate limit and a bot check**; tracking pages are scraped.
- Cache the rendered timeline at the edge for a short TTL (30-60 s) and **push invalidation** when a terminal event lands — a delivered parcel doesn't need a database read per refresh.
- **Privacy**: the public page shows coarse location and no customer PII; the shipper's name may be hidden until first scan for marketplace sellers.
- **One bad link**: the same shipment can be tracked under the shipper's number and the carrier's number — keep an alias table.

## 6. What breaks in production
- Carrier API goes down: keep polling paused with backoff, and mark the shipment "updates delayed", not "stuck".
- Duplicate scans at the same depot: same event key dedupes; two different keys at the same second are both kept.
- Time zone bugs across DST: never compute "delivered today" from local strings — do it from UTC instants with the lane's zone.
- Clock skew on depot scanners: compare with event receipt time and clamp impossible futures.

## 7. What separates a strong answer
Ingestion that is idempotent and keeps an append-only event log rather than mutating status, a state machine that validates transitions and ranks sources instead of trusting arrival order, ETA as a computed range with an audit trail, a public page that is cached, invalidated by push and stripped of PII, and explicit handling of out-of-order, duplicate and late events — because in freight, all three are the normal case.
