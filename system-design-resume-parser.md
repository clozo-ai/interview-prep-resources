# Design a résumé parser and candidate matching system: the system design interview breakdown

**The prompt:** "Design a service that parses uploaded résumés into structured fields, and ranks candidates for a job description."

The interview is about **messy, adversarial documents**, **extraction you can audit and correct**, and **ranking with an explanation**.

## 1. Clarify in one breath
- Actors: recruiter, candidate (uploads the file), the job's hiring manager, the ATS that consumes the output.
- Objects: `document` (upload + layout + text), `resume_version`, `extracted_profile` (skills, roles, dates, education, contacts), `job`, `match_score` with reasons.
- Targets: a 50-page PDF or a scanned image parses in seconds; a recruiter can see where each field came from and fix it; the same input produces the same extraction version.

## 2. Ingest is where most bugs live
- Accept PDF, DOCX and images. Store the original immutable, compute a content hash, and cache the extracted text by hash so re-processing a duplicate costs nothing.
- PDF text extraction is order-dependent; multi-column layouts interleave lines. Keep layout signals (line boxes, columns) so parsing can reconstruct sections; scanned PDFs go to OCR with a "low confidence" flag on every string it produces.
- Files are untrusted: parse in a sandbox with a timeout and size limit; never execute macros.

## 3. Extraction as a pipeline of versioned stages
`text normalization -> section segmentation -> entity extraction -> date normalization -> validation`. Every stage records its version and confidence, so the output of an old parser can be replayed and a regression is caught by a test corpus of anonymised résumés.
- Dates are the classic trap: "2021–Present", "Jan '20", "3 years". Normalise to `(start, end_or_present)` with a `resolution` field saying how it was derived, and never invent a duration.
- LLM extraction may be used for free-text summaries and skills, but structured fields (company, title, dates) should be extracted deterministically where possible, with the LLM as a fallback and the source span recorded.

## 4. A taxonomy for skills and titles
- Skills are matched against a normalised taxonomy with aliases and implied skills (e.g. "React" implies "JavaScript"). The taxonomy is versioned; storing the taxonomy version with an extraction lets you re-score without re-parsing.
- Job titles are mapped to a seniority ladder per function, so "Engineering Manager" and "Lead SWE" are comparable for matching.

## 5. Ranking with reasons
- Score = weighted combination of explicit skill match, title/seniority fit, years in relevant function (from normalised dates), location and availability. Each component returns a reason string and the evidence spans.
- Avoid the black-box trick: the recruiter must see why a candidate ranked third — "strong Python match, no Kubernetes, 2 years less seniority". Also expose fairness guards: do not use protected attributes, and check stability when names or schools are removed.

## 6. Corrections and feedback
- Recruiter corrections are stored as overrides against the extracted field, not edits to extraction. Overrides are training signal and are applied on top of the model output, so a re-parse never loses them.
- GDPR-style deletion is by content hash and profile id; ensure derived indexes are purged too.

**Trade-offs to name:** deterministic extraction with LLM fallback (auditable, brittle on odd formats) vs LLM-first (broad coverage, inconsistent); caching by hash (cheap re-runs) vs storage; explainable scoring (trust) vs learned ranking (accuracy).

## 7. Follow-up that separates candidates
"An OCR error turned a 2019 graduation into 2013 and the candidate dropped out of the shortlist." Answer: OCR-derived fields carry low confidence; low-confidence dates never fail a hard requirement on their own — they are flagged for review, and the score band reflects uncertainty.

Full breakdown in the repo: `system-design-resume-parser.md`.
