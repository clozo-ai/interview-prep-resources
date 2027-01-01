# Design crash reporting for a mobile app: the system design interview breakdown

**The prompt:** "Your app crashes on users' phones. Collect a stack trace, device info and the last few breadcrumbs, group identical crashes, alert when a new one spikes, and let the team see how many users are affected. Design the backend."

This is a classic "write-heavy, tiny payloads, noisy data, unbounded cardinality" design. The signature skill is the **grouping key** and the **rollups**.

## 1. Clarify in one breath
- Events: a crash = app version, OS, device model, stack trace, optional breadcrumbs and user id. Maybe 1-5 KB each.
- Scale: 1M crashes/day = ~12/s average, but a bad release can be 100× in minutes.
- Reads: a list of "issues" (grouped crashes) with counts and affected users, sorted by trend; a detail view with the stack and samples.
- Alerts: a new crash type, or a crash rate crossing a threshold right after a deploy.
- Must dedupe: the same bug on 50,000 phones is one issue with a count.

## 2. The grouping key is the interview
- **Fingerprint a crash server-side:** normalize the stack trace — strip memory addresses and line numbers where debug symbols are unavailable, keep module + function + class, take the top N frames (usually the app's frames, not OS framework frames), hash the normalized trace. Include the exception type.
- **Store the raw trace, and the fingerprint.** The fingerprint is the grouping; the first trace of a group is the canonical sample; others are linked (`issue_id`) so you can show "this is the same code path".
- **Versions matter:** the same stack trace across app versions can be the same issue — keep `app_version` as an attribute of the event, not in the fingerprint, so a regression shows as counts rising on a version.
- **Symbolication** (turning addresses into function names) happens server-side or in a worker with the debug symbols for that version — keep it offline from the ingest path; store unsymbolicated events and update the issue when symbols arrive.

## 3. Ingest pipeline
- **SDK** batches events (e.g., every 30 s or 100 events) and posts gzip'd JSON; it persists batches on disk so a crash during a crash doesn't lose the event.
- **Stateless ingest service** behind a load balancer: auth by project key, parse, attach server timestamp, drop obvious duplicates (a `event_id` uuid per crash) → **Kafka** partitioned by `project_id`.
- **Processor** consumes: normalizes and fingerprints, writes raw event to object storage (or a columnar store) and upserts into the issue table.
- **Backpressure:** if Kafka lags during a storm, sample events with a recorded sample rate; the SDK can also be told "send 1 in 10" so the phone doesn't spam.

## 4. Storage and rollups
- **Raw events**: object storage partitioned `project/date/hour` (Parquet), cheap, for detail views and re-fingerprinting after a symbol upload. Keep e.g. 90 days.
- **Events table** (ClickHouse / TimescaleDB): `project, issue_id, app_version, os, device, ts, user_id` — this is what you aggregate.
- **Issues table** (Postgres): `id, project, fingerprint, title, first_seen, last_seen, status(open/resolved/ignored), assignee`.
- **Rollups for the list view**: per issue per hour counts and distinct users (HLL), per version, per OS. The dashboard reads rollups, never raw rows.
- **Affected users** uses an HLL per issue per day — "~12,400 users (est.)" and exact when someone asks for the list of user ids (bounded).

## 5. Alerting
- **Spike detection** on the per-issue minute counts: compare the last 5 minutes to the same hour a day ago (ratio + minimum absolute count to avoid noise) → fire once per issue per window.
- **New issue** (first_seen within 10 min) → alert the release channel immediately; this is the deploy-regression detector.
- **Rate-based alert** per version: crash-free sessions percentage. Compute sessions from the SDK's "app opened" events — this is the metric that matters to a team ("v2.3 drops crash-free sessions from 99.6% to 97%").
- **Alert hygiene:** dedupe alerts by issue, resolve them automatically when rates fall, and keep an "ignored until" state so a noisy known issue doesn't page every hour.

## 6. Follow-ups to be ready for
- *"How do you re-group after uploading symbols?"* — New debug symbols can change the fingerprint for old events; keep raw events so a background job re-fingerprints a time range, and merge issues that collapse into one (keep an alias table `fingerprint → issue_id` so links and alerts survive).
- *"How do you stop a duplicate storm from a retry?"* — `event_id` dedupe in the processor with a sliding window; exactly-once isn't needed, "at most once per crash per day" is good enough and cheap.
- *"How does the count stay fast?"* — Aggregate on write per minute; the list view only reads materialized counts. A full scan over raw events happens only in the detail page's charts for a single issue.
- *"Multi-tenant load?"* — Kafka partition by project; one noisy project gets its own partition and rate limit. Rollups are per project so queries never cross tenants.
- *"What about privacy?"* — No user id required; hash it per project. Breadcrumbs may contain URLs — scrub with a regex at ingest, and allow a "no PII" project setting. Retention per project.

## 7. What to say first
"Stateless ingest → Kafka by project → processor that fingerprints each crash by normalizing and hashing the app frames of the stack trace and groups it into an issue. Raw events go to object storage; counts and affected users (HyperLogLog) go to minute/hour rollups in a columnar store; the issue list reads rollups only. Alerts fire on new fingerprints and on crash-rate spikes against a baseline, and debug symbols turn into symbolication plus a re-fingerprint job, backed by the raw events we kept."
