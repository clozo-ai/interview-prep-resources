# Design a content moderation system: the system design interview breakdown

**The prompt:** "Design moderation for a platform where users post text and images. Bad content should be caught before it spreads, but good posts should not sit in review for an hour."

The shape is **a fast pre-publish classifier for obvious cases, an async deep review for the rest, a queue for humans, and an appeals path with an audit trail**.

## 1. Clarify in one breath
- Content types: text, images, links, maybe video. Policies: spam, abuse, NSFW, illegal, impersonation.
- Choices that change everything: **post-moderation** (publish, remove later) vs **pre-moderation** (hold until approved). Most platforms use a hybrid: auto-publish when the model is confident, hold when it is not.
- Cost of mistakes is asymmetric: letting bad content through is visible and viral; wrongly blocking a user's post is a support ticket and lost trust.
- Scale: millions of posts/day, spikes during events; humans to review maybe 1-5% of it.

## 2. Two lanes: fast synchronous check, slow deep check
- On submit, the post goes through a **light synchronous check**: exact-duplicate and link-spam heuristics, a small text classifier (<100ms), a blocklist, user reputation. Result within the request: publish, hold, or reject with a reason.
- The **deep check** runs asynchronously on a queue: bigger multimodal model, OCR on images, context from the thread. If it later disagrees, the post is hidden and the author notified. This is the post-moderation lane, and it keeps publish latency low.
- Thresholds per category: spam can be aggressive; abuse against a specific person needs care. Store the model version and score on the decision so you can replay when a model changes.

## 3. The human queue is a product too
- Items flagged by the model go to a priority queue ordered by reach and uncertainty (a post by a 1M-follower account gets looked at first; a post the model is 51/49 on matters more than a 99% spam).
- Reviewers see the content, the thread, the author's history and the model's reason; each decision writes `(item, reviewer, label, policy_version, ts)` - this is your audit trail **and** your future training data.
- Reviewer throughput is measured; backlog and age of oldest item are the two queue metrics that matter. If queue age exceeds a target, the auto-publish threshold relaxes.
- Reviewer wellbeing: rotate exposure to the worst categories and cap it per shift; it is a real systems constraint (attrition makes the queue slow).

## 4. Appeals and consistency
- Every action creates a **case** the author can appeal with one click; an appeal goes to a different reviewer (or a second pass) with the original decision visible.
- Consistency: the same content should get the same label regardless of who reviews. Periodic **golden sets** (known-good/known-bad items seeded into the queue) check reviewer calibration; a reviewer who disagrees with the gold set too often is re-trained.
- Transparency: authors see the rule that was applied; a "why was my post hidden" panel cuts appeals.

## 5. Feedback loop and drift
- Human labels feed back into model training on a schedule, with a held-out set to catch regressions before rollout.
- Watch for distribution shift: new slang, new spam patterns around events. Track the false-positive rate on a sampled human-reviewed set weekly, not just the model's offline AUC.
- Spam is adversarial: bad actors adapt. Rotate features, weight recent data, and keep rule-based backstops (link velocity, account age, device) for the zero-day pattern before the model retrains.

## 6. Follow-ups you should expect
- *"A famous account posts something borderline."* Priority queue by reach, plus an option for the author to request a fast re-review. Automatic takedown until reviewed if the category is high-risk.
- *"The model service is down."* Fall back to heuristics + a higher share of human review, or a temporary pre-moderation for new accounts. Say what degrades: latency and queue length, not correctness.
- *"Coordinated spam campaign."* Cluster by content hash / near-duplicate (simhash), a signal seen N times in a minute is spam regardless of the per-item score.
- *"How do you know it works?"* Precision/recall on a human-labelled sample, appeal overturn rate, time-to-takedown for known-bad, queue age, false-positive complaints per 10k posts.
- *"Video?"* Sample frames + audio transcript into the same text pipeline first; escalate to frame-level model only if the cheap pass is unsure.

## 7. What good sounds like
"A fast synchronous pass catches obvious spam and blocklist hits and decides publish or hold; everything else publishes and gets a deeper multimodal check asynchronously, which can hide it later. Flagged and uncertain items go to a priority queue ordered by reach and model uncertainty, with reviewers writing decisions, policy version and reasons to an audit log that doubles as training data. Every action is appealable to a second reviewer, and golden-set items keep calibration honest. Model version and scores are stored so decisions can be replayed."
