# Design a data annotation platform: the system design interview breakdown

**The prompt:** "Design a platform where a team uploads datasets (images, text, audio) and a crowd of annotators labels them: bounding boxes, spans, categories, with quality control."

The interview is about **many small tasks claimed by many workers**, **overlap-based quality measurement**, and **work that must never be done twice or lost**.

## 1. Clarify in one breath
- Actors: requester (uploads data, defines the labeling schema), annotator (claims and labels tasks), reviewer (spot-checks), admin.
- Objects: `dataset`, `item`, `task`, `assignment`, `annotation`, `review`.
- Targets: no task is handed to two annotators unless overlap is requested; an annotator's work is autosaved; quality is measurable per annotator.

## 2. Items, tasks and assignments
- An `item` is one unit of raw data stored in object storage; a `task` is one question about an item under a schema (and a schema version).
- Work is claimed from a queue: a claim is a conditional update `state: open -> assigned` with `assignee_id` and a lease `expires_at`. The lease expiry returns abandoned tasks to the queue so a closed laptop does not block the dataset.
- If the schema asks for k overlapping annotations, a task spawns k assignments; each assignment is independent and the task is complete when all k are submitted or the policy stops early.

## 3. The labeling UI is a thin shell over the API
- The UI loads a batch of assignments (say 20), labels offline-friendly, and posts each annotation with the assignment id as idempotency key; the next batch is prefetched while the current one is worked.
- Autosave writes a draft every few seconds to the assignment row, so a dropped connection loses at most seconds of work.
- The schema is data, not code: field types (box, polygon, span, category, free text) with validation rules, versioned per dataset; annotations record the schema version they were made under.

## 4. Quality through overlap and gold
- Agreement: when k annotators label the same item, compute agreement (e.g. IoU for boxes, exact match for categories, token F1 for spans) and mark items below a threshold for review.
- Gold tasks: a small set of items with known answers are mixed into queues; an annotator's accuracy on gold tasks is a running quality score that gates access to higher-value work.
- Reviewer verdicts are separate rows (`accept`, `fix`, `reject`) and the final label of an item is the accepted annotation or the consensus; the original annotations are never mutated.

## 5. Throughput and fairness
- Queues are per dataset (and optionally per skill group); an annotator sees the queue with the best match to their skill score and language, claimed in small batches to avoid hoarding.
- Rate limits per annotator and per second keep the API stable; the queue is a priority structure (deadline, gold share, item order) rather than a plain FIFO.
- Leaderboards and pay depend on accepted annotations only, computed from review rows, so a rejected annotation is visibly not paid.

## 6. Storage and cost
- Raw items live in object storage and are served via signed URLs; the database stores metadata and annotation JSON.
- Annotation payloads are validated against the schema before insert; large payloads (polygon point lists) can be stored compressed in their own table.
- Export to the requester is an async job that streams accepted annotations to a file in object storage and hands back a signed link, so no export runs inside a request.

## 7. Trade-offs to name
- **Batch claim vs one-at-a-time:** batch claim reduces round trips and risks hoarding; one-at-a-time is fair on small queues and chatty on the API.
- **Exact agreement vs gold-only:** agreement catches disagreements between people but not shared mistakes; gold catches absolute errors on a small sample. Use both.
- **Consensus vs adjudication:** majority vote is cheap and wrong on hard items; a reviewer per disagreement is right and expensive — route only low-agreement items to reviewers.

**The one line to land:** annotation is a leased task queue where every assignment is claimed with an expiring lease, saved idempotently, and judged by overlap agreement plus gold accuracy before it becomes a label.
