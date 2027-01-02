# Design a product recall management system: the system design interview breakdown

**The prompt:** "A manufacturer discovers a batch of a product may be faulty and must recall it. Design the system that tracks which units are affected, notifies owners, and proves the recall is done."

The interview is about **a problem defined by narrow identity (which units?) and by evidence (did the fix happen?) rather than by scale**.

## 1. Clarify in one breath
- Actors: manufacturer quality team, distributor / retailer, repair technician, end consumer, regulator.
- Objects: `product model`, `batch/lot` (production lot, serial range, factory, date), `unit` (serial number, lot, current owner, status), `distribution record` (lot -> region/retailer quantities), `recall campaign` (model, scope rule, reason, remedy, deadlines), `remedy record` (unit, type: repair/replace/refund, technician, date, proof).
- Targets: identify every affected unit (not just by SKU - by serial range and lot), reach as many owners as possible, and produce a defensible completion report by a deadline.

## 2. Scope is a rule over batches and serial ranges, not a boolean on the model
- A recall campaign carries a scope definition: which lots, which serial ranges within each lot, and an optional production-date range. Serial numbers within a lot are what distinguish affected from unaffected units; if you only scope by model you recall millions of good units and the cost explodes.
- Evaluate the scope once into a materialised set of affected units (or a generated range table), and store the scope rule alongside. A later campaign extension creates a new campaign version that adds ranges - it does not rewrite the first one.
- Units are not known at recall time if retailers have not reported sales. So the design must track "count of affected units by distribution path" and reconcile later when owner registrations arrive. Say that the coverage gap is the real metric.

## 3. Registration and ownership
- Owners register a unit by serial number (plus proof of purchase if fraud is a risk). The same serial can be resold or registered twice - the registration table is append-only, and the current owner is the latest non-deleted registration. Warranty-claim systems do the same thing.
- Serial lookups must be fast and forgiving of typos: normalise, checksum-validate, and suggest near matches. A lot of real recall traffic is someone mistyping the serial from a sticker.
- Privacy: the consumer's contact details belong to whoever collected them. The campaign stores a reference to a contact channel, and each notification carries an unsubscribe that is respected per campaign and per channel.

## 4. Notification is a campaign, not a blast
- Channels: email, SMS, postcard, in-store notice, app push. Each `notification` row is (campaign, unit or owner, channel, attempt, status). Sending is asynchronous behind a queue with per-channel rate limits, idempotent by (campaign, recipient, channel, attempt).
- Escalation: first notify, then retry after N days on a second channel for the unreached. The definition of "unreached" is "no delivered/open event" - which needs delivery webhooks or tracking, and a clear policy for what evidence counts.
- Statutory notices may require proof (delivery receipt). Store the provider's message id and receipt with the notification record so the regulator audit can see a copy of what was sent.

## 5. Remedy proves completion
- A remedy record is created by the technician or the retailer system: repair with a part serial or a replace with a new unit serial. The original unit's status becomes `remedied` only when the remedy record validates against campaign (unit is in scope, remedy type allowed).
- Some remedies happen offline (a technician with a van). Use offline-first tablets with a local queue keyed by `(campaign, serial)` and sync idempotently; a duplicate sync must not create two remedy records.
- Completion percentage is `remedied units / estimated affected units in the field`. The denominator is a model - impacted units that ever shipped - not units ever produced. The gap between produced and shipped is where the interviewer digs.
- Recall is declared complete when a threshold is met and the regulator accepts it. The report needs count by region, by remedy type, by date, and the list of unreached units. Build it as a projection, not by scanning the notification table at report time.

## 6. Integration and the messy data
- Retailer point-of-sale and distributor shipment data arrive as periodic files (CSV/SFTP or API), often with their own serial formats and blank fields. Ingest as raw rows first, clean with versioned normalisation rules, and keep the raw row linked to the cleaned row. Data quality problems then become a query ("how many units have no lot?"), not a mystery.
- Serial uniqueness can be violated by the data you receive (one serial appears in two shipments). Resolve by keeping all claims and picking the most recent distribution record, and flag the conflict for ops review.
- Timezones and deadlines: "remedy by 30 days from notice" is computed in the recipient's local jurisdiction dates. Store both the rule and the computed deadline on the campaign recipient row.

## 7. What the interview is really checking
- Scope is lots plus serial ranges, materialised as a unit set, with campaign versions rather than edits.
- Append-only registrations so ownership is a projection; filtered consumer contact data.
- Notifications as tracked rows with retries, escalation, and delivery evidence for audits.
- Remedy records validate against scope and come from offline-capable apps; completion is a projection over a modelled denominator.
- Messy distributor data kept raw and cleaned by versioned rules; conflicts surfaced, not hidden.
