# "Tell me about a time you made a mistake": the interview answer that earns trust

**The prompt:** "Tell me about a time you made a mistake." It sounds like a trap. It is a trust test: can you name something real, own it without theatre, and show that you changed something afterwards?

## What the interviewer is actually scoring
- **Ownership** — you say "I" for the decision, not "we" for the mistake and "I" for the fix.
- **Judgement about severity** — a real mistake with real consequences, not "I worked too hard".
- **Learning that stuck** — a process change, a check, a habit, not "I learned to be more careful".
- **Not self-flagellating** — nobody wants a person who spends the answer apologising.

## The answer structure (45–90 seconds)
1. **The situation, in one sentence.** What you were doing, the stakes, your role.
2. **The decision, in first person.** "I decided to…" — the mistake is the decision, not the weather.
3. **The impact, honestly.** "It cost us X" — a day of a rollout paused, a customer-visible error for 40 minutes, a missed date. Quantify without dramatising.
4. **What you did in the moment.** Detect, tell the right people early, fix, communicate. This is where "I raised it myself" does more than any adjective.
5. **The change that prevents the repeat.** The checklist, the test, the guardrail, the review step, the alert — something a new hire could follow.
6. **One line on how it still shapes how you work.**

## A worked example
"My second month in the team I was asked to speed up the nightly reconciliation job. I led the team to bolt a materialised view onto the read path thinking it would shave hours. It did: the job went from 6 hours to 40 minutes. But the view updated on write, and the write path tripled latency during peak. We saw it in the dashboards that evening. I flagged it in the morning incident review myself, proposed rolling it back that day, and it came out. The job was slow again for a week while I did it properly: a change feed and an incremental run.
After that I started timing every optimisation against the write path before shipping it. It's a two-minute check — 'what touches this on the write side?' — and we now have it in the PR template for performance work. I still reach for the bold fix first. I just measure the blast radius first now."

## The mistakes to avoid
- The humble-brag. "I care too much." It reads as unable to name a real error.
- The blaming story that only documents someone else's failure.
- The catastrophic story with no learning. Interviewers ask "and what changed?" immediately and it has to be a *system*, not a promise.
- The old story with no recent answer. Keep one from the last year or two, current enough to show the change still holds.

## Common follow-ups
- *"What would you do differently?"* — Name the check, then the person you would have asked earlier. "I'd have pulled the on-call engineer into the design review before writing the code."
- *"How did you know it was your mistake?"* — Show the reasoning. "The dashboards only changed after my deploy; I checked the timestamps rather than assuming."
- *"How did you tell people?"* — Early, plain, no blame. "I said what broke, what I was doing about it, and when I'd report back."
- *"Did you get in trouble?"* — Honest and calm. "No — my manager cared that I owned it and fixed the cause."

## The 3-sentence version
"Early on I made a call that looked faster and still hit the goal, but it quietly tripled write latency; I spotted it in the dashboards that evening and raised it myself the next morning. We rolled it back and I rebuilt it properly."
