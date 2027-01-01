# "Tell me about a time you took a risk" — the interview answer that shows judgement, not recklessness

**The question:** "Tell me about a time you took a risk." Sometimes: "…a calculated risk", "…a gamble that paid off (or didn't)."

Interviewers use this question to see whether you can **name the downside, price it, and decide anyway**. A story with no downside isn't a risk. A story with no thought behind it is a gamble. They want the middle: you saw the odds.

## What they're really testing
- **Risk awareness:** you can say what could have gone wrong — and what it would have cost.
- **Ownership:** it was your call to take it (or your call to propose it), and you stood behind it.
- **Judgement:** you reduced the risk where you could (a pilot, a flag, a fallback), then moved.
- **Learning:** whether it worked or not, you can say what you'd do again.

## The structure (STAR, with the R doing heavy lifting)
- **S/T:** the decision in front of you, the constraint (deadline, cost, old system, unhappy customer).
- **Your call:** what you chose and why — name the risking option and one thing you rejected.
- **The odds:** the realistic bad outcome, what it would cost, and the cheap way you capped it (a feature flag, a reversible migration, a small pilot, a fallback plan).
- **Outcome:** what actually happened — honest numbers, and if it failed, what it taught.
- **Learning:** one line about how you now decide when to take a risk.

## A worked example (engineer switching a database)
"We had a 400 GB Postgres primary and a checkout that timed out at every peak. The team's plan was to wait a quarter for the platform team. I proposed we migrate to a managed Postgres with a replica cutover over one weekend — my risk was checkout downtime if the cutover or the failback went wrong on a Saturday night.
I capped it: ran a full restore and a dry-run cutover the week before, kept the old primary as a read-only fallback and wrote a one-command failback, and put a feature flag on the write path so we could send traffic back in under five minutes. The bad case was two hours of degraded checkout; the cost was roughly one weekend of orders.
It went through in 40 minutes of write downtime, and p95 checkout dropped from 1.9 s to 420 ms. I wrote a one-page postmortem of the process so the next team could copy it. If the dry run had shown the cutover exceeded an hour, I'd have postponed — I try to take risks I can walk back from."

Why it works: the downside is named with a cost, there's a cap and a failback, the outcome is specific, and the last line shows this wasn't a coin flip.

## A story where it didn't pay off
Equally fine — sometimes better, because it kills the "everything I do works" smell. Same structure, then: "the pilot showed it wasn't worth it, so we went back; the cost was two weeks, and what it saved us was six. I'd set the pilot closing bar earlier next time." End on the learning, not the failure.

## Risk types to draw from
- **Technical:** an early migration, adopting a new framework, deleting old code, cutting a dependency, a big refactor shipped behind a flag.
- **Product/process:** launching an experiment, killing a feature, changing a meeting or a review process against habit.
- **People/career:** taking on an unfamiliar project, a new team, speaking up about a problem, switching careers — keep the story professional and specific.
- **Customer/partner:** a pricing change, a pilot with a marquee customer, a commitment on a deadline you carved a plan for.

## Traps
- Answering with an adventure story (skydiving) when they asked about work judgement.
- "I don't really take risks" — sounds like you avoid decisions.
- A risk whose worst case was trivial ("I chose a different library") — say what it could have cost.
- No numbers and no cap: sounds like recklessness.
- Telling only the win — interviewers remember the honest "here's how I bounded it".

## If you're junior and haven't led a big risk
Take responsibility for a small one: proposing a different approach in a review, shipping behind a flag, running an experiment, taking the unfamiliar ticket. The question is about judgement under uncertainty, not size — name the downside honestly for your level.

## One sentence to remember
"Risks I take are ones I can walk back: here was the bad case, here was the cap, here is what happened — and here is how I'd decide next time."
