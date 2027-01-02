# Design a document OCR and extraction pipeline: the system design interview breakdown

**The prompt:** "A fintech ingests 5 million documents a month - invoices, receipts, IDs, contracts - and must turn each one into structured fields with confidence scores, in under a minute for 95% of files. Design it."

The interview is about **a multi-stage pipeline with budgets**, **confidence and human review**, and **idempotency when retries happen**.

## 1. Clarify in one breath
- Input: PDF, scanned image, phone photo. Output: page images -> text with bounding boxes -> document type -> key-value fields, each with a confidence.
- Latency budget and accuracy target per document type; some documents need human review.

## 2. A pipeline of durable steps, not one function
- Stages: `ingest -> normalize (deskew, denoise, page split) -> OCR -> layout -> classify -> extract -> validate -> deliver`.
- Each stage writes its output to object storage and marks progress in a `document(id, status, current_stage, attempts, sla_deadline, created_at)` row. The queue message carries only the document id; the worker reads state from the database, so a crash is a retry, not a lost file.
- Stages are idempotent: write output to a key derived from `(document_id, stage, version)`. Re-running overwrites the same object.

## 3. Separate the fast path from the slow path
- A cheap, fast OCR on the first page can answer "is this even the expected type?" in seconds; expensive layout/extraction models run only after classification.
- GPU workers pull from a queue partitioned by document type so a burst of receipts does not starve contracts. Backpressure: when queue depth exceeds a threshold, the API returns `202` with an estimate instead of blocking.

## 4. Confidence is a first-class output
- Every extracted field has `value`, `confidence`, `page`, `bbox`, and the model version that produced it.
- Validation rules add a second layer of confidence: totals that must sum, dates in range, checksum digits on IDs. A field that fails validation is flagged even if the model was confident.
- Thresholds are per field: below threshold routes the document to a review queue, where a human corrects it and that correction is stored as labelled data.

## 5. Retries, poison documents and versioning
- Bounded retries per stage with exponential backoff; after N failures move to a `needs_attention` state with the last error, never an infinite loop.
- Model versions are pinned per document so reprocessing with a new model is an explicit batch job, and old outputs stay reproducible for audits.

## 6. Trade-off to name
- **Latency vs accuracy**: a larger model is slower. Run the small model first and only escalate the uncertain 10% to the big model - most documents finish fast and the hard ones get the quality they need. State the escalation threshold in terms of confidence, not vibes.

Full breakdown in the repo: `system-design-document-ocr.md`.

**A receipt's total fails the sum check but the model is 99% confident. Where in the pipeline is that decided, and what does the caller receive?**
