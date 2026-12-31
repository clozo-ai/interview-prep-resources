# "What is your greatest achievement?" - how to answer it in an interview

This question is not about your proudest moment. It is a test of whether you can pick the right story without being told which one, tell it in under two minutes, and make the interviewer's job easy.

## What the interviewer is really scoring

- **Judgement**: did you choose something relevant to this role, not just the biggest thing you ever did?
- **Ownership**: can they hear what *you* did, as opposed to what your team did?
- **Impact**: is there a number, and do you explain what it means?
- **Calibration**: do you describe a real achievement or inflate a routine task?

## The four-part structure

1. **Name it in one sentence.** "The thing I'm proudest of is cutting our checkout API's p99 latency from 1.4s to 180ms in one quarter."
2. **The situation and the constraint.** Two sentences. What was broken or blocked, and why it was hard (traffic, a legacy service, a deadline, a team that disagreed).
3. **What you did.** Three or four sentences, in decisions: what you measured first, the trade-off you chose, who you had to convince.
4. **The result and what you learned.** The number, then one line on what you would do differently or what it changed.

That is it. Roughly 90 seconds spoken.

## A worked example

> "The achievement I'd pick is taking our search service from 3.2s to 400ms at the same cost. Search was the main reason users abandoned the page, and we had one quarter before the holiday traffic peak.
>
> I started by measuring, and 70% of the time was a single query that joined four tables after the fact. I proposed denormalising into a read model updated by the event stream, which meant the listings team had to add one field to its payload - they pushed back, so I shipped it behind a flag for one category and showed the numbers after a week.
>
> It rolled out fully in five weeks. p95 went from 3.2s to 400ms and search-to-detail clicks rose by 12%. What I'd do differently: I'd have run the partial rollout for a second category sooner instead of waiting for the first read model to be perfect."

## Choosing the right achievement

Pick the story that matches the competencies in the job description. If the role is about scale, pick the load story. If it is about influence, pick the story where you changed someone's mind. Keep two more achievements in reserve - the interviewer may follow up with "tell me about another one".

Good candidates:
- a project you shipped that changed a metric;
- a fix that removed a recurring problem (an outage class, a manual process);
- a decision that saved money or time and was measurably better after;
- something you started that others now use.

Avoid:
- a purely personal makeover with no relevance to the job (unless the role values it directly);
- a team win where "we" never becomes "I";
- anything you cannot quantify even roughly.

## Follow-ups to rehearse

- "What was the hardest part?" - have the real obstacle ready, and what you tried first.
- "Why was that hard for you, not someone else?" - point at a skill this role needs.
- "What would you do differently?" - name a genuine lesson, not a humble-brag.

## The mistakes that sink this answer

- Repeating your resume in full.
- Choosing a story from ten years ago that no longer reflects how you work.
- No metric. If there is truly no metric, give a concrete before/after.
- A story so big the interviewer cannot tell what you personally did.

Write the four parts on one card, say it out loud three times, and trim until it fits in 90 seconds. That rehearsal is most of the score.

Free worked interview questions across companies: [interview.clozo.ai/q](https://interview.clozo.ai/q/?utm_source=github&utm_medium=organic&utm_campaign=50ch&utm_content=IC-2026-12-31-34)
