# Design an online quiz platform: the system design interview breakdown

**The prompt:** "A platform runs timed quizzes for 500,000 students at once. Each student gets the same questions in a different order, answers autosave, a timer ends the attempt, and a crash must not lose your answers. Design it."

The interview is about **per-student state**, **autosave with conflict rules**, and **the deadline being a server fact**.

## 1. Clarify in one breath
- A **quiz** has **questions**; an **attempt** is one student taking one quiz, with its own start time and deadline.
- Answers are **per question per attempt**, saved as the student works; finalisation happens at submit **or** when the timer ends.
- 500k students at once is a **write** problem (autosave) far more than a read problem.
- A crash / refresh must restore the student's attempt exactly.

## 2. Attempt state: the thing that must survive
- An attempt is a row: `attempt_id, quiz_id, student_id, started_at, expires_at, status (in_progress|submitted|expired), question_order, score`.
- `question_order` is generated **server-side at start** (shuffle seed stored), so refresh restores the same order and nobody can claim the quiz was different.
- Answers live in their own table: `(attempt_id, question_id, answer, updated_at, version)` with a unique key on `(attempt_id, question_id)`. Upsert on save.

## 3. Autosave that doesn't lose work or overwrite newer
- Save on a **debounce** (every change after 1-2 s idle) and on **navigation between questions**; the client keeps a **local draft** (localStorage/IndexedDB) so a lost request is retried, and shows "saved at HH:MM".
- **Last-write-wins is wrong** for multi-tab: include a **client sequence number / version** per answer; accept a write only if its version is newer than the stored one. That's one conditional upsert.
- Finalisation is a **single transaction** that marks the attempt submitted and freezes answers; a later autosave is rejected because the attempt is no longer in progress.
- A single attempt is small and never shared: shard by `student_id` or `attempt_id`, so autosave is a point write on one shard.

## 4. The timer is a server rule
- The countdown the student sees is **cosmetic**; the server stores `expires_at = started_at + duration` and rejects answers with `now() > expires_at` in the same conditional write.
- Grace window: allow a few seconds of network latency past the deadline (e.g. accept while `now() <= expires_at + 5s`) and say why.
- **Auto-submit at expiry**: do not depend on the client to send a submit. A sweeper (or the read path when the student returns) finalises attempts past `expires_at` from whatever answers were saved. This is the difference between "lost my answers" and "I ran out of time".
- Server clock is the only clock: never trust a client timestamp for the deadline.

## 5. Reading questions at scale
- The quiz paper is the same for everyone: cache it hard (CDN/Redis) with a version, and deliver it once at start; the per-student view is just an order + the paper.
- A burst at exam open (500k logins in 60 s) is the peak: queue or rate-limit starts per quiz, pre-warm the cache, and make start **idempotent** — a student clicking twice gets the same attempt, found by unique `(quiz_id, student_id, active)`.

## 6. Grading and results
- Auto-graded questions: grade in a worker after submit (or incrementally) — not inline in the submit request if the quiz is large.
- Free-text answers: queued for grading, attempt results stay `pending` with partial scores visible.
- Results are read once per student after release: cache per attempt, publish at a set time (release_at) by flipping a flag, not by recomputing.

## 7. Edges and integrity
- **Two tabs**: same attempt id, version rule decides; show a "this attempt is open elsewhere" banner.
- **Reconnect**: client sends its highest known version per answer; server returns newer ones — a two-way delta.
- Extension/accommodation: `expires_at` is per attempt, so an extension is a single row update.
- Proctoring and anti-cheat are product extras — mention them, don't rebuild them.

## 8. What separates a strong answer
Per-attempt state with a server-generated question order, autosave as a versioned conditional upsert with a local draft fallback, the deadline enforced server-side with a grace window and auto-finalisation from saved answers, idempotent start, and grading off the request path.
