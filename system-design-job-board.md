# Design a job board: the system design interview breakdown

**The prompt:** "A job board lets employers post roles, lets candidates search and apply, and sends alerts when a matching job appears. It has 2 million live jobs, gets crawled by Google all day, and must stop spam postings. Design it."

The interview is about **search over changing listings**, **apply once and remember**, and **abuse control on the write side**.

## 1. Clarify in one breath
- **Employers** post, edit, and expire **jobs**; **candidates** search, save, alert, and **apply**.
- Reads (search, job page, crawl) dwarf writes (postings, applications) — the search read path is the system.
- Each job has an **expiry** and an **owner**; the same role may be reposted, which complicates dedupe.
- Spam is a first-class requirement, not an afterthought.

## 2. The job record and its lifecycle
- A job is a row with `employer_id, title, description, location, salary_range, status (draft|live|expired|closed), posted_at, expires_at`. Status transitions are explicit; a live job past `expires_at` is flipped by a sweeper and disappears from search on the next refresh.
- **Post → moderation → live**: a new job goes live provisionally but is checked by a moderation worker (keyword rules, duplicate detection, employer reputation). Downgrade to `under_review` if flagged; never block publishing on a human.
- Editing a live job **re-indexes** it: write the row, then emit an indexing event; the search index is eventually consistent with the row.

## 3. Search that doesn't melt
- A dedicated search index (or a filtered relational query for small scale) — explained as a **denormalised document per job**: title, company, location, tags, salary, posted_at, freshness score.
- Search is **read-heavy and bursty**: cache hot queries (role + city) for 30-60s; common filters (remote, senior) get their own precomputed sets.
- Ranking: relevance plus **freshness** and an quality signal — but be honest that ranking is a product decision driven by data, not something you invent on a whiteboard.
- **Crawl/SEO traffic** is the largest source of reads: serve job pages as statically rendered/cached HTML with a versioned cache keyed by job id, and a `sitemap` regenerated periodically from the live set.

## 4. Apply: idempotent and remembered
- An application is `(job_id, candidate_id, resume_version, cover_note, created_at)` with a **unique constraint on (job_id, candidate_id)**; applying twice returns the same application, not a duplicate email to the employer.
- The application is written to our DB and delivered to the employer as a **notification/job on a queue**; delivery retries are idempotent, keyed on application id.
- **Candidate's profile and resume** are the source of truth, not the application — the application stores a versioned reference so the employer sees what was sent.
- Employer inbox and status updates (viewed, shortlisted) are the **same event log**, so candidates can see state without us emailing on every transition.

## 5. Alerts and matching
- "Saved search alerts": store the search criteria with a `last_seen_at`; a scheduled job runs the same index query, dedupes against `last_seen_at`, and fans out. Doing it as a **query per saved search** is fine for the long tail — and you can batch by identical queries.
- Email/notification delivery is async and rate-limited per candidate; a candidate with 40 alerts a day is a bug, not a feature.

## 6. Spam, dedupe, and abuse
- **Duplicate posts**: fingerprint the job (normalised title + company + location + salary band) and flag near-duplicates of an employer's live jobs.
- **Employer reputation** (verified domain, payment, past job quality) gates posting limits — new employers get a lower quota and moderation sample.
- Rate limit posts per employer and per IP; scrapers hitting job pages get their own cached path so they never touch the DB.
- A candidate **applying twice to the same job** after a repost is a new application only if the job id changed — be explicit about what identifies a job.

## 7. What separates a strong answer
Job lifecycle with explicit expiry and moderation, a denormalised search index that is refreshed from an event stream, statically cached job pages for crawl traffic, a unique `(job_id, candidate_id)` application that is safe to retry, async delivery, and a named abuse layer on the write side.
