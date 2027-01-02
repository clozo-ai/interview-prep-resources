# Design an EV charging network: the system design interview breakdown

**The prompt:** "Design the software behind a network of electric vehicle charging stations: drivers find a free charger, start a session, and get billed for the energy delivered."

The interview is about **physical devices with unreliable connectivity**, **reservation and session state that must survive disconnects**, and **metering that is auditable for billing**.

## 1. Clarify in one breath
- Actors: driver (app or RFID card), charger (OCPP-speaking hardware), site host, payments.
- Objects: `station`, `connector`, `session`, `reservation`, `meter_sample`, `tariff`, `invoice`.
- Targets: a driver can start and stop a charge with no app connectivity, every kWh billed traces to meter readings, the map shows a charger as available only when it really is.

## 2. Chargers are edge devices: cloud is a coordinator, not a controller
- Each charger keeps a persistent connection (OCPP over WebSocket) to a charge-point management system (CPMS). Commands (`RemoteStartTransaction`, `RemoteStopTransaction`) are sent over that connection and confirmed by the device; the device also acts locally (offline authorization via a cached local list, local stop).
- The charger is the **source of truth for the session's energy**: it meters the kWh and sends `MeterValues` and a final `StopTransaction` with the meter stop reading. If the link drops mid-session, the charger keeps charging and reconciles later; the session stays `active_unknown` in the cloud rather than being force-closed.
- Sequence numbers on OCPP messages make the ingest idempotent and ordered; a reconnect replays missed messages from the device's queue.

## 3. Availability on the map
- Connector status (`available / occupied / reserved / faulted / offline`) comes from device `StatusNotification` heartbeats. A connector with no heartbeat for 90 seconds is marked `unknown`, not `available` — showing a dead charger as free is the worst UX in the product.
- The map is a read model built from connector status + geo index; clients query by bounding box and filter by connector type and power. State changes publish to a fan-out channel for apps and webhooks.

## 4. Reservations and the start handshake
- A reservation holds a connector for 10–15 minutes with a unique active reservation per connector. Starting a session via the app: the app asks the cloud, the cloud reserves, sends `RemoteStartTransaction` with an id tag, and waits for `StartTransaction` confirmation with the charger's own transaction id. If the charger never confirms, the reservation expires and the driver is told before they drive there.
- Authorization is separate from identity: an RFID card or app token maps to a driver account and a payment method. Offline, the charger validates against a locally cached allow-list of id tags; those sessions arrive late and are billed when they upload.

## 5. Metering and billing
- Store every `MeterValues` sample `(session_id, at, energy_kwh, power_kw, soc)` in an append-only time-series table. Billing uses the first and last meter readings (the signed start/stop values), not the sum of samples, so a missed sample never changes the bill.
- Tariff = energy price per kWh + time-based fee + idle fee after the session ends (per-minute once the car stops drawing), all effective-dated per site and connector type, versioned on the invoice.
- Invoices are created idempotently per session; payment, ledger, refunds and receipts flow from the invoice id. Disputes can show the driver the meter curve, which is the proof.

## 6. Faults and operations
- A charger that errors asynchronously (`faulted` status with an error code) opens a maintenance ticket and flips the connector to `faulted`; a remote reset is a command with a result callback and a retry cap.
- Fleet analytics: utilisation per connector per hour feeds site-host reports and tariff decisions.

**Trade-offs to name:** OCPP WebSocket (standard, stateful, needs connection management) vs MQTT/HTTP device API (simpler scaling, lose OCPP ecosystem); cloud-authoritative start (central control) vs local decision (works offline, needs synced allow-lists); reservations (better arrival certainty) vs pure first-come (fewer no-show holds).

## 7. Follow-up that separates candidates
"Two drivers start the same charger at the same second: one with the app, one tapping a card." Answer: the CPMS keeps one active transaction per connector; the second `StartTransaction` is rejected or queued by the charger, and the backend authorizes only the first id tag for that transaction id, so the card tap is refused with a "session already active" message and no double billing.

Full breakdown in the repo: `system-design-ev-charging-network.md`.
