# Design an online exam proctoring system: the system design interview breakdown

**The prompt:** "Design the software that watches a candidate during an online exam: webcam, screen and audio, a live human proctor for many candidates at once, and an integrity report after the exam."

The interview is about **many unreliable media streams**, **real-time signal detection that must not decide guilt alone**, and **a review workflow whose evidence is immutable**.

## 1. Clarify in one breath
- Roles: candidate (in a browser), proctor (watches a pool of candidates), reviewer (reads the report afterwards), exam owner (sets rules).
- Events: `exam_started`, `heartbeat`, `violation_detected`, `proctor_flagged`, `exam_submitted`, `report_finalised`.
- Targets: a violation reaches a proctor in under 5 seconds, no recorded evidence is lost once the exam ends, every flag carries a timestamped clip.

## 2. The client is the weakest link
- The candidate's laptop camera and browser are untrusted: the client only uploads evidence and heartbeats, the server decides.
- A heartbeat every few seconds carries the exam id, sequence number and the last uploaded chunk id. Gaps in sequence numbers tell the report that the connection dropped instead of hiding it.
- Capture must degrade, not stall: if bandwidth drops, cut frame rate first, then resolution, and keep audio — audio is cheap and matters for the "someone is reading the answers" case.

## 3. Streaming media to the server
- Each media chunk is uploaded with a direct-to-object-storage URL (presigned), keyed by `exam_id/session_id/stream/seq`, so the API tier never proxies video bytes.
- Server-side detection runs per stream as a pipeline: face-presence in frame, multiple faces, gaze-off-screen, screen-share focus lost, voice activity, second speaker.
- Detections are events, not conclusions: each carries model version, confidence and the chunk id it came from, because model versions change and a report must be explainable.

## 4. Live proctors and a pool of candidates
- A proctor watches N candidates in one grid; a "needs attention" candidate shifts to the front when the detection score crosses a threshold.
- Assignment is a lease: a candidate is owned by exactly one proctor at a time, leases expire with a TTL so a disconnected proctor's candidates are re-queued.
- Escalation is a state machine: `flagged -> acknowledged -> chat_sent -> resolved`, and only the assigned proctor can move it, which prevents two proctors typing at the same candidate.

## 5. Evidence you cannot lose
- When a detection fires, the server pins the chunks covering `[t-15s, t+5s]` from each stream into a clip, storing the clip references on the event. Retention policy is applied later by a sweeper, never by the live path.
- Once the exam is submitted, the session is sealed: no new chunks accepted, a manifest of expected vs uploaded chunk ids is computed, and missing chunks are marked in the report.
- Object storage lifecycle keeps clips hot for a dispute window (say 30 days) then moves them to cold storage.

## 6. Post-exam report
- The report is a projection over events: timeline of flags with clips, stream health (dropped frames, reconnects), and a reviewer verdict per flag.
- Reviewer verdicts are append-only: a flag is `confirmed`, `false_positive` or `unreviewed`, and a candidate's final integrity score is computed from confirmed flags only.
- Re-running detection with a newer model is a backfill job that writes new events with a new model version; it never overwrites the originals.

## 7. Trade-offs to name
- **Stream everything vs upload chunks on event:** streaming is simpler for live proctoring; chunk-on-event saves bandwidth but leaves gaps in evidence.
- **On-device detection vs server-side:** on-device saves bandwidth and can be tampered with; server-side is trustworthy but needs every frame uploaded.
- **Auto-fail vs human review:** auto-fail is fast and unfair under false positives; a reviewer queue is the honest middle, and the system must make review cheap.

**The one line to land:** the client is a sensor that ships evidence with sequence numbers, the server turns frames into explainable versioned events, and a sealed session with pinned clips makes every integrity verdict something a reviewer can check.
