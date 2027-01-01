# "Tell me about a time you automated something": the answer that shows leverage

**The question:** "Tell me about a time you automated a manual process."
**What they are actually testing:** whether you notice repeated work, whether you finish the automation, and whether you measure the time you gave back. The magical word in the answer is **leverage** — the same task repeated by ten people is ten times the value.

## 1. Pick the right story
Choose a story where:
- The manual process was **repeated and painful** (a weekly report, a deploy checklist, a data backfill, a test that was done by hand).
- You were the one who **noticed** it, not just the one who was assigned it.
- There is a **before and after** you can name in hours or error rates.

Avoid "I wrote a script once" with no repeat cost; avoid a story where the automation took longer than doing it manually would have (unless you can say why that was still right).

## 2. The structure: STAR with the emphasis on the A and the R
- **Situation (2 sentences):** what the manual process was, how often, who did it.
- **Task:** the cost — "two engineers spent half a day every release week; the error rate was real, we'd missed a step twice."
- **Action (the bulk):** what you built, what you chose *not* to build, and how you got people to trust it.
- **Result:** hours saved per month, errors that stopped happening, and who uses it now.

## 3. A worked example
- **S:** "Every Monday someone rebuilt the weekly metrics spreadsheet by hand from four exports. It took about three hours and two releases ago we shipped a stale number to the board."
- **T:** "I wanted it done before the next Monday and I didn't want to own it forever."
- **A:** "I scripted the four exports into one query and scheduled it to email a generated sheet every Monday at 6am. The important part was trust: for the first four weeks I ran it side by side with the manual version and diffed them, so the team could see they matched. Then I wrote a one-page runbook and handed the schedule to the team's on-call so it wasn't my pet project — I made the failure mode loud instead of silent: if a query fails, the email says so rather than sending an empty sheet."
- **R:** "Three hours a week became zero, and the stale-number class of bug went with it. Two other teams copied the pattern for their own weekly reports, so it saved roughly 15 hours a month in total. I learned that the automation is the easy half — getting people to trust it and handing it off is the real work."

## 4. Make the leverage explicit
- **Quantify**: hours per week, people affected, errors prevented. Say how you estimated if you didn't measure exactly ("about").
- **Name the multiplier**: "it wasn't three hours for me, it was three hours for every analyst on the team".
- **Show the design trade-off**: what you deliberately didn't automate ("I didn't try to auto-fix the bad rows; I made the job fail loudly and notify a human, because the failure mode that caused the board mistake was silence").
- **Show it survives you**: the schedule lives on the team, there's a runbook, it's not a laptop cron job. Interviewers love "and it still runs without me".

## 5. Follow-ups and how to handle them
- *"Did it break?"* — yes, say how. "A schema change broke the query in month three; because the failure was loud, the team fixed it the same day and I added a schema test to the runbook."
- *"How long did it take to build?"* — a real number. "About a day and a half; the side-by-side comparison was half of that and worth every minute."
- *"Why didn't you just ask ops to do it?"* — the answer is the leverage: a human fix here is permanent cost, an automation is one-off.
- *"What would you automate next?"* — have an answer: the next-highest repeated task and the bar you'd apply (repeat frequency × error cost × human time).

## 6. What not to do
- Don't claim the whole team's work as yours — say "I built it, and the team adopted it".
- Don't skip the result, and don't inflate it. "Three hours a week" is credible; "saved millions" is not.
- Don't make the automation itself sound heroic — the interviewer wants the judgment: noticing, prioritizing, handing off.
- Don't tell a story where the automation failed and you abandoned it — unless you can say why stopping was the right call.

## 7. The 20-second version
"Every Monday someone rebuilt the weekly numbers by hand — three hours and a stale number reached the board once. I scripted the exports into a scheduled generated report, ran it beside the manual version for four weeks to prove the outputs matched, made failures loud instead of silently empty, and handed the schedule to the team's on-call with a runbook. Three hours a week became zero, two other teams copied it, and it still runs without me. The lesson was that trust and handoff are the real work, not the script."
