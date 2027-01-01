# "How do you handle failure?": the interview answer that shows you own the recovery

**Why interviewers ask it.** They are not asking for your darkest hour. They want to hear whether you can be trusted with something that breaks: do you see it early, do you say it out loud, do you fix the cause, and do you change something so it does not happen again. A vague "I stay calm and work hard" answer proves none of that.

**The shape (about 90 seconds).** Name a real failure that was yours — a deadline missed, a change that broke something, a decision that turned out wrong. Then walk four beats:

1. **What happened** — one or two sentences, concrete: the change, the impact, who noticed.
2. **What you did in the moment** — how you found out, what you told whom and how fast, what you did to stop the bleeding.
3. **What you found afterwards** — the cause, in your own words, without blaming a person or a tool.
4. **What you changed** — a check, a test, a habit, a conversation that made the same failure harder next time. End with what you now do differently.

**What a strong answer sounds like.**
- "We shipped a pricing change on a Thursday; I had skipped the canary step because the change looked small. By Friday morning, about 4% of orders had the wrong discount. I saw it in the support queue before the dashboard showed it, told the lead within ten minutes, and we rolled back in twenty. The cause was a config flag I had set per environment and forgotten. After that, I added a pre-deploy checklist item for flags and a smoke test that compared a sample of orders against the expected price. I have not skipped a canary since."
- Notice what is and is not there: no melodrama, no villain, no "I'm a perfectionist". The failure is real, the recovery is specific, the fix outlives you.

**Common traps.**
- *A fake weakness.* "I care too much" is not a failure. Pick something with a cost attached.
- *The blame answer.* "The QA team didn't catch it" tells the interviewer you will blame others when it is your turn.
- *No fix.* If the story ends at the rollback, the interviewer cannot tell whether you learned anything. Say what changed in how you work.
- *A catastrophe you didn't cause.* If you were not the owner, choose another story — they are testing your ownership, not your luck.
- *Too long.* Two minutes at most. The interviewer will ask for the details they care about.

**Questions they might follow up with.** "What did your manager say?", "How did you know it was fixed?", "What would you do differently — and did you actually do it?" Have a straight answer for each; the last one is where your fix should come back into the story.

**How to practise it.** Write your answer out in four lines — happened / did / cause / changed — and say it aloud twice. Then trim it to 90 seconds. Record yourself and check that you said the word "I" for the decision and "we" only for the team effort.

**One line to take with you.** Interviewers forgive failure; they do not forgive not noticing it, not telling anyone, or not changing anything afterwards.
