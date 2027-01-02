# Design an app store: the system design interview breakdown

**The prompt:** "Design an app store for a mobile OS: developers submit apps and updates, users browse charts and search, installs are served from a CDN, and every install and rating feeds the rankings. Design it."

The interview is about **a publishing pipeline with human review**, **ranking that is expensive to compute and cheap to read**, and **downloads that are mostly a CDN problem**.

## 1. Clarify in one breath
- **Apps** are published by developers; a **release** is a version with binaries and metadata.
- **Charts** (top free, top paid, categories) are precomputed lists, read by everyone.
- **Installs** are the product event: download binary + record the install per user/device.
- **Ratings and reviews** are per user per app and feed the ranking.

## 2. Publishing: draft, review, live
- `app(app_id, developer_id, name, category, description, icon, status)`, `release(release_id, app_id, version, build_url, changelog, min_os, status (draft|in_review|approved|live|pulled), rollout_percent)`.
- The binary uploads to object storage in a separate request; the release references it. Signing (developer signature verified by the platform) happens once at upload.
- **Human/automated review** is a state machine: a queue of submitted releases, reviewers with a decision (approve/reject with reason). Reviewer and timestamp are recorded. The queue is the project-management side of the system; keep it simple.
- A release going live emits an event that updates the catalogue index, the CDN manifest, and the "what's new" feed.

## 3. Downloads are a CDN with a manifest
- The install client asks the API for a **manifest** for `(app_id, version, device_os, device_arch)`: the signed URL of the binary plus its hash and size. Manifests are cached per (app, version, os) at the edge.
- The binary is immutable per release: upload once, serve forever from the CDN by URL with the hash in the path. No invalidation needed.
- The API is still on the path for the manifest, so it must handle release-day spikes (a popular app's update): cache the manifest, rate-limit per developer is not needed, and the CDN absorbs the bytes.
- **Delta updates**: if the platform supports binary diffs, the manifest includes the diff from the previously installed version; diffs are computed at publish time per supported previous version and stored next to the full binary.

## 4. Install events and idempotency
- The client posts an install event: `(user_id, device_id, app_id, release_id, installed_at)`. Deduplicated per `(device_id, app_id, release_id)` — reinstalling the same version is not a new install for the installer count.
- Installs are high-volume write events; shard by `device_id`, append to a log, and aggregate downstream. The install count shown in the store comes from an hourly rollup, not a live count on the events table.
- Uninstalls are the same event shape with a type; retention metrics follow.

## 5. Rankings: batch, snapshot, explainable
- Ranking is a function of installs in a window, rating average and volume, recency, and sometimes a curated boost. It is computed by a scheduled job (hourly for charts, daily for categories), writing a **ranked list per chart** as an immutable snapshot.
- Chart reads are a single key lookup of a short list with app cards denormalised into the snapshot; this is why the chart is fast and why ranking can be as fancy as you like.
- Every snapshot stores the inputs (installs, ratings) so a ranking decision can be explained later — app developers will ask.
- Filtering (a user's region, age rating) happens at read time over the snapshot's small list.

## 6. Search and browse
- The catalogue index holds app name, developer, keywords, category, description, and a popularity input; updated on release and on chart refresh.
- Search ranks by text relevance with an install-derived popularity prior; category browsing is the chart list per category.

## 7. Ratings and reviews
- `rating(user_id, app_id, stars, updated_at)` with a unique key on `(user_id, app_id)`; the aggregate (count, average) lives on the app row and is updated in the same transaction or by a rollup job.
- Reviews are text + star, with developer replies as a child row. One review per user per app per version is the usual rule — state it.
- Review moderation is a queue with keyword filters; hidden reviews stop contributing to the average.
- The average on the app card comes from the app row, never from scanning reviews.

## 8. Developer side
- A developer console reads: releases and their status, install and crash rollups per version, review replies. All from rollups, never from raw event tables.
- Crash reports are grouped by fingerprint at ingest and stored as rollups per version; the app's "stability" metric on the store page comes from there.

## 9. Edges worth naming
- **Rollout percentages**: a release can be served to 10% of devices. The manifest request takes a stable hash of `device_id` and returns the new version only if the bucket is in the rollout — no per-device table.
- **Pulled apps** (malware, policy): a status flip on the app; the manifest endpoint returns "pulled" and the client can prompt uninstall. Cached manifests have a short TTL because of this case.
- **Paid apps**: purchase receipt validation happens at install time and is its own small service.

## 10. What the interviewer is listening for
- "Binaries are immutable and served from the CDN; the API only serves a manifest."
- "Charts are snapshots computed by a batch job with the inputs stored for explanation."
- "Installs are deduplicated events and counted through rollups; the install count is never a live count."
- "Rollout by hashing the device id — no per-device state."
