# Design a smart lock access system: the system design interview breakdown

**The prompt:** "Offices and rentals have smart locks on doors. Residents and staff unlock with a phone, guests get time-limited codes, and the lock must keep working when the internet is down. Design it."

The interview is about **authorization that lives at an edge device with intermittent connectivity, offline grants, and an audit trail that cannot be forged**.

## 1. Clarify in one breath
- Actors: resident/staff (unlock via app, badge or code), guest (time-limited code or link), building admin (grants, revokes), lock device (edge), the cloud (grants, audit, sync), integrator (other access systems).
- Objects: `lock` (device id, battery, firmware, time last seen), `credential` (user, type: app key, badge, PIN, phone BLE key), `grant` (credential, lock, valid from/to, schedule, revoke state), `access event` (lock, credential id, time, method, result), `guest pass`.
- Targets: unlock in under a second for the common case; the lock keeps enforcing grants when offline; revoked access cannot keep working forever; every unlock is auditable and the log is tamper-evident.

## 2. Authorization must be representable at the lock
- The cloud issues grants and syncs them to the lock as a compact grant list (credential id or public key hash, time window, schedule masks). The lock evaluates the decision locally so a network outage does not lock people out.
- Each credential is a keypair on the phone; the lock stores the public key hash (not the secret) and verifies a signed challenge on unlock (BLE/NFC). PINs are verified against a salted hash stored on the lock; guest codes are one-time or time-bounded credentials.
- A lock holds only the grants relevant to it, with a size cap (a few thousand for a busy office door). The sync is incremental: add/remove entries with a monotonically increasing `grant_version` so the lock knows it has applied everything up to N.

## 3. Offline grants and revoke semantics
- The lock has a clock (synced when online, RTC drift corrected). Grants have absolute time windows, so offline the lock still enforces "from Monday 9:00 to Friday 18:00".
- Revocation is the hard case: a revoked credential still works at an offline lock until it syncs. Options: short-lived grants that expire and must be renewed (bounded exposure, more traffic), or a revocation list synced with every other grant change. In practice: grant TTLs of hours for staff app keys and explicit revoke entries, and note the window of risk out loud.
- For high-security doors, revocation can require online check or a "deny list" pushed through a nearby gateway. Say which trade-off you choose per door category.

## 4. Access events and the audit trail
- Every unlock attempt - success or failure - creates a local event with timestamp, credential hash, method and result. Events are buffered on the lock (durable queue on flash) and uploaded when connected, with the lock's id and a sequence number so uploads are idempotent and ordered.
- Tamper-evidence: the lock signs events (or chains a hash per event), so the cloud can tell that no event was inserted or removed. Upload is at-least-once; the server deduplicates on (lock, seq).
- When offline for a long time, the lock keeps the last N events (ring buffer) and a counter of dropped ones, and reports both on the next sync. "The door was offline for 3 days" is visible on the dashboard.

## 5. Sync protocol that fits a battery device
- Devices are battery-powered: no always-on socket. The lock polls the cloud (or wakes on a gateway beacon / on demand unlock) with a long poll interval; the cloud cannot push reliably. Sync is a small request/response: "I am lock L at version V; here are my new events; send me changes after V".
- Keep payloads small (compact binary or protobuf), batch events, and use incremental grant diffs. A door used 200 times a day with a 15-minute poll can still sync in time because reads do not need the cloud.
- Firmware updates are a separate channel, staged (canary locks first), verified by signature, and resumable; a bricked lock is a physical visit.

## 6. Guest passes and integrations
- A guest pass is a grant with a start and end time, a specific lock or group, and often a one-time PIN displayed on a page or a link. Generate it server-side, show the code once or in a time-limited link, and log every use. Revoking a pass before its start is a normal cloud operation.
- Integrations (calendar bookings, Airbnb-style stays, staff badges) create grants via an API with idempotency keys and their own audit trail. A booking system that syncs a "stay" is a batch of grants with a start/end around check-in/check-out, including a cleaner window.
- Webhooks for "door opened", "grant about to expire", "lock battery low" - each with retry and a poison-queue for repeated failures.

## 7. What the interview is really checking
- Local evaluation at the lock so offline never means unlocked-out; compact grant list with incremental versioned sync.
- Revocation semantics stated honestly (TTL vs deny list) and chosen per door category.
- Durable, ordered, signed access events uploaded at-least-once and deduplicated.
- A sync protocol designed for a battery device (poll, small payload, wake-on-gateway).
- Guest passes and third-party grants with idempotency and audit.

**Trade-offs to name:** local grants (offline works) vs online check (instant revoke, fails offline); short-TTL grants (bounded stale access, more syncs) vs long grants with deny list (less traffic, stale risk); push via gateway (fast revoke) vs poll only (cheaper, slower); strong event signing (tamper-evident, battery/CPU cost) vs hash chain per lock (cheaper, per-device trust).

## 8. Follow-up that separates candidates
"The building's internet link goes down at 8am, the lock's battery has 20% left, and an employee who was fired yesterday still has an unexpired grant on the door." Answer: the lock enforces the local grants it has, so the fired employee's grant works until it expires or syncs - that is why grant TTLs should be short for staff (hours) and the manager's revoke action should have been synced before the outage; on reconnect the lock uploads its buffered signed events, receives the deny/removal at version N+1, and the audit report shows the door was offline from 8:00 and exactly which credentials were used in that window.

## 9. The 60-second summary
The cloud issues grants (credential hash, time window, schedule) synced incrementally with version numbers to each lock, which decides locally so unlocks work offline; credentials are public-key or hashed PIN, and revocation is bounded by short TTLs or a deny list chosen per door; every attempt is a durable, ordered, signed event uploaded at-least-once and deduplicated by (lock, seq); the battery device syncs by polling with tiny payloads; guest passes and third-party bookings are just time-bounded grants created idempotently and audited.
