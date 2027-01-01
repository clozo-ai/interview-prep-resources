# Design a video transcoding pipeline: the system design interview breakdown

**The prompt:** "Users upload a 2GB video. Within a couple of minutes it should be playable at different qualities on any device. Design that pipeline."

The trap is answering "run ffmpeg on a server". The interviewer wants **queueing and parallelism**, **idempotent retries**, **the output format the player actually needs (HLS/DASH segments)**, and the **cost** of transcoding every uploaded minute.

## 1. Clarify in one breath
- Assume ~5,000 uploads/hour at peak, average 3 minutes and 500MB each.
- Outputs: a ladder of resolutions (240p → 1080p), HLS (`.m3u8` + `.ts`/`.m4s` segments) for streaming, a thumbnail sprite, and an MP4 download.
- "Playable fast" means: a low-res preview plus the first segments ready in under ~60s; full ladder in a few minutes.
- Money question: transcoding is CPU-bound; per-minute cost is the metric to optimise.

## 2. Upload path
1. **Resumable direct upload** to object storage: the client asks the API for a **presigned multipart URL**, uploads in parts, and on completion calls `POST /uploads/{id}/complete`.
2. The API checks the manifest (parts, size, checksum) and writes a `video.uploaded` event to a queue. Upload is separate from transcoding so a slow upload fails alone.
3. Nothing is processed until the upload is confirmed complete — half-uploaded objects are garbage-collected after a TTL.

## 3. Transcode orchestration
- **Job queue** (SQS/Kafka) with a controller that **splits the work by segment**: a 3-minute video is chunked into ~10s segments (or GOP-aligned ranges) and each `(video, rendition, segment)` is a task. That is how a single long video finishes in minutes instead of an hour: you fan out across hundreds of workers.
- Workers are **stateless containers with ffmpeg**; they pull a task, fetch the source segment, transcode to one rendition, upload the segment, and ack. Scale the worker pool on queue depth.
- **Per-title encoding**: probe complexity first, pick a bitrate ladder for this title rather than a fixed one — cuts storage and bandwidth 20–40% on simple content.
- **Idempotency**: task key = `(video_id, rendition, segment_index, source_checksum)`. Workers write to a temp key and copy to the final key on success; a retried task overwrites the same deterministic path, so retries are safe.
- **Packaging**: once all segments of a rendition exist, a small packager job writes the `.m3u8` playlist (and a DASH manifest) pointing at segment URLs. Playback begins with the lowest rendition's playlist as soon as it exists — do not wait for the whole ladder.
- **Thumbnails**: a separate sampled job produces a poster frame and a sprite sheet for scrub previews.

## 4. Delivery
- Segments live in object storage behind a CDN; the player fetches the manifest, then segments in order, and **ABR (adaptive bitrate)** switches renditions based on measured bandwidth.
- Playlists are short-TTL cached (seconds); segments are immutable and cached forever.
- Signed URLs or tokenised CDN so only paying/authorised viewers stream.

## 5. Failure modes to name
- **Corrupt upload**: ffprobe fails on the source → mark video `failed`, notify the uploader with a retry, do not retry the transcode forever.
- **Worker dies mid-task**: the queue redelivers after visibility timeout; idempotent keys make the redo harmless.
- **One segment keeps failing** (bad bytes at offset): after N attempts, mark the rendition degraded, keep the others, and alert.
- **Retry storm / poison video**: cap attempts per task with a DLQ; a video that fails the DLQ does not block the queue.
- **Cost runaway**: cap concurrent renditions per video, use spot workers, and skip renditions nobody requests (e.g. 4K only on premium uploads).

## 6. Follow-ups
- *Live streaming?* Same packaging, but the source is a live RTMP/WebRTC feed split by a live packager, not an uploaded file.
- *How do you know a rendition is ready?* Per-video state machine: `uploaded → probing → transcoding (per rendition) → packaging → ready`, stored in a DB, events emitted at each transition; the API exposes it for polling/webhooks.
- *How do you store state?* A small SQL table per video with a JSON column of rendition states; the queue is the source of truth for in-flight tasks.
- *What do you monitor?* Queue depth, per-task p95 duration, transcode seconds per source minute, failure rate by stage.

## 7. The 60-second answer
"Client uploads via presigned multipart to object storage, then the API queues a `video.uploaded` event. A controller probes the file, picks a ladder, and fans out tasks per `(rendition, segment)` to stateless ffmpeg workers; task keys are deterministic so retries are idempotent. A packager writes HLS/DASH manifests per rendition as soon as its segments are complete, so playback starts on the lowest rendition early. Segments are immutable, CDN-cached; playlists short-TTL. State is a per-video state machine; failures go to a DLQ and notify the uploader. Scale workers on queue depth; per-title encoding and skip-unused renditions control cost."
