# "Tell me about a time you failed" - how to answer without flinching

This question is not looking for a failure. It is looking for what you do *after* one: whether you can name the cost, find the cause in your own decisions, and change something so it does not happen again. Candidates lose it in two ways - a fake failure ("I worked too hard") or a real one told like a confession with no lesson.

## The four sentences

1. **The failure, plainly.** What you were responsible for and how it went wrong.
2. **The cost.** Who was affected and how much - a launch slipped, a customer waited, a rework took a month.
3. **Your part.** Not what the vendor did or how under-resourced the team was; the specific decision you made that made it worse.
4. **The change and the proof.** What you changed afterwards, and one time it was tested and held.

## Worked example

A backend candidate, on a migration:

> "I was responsible for moving our user-service from a monolith to a service. We tested performance for weeks but I underestimated the auth flow - it made two extra calls to the monolith per request, and I had only load-tested with cached sessions. On the day we shifted 10% of traffic, p99 went from 180 ms to 1.4 s, and we rolled back after about 20 minutes. The cost was a day of the team's time and a delayed cutover. The part that was mine: I never wrote down the assumptions behind the load test, so nobody caught it in review. After that I started writing a one-page 'what the benchmark assumes' section in every migration plan, and the next two services launched without a spike."

Why it works: real, specific, numbered, and the lesson shows up in a behaviour, not a platitude.

## What to listen for in a follow-up

- **"What did your manager say?"** Answer it honestly - it shows whether the story survived contact with the people involved.
- **"What would you do differently now?"** Concrete steps, not "communicate better".
- **"How do you know it's fixed?"** A later project where the same risk appeared and was caught.

## Choosing the story

- It should be **meaningful** - more than a missed ticket - but not a career-ending scandal.
- It should be **over** (not "we are still failing at this").
- It should be **yours** - the decision, the responsibility, and the fix are all things you did.
- It should show one of these: you shipped something without being sure, you skipped a check that mattered, you misjudged a scope, you did not raise a risk early enough.

## What to avoid

- **The disguised strength.** "I fail because I'm a perfectionist."
- **No cost.** If nothing bad happened, it is not a failure.
- **Blame in the wrong places.** "The vendor's API was terrible" tells the interviewer you would describe a problem the same way in a postmortem.
- **The over-rehearsed answer.** If it sounds like a rehearsed story with no tone of reflection, interviewers discount it.

## A second variant: "the work went fine but the process was wrong"

You can also tell a failure where the result was okay but the process was not: *"We shipped on time, but I changed the data model in the last week without telling QA, and the next release was the one that broke."* It works when the interviewer pushes for something other than a lifetime low.
