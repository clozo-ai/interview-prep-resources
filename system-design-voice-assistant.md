# Design a voice assistant pipeline: the system design interview breakdown

**The prompt:** "Design the backend for a smart-speaker assistant: user says 'set a timer for 10 minutes' or asks a question, the device streams audio, the assistant responds in under a second for commands. Support thousands of concurrent devices."

The interview is about **a low-latency streaming pipeline into speech recognition and intent handling, with barge-in and a strict latency budget**.

## 1. Clarify in one breath
- Actors: smart speaker (mic, wake word detection, speaker), streaming gateway, ASR (speech-to-text), NLU/intent router, skill/action service, TTS (text-to-speech), device/account registry.
- Objects: `session` (device, user, utterance id), `transcript`, `intent` (name, slots), `response`, `timer`/`reminder` state.
- Targets: wake word → audio response ≤ 800ms for local commands ("timer 10 min"), ≤ 1.5s for cloud queries; 10k concurrent streams; barge-in (user interrupts playback) must stop audio fast.

## 2. Streaming, not request-response
- The device detects the wake word locally, opens a bidirectional stream (WebSocket or WebRTC) to the gateway and streams audio frames with the session id. The gateway fans audio to ASR incrementally and returns partial transcripts to the device (so the screen/EQ can react).
- ASR endpointing decides end-of-utterance; a VAD-based endpoint is faster for short commands. Keep partial transcripts in the session; only the final transcript triggers NLU.
- The device sends an `utterance_id`; every downstream call carries it so retries are idempotent and logs can be joined end-to-end.

## 3. Intent routing: local-first, cloud for the rest
- Fast path for high-frequency local intents (timers, alarms, volume, music controls): the device or a local/intent model resolves directly, no cloud round trip. This is how you hit sub-second.
- Cloud path: NLU parses transcript → intent + slots, confidence check; if confidence low, a clarifying question ("did you mean...") rather than guessing. Built-in intents (timer, weather, questions) vs third-party skills: route to a skill service with an explicit interface (request/response schema) and timeout.
- Anything the user can say should either resolve, clarify, or be politely unsupported — never hang. Hard timeout on each hop (NLU 150ms, skill 400ms) with fallback "I didn't catch that".

## 4. Response path and barge-in
- TTS streams audio chunks back on the same session; the device starts playing the first chunk before synthesis finishes. For cached phrases ("Timer set for 10 minutes"), audio can be pre-synthesized templates with the slot filled in.
- Barge-in: the device detects speech while playing (echo cancellation) and sends a `barge_in` signal that cancels the current turn — backend stops TTS streaming and aborts skill calls for that `utterance_id`. Cancel propagation matters: a timer response arriving after barge-in must not override the new utterance.

## 5. Timers, reminders and state
- Timers and reminders are per-device (and per-user if multi-room) state with a fire time; store in a durable store and a scheduler with per-account alarms — a missed timer is the worst failure. If the device is offline at fire time, the device keeps its own local copy; backend record reconciles on reconnect.
- Account/device registry holds household + room mapping for "turn off the kitchen lights".

## 6. What the interview is really checking
- Streaming ASR with partials, endpointing, utterance id end-to-end.
- Latency budget allocation and local fast path.
- Timeout, clarify, fallback instead of indefinite waits.
- Barge-in and cancellation semantics; durable timers.

**Trade-offs to name:** on-device (fast, private, limited vocab) vs cloud ASR (better, latency); one model for all vs per-domain NLU; streaming TTS (fast start, cancelled audio) vs full synthesis (clean, slow); local timers (works offline, sync issues) vs cloud timers (single source, latency at fire time).

## 7. Follow-up that separates candidates
"User says 'set a timer for 10 minutes' and immediately says 'stop' — the speaker says 'Timer set for 10 minutes' anyway." Answer: the stop barge-in cancels the current `utterance_id` and TTS stream; the response already queued should be dropped client-side on barge-in, and the timer creation is idempotent per utterance so cancellation can roll it back or the second 'stop' cancels the timer explicitly. Clear ownership: barge-in cancels playback immediately, and the new utterance carries a fresh id.

## 8. The 60-second summary
Wake word on device → streaming audio session with utterance id → incremental ASR → local fast path for simple intents, cloud NLU/skills with timeouts and clarify → streamed TTS with templates → barge-in cancels turn → durable timer/reminder state per device.
