# How to explain a project in an interview without drowning in detail

*Draft IC-2026-12-31-08 · Pillar 5 (career development). Format: long-form article or LinkedIn post. Targets: Hashnode, GeeksforGeeks, Indie Hackers, LinkedIn, Bluesky thread (condensed).*

---

Most candidates lose the "tell me about a project" question in one of two ways.

Some give the tour: the technology, the framework, the migration, every dead end. Three minutes later the interviewer still does not know what changed because of it.

Others give the summary: "we built a service that processes invoices." Fifteen seconds. Now the interviewer has nothing to ask about, so they ask something safer and harder: a puzzle.

The candidates who do well do neither. They answer in a spine, and they let the interviewer choose where to go deeper.

## The spine: five sentences, in this order

1. **Context.** What the system was and who used it, in one sentence.
2. **Constraint.** What made it hard: the load, the deadline, the legacy code, the team size.
3. **Decision.** What you chose and why - and what you chose against.
4. **Result.** What changed, with a number if you have one.
5. **Lesson.** What you would do differently, or what you learned about the system.

That is the 60-second version. Almost every strong answer follows this shape, whether the project was a migration, a new feature, a bug hunt or a research result.

Here is what it sounds like filled in:

> "The nightly invoice run took about nine minutes and reconciliation could not start until it finished. The slow part was one database query repeated per customer over the same usage events. I batched the roll-up into a single pass and ran old and new side by side for a week, comparing every invoice line. The run went from nine minutes to about forty seconds, and reconciliation now starts an hour earlier on month-end. If I did it again I would add the event-count metric before the change, not after, because it took a week to find the real cost."

Five sentences. Notice how many doors it opens: why that query, how you verified, what the metric was. The interviewer picks the door. That is the point.

## The 5-minute version is a map, not a monologue

When the interviewer wants more, resist narrating chronologically. Offer the structure:

- "There were three decisions that mattered: the data model, the cutover, and the rollback. Want me to start with the data model?"

Now they choose. Every time you give them a choice, you look like an engineer who has already thought about the problem instead of someone reciting a wiki page.

## What the interviewer is actually scoring

- **Ownership.** "We" is fine for context, but the decisions should be yours. If the team of eight did it, say which part was yours.
- **Judgment.** A decision without alternatives sounds like luck. "We used X because Y, and not Z because the team already had Z running" is a trade-off they can score.
- **Clarity.** If you cannot explain it in plain words, they assume you cannot explain it to a stakeholder either.
- **Measurement.** A number - latency, cost, error rate, time saved - is evidence you know what changed. No number is fine: say so honestly, and say what you would measure next time.

## Mistakes that cost offers

- **Naming tools instead of decisions.** "We used Kafka" tells them what you downloaded. Why Kafka, and why not the queue you already had, is the answer.
- **Hiding the failure.** A story about a rollback, done well, is stronger than a story about a smooth launch. Interviewers remember honesty longer than they remember architecture diagrams.
- **Skipping the constraint.** Every decision is easy in a system with no load, no deadline and no legacy. The constraint is what makes your choice impressive or reasonable.
- **Going long by default.** Past two minutes without a prompt, you are usually losing the room. Look for a nod and ask which bit they want.
- **Borrowing stories you cannot defend.** They will ask one follow-up question per layer. A project you lived through survives that; a story you memorised does not.

## Questions that follow, and how to be ready

- *"What would you do differently?"* Have one honest answer, tied to a decision you already described.
- *"How did you measure it?"* If you did not, say what you would measure now.
- *"Who else was involved?"* Names are not needed; roles and your part in the decisions are.
- *"What was the hardest part?"* Pick a technical or coordination problem with a real trade-off, not "the deadline".
- *"Why not X?"* Have one alternative ready for the main technical choice.

## A pre-interview checklist

For each project on your resume, write the five-sentence spine. Then write one alternative you rejected, one thing you would do differently, and one number you can defend. If you cannot fill all five sentences, you do not know that project well enough to lead with it.

Then say it out loud, timed. The gap between the story in your head and the story in your voice is always a surprise.

---

*Footer (adapt per platform): Free 2,500+ interview questions with worked answers — https://interview.clozo.ai/q?utm_source=<platform>&utm_medium=organic&utm_campaign=50ch&utm_content=IC-2026-12-31-08 · Realtime AI interview copilot for Mac and Windows: https://interview.clozo.ai/?utm_source=<platform>&utm_medium=organic&utm_campaign=50ch&utm_content=IC-2026-12-31-08*
