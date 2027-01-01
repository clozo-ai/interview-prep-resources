# "Tell me about a time you led a project": the answer that shows ownership

This question is about one thing: whether you can move work forward without authority over people. The interviewer wants a story where *you* took a goal that was not a task list, broke it down, made the hard call, and the team actually shipped. "Lead" here does not mean "manager".

## The four-part structure

1. **The situation and the stakes** - in two sentences, so the interviewer knows what was on the line.
2. **The first decision** - something you chose with incomplete information. This is what shows leadership, not the shipping.
3. **How you got people with you** - the disagreement, the priority call, the plan that made it safe for others.
4. **The result, and what you would do differently** - real numbers if you have them; a mistake if you have one.

Aim for 90 seconds. Most candidates talk for four minutes about the project's features and never mention a decision they made.

## A worked example

Role: mid-level backend engineer, no formal lead title.

> "Our checkout page had a 4-second p95 and the team had three different ideas about how to fix it - a rewrite, a caching layer, or something more surgical. Nobody had checked where the time actually went, so my first decision was to spend a week on a breakdown before anyone committed to a design. I instrumented the three slowest calls, found that 70% of the latency was a single pricing query that recalculated from scratch on every item update, and took the finding back to the team with a small fix that could ship in a week.
>
> The senior engineer still wanted the rewrite, so we compromised: ship the query fix first to buy a quarter, then revisit the design with the time series we'd now have. I wrote the proposal, ran three short reviews to get everyone's objections written down, and we shipped it in a sprint. Checkout p95 went from 4.1s to 1.3s and the recall rate on the pricing path dropped to zero. The thing I would do differently: I should have called the disagreement with the senior engineer earlier and in person instead of letting it run in the review thread."

Why it works: the lead action is a *decision under uncertainty* (measure first), then the plan that brought a sceptic along, then a number, then a misstep.

## Picking the story (before the interview, not during)

Do the braindump to find a project where:

- **You were not the most senior person and it still moved because of you.** That signals leadership more than a senior project does.
- **There was a real fork in the road.** A project with no decision is just a task list.
- **Something went wrong and you handled it.** "And then it was smooth" is a fine result but a weak story.
- **The impact is measurable.** A number that is yours and that you can explain.

From your last 2-3 years, pick three such projects and keep those stories ready. Map each one onto these four parts.

## The leadership signals the interviewer listens for

- **You decided.** Saying "we decided" about everything is the most common way to lose points here.
- **You made it possible for others to decide.** Reviews, a document, a written plan.
- **You managed up.** Informing your manager, and exercising judgement about when to escalate.
- **You owned the outcome, including the parts you did not own.** "The API broke in staging and that was on me to get our schedule right."

## Follow-ups to prepare for

- "What did you do when X pushed back?" - have the specific disagreement ready; a story without friction sounds sanitised.
- "What was your hardest decision in it?" - the answer is in part 2 of your story; practise saying it in one sentence.
- "What would you do differently?" - an honest answer with a specific behaviour change reads as seniority.
- "How did you measure success?" - the number and how you chose it.
- "What did *you* do that someone else could not have?" - this is the "so what?" question; answer it without making it about taking credit.

## What to avoid

- **"I led the team"** with no mechanism - how, exactly?
- **Reciting the project plan** instead of the decisions in it.
- **The blame version** - if the story is about how the team failed and you were right, it lands badly; it is your story, not the team's trial.
- **Thirty minutes of context** - two sentences then the decision.

Practise this one out loud until you can tell it in a minute without notes; it is the story most likely to set up the rest of the loop. If you want to check your version against what interviewers push on, the free question library at [interview.clozo.ai/q](https://interview.clozo.ai/q?utm_source=github&utm_medium=organic&utm_campaign=50ch) has the breakdowns, and Interview Clozo is the real-time AI interview copilot for Mac and Windows that maintains this repository.
