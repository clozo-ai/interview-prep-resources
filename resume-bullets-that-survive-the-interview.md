# Resume bullets that survive the interview

A resume is not a wish list. Every line is a question the interviewer will ask, and the ones they can only ask once are the weak ones. The bullets that get you hired are the ones that give the interviewer something specific to dig into and give you something specific to defend.

## The shape of a strong bullet

    Action verb + what you built + the constraint or the technology + the result, with a number

> "Cut the nightly invoice run from 9 minutes to 40 seconds by replacing a per-customer query with a single batched roll-up over usage events."

That bullet answers the four questions a reader has - what, how, how hard, so what - in one line. Compare:

- **Weak:** "Worked on the billing system and improved performance."
- **Weak:** "Responsible for the invoice pipeline. Used SQLAlchemy and PostgreSQL."
- **Strong:** the version above: the verb is a measurement ("cut"), the how is specific, the result is a number the interviewer will ask about (and you have the story ready).

## The four questions every bullet must pass

1. **So what?** A number in the result. If you do not have a number from the project itself, use a count (how many users, how many endpoints, how many days) or a time saved.
2. **How?** The mechanism, not the tool list. "Rewrote the query layer" is a mechanism; "used SQL" is not.
3. **Was it yours?** Interviewers will ask "what did you do?" Pick a verb that says it: wrote, designed, led, replaced, cut, shipped, debugged. "Participated in" is a bullet with no contribution in it.
4. **Can you talk about it for twenty minutes?** If not, cut it. A resume is an interview agenda, not an archive.

## Rewrites

| Before | After |
|---|---|
| "Built a REST API with FastAPI." | "Built a FastAPI service that serves 40 endpoints to 12k daily users, with p95 latency under 120 ms." |
| "Fixed bugs and improved code quality." | "Traced a memory leak in the ingestion worker and cut RSS from 3 GB to 400 MB, ending a weekly crash-report cadence." |
| "Led a team of 5 engineers." | "Led a 5-person team through a six-week migration, shipping it with three days of zero-downtime cutover and no customer-visible incidents." |
| "Wrote tests." | "Raised test coverage on the payments module from 31% to 82%, catching a rounding bug before it reached production." |
| "Familiar with Docker, Kubernetes, Kafka." | "Moved the deploy pipeline from a shared VM to Kubernetes; deploys went from a 40-minute manual run to a 6-minute automatic one." |

Skills sections are for keywords. Projects are for proof. Keep each to a single line, and put the two projects you can talk about most in the first third of the page.

## The "why is this here?" test

For every line, ask: **if I delete this, does anything get weaker?** Responsibilities ("attended standups") and tool lists ("used Jira") fail this test. Numbers and mechanisms pass it. When the page is too full, delete the bullets that describe your job rather than your work.

## One-line summary

The top of the resume gets eight seconds. Write the summary as a claim with a proof:

> "Backend engineer (4 years, Python/Postgres) who has run on-call for a billing service and cut its slowest endpoint by 90%."

That is the same claim your first bullet will prove. The reviewer then reads the bullets looking for the proof - which is exactly where you want them to look.

## Before you apply

- Count the numbers: at least one per bullet.
- Read each bullet aloud; if you stumble, it is too long.
- For each bullet, have the follow-up story ready (what you considered, what you rejected, what you would change).
- Check every technology you name: if the interviewer asks "why that one?", you need two alternatives you rejected.

---

*This guide is part of the [Interview Clozo](https://interview.clozo.ai/?utm_source=github&utm_medium=organic&utm_campaign=50ch&utm_content=IC-2026-12-31-20) interview-prep resources. For 2,500+ interview questions with worked answers, see the free library: https://interview.clozo.ai/q/?utm_source=github&utm_medium=organic&utm_campaign=50ch&utm_content=IC-2026-12-31-20*
