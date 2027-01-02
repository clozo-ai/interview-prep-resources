# Design a customs clearance platform: the system design interview breakdown

**The prompt:** "Design the system that clears imported shipments through customs: importers file declarations, duties are calculated, officers inspect, and goods are released or held. Design it."

The interview is about **a workflow with money attached, a tariff book that changes, and a decision you must be able to justify months later**.

## 1. Clarify in one breath
- Actors: importer or broker (files declarations), customs officer (reviews, inspects), carrier (arrival manifest), payment provider (duties).
- Objects: `shipment` (waybill, carrier, arrival), `declaration` (importer, line items with HS code, origin, value, quantity, state), `tariff rule` (HS code, rate by origin/value band, validity dates, exemptions), `assessment` (duty + tax + fees), `inspection`, `release`.
- Targets: correct duty on every declaration; a declaration never changes after assessment without a new version; clearance fast when there is no inspection; audits replayable.

## 2. A declaration is versioned, not edited
- When an importer fixes a mistake, you do not mutate the declaration - you create a new version with a reason, and the officer sees the diff against the previous one. This matters because a later dispute asks "what exactly did you assess, and on what basis". An append-only `declaration_version` table plus a `head_version` pointer makes rollback and audit trivial.
- States: `draft` -> `submitted` -> `under_review` -> `assessed` / `inspection_required` -> `cleared` / `held`. Every transition is an event with actor, time and reason. Strong answers draw this state machine and defend that no state is skipped by an update in place.

## 3. Duties are computed from a tariff that is dated
- The tariff book (HS code -> rate, exemptions, trade-agreement reductions, value thresholds) is versioned by effective date range. Assessment picks the tariff rows valid on the date of acceptance (customs value date), not today; say why: a rate change tomorrow must not re-price today's declaration.
- Evaluation is a pure function `assess(declaration_version, tariff_version) -> assessment_line[]`. Save the tariff version id on the assessment so it is reproducible. A correction to the tariff is a new version; any declaration already assessed is re-assessed only via an explicit amendment.
- Watch anti-dumping and quotas: some lines have per-declaration limits or a shared national volume. A quota is a counter with a lock - you must decrement it atomically at assessment, and release it if the declaration is later cancelled. Explain that this is one of the few places a global mutable counter is right.

## 4. Risk decides who gets inspected
- Not every declaration is inspected. A rules engine scores risk (origin, value, trader history, HS code, random sampling) and routes `green` (release directly), `amber` (document check), `red` (physical inspection). The risk rules are versioned configuration, and the score is stored with the declaration so an audit can see why it was routed that way.
- Inspection creates a record: officer, place, photos, findings, and a decision (release / reclassify / hold / seize). Findings that change HS code trigger a re-assessment with the corrected code, and the difference is billed - do not silently overwrite the original assessment.
- Serialize on shipment: an officer can be assigned to many inspections, but one shipment has one open inspection at a time. Assign with a unique partial index on `(shipment_id) where state='open'`.

## 5. Money, holds and release
- Duties are billed on assessment; release usually requires payment or a guarantee. A guarantee (bond) is a promise with a limit - model it as an account with a balance, debited per release and topped up. This is why release should watch the payment event rather than polling a payment table.
- On payment confirmed (idempotent callback), the release is created and the carrier is notified; the carrier manifest and customs release must reconcile at the gate. Produce a release token that the gate scan verifies (signed, offline-verifiable), so trucks do not wait on a network call.
- Held / seized / abandoned goods have clocks: storage charges accrue daily and an unclaimed shipment escalates to auction after N days. Schedule those on a durable job queue with one job per shipment per due date, idempotent by (shipment, due_date) so a retried tick does not double-charge.

## 6. Scale and the operational edges
- Arrival manifests arrive in batches (a plane with 300 waybills). Accept the manifest as one event and fan out shipments; partial failure must not lose the manifest - store the raw manifest, process idempotently, report unmatched waybills.
- Search: officers look up by importer, waybill, HS code, date, status. That is a search index (or a read model) built from the same events, not a query across the write tables with five joins.
- High value / low trust path vs low value automated path: fast-lane release for trusted traders under a threshold, full path for the rest. State the threshold as configuration.

## 7. What the interview is really checking
- Versioned declarations and an explicit state machine with audited transitions: nothing is edited after assessment.
- Dated tariff versions and reproducible assessments; quotas as atomic counters with release on cancel.
- Risk routing decided by versioned rules and stored with the declaration.
- Payment/guarantee watching via events; an offline-verifiable release token for the gate.
- Batched manifests processed idempotently, read models for officer search, and time-based charges on a durable job queue.
