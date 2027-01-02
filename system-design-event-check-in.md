# Design event check-in: the system design interview breakdown

**The prompt:** "A 60,000-seat stadium opens its gates two hours before kickoff. Staff scan QR codes on phones. Each ticket must admit exactly one person, scanning must keep working when the venue's wifi drops, and a fan whose first scan fails should not wait in the wrong queue. Design it."

The interview is about **exactly-once at the gate**, **offline-first scanning**, and **what happens when the network is the least reliable part**.

## 1. Clarify in one breath
- A **ticket** belongs to an **event** and a **seat**, and carries a signed **token** (QR) rather than a bare ID.
- Gates scan, validate, and **admit**; each ticket is admitted **once** across all gates.
- Scanning has to work **offline** — the stadium's wifi is a shared, overloaded resource.
- Fans can be transferred tickets up to the moment of entry, so the valid-ticket set changes until kickoff.

## 2. The token and the validation rule
- The QR payload is a **signed token** (ticket id, event id, issued-at, nonce) signed by us — any scanner can verify authenticity offline with the public key, no round-trip needed.
- Signing alone does not stop **duplicate use** of the same QR. That needs shared state: an **admission record** keyed on ticket id.
- The venue gate is the single place where "admitted" is decided.

## 3. Offline scanning: the hard part
- Each gate device holds a **local copy of the valid ticket set** for the event (ids plus a signature check), synced ahead of doors. With 60k tickets that is a few MB — pre-download at gate open, not per scan.
- A scan is committed **locally first** (ticket id, gate id, device id, timestamp, local sequence number) and admitted on the device. This is what keeps queues moving when wifi drops.
- All devices sync to a **central admission log** as network is available; the log has a unique constraint on **ticket_id**, so the first accepted admission for a ticket wins and later duplicates become "already admitted" alerts.
- Conflicts (same ticket scanned at two gates while offline) are rare but real: accept the earlier `scanned_at` as the admission, and let the staff at the second gate know — a human resolves a "already in" alert at the turnstile.

## 4. Keeping reads fast and correct
- The **valid ticket set** is read constantly by devices and written only by transfer/refund. Serve per-event snapshots with a version number; a device that reconnects asks for "changes since version N" (a delta), not the whole set.
- Ticket **transfers** invalidate a QR: old token remains signed but the ticket now has a new nonce, so old QR fails signature check against the current record. Include the nonce in the signed payload, and treat any older nonce as void.
- **Re-entry**: set a per-event policy (single admission vs re-scan allowed) as a flag; the admission log stores `sequence` so re-entry is "admit again if policy allows and inside re-entry window".

## 5. Edges and abuse
- A screenshot of someone else's QR is the common fraud: first scan wins, so a fan who arrives second gets an "already scanned at Gate 4 at 18:42" message — the log tells staff exactly where.
- **Peak is not spread evenly**: gates open at once. Pre-sync devices before door time and cap each device's sync requests; the scanner's admission decision never depends on the network.
- Device clock skew: use the device's local monotonic counter plus wall clock, but **server assigns final ordering on sync**.
- Lost device mid-event: its unsynced admissions are on disk, replayed when it comes back; a replacement device pulls the event's admission log and the valid set.

## 6. What separates a strong answer
Signed QR verified offline, admission decided locally and reconciled through a deduplicated central log keyed on ticket id, pre-synced valid-ticket snapshots with delta sync, a nonce-versioned token so transfers void the old QR immediately, and a clear human path for the rare offline duplicate.
