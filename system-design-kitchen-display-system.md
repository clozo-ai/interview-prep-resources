# Design a restaurant kitchen display system: the system design interview breakdown

**The prompt:** "Orders arrive from dine-in tablets, the app, and delivery partners. The kitchen sees tickets on screens, marks items started and ready, and expo hands them to servers. Tickets must never be lost when the network blinks. Design it."

The interview is about **a real-time workflow device on a flaky network, with order state that must stay in order and never drop a ticket**.

## 1. Clarify in one breath
- Actors: server or customer (place order), kitchen stations (grill, fry, cold, bar - each sees only its items), expo (assembles and closes tickets), delivery partner (waits for ready).
- Objects: `order` (source, table or customer, items with modifiers), `ticket` (order, station list, priority, status), `item task` (ticket, station, state: queued, started, ready), `expedite` (ticket ready for pickup).
- Targets: a new order appears on the kitchen screen in under 2s; a ticket is never lost; a dropped connection does not freeze the screen; station updates show up everywhere in order.

## 2. Order intake from three sources into one format
- Dine-in POS requests, app orders and partner webhooks all normalize to one internal order model: line items with station routing (a burger goes to grill and to assembly, fries to fry), modifiers, and a promise time. Partner webhooks are idempotent on their order id; the app's submit is idempotent on a client key.
- Routing rules map each menu item to stations (config, not code). A combo expands into multiple item tasks; each station only sees its own tasks, which is what keeps screens readable during a rush.
- Fire times: appetizers fire immediately, mains after a hold or when the server marks "fire mains". The ticket carries a `fired_at`; unfired items sit in a pending lane.

## 3. Real-time delivery that survives a bad wire
- The kitchen screen holds a websocket (or SSE) to a realtime gateway; each station subscribes to its station channel. The gateway fans out from an order event stream.
- The screen keeps its local state and a monotonic sequence number per channel. If the socket drops, the screen reconnects, sends the last sequence it saw, and the gateway replays missed events from a short buffer (or the screen refetches the station's open tickets snapshot and reconciles). Events are idempotent by `(ticket_id, item_id, state, seq)` so replays are harmless.
- Updates are small deltas ("item X started"), not full tickets. Every state change is written to the database first, then published; the screen can always rebuild from the snapshot.
- A heartbeat/ping every few seconds makes a dead screen detectable; if pings stop, the gateway pushes a "this screen is offline" alert to the manager, and the ticket still exists on other screens.

## 4. Ticket state and ordering
- Ticket states: `open` -> `fired` -> `in_progress` -> `all_ready` -> `expediting` -> `closed` (or `voided`). Item tasks per station: `queued` -> `started` -> `ready`.
- The kitchen cares about FIFO fairness within a station but not strict order: when an item is started, a station's queue reorders by promise time and priority (VIP, delivery waiting). Keep the ordering computed on the server per station rather than trusting the client's screen.
- Concurrent taps (two cooks mark the same item ready) resolve by compare-and-set on the task state; the second tap is a benign no-op and both screens see `ready`.

## 5. Timers and the promise clock
- Each ticket has a promise time and a target cook time; the screen colors tickets green/amber/red by remaining time. The server computes the color target time, the screen just compares to its own clock (offset synced by a small handshake).
- When a delivery partner is arriving, the ticket priority rises and the expo queue reorders. A "hold" state (waiting on a slow station or the customer) pauses the clock, and that is recorded.
- Alerts for overdue tickets go to the manager's device, not the kitchen screen, to avoid a wall of sound.

## 6. Closing the loop and reconciliations
- When expo closes a ticket, the closure event updates the order, notifies the customer or the delivery dispatch (order ready for pickup), and marks the ticket complete. Closed tickets show in a "last hour" tab for the manager.
- Voided/comped items are state changes with a reason, not deletions, and are logged for the shift report.
- A nightly (or shift-end) reconciliation compares open tickets in the kitchen database with open orders in the POS and flags any mismatch - lost tickets are the one failure a restaurant cannot forgive.
- If the kitchen screen is offline for a while, a ticket could be entered via a fallback "paper mode" (print) that is reconciled when the screen returns.

## 7. What the interview is really checking
- One normalized order model fed by three sources with idempotent intake and station routing.
- A realtime channel with sequence numbers, replay or snapshot reconcile, and idempotent deltas - not a naive websocket that trusts state.
- Ticket/task state machines with compare-and-set for concurrent taps and server-side ordering.
- Clocks and promise timers computed on the server and synced to devices.
- Losing a ticket is the fatal bug: reconciliation, snapshot rebuild and fallback printing.

**Trade-offs to name:** websocket with replay (real-time, stateful gateway) vs short polling every 3s (simpler, noticeable lag); server-computed queue order (fair) vs client-local ordering (fewer round trips, inconsistent); exposing stations separately (readable) vs one all-items screen (single overview, clutter); printing fallback (never lose a ticket) vs pure digital (clean, single point of failure).

## 8. Follow-up that separates candidates
"The kitchen wifi drops for 45 seconds in the middle of a dinner rush; the screens keep working and cooks tap items ready the whole time." Answer: the screen keeps local state and queues its actions; on reconnect it resends the queued taps with their client ids and the server applies them idempotently by (task, state), then the screen pulls a fresh station snapshot plus the events it missed by sequence; any tap that arrived late is reconciled, not duplicated, and the manager gets a one-line notice that the station was offline.

## 9. The 60-second summary
Orders from POS, app and partners normalize into one model with station routing and idempotent intake; state is written to the DB then fanned out as small deltas over a sequenced realtime stream that replays missed events or rebuilds from a snapshot after a reconnect; ticket and item-task state machines use compare-and-set so concurrent taps are safe; the server computes station ordering, priority and promise clocks; closing notifies dispatch or the customer, and a shift-end reconciliation plus a print fallback make sure no ticket is ever lost.
