# Design resumable uploads for a 5 GB file: the system design interview breakdown

**The prompt:** "Users upload videos up to 5 GB from phones on flaky mobile networks. A 4 GB upload that fails at 95% must not start again from zero. Design it."

The interview is not about S3. It is about chunking, resumability, integrity and what the server remembers between attempts.

## 1. Clarify in one breath
- Max 5 GB, typical 200 MB. Mobile networks drop; users background the app.
- Upload should survive: app kill, network switch (Wi-Fi → 4G), tab reload, a laptop sleeping.
- The client can retry a single chunk; the server can run several chunks in parallel.
- Only the uploader may resume — the session is authenticated and scoped.

## 2. The flow that survives the follow-ups
1. **Initiate** — client sends `filename`, `size`, `content_type`, `sha256` (if cheap to compute) and gets back an `upload_id`, the `chunk_size` (e.g. 8 MB) and the number of parts.
2. **Server-side session row** — `upload_sessions`: `upload_id`, `user_id`, `size`, `chunk_size`, `parts_expected`, `status`, `expires_at`. Optionally pre-create the multipart upload in object storage.
3. **Upload parts** — client uploads `PUT /uploads/{upload_id}/parts/{n}` with the raw bytes (or a pre-signed URL to object storage). Each part has its own checksum (`Content-MD5` / `x-checksum-sha256`). The server stores `(upload_id, part_number, etag, size, checksum)`.
4. **Resume** — after a crash, `GET /uploads/{upload_id}` returns the list of part numbers already stored with their ETags/sizes. The client skips them and sends only the missing ones. **The server is the source of truth for progress**, never the client's local state.
5. **Complete** — `POST /uploads/{upload_id}/complete` with the list of `(part_number, etag)`. The server assembles (or calls `CompleteMultipartUpload`), verifies total size and the whole-file hash, marks the file `ready`, and returns a file id.
6. **Abort / expire** — `DELETE /uploads/{upload_id}` or a TTL job aborts sessions older than 24 h and frees the parts.

## 3. The hard parts the interviewer is looking for
- **Idempotent parts.** Re-uploading part 7 overwrites part 7. Same key, same bytes → same result. A retry after a timeout is always safe.
- **Integrity per part and at the end.** Per-part checksum catches a corrupted chunk at 3 MB instead of after 5 GB. The final whole-file hash (or a checksum-of-checksums) proves the assembled object is what the client sent.
- **Parallel parts, bounded.** Four to eight parts in flight; each part is retryable independently. Progress = bytes acked, not bytes sent.
- **Pre-signed URLs so bytes don't touch the API.** The API handles metadata and sessions; object storage handles the bytes. Pre-signed per-part URL, short TTL, re-issued on demand.
- **Resume window and race.** Two devices resuming the same `upload_id` can upload the same part; last write wins, and the ETag stored is the one from the completion list. TTL cleans up abandoned sessions.
- **Sessions are cheap to expire.** Parts cost storage; a lifecycle rule + TTL keeps garbage bounded. Never leave orphaned 5 GB assemblies.
- **Complete is a single atomic step.** Either the file exists and is marked ready with its hash, or it doesn't exist. If `complete` fails because a part is missing, return which part numbers are missing — the client resumes those.
- **Dedupe by content hash.** `sha256` on the session lets a repeated upload of the same file return the existing file id without moving bytes.

## 4. Failure modes worth naming
- Chunk 17 fails midway → the client retries chunk 17 only; parts 1–16 stand.
- Network switches → new TCP connection, same `upload_id`, `GET` the parts, continue.
- App killed after the last byte, before `complete` → session still `uploading`; user reopens, `GET` shows all parts present, client calls `complete` immediately. No re-upload.
- Server crashes between storing part and acking → client retries the part; idempotent overwrite.
- Whole-file hash mismatch → return `409` with the hash; the client re-sends (or the server names the bad part via per-part checksums).

## 5. What to name as alternatives
- **TUS protocol** (`HEAD`/`PATCH` with `Upload-Offset`) solves offset-based single-stream resumption; good when you want a standard and no parallel parts.
- **S3 multipart** is the storage primitive: `CreateMultipartUpload`, `UploadPart`, `ListParts`, `CompleteMultipartUpload`, `AbortMultipartUpload` — the API above is a thin session layer over exactly that.

## 6. The 60-second version
"Client initiates an upload with size and hash; server creates an upload session and hands back an upload_id and chunk size. Client uploads fixed-size parts to pre-signed URLs, each with its own checksum; server records each stored part. Resume is a GET that lists stored parts, so a crashed upload continues with the missing parts only. Complete lists the parts and ETags, verifies size and whole-file hash, then atomically marks the file ready. Parts are idempotent, sessions expire by TTL, and the bytes never pass through the API."
