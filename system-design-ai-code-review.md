# Design an AI code review bot: the system design interview breakdown

**The prompt:** "Design a bot that reviews every pull request in an org of 2,000 repos and leaves comments within 2 minutes, without spamming: context-aware, deduplicated, and dismissible."

The interview is about **an event-driven pipeline against a rate-limited API, context assembly within a token budget, and quality gating so the bot is not annoying**.

## 1. Clarify in one breath
- Actors: PR author, reviewer humans, the bot (GitHub App with per-repo permissions), the model provider.
- Objects: `installation` (org), `repo` (settings: enabled rules, ignore paths), `pr_event`, `review_run` (base sha, head sha, diff, model, cost), `comment` (file, line, rule, fingerprint), `feedback` (resolved/dismissed/ thumbs).
- Targets: first comment on a small PR within 2 minutes; never two runs on the same PR head sha; a comment once dismissed on that line is not re-posted on the next push.

## 2. Event ingest and dedupe
- GitHub webhook → queue (per-repo partition key so one noisy repo cannot stall another). Some events arrive twice: key a `review_run` on `(repo_id, pr_number, head_sha)` and skip if it exists or is in-flight.
- Filter early: skip draft PRs, skip repos over quota, skip diffs over a size cap (or review file-by-file), skip paths that match `ignore_paths` (lockfiles, generated code, vendored dirs). A bot that comments on a `package-lock.json` diff is a bot people disable.
- On new pushes to an already-reviewed PR, review only the **incremental diff** since the last reviewed sha, not the whole PR.

## 3. Context assembly within the token budget
- What the model needs: the diff hunks, the full content of the touched files (bounded), the repo's `CONTRIBUTING.md` / review rules, and the PR title/description. Rank by relevance and truncate; give line numbers from the **new** file so comments can be anchored.
- Build a small symbol context: for each changed function, include its signature and the callers from the repo index (tree-sitter parse, cached per commit). Diff-only reviews produce comments like "this variable is undefined" that are wrong because the definition is in another file.
- Cost and time scale with tokens: a 20-file PR exceeds the budget, so split into chunks by file and review in parallel with concurrency capped by the provider's rate limit.

## 4. Posting comments well
- Model output as structured JSON: `[{file, line, severity, confidence, message, suggestion}]`. Validate every comment against the diff (file exists, line within a changed hunk) — unanchored comments get posted at file level or dropped.
- Deduplicate by **fingerprint** `hash(file, normalized_snippet, rule)` so the same issue re-found on the next push does not create a new comment thread; instead reply to the existing thread or resolve it if fixed.
- Severity gating: only `error`/`warning` with confidence above a threshold by default; a configurable per-repo cap (e.g. ≤ 8 comments per PR, sorted by severity) so the bot does not bury the human reviewer. Summarise the rest in one PR summary comment.
- Respect dismissal: if a user resolves a thread as "won't fix", store `(repo, fingerprint, dismissed_by)` and suppress that fingerprint for that repo (expire after 90 days so a re-introduced bug is caught).

## 5. Feedback loop and evals
- Track comment outcomes: resolved (fixed), dismissed, outdated, reacted. Weekly, compute acceptance rate per rule/category, and tune thresholds; offline, keep a labelled set of PRs to evaluate prompt/model changes before rollout (golden set regression).
- Rollout: shadow mode first (comments collected but not posted) on a few repos, compare against human review to calibrate confidence before enabling.

## 6. Reliability and limits
- GitHub API rate limits are per installation and per repo: token bucket per installation, and a queue priority (new PRs before re-reviews). Back off on secondary rate limits and respect `Retry-After`.
- The model provider is the slow dependency: hard timeout per chunk (e.g. 25s), a cheaper model fallback for oversized chunks, and a run-level deadline so a PR posted at 17:59 still finishes.

**Trade-offs to name:** diff-only (fast, cheap) vs full-file context (accurate, costly); comment everything (max coverage, annoying) vs gate by confidence and cap; per-push incremental (cheap) vs whole-PR re-review (may repeat); inline comments vs one summary.

## 7. Follow-up that separates candidates
"The author pushes a fix and the bot re-posts the same three comments." Answer: the fingerprint is keyed on the snippet, not the line number, so a line shift after an inserted line does not create a new fingerprint; the re-run checks the existing threads for that fingerprint, and marks or replies to them instead of opening new ones.

Full breakdown in the repo: `system-design-ai-code-review.md`.
