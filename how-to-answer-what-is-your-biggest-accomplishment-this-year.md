# "What is your biggest accomplishment this year?" — the interview answer that shows scope, not luck

**The question:** "What are you most proud of accomplishing this year?" or "What is your biggest accomplishment in your current role?"

It is the same question as "tell me about a time" — with a **multiplication**: they want to see that the thing was big, that you can measure it, and that you'd do it again.

## What they're really testing
- **Scope and ownership.** Did you lead it, or were you in the room? How much of the result is yours to claim honestly?
- **Impact that is measurable.** How do they know it worked? A number, a decision, a system now running without you?
- **Judgement under constraints.** "We had no budget, a deadline, a dependency on another team" — the constraints make it yours.
- **What you took from it.** A lesson or a repeatable method, not just a war story.

## The 60-second structure
1. **Headline (one line):** the result, with the number, before the story. "I cut our checkout error rate from 4% to 0.6% across two quarters."
2. **The situation and the obstacle:** one sentence on why it was hard — not a task, an obstacle.
3. **What you did — two or three moves.** Pick the ones that were yours, not the team's.
4. **The result, in evidence:** the number, the timeline, and what it changed for the company (revenue, retention, on-call load).
5. **What it taught you / what you'd do again.** Close the loop.

## A worked example (software engineer)
"My biggest one this year was cutting our checkout error rate from about 4% to under 1% in a quarter. The hard part wasn't the code: we had a payment provider dependency, an ops team that would lose visibility if we changed the logs, and only one engineer — me — on it. I did three things. First, I built a dashboard of the actual failures before touching anything — turns out 70% were timeouts to one API around noon, not a rare bug. Then I put a queue and a retry with idempotency in front of that call so a slow payment wasn't a failed payment. And I wrote a runbook so on-call could spot the pattern in ten seconds. The error rate dropped to 0.6% and support tickets about failed payments fell by about a third that quarter. The thing it taught me: I'd have guessed wrong without measuring first — so now my first PR on any incident is the dashboard, and that's become the team's habit too."

Why it works: the number is the headline, the obstacle is real, the moves are individual and specific, the result is measured, and the lesson is a behaviour that changed.

## For a non-engineering role, the same shape
"My biggest win was a channel where I inherited a 1.2× return on spend and took it to 3× in five months. The obstacle was that we had no data on which creatives converted — I tagged everything, found that one format was 80% of the return, and cut the rest so the same budget went into it. The result was a channel that now runs at nearly three times the return, and a weekly report the team still uses. What I took from it: most growth came from killing things, not adding them."

## Variations
- **Junior:** pick something where the scope matches — "I built a tool that saved my team two hours a week" is honest and strong if the number is real.
- **Senior:** make the leverage visible — a decision that unlocked others ("I talked two teams into a shared schema so we shipped a quarter earlier").
- **If you have to choose among several:** pick the one with a number, a real obstacle and your name on the moves — not the biggest title and the least evidence.

## Traps to avoid
- **Team achievement, no \"I\".** "We shipped a new platform" — what did *you* do?
- **No number.** If you genuinely cannot measure it, measure the next best thing: time saved, incidents removed, customers moved, decisions unblocked.
- **The heroic war story with no lesson.** A person who fixed it at 3 a.m. by replacing a disk is a hero; a person who built the alert is an engineer.
- **Something you can't talk about in detail.** They will ask "why was that so hard?" — choose one you can go three levels deep on.
- **Claiming the result alone.** Say \"the team shipped it; I owned the retry design and the dashboard\" — honest scope is more credible than a solo claim.

## One line to close with
"The thing I'm proud of isn't the number itself — it's that the fix is still running without me and the team kept the habit of measuring first."

## Related questions to be ready for
- "Tell me about a time you were proud of your work."
- "What is the achievement you'd highlight on your resume first?"
- "Tell me about a time you made an impact outside your direct responsibilities."
- "Tell me about a goal you set and exceeded."
