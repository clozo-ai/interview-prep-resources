# Design a pharmacy system: the system design interview breakdown

**The prompt:** "Design a pharmacy platform: prescriptions arrive from doctors, pharmacists verify them, patients pick up or get delivery, and controlled drugs are tracked."

The interview is about **regulated workflows with a human check**, **stock and batch/lot tracking with expiry**, and **an audit trail a regulator would accept**.

## 1. Clarify in one breath
- Actors: prescriber, patient, pharmacist, pharmacy stock, insurer (sometimes).
- A prescription has lines (drug, dose, quantity, refills), a status, and a legal record that cannot be silently edited.
- Targets: a prescription is never dispensed twice, expired stock is never sold, every change is attributable to a person.

## 2. Prescription lifecycle
- `received -> validated -> (clarification_needed) -> verified_by_pharmacist -> dispensed -> collected | delivered -> closed`, with `cancelled` and `partially_dispensed` states.
- The pharmacist's verification is a signed step: who, when, and what they checked. Corrections are amendments (new version referencing the old), never overwrites.
- Refills decrement a counter in a conditional update; the same rule also guards against double dispense when two tills try at once.

## 3. Stock, batches and expiry
- Stock is kept per **batch** (lot number, expiry date, quantity on hand), not as a single product count. Dispensing picks batches by first-expiry-first-out (FEFO).
- A dispense is an append-only stock movement against specific batches, with a conditional decrement so the shelf count and the system count cannot both succeed on one box.
- Expired batches are excluded from allocation automatically and written off by a scheduled job with a reason; recalls mark a batch and find every dispense that touched it.

## 4. Controlled substances
- Controlled drugs need a separate ledger: every receipt, dispense and destruction is an entry, and a periodic count reconciles book vs physical with a witness signature.
- Perpetual inventory: the balance is the sum of entries; a discrepancy is a case, not an edit.

## 5. Patient-facing flow
- Pick-up: patient is notified when ready; handover checks identity, and the collection is recorded against the prescription.
- Delivery: a courier handoff with proof of delivery; age or ID checks are rules on the prescription type, not a note.
- Refill reminders and interaction checks run as jobs against the patient's active medication list; the check result is stored with the dispense attempt.

## 6. Integrations and safety
- Prescriber and insurer links are adapters with retry and a dead-letter queue; an unacknowledged message is visible, never assumed delivered.
- All drug identifiers are coded (a national formulary code) with a mapping table; free-text drug names are resolved by the pharmacist, not guessed.
- The audit log is append-only and hash-chained per day so tampering is detectable; it is the legal record for inspections.

## 7. Trade-offs to name
- **Stock by product vs by batch:** product-level is simpler and cannot enforce expiry or recalls.
- **Dispense on verification vs on handover:** on verification reserves and risks waste on no-shows; on handover exposes the shelf to double-selling.
- **One national stock pool vs per-location:** per-location is accurate for pickup; pooling needs transfers that are themselves movements.

**The one line to land:** a pharmacy system is a regulated state machine over prescriptions sitting on a batch-level stock ledger, with a hash-chained audit log as the legal memory.
