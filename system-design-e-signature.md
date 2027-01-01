# Design an e-signature service: the system design interview breakdown

**The prompt:** "A company sends a contract to three people for signature. Each signs in a particular order, by drawing or typing their name. When the last one signs, everyone gets a sealed PDF with a tamper-evident audit trail. Design it."

The interview is about the state machine and the audit trail, not about PDF libraries.

## 1. Clarify in one breath
- A document goes through **draft → sent → partially signed → completed → (declined / voided / expired)**.
- Signing order is sequential (A, then B, then C) or parallel — the design should support both per recipient.
- The audit trail must survive a dispute: who viewed what when, from which IP, which version of the PDF.
- Completed documents are immutable. A "signed PDF" is never edited again.

## 2. Data model
- **documents** `(id, tenant_id, owner_id, title, status, current_version_id, created_at)`.
- **document_versions** `(id, document_id, pdf_object_key, sha256, page_count)` — every send creates a version. Never overwrite the bytes.
- **fields** `(id, version_id, type[signature|date|text|checkbox], page, x, y, w, h, recipient_id, required)` — where the ink goes.
- **recipients** `(id, document_id, name, email, role[signer|cc], order, status[sent|viewed|signed|declined])`.
- **signatures** `(id, recipient_id, version_id, type[drawn|typed], image_key or font, signed_at, ip, user_agent, consent_text)`.
- **events** (the audit trail) is append-only: `(id, document_id, recipient_id, type, ts, ip, user_agent, meta_json)`.

## 3. The signing flow
- **Create** uploads a PDF, stores it as version 1 in object storage, computes its SHA-256 and records it.
- **Send** generates one unguessable token per recipient (`/sign/<token>`, 256-bit random, expiring), marks the document `sent`, and emails the first recipient in order. The token *is* the authentication — no login required for external signers; the link is single-purpose and scoped to that recipient.
- **View** logs a `viewed` event, renders the PDF in the browser with the fields overlaid as a form.
- **Sign** posts the drawn signature (PNG) or typed name, timestamp and the consent line. Server writes a `signatures` row and an `events` row in one transaction, flips the recipient to `signed`, then advances the state machine: next recipient gets an email, or if all required are signed the document moves to `completing`.
- **Seal the document** is an async job: take the original version's PDF, stamp each signature image and "Signed by X on date" text at its field coordinates (or append a signature page), then append the audit-trail pages (event list, IP, hashes). Compute a new SHA-256 and write it as a **new sealed version** in object storage. The signature records point at the sealed version.
- **Idempotency:** the sign endpoint accepts an `Idempotency-Key`; a double-click or retried request returns the same result and does not add two signatures. The "all signed" transition is guarded by a conditional update on the document status (`WHERE status = 'sent' ...`), so two parallel final signers cannot both trigger sealing.

## 4. The audit trail and tamper evidence
- **Append-only events table**, no updates or deletes; writes go through the service that owns the document.
- **Optional hash chain:** each event stores `prev_hash` and `hash = sha256(prev_hash + payload)`. At completion the final hash is written into the sealed PDF's certificate page. Recomputing the chain proves nothing was inserted or removed, without needing a blockchain.
- **Certificate of completion** page lists recipient, email, time, IP, and document hash, plus the tool version — enough to hand to a counterparty.
- **Retention and legal hold:** completed documents stay; access to download is time-limited signed URLs (object storage), not public links.

## 5. Failure cases to have ready
- *"Signer clicks the link twice / on two devices"* — token is a capability; signing is idempotent per recipient (a `UNIQUE(recipient_id)` on signatures means the first wins, the second returns the existing signature).
- *"The last signer is on a plane and the email is lost"* — resend issues a new token (old one revoked), and the state machine can expire a pending recipient after N days and notify the sender.
- *"Sealing job crashes partway"* — the job is idempotent and keyed by `version_id`; it writes to a temp key then copies to the final sealed key, and the document status flips only after the object exists.
- *"Someone edits the PDF in the browser before signing"* — the server renders the PDF itself from the stored version; the client only submits field values (signature image, dates), never document bytes.

## 6. Delivery and notifications
- Email goes through a queue with retries (bounce handling; the recipient row records delivery status). In-app notifications for logged-in senders.
- Webhooks on `completed`, `declined`, `viewed` with an HMAC signature so customers can integrate.

## 7. Follow-ups to be ready for
- *"Where do you store signature images?"* — Object storage alongside the sealed PDF; the DB holds the key and the hash. They are personal data — encrypt at rest, and never put them in an audit-log text field.
- *"How do you support 100 signers and parallel order?"* — `order` groups recipients into rounds: everyone in round N signs, then round N+1 is notified. Parallel is all in round 1.
- *"What about mobile?"* — The signing page is a responsive HTML overlay; the ink is captured from touch events to a PNG. No PDF editing in the client.
- *"How do you prove the signer is who they say they are?"* — Email-first (link possession) is the baseline; optionally a one-time code to email/SMS before signing, and that check is recorded as an event.

## 8. What to say first
"It's a state machine over an immutable document: every send makes a new version, the signer gets an unguessable single-purpose link, and signing writes a signature plus an append-only audit event in one transaction. When the last required signer signs, an idempotent job stamps the signatures into a new sealed PDF with a certificate page carrying a hash chain of the audit events, and the document becomes immutable. Unique constraints make double-signing impossible and a conditional status update makes 'all signed' fire exactly once."
