# Design a survey builder: the system design interview breakdown

**The prompt:** "A user creates a survey — text, multiple choice, rating, grid questions — adds skip logic and branching, sends it out, and reads responses as they arrive. Design it."

The interview is about **a document that is also a program** (questions with branching), **a response that must survive partial submission**, and **read models that are cheap even when millions of people answer**.

## 1. Clarify in one breath
- Author side: create a survey, add questions of several types, reorder, add logic ("if Q3 = Yes, go to Q7"), publish a version, share a link.
- Respondent side: open the link on a phone, answer over several minutes, come back later, submit once.
- Reader side: counts per option, completion rate, responses by question, export.
- Constraints: surveys can be edited after launch; a link can go to 100,000 people at once; responses are one per respondent (mostly).

## 2. The survey is a versioned document, not a row per question
- Store the whole definition as one JSON document `surveys(id, owner, status, current_version)` plus `survey_versions(survey_id, version, definition JSON)`.
- **Publishing freezes a version.** Respondents are pinned to the version they opened. Editing after launch creates version +1 in draft; the live link keeps serving the old version until you flip it. Otherwise a respondent mid-survey hits questions that moved, and your counts mix two different surveys.
- **Logic lives in the version.** "if Q3 = Yes → go to Q7" is stored as a rule attached to the question (`next_if`, `next_else`). The respondent client evaluates it to decide what to show next; the server re-evaluates on submit to know which questions were actually in scope.

## 3. Serving the survey: read-heavy, cache it hard
- `GET /s/{public_id}` returns the pinned version definition. This is 99% of traffic and it is the same for everyone → CDN in front, cache by `(public_id, version)` with a short TTL; purge on publish.
- **Do not require login.** A public link with an opaque `public_id` is the point. Anonymous responses need a response token, not an account.
- Personalised links (email invite `?r=token`) carry a respondent token; the token both identifies the invite and prevents one person answering twice.

## 4. Responses: append partial, submit once
- Each respondent gets a `responses(id, survey_id, version, respondent_token, status, started_at, submitted_at)` row created on first page load (status `in_progress`).
- **Save answers as they change**, not only on submit: a row per question answer in `answers(response_id, question_id, value_json)` upserted. People close the tab. If you only write on submit, the drop-off numbers you promised are lies.
- **Submit** flips status to `submitted` with a single conditional update (`WHERE status='in_progress'`) so a double tap cannot create two responses. Answers already saved are final; a submitted response is immutable (edits become a new response or an explicit amendment).
- **Validation on submit** re-runs required questions that were in scope per the branch path. Questions that were skipped by logic are allowed to be empty — this is the bug that bites: a strict "all required fields" check rejects a valid branch where Q7 was never shown.

## 5. Reading results without melting the database
- Raw rows are the source of truth; **counts are pre-aggregated**. On submit, increment counters per `(survey_id, version, question_id, option)` in a fast store (Redis or a counters table with upserts) — one write per answer, done in the same request or a queue consumer.
- `in_progress` responses feed completion and drop-off: count started, count reached each question. This is a funnel per question and it needs no new data, just carried counts.
- **Free-text** goes to the raw table and a search index; never aggregate it. Paginate responses by `(submitted_at, id)` keyset, never OFFSET over millions.
- **Exports** are a background job writing a CSV to object storage; never a synchronous query from the dashboard.

## 6. Failure and edge cases
- **Version flip mid-flight**: respondent opened v2, you published v3. Their submit is validated against v2 (the version on their response row), not current.
- **Duplicate submit from flaky mobile**: the conditional status update is the guard; the API is idempotent on `respondent_token`.
- **Bot flood on a public link**: rate-limit per IP + token bucket, and a simple proof-of-work or captcha only when per-IP submit rate spikes. Do not captcha every respondent.
- **Deleted question in a new version**: old responses still reference `question_id`; results view reads the version definition to label it. Never join answers to the live draft.
- **Partial answers left open for days**: sweep `in_progress` older than N days into `abandoned` so your completion numbers are honest.

## 7. What separates a strong answer
The versioning split (definition is a document, responses pin a version), partial saves with an idempotent submit, logic evaluated on the client for UX and on the server for validity, counters instead of live aggregates, and the honest funnel. Say that a survey editor is a small editor plus a small rules engine — and that most of the design is about what happens after publish.
