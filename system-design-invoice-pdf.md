# Design a PDF invoice generation service: the system design interview breakdown

**The prompt:** "Design the service that turns an order into a PDF invoice, numbers it, stores it, and emails it to the customer."

It looks small. The interviewer is checking whether you spot the **hard requirements hiding in boring systems**: unique sequential invoice numbers with no gaps, an immutable archived copy for tax audits, idempotency so a retry never emails the customer twice, and template versioning so an old invoice still renders the same in five years.

## 1. Clarify in one breath
- Each order produces exactly **one** invoice; invoices are legal documents and are never edited after issue (a change is a credit note).
- Invoice numbers must be **sequential per legal entity / year** with no duplicates and ideally no gaps (many tax authorities require gapless sequences).
- Retrieval: a customer can download any invoice for years (say 7–10, per jurisdiction); support can look one up by order id.
- Volume is modest (thousands per hour) — correctness beats throughput here.

## 2. Flow
1. **Trigger**: the order service emits `order.paid` (or a scheduler runs daily billing) into a queue.
2. **Allocate number**: the worker calls an **invoice-number service** which hands out the next number for `(entity, year)` from a database sequence table — a single row per entity/year, incremented in a transaction. Gaps only happen if you allocate before you know the invoice will succeed, so allocate **inside the same transaction that writes the final invoice record**.
3. **Render**: fetch the invoice data snapshot (line items, tax, addresses as they were at purchase), merge into a template, render PDF **asynchronously in a worker** (CPU-bound, can take 100–500ms). Use a headless browser or a PDF library with a **pinned template version**; store the template version id on the invoice row.
4. **Store immutably**: write the PDF to object storage under a content-addressed key (`entity/year/number-<sha256>.pdf`), with object-lock/versioning on. The DB row points to the object key and stores the data snapshot (JSON) alongside it.
5. **Deliver**: enqueue an email job with the invoice id, not the PDF bytes; the mailer fetches the object, attaches it, sends. On retry, the mailer checks `invoice.emailed_at` first — mark-before-send plus an idempotent send key so the customer never gets two copies.
6. **Self-serve download**: the portal returns a short-lived signed URL to the object; never proxy PDFs through the app servers.

## 3. Idempotency and correctness
- The queue delivers at least once, so the invoice worker keys on `order_id`: if an invoice already exists for the order, return it instead of allocating a new number.
- A partial failure (number allocated, render crashed) is the classic bug: wrap "allocate number + insert invoice row in state `pending`" in one DB transaction, then render outside it; a retry finds the pending row and reuses the same number. A reconciliation job sweeps `pending` rows older than N minutes.
- **Credit notes / corrections** never mutate the invoice: they create a new document referencing the original, with their own number series.
- Currency, tax rates, and legal text are snapshotted with the invoice; do not re-compute from today's tax tables.

## 4. Failure modes
- **Template deployed mid-batch**: old invoices would re-render differently — pinned template version per invoice avoids it; rendering from the stored snapshot makes regeneration identical byte-for-byte.
- **Object store hiccup**: worker retries with backoff; if it fails repeatedly, the invoice stays `pending` and the sweeper picks it up; the customer is not emailed until the object exists.
- **Email bounce**: track delivery status separately from generation; resend does not create a new invoice.
- **Duplicate webhook from payment provider**: idempotent on `order_id` again.
- **Sequential-number bottleneck**: one row per entity/year is fine at this volume; if you need scale, pre-allocate blocks (but blocks mean gaps on crash — document the trade-off).

## 5. Follow-ups
- *How do customers find old invoices?* Portal query by order id + date, signed URL; search is by order id, not full-text.
- *Multi-entity / multi-currency?* One number series per legal entity per year, per jurisdiction rules; the invoice records the entity.
- *Audit / retention?* Immutable object storage with versioning and object lock, retention policy set to the jurisdiction's minimum (e.g. 7 or 10 years).
- *How do you test a legal document?* Golden-file tests: fixed input snapshot → byte-compare rendered PDF text; snapshot tests on template version bumps.
- *Regenerate an invoice?* From the stored snapshot + pinned template version — that is why both are kept.

## 6. The 60-second answer
"Order paid → queue → worker allocates the next number for (entity, year) inside the same DB transaction that inserts the invoice row as pending, then renders the PDF from a stored immutable data snapshot with a pinned template version, uploads it content-addressed with object lock, marks it issued, and enqueues an email keyed by invoice id so retries never double-send. The portal serves signed URLs. Corrections are credit notes, never edits. A sweeper reconciles stuck pending rows. Immutable storage plus versioning covers audit retention."
