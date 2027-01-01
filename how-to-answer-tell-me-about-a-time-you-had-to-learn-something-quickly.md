# "Tell me about a time you had to learn something quickly": the answer that shows how you learn

**The question, verbatim:** "Tell me about a time you had to learn something new quickly."

The interviewer is not impressed by the thing you learned. They are watching **how you learned it** — because that is what you will do in week one of the job.

## What a weak answer sounds like
- "I'm a fast learner." (A claim.)
- "I read the docs and figured it out." (No method, no evidence of speed.)
- "I already knew most of it." (Undermines the question.)

## The structure that works: Gap → Plan → Proof
1. **Gap (1 sentence):** what you did not know, and the deadline that forced it.
2. **Plan (2–3 sentences):** the specific order you learned in — smallest working example, then docs, then the source or a person. Name the first thing you shipped.
3. **Proof (2 sentences):** what was working at the end, with a number or a date.

## A worked example (adapt, don't copy)
> "We had to move a service onto Kubernetes in three weeks and I'd never run anything on it. I gave myself two days to be dangerous: I deployed the simplest possible container to a local cluster, broke it on purpose to learn what the error messages meant, then read the docs only for the pieces I'd hit. By day three I had our staging service running with a health check and a rollback. The part I got wrong first was networking — I'd assumed services were reachable the way they are on a VM — so I wrote that down for the rest of the team. We shipped to staging in ten days and production on day nineteen, and I wrote a one-page runbook that the next person used."
>
> "My rule is: get the smallest thing working first, then read just enough to explain why it worked — and write down the thing that surprised me."

Why it lands: a method you can apply to anything, a concrete artefact (the runbook), and a moment of surprise you turned into documentation.

## If you're early career
A course project, a hackathon, an on-call shift where you learned a tool at 2am — any of these work if you name the order you learned in and the first thing you got working. The learning loop matters more than the scale.

## Follow-ups you should expect
- *"What did you learn that you still use?"* Name a transferable thing — a debugging habit, a way of reading docs — not the tool.
- *"What would you do differently?"* One honest adjustment: "I'd have asked someone for a 15-minute walkthrough on day one instead of day four."
- *"How do you know you learned it properly?"* You could teach it, or you shipped something with it, or you wrote the runbook someone else followed.
- *"What's something you're learning right now?"* Have a real answer ready — it shows the habit is current.

## The 30-second version to rehearse
"Smallest working example first, break it to learn the errors, read docs only for what I hit, then write down what surprised me. That's how I went from never using Kubernetes to running our staging service in three days."

---
*More answers like this: [interview.clozo.ai/q](https://interview.clozo.ai/q/?utm_source=github&utm_medium=repo&utm_campaign=repo-guides&utm_content=learn-quickly)*
