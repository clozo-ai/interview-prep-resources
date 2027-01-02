# Design a plagiarism and similarity checker: the system design interview breakdown

**The prompt:** "Students submit essays; the system returns a similarity report showing which parts match other documents, with sources. Millions of documents, thousands of submissions a minute at deadline time. Design it."

The interview is about **near-duplicate detection at scale on text: shingling and fingerprints, an inverted index, and a report that is fast while the corpus is huge**.

## 1. Clarify in one breath
- Actors: student (submit), instructor (reads report), the corpus (past submissions, a web crawl, journals), the indexer (adds documents).
- Objects: `submission` (text, author, assignment, status), `document fingerprint` (shingles or winnowed hashes), `match` (submission, source, spans, score), `corpus document` (id, source type, text or hash set).
- Targets: report in seconds to a couple of minutes at deadline peak; matches with spans, not just percentages; index of billions of shingles; sourcing the match to the exact document.

## 2. Text normalization before anything clever
- Normalize: lowercase, strip punctuation and extra whitespace, handle encoding, optionally strip stop words for some passes but keep them for span reporting. Keep an offset map back to the original text so spans in the report line up with the student's essay.
- Short passages matter (a copied paragraph), so do not only compare whole documents. The unit is a **shingle**: k consecutive words (k around 5-8 is typical). A copied 30-word paragraph yields many matching shingles even if the rest of the essay is original.

## 3. Fingerprinting and the inverted index
- Hash each shingle (a rolling hash makes this linear in text length). A document of 2,000 words gives ~2,000 hashes. Storing all of them for a billion documents is huge.
- **Winnowing** (or minhash with banding) keeps only a subset of hashes per document (e.g. the minimum in each window of w shingles) while guaranteeing that any sufficiently long shared passage still shares at least one kept hash. That reduces the index by an order of magnitude with a bounded loss of recall.
- The index is inverted: `hash -> posting list of document ids (and position)`. For a submission, look up each fingerprint, count how many source documents share it, and take the top candidates by overlap (this is a candidate generation step, never the final answer).
- Shard the index by hash prefix so a submission's lookups fan out predictably; posting lists are sorted, compressed and appended as new documents arrive.

## 4. Scoring and reporting spans
- For the top candidates, compute the real overlap: align shingle positions to find contiguous matched runs, merge them into passages, and attribute each passage to its source document and URL. Report: overall similarity percent, per-source percent, and the matched text with source.
- Exclude the obvious false positive: the assignment's own prompt (or quoted material and references) should not be counted. Store the assignment's prompt fingerprint and the submission's bibliography range, and exclude both from the reported similarity.
- Ranking: weight longer contiguous matches more than scattered shingle hits; cap the number of sources shown (top 10) with the rest in a summary.

## 5. The deadline spike and the index write path
- At deadline, thousands of submissions arrive in minutes. Submission is asynchronous: accept the upload, return an id, process on a queue with priority. The student sees "checking" and the report appears when done; a worst-case SLO (say 10 minutes at peak) is stated explicitly.
- New submissions are indexed after they are checked so later submissions can match earlier ones. Indexing at that volume is append-heavy; use a log-structured store or a search engine's inverted index with batch refresh. A submission only needs to be searchable by the time the next wave arrives, so a small refresh delay is fine.
- Precomputed corpus (web crawl, journals) is indexed offline and updated in batches; temporal scope: compare against documents available at submission time so a student is not matched to a copy posted later.

## 6. False positives, languages and abuse
- Quotations and common phrases: ignore shingles that appear in more than a small fraction of documents (a stop-list of very frequent hashes) - they add noise and false positives.
- Multiple languages: shingling is largely language-agnostic if tokenization handles scripts; a small language-specific normalization for CJK (character n-grams rather than words) is the usual fix.
- Abuse: resubmission of the same essay by different accounts is caught because the first is in the corpus; a student editing spacing or synonyms on a few words is still caught by shingle overlap. A paraphrase-only rewrite defeats shingles - name that limit honestly and mention embeddings as a stretch for semantic similarity.

## 7. What the interview is really checking
- Shingles and a normalized offset map, not whole-document hashing.
- Winnowing/minhash to shrink the index; an inverted index sharded by hash and posting lists.
- Candidate generation from the index, then exact span alignment and attribution for the report.
- Excluding the assignment prompt and references to avoid false positives; frequent-hash skip lists.
- An asynchronous queue and expected SLO for the deadline spike, and the write path that makes each submission searchable for the next one.

**Trade-offs to name:** all shingles (high recall, huge index) vs winnowed/minhash (much smaller, small recall loss); synchronous report (feels instant, backlog at peak) vs async with SLO (scales, user waits); precomputed static corpus (cheap to query) vs live web indexing (fresher, far more work); shingles only (precise spans, misses paraphrase) vs embeddings (semantic, no clean span, expensive).

## 8. Follow-up that separates candidates
"At the deadline 6,000 essays arrive in 10 minutes and each check needs 0.5 seconds of index lookups, plus 200 students pasted the same template from the course page." Answer: submissions go on a queue with workers scaling by queue depth, priority by assignment deadline, and the SLO of minutes is communicated; the frequent-hash skip list removes the course template's shingles so it is not the top match for everyone; each processed essay is indexed immediately after so the 6,000 can match each other in arrival order, and the report shows spans against the earlier copies.

## 9. The 60-second summary
Normalize text and fingerprint word shingles, keep a winnowed subset for index size, and store an inverted index sharded by hash; for each submission look up fingerprints to generate candidates, then align positions to produce matched spans, attribution and a similarity score; exclude the assignment prompt, references and very frequent hashes to cut false positives; process asynchronously with a stated deadline-peak SLO and index each submission after checking so later ones can match it.
