# Design a vending machine fleet telemetry system: the system design interview breakdown

**The prompt:** "10,000 vending machines across a country report sales, stock and faults. Drivers restock from route plans, and the chain's dashboards show revenue per machine. Design it."

The interview is about **a fleet of cheap, unreliable IoT devices and the data pipeline feeding both money reports and a human route planner**.

## 1. Clarify in one breath
- Actors: machine (edge, often on a cellular modem), driver (restocks, fixes), operator (dashboards, pricing), payment processor (card taps).
- Objects: `machine` (id, model, firmware, SIM, geo, status), `planogram` (machine model: SKUs per slot, capacity), `event` (machine, timestamp, type: sale / door open / fault / refill, payload), `stock` (machine, slot, quantity), `route` (driver, stops, plan).
- Targets: revenue numbers never wrong for long; the machine keeps selling when offline; dashboards within minutes; a restock route is planned from real stock, not history.

## 2. The edge is the hard part
- Machines are cellular, sometimes offline for hours, with a weak clock. Sales are stored locally in a durable queue with sequence numbers; a cash sale cannot be replayed from anywhere else, so the queue must survive reboot and the machine must not lose events if it loses power.
- Each sale is an event with an idempotency key generated on the machine (device id + sequence + timestamp). The backend deduplicates on it - delivery is at-least-once, and duplicates are expected.
- Timestamps: trust the machine's clock only as "as good as its last sync"; store both the device time and the received time. For daily revenue buckets, use the device time where sane and flag large clock skew.

## 3. Sale, stock and money are three views of one event
- A sale event carries the slot, SKU, price, payment method (cash, card, mobile) and the transaction reference from the payment processor if there is one. Card transactions need reconciliation against the processor's settlement file; cash transactions are only known from the machine.
- Stock is derived from events: a refill sets the slot to the counted quantity, a sale decrements it, a planogram change resets the model. Rather than recompute, keep a `stock` row per (machine, slot) updated by the event stream, and let the machine's own periodic stock report correct drift. Both numbers are stored; a mismatch is a fault signal ("sold 3 but sensor says 0").
- Refund/void is its own event with a reason, never a deleted sale.

## 4. The pipeline: ingest, not a per-machine database table
- Ingest endpoint accepts batched events per machine, authenticates by machine certificate or key, and writes to a partitioned log (partition by machine). Downstream consumers update stock, revenue rollups, fault state and dashboards.
- Raw events are retained in an archive (object storage partitioned by day) for audits and re-computation; the operational tables are derived and can be rebuilt by replaying the log. That distinction - immutable log of truth, derived views - is the one most candidates miss.
- A machine that has gone silent for N minutes is itself an event worth raising: "offline" is a fault type, and heartbeats every few minutes make it detectable.

## 5. Route planning and restocking
- A route is built nightly from predicted demand and current stock: machines with low stock or high recent velocity near the driver's depot. This is a vehicle routing problem - in the interview, say "greedy by urgency and cluster by geography" and do not try to solve it exactly.
- The driver app shows stops with what to load (per-SKU quantities from planogram minus stock). The refill event they submit (slot counts) is the authoritative stock reset and also closes the stop.
- Dynamic re-routing: a "cash drawer full" or a "compressor fault" on a machine near a driver inserts a stop; urgent faults and sales-weighted urgency order the queue.

## 6. Faults, firmware and cash logistics
- Fault events (jam, temperature out of range, payment reader error, door left open) carry a code and severity. Recurrent codes on a machine model become a fleet-wide alert; single faults go to the driver's stop list.
- Cash: machines collect coins and notes. A "cash box full" event triggers a pickup; driver entries record cash removed and create an audited handover that finance reconciles against bank deposits.
- Firmware and price updates: a signed config pushed to machines in batches with a canary group; a machine that rejects the update reports it and is retried once, then flagged. Never push to the whole fleet at once.

## 7. What the interview is really checking
- Durable, idempotent event queue on the device and dedupe on a device-generated key.
- Events as the truth: stock and revenue as derived views with the machine's periodic stock count as a reconciler.
- A log-plus-consumers pipeline, not a fat synchronous ingest, with offline detection via heartbeats.
- A route planner built from planned demand minus stock, with the driver's refill closing the stop.
- Fault taxonomy, cash logistics audit, staged firmware rollout.

**Trade-offs to name:** derive stock from events (consistent with sales) vs trust the machine's sensor count (physical truth, may lag); real-time revenue (fresh dashboards) vs end-of-day batch (simpler, delayed); price in the event (auditable) vs look up price at ingest (wrong if price changed later); push firmware to all (fast) vs staged canary (safe, slower).

## 8. Follow-up that separates candidates
"A machine loses cellular for 6 hours during a busy Saturday, sells 200 items for cash, and comes back with a full backlog." Answer: the machine buffers all events in a durable local queue with sequence ids and resends in batches; the ingest accepts them idempotently, dedupes by (device, seq), applies them in device timestamp order to stock and revenue; the offline gap is visible on the dashboard from the heartbeat monitor, and the reconciliation of cash against the driver's next pickup flags any mismatch.

## 9. The 60-second summary
Machines buffer idempotent events (sales, refills, faults, heartbeats) in a durable queue and upload in batches when the link returns; ingest writes to a partitioned log that is the truth, while stock, revenue rollups and dashboards are derived consumers; the machine's periodic stock count reconciles drift; routes are planned from urgency and geography with the driver's refill resetting stock; faults, cash pickup and staged firmware updates run through the same event stream.
