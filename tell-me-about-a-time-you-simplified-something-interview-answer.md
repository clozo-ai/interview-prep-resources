# "Tell me about a time you simplified something": the interview answer that shows judgment, not laziness

**The prompt:** "Tell me about a time you simplified something that had become complicated."

Interviewers ask this to hear whether you can see **where complexity actually costs**, whether you can **sell a reversal** to people who built the old thing, and whether the simplification **held** — or crept back.

## 1. What a strong story has — four beats
1. **The cost was real and measurable.** A release checklist with 41 steps, a config with 300 flags, a service with 5 ways to do the same call, a monthly outage caused by a path nobody understood. Name what the complexity *cost*: hours, incidents, onboarding time.
2. **You found the source, not the symptom.** The symptom was "people forget step 30". The source was two systems that should have been one. Saying "I traced why the checklist kept growing" is the judgment.
3. **You made the change and took the risk.** Simplifying usually means **deleting**, which is socially harder than adding. Say who used it, how you proved they didn't need it (usage data, grep, interviews), and how you de-risked removal (feature flag, shadow period, one-way door).
4. **It stayed simple.** The new path was shorter *and* the old one couldn't come back — a lint rule, a removed dependency, a single entry point. Complexity that returns in three months wasn't simplified, it was postponed.

## 2. A full example answer (adapt it, don't recite it)
*"Our deploy process had a 41-step runbook and still had a bad release every few weeks. I asked why step 17 existed and the honest answer was that nobody knew, so I read the runbook against the actual scripts for a day and found that 22 of the steps were manual workarounds for two scripts that didn't quite fit together. I proposed collapsing them into one script that did the backup-then-swap atomically, which meant deleting the old one — three teams used it in their own pipelines, so I ran it in shadow mode for two weeks and compared outputs before switching anyone. The checklist went from 41 steps to 9, the next six releases had no bad deploys, and I added a CI check that fails if a new manual step is added without a test. What I'd do differently is talking to the on-call engineers first — two of them had noticed the same thing months earlier and I spent a day rediscovering it."*

Now map it: measurable cost (41 steps, bad releases), the source (two incompatible scripts), the deletion with social risk (three teams, shadow mode), and the guardrail (CI check so the steps don't return). Note the honest "what I'd do differently" — interviewers trust it more than a flawless story.

## 3. Traps to avoid
- **"I just removed a lot of code."** Simplification must be about *outcomes* (fewer steps, fewer incidents) not line count.
- **Making it a story about other people being stupid.** "The previous team over-engineered it" is a red flag; you inherited a system built for conditions that had changed — that's the generous, senior framing.
- **Simplification that broke someone.** If you removed something and a customer complained, owning that in the story is fine — say how you caught it and what the net win was.
- **No measurement.** "It felt cleaner" isn't evidence. "Onboarding dropped from two days to an afternoon" is.

## 4. Follow-ups you should be ready for
- *"What did you leave complicated on purpose?"* — the good answer names a boundary you chose not to touch because it wasn't yours or because the cost of the change outweighed the benefit.
- *"How did you get buy-in for deleting something?"* — data on usage, a shadow run, a reversible rollout, and one respected person who agreed early.
- *"What would you simplify here?"* — have something concrete ready about your current or last system, and say how you'd know it worked.

## 5. The one-line version
"A good simplification story has a cost you can measure, a root cause you traced, a deletion you got people to agree to, and a guardrail that keeps the complexity from coming back."
