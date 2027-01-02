# Design an audio transcription service: the system design interview breakdown

**The prompt:** "Design a service that takes an uploaded audio file (a call, a meeting, a podcast), returns a timestamped transcript with speakers, and handles files of any length."

The interview is about **long-running jobs over big files**, **a pipeline with stages that fail independently**, and **output that is useful (timestamps, speakers) rather than just text**.

## 1. Clarify in one breath
- Input: an audio object in blob storage (uploaded, or delivered by a webhook from a recording provider), language hint optional.
- Output: a transcript with word-level timestamps, speaker turns, and confidence per segment.
- Typical file: 30 s to 3 hours. Jobs are asynchronous; the client polls or gets a callback.
- Targets: no file lost, jobs resumable after a worker dies, costs bounded per minute of audio.

## 2. Ingest and normalisation
- Upload completes → an event carries the blob path, duration probe, and a content hash. Deduplicate on the hash so the same file processed twice returns the same transcript.
- Normalisation stage: convert to 16 kHz mono, split channels if stereo (often already two speakers), detect language if not given.
- Long files are **chunked with overlap** (e.g. 30 s windows, 2 s overlap) so words at boundaries are not cut; chunk ids and offsets are stored so the final transcript can be stitched back into original timeline positions.

## 3. Pipeline stages as a DAG
- Stages: `normalise -> transcribe(chunks, parallel) -> diarise -> align -> merge -> finalise`. Each stage reads its inputs from storage, writes outputs keyed by job id and stage, and records completion.
- The orchestrator keeps job state as a state machine (`queued -> prepping -> transcribing -> diarising -> merging -> done | failed`) with a retry budget per stage.
- Chunks are independent work items in a queue, so a 3-hour file is hundreds of parallel tasks; a failed chunk is retried alone, not the whole file.

## 4. Diarisation and alignment
- Diarisation answers "who spoke when" with speaker clusters (`speaker_1`, `speaker_2`) — not names; naming is a separate optional step.
- Aligning diarisation turns to word timestamps assigns each word a speaker; overlaps are resolved and stored with a confidence so the UI can mark uncertainty.
- Optional summarisation reads the merged transcript; it never edits the transcript.

## 5. Model serving and cost
- Transcription model runs behind a batch inference queue with per-tenant concurrency limits; GPU workers scale on queue depth. If the model is one of several providers, keep an adapter and a per-language routing policy.
- Estimate cost from duration before running; an over-budget file fails early with a clear message instead of after an hour.
- Keep the model id and version with the transcript, because re-running with a new model gives different text.

## 6. Delivery and search
- The merged transcript is written as JSON (segments, words, speakers) plus a plain-text view; a webhook notifies the client, and a signed URL grants time-limited access.
- For search, segments are indexed with timestamps so a hit jumps to the right second; the audio is served through signed URLs, never a public bucket.

## 7. Trade-offs to name
- **Chunked vs whole-file transcription:** chunking parallelises and bounds memory but needs overlap and stitching; whole-file is cleaner and slow and memory-hungry.
- **Diarise then align vs joint model:** separate stages are swappable and debuggable; a joint model is more accurate and harder to operate.
- **Store words vs segments:** word timestamps enable karaoke-style playback and cost storage and complexity.

**The one line to land:** transcription is a chunk-parallel pipeline with a job state machine, where every stage writes immutable artifacts keyed by job and chunk so any part can be retried alone.
