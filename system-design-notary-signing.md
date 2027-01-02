# Design a remote notary and document signing service: the system design interview breakdown

**The prompt:** "Design a service where a document is notarised remotely: identity check, live video session with a notary, signature, and a tamper-evident sealed copy."

The interview is about **identity plus presence plus evidence**, and **a document whose bytes must never change after signing**.

## 1. Clarify in one breath
- Actors: signer(s), notary, the platform (recording and custody of evidence), verification providers (ID document, liveness, knowledge-based questions).
- Objects: `envelope` (the document bundle and who must sign), `signer`, `session` (video), `notarial_act` (jurat or acknowledgement), `seal`, `evidence_bundle`.
- Targets: the sealed document is byte-identical to what was signed; every seal is reconstructable from evidence years later; a notary can only seal inside their jurisdiction and commission dates.

## 2. The envelope is a state machine with an ordered roster
- `draft -> sent -> partially_signed -> notarised -> sealed -> archived`, with signing order (sequential or parallel) and per-signer state. Each signer's action is a signed event: who, when, which document hash, which IP and device, which identity-check result.
- The canonical document version is hashed before anyone signs. Any edit after the first signature creates a new version and invalidates earlier signatures — better to lock edits than to silently re-hash.

## 3. Identity and presence
- Identity is a tiered result: document scan match, liveness check, knowledge-based questions, and the notary's own visual confirmation on the video call. Store the provider's verdict and score as evidence, not a boolean.
- Presence is a recorded video session. Recordings and ID images are encrypted at rest with per-envelope keys; a sealed envelope stores references and hashes, so the evidence bundle can be reassembled on demand.

## 4. Sealing and tamper evidence
- The seal is a detached signature over the hash of (document bytes, signer events, notarial act, session record). Timestamp it with an RFC 3161 authority so the existence time is provable.
- Verification runs offline from the bundle: recompute the document hash, verify each signature, check the timestamp token, check the notary's commission as of the signing date. Commission records are versioned because commissions expire.

## 5. Jurisdiction and commissions
- A `notary` has one or more `commission` rows: state, start and end date, seal image reference. A booking only offers notaries whose commission covers the signing date and whose state rule on the signer's location is satisfied.
- Rules are effective-dated configuration, so a law change is a new version rather than a code path.

## 6. Disputes and long-term retention
- Evidence retention is set by law (often 5–10 years). Move artefacts to cold storage after the hot index ages out, but keep hashes and metadata hot so verification is quick.
- A dispute is "prove the signer signed on date X": produce the bundle, the timestamp, and the notary's journal entry. The journal is an append-only log per notary with its own hash chain.

**Trade-offs to name:** hosted recording (simple evidence, privacy cost) vs client-side capture (stronger non-repudiation, harder support); locking edits after the first signature (integrity) vs allowing re-send (convenience); per-envelope keys (small blast radius) vs one KMS key (simplicity).

## 7. Follow-up that separates candidates
"The notary's commission expired the day before the signing and nobody noticed until a court challenge." Answer: the booking validates the commission for the signing date and re-checks at seal time; the journal is immutable, and an exception report lists every seal made outside commission.

Full breakdown in the repo: `system-design-notary-signing.md`.
