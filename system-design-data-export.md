# Design a data export system: the system design interview breakdown

**The prompt:** "Users can download everything we know about them — orders, activity, uploaded files. Some accounts have 400 million rows. Design the export."

The trap is "SELECT * and stream it". The interview is about long-running jobs, memory, fairness between tenants, and proving the file you handed out is the data you meant to export.

## 1. Clarify in one breath
- Example: 20M accounts, a typical export is a few thousand rows, the worst case is hundreds of millions (a merchant or a power user).
- Requested from a settings page; the user gets a link, not a spinner, because big exports take minutes to hours.
- Formats: CSV and JSON; files up to several GB; link expires.
- Compliance flavour: "download my data" must be complete and consistent — a snapshot, not a smear across an hour of writes.

## 2. The flow that survives the follow-ups
1. **Request** creates an `export_jobs` row: `id`, `user_id`, `dataset`, `filters`, `format`, `status = queued`, `requested_at`, a `snapshot_watermark` (for us: the max `created_at` committed at request time), dedupe key.
2. **One job per request, deduped** while one is queued/running for the same dataset — a user double-clicking "Export" must not queue ten jobs.
3. **Worker** picks the job, opens a cursor over the dataset **as of the watermark** (`WHERE created_at <= watermark`, `updated_at <= watermark` for mutable rows; or read from a replica with a consistent snapshot / a point-in-time export for large tenants).
4. **Stream to disk, never to memory**: keyset pagination (`WHERE id > last_id ORDER BY id LIMIT 5000`), write CSV chunks, roll the chunk every ~100k rows or ~100 MB, upload to object storage. Do **not** `OFFSET 20000000` — it scans and skips; keyset is O(1) per page.
5. **Manifest + signed URL**: when all chunks are uploaded, write a `manifest.json` (chunk list, row counts, checksum per chunk, total rows), then a single short-lived signed URL (or a zip) that expires in, say, 7 days.
6. **Notify** the user (email + in-app) with the link; the settings page shows job status (`queued → running → ready → expired`).

## 3. The hard parts the interviewer is looking for
- **"Complete and consistent" is a watermark problem.** Rows written while the export runs either belong to this snapshot or the next one — never half. State the watermark explicitly; a naive `SELECT` on a live table gives you something a compliance reviewer will call inconsistent.
- **Memory is the failure mode.** A 400M-row `fetchall()` kills the worker. Keyset pagination + a streaming writer keeps memory flat regardless of size.
- **Fairness between tenants**: one merchant with 400M rows cannot starve everyone else. Per-tenant concurrency limit (1 running job per user), a separate queue for "large" exports, and a chunk-level scheduler that yields between chunks.
- **Timeouts and retries**: each chunk is retryable on its own. Chunk upload is idempotent (overwrite by key). Job lease with a heartbeat and a timeout so a dead worker's job is picked up again, not lost.
- **Checksums**: hash each chunk and record row counts in the manifest so "the file arrived truncated" is provable.
- **File size**: chunked files + a zip or a manifest; the link points at the manifest, so the client reads a stable, complete export.
- **Read load**: export from a **replica**, not the primary; rate-limit the worker's reads so a 400M-row export doesn't saturate replication lag.
- **Expiry and cost**: object storage lifecycle rule deletes chunks after N days; the job row records `expired_at`. Re-export is cheap.

## 4. Storage and scale
- `export_jobs`: small table, indexed by `user_id, status`.
- Chunks: `s3://exports/{job_id}/part-00001.csv.gz` — include the compressible type in the key.
- A queue (SQS / Redis / Postgres `SKIP LOCKED`) hands jobs to workers; a scheduler promotes large jobs to a slower lane.
- For JSON: newline-delimited JSON (`NDJSON`) streamed the same way; one record per line so it's still streamable.

## 5. Failure modes worth naming
- **Worker dies mid-job** → job lease expires → another worker resumes from the last completed chunk (the manifest is the state).
- **Schema changes mid-export** → the job pins a schema version; the manifest says which one.
- **Replica lag** → the watermark is read from the primary at request time; the replica's snapshot is opened to that watermark, or the job waits until replica lag < threshold.
- **Huge single rows / files** (uploaded photos) → include a CSV of URLs, not the blobs inline.
- **Security**: the signed URL must be scoped to that user's export only, short-lived, and logged. An export link is a credential.

## 6. What a strong answer sounds like in 60 seconds
"Async job, watermarked snapshot, keyset-paginated streaming to chunked files in object storage, a manifest with checksums, a short-lived signed URL, per-tenant fairness, and expiry. On a replica so export load doesn't touch the primary. The follow-up I'd want is what happens to rows written after the watermark — they belong to the next export."

**Follow-ups to expect:** how do you export a tenant with 1 billion rows (shard by time, split into multiple jobs, parallel workers)? How do you guarantee the link can't be shared (single-use token, auth check on download)?
