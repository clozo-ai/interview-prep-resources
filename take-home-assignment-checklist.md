# The take-home assignment: a checklist that gets you to the interview

A take-home is not a coding test. It is the first design review the team will have with you: whether your code is easy to run, easy to trust, and easy to change. Most candidates lose on those three, not on the algorithm.

## Before you write a line

- **Read the prompt twice and write down the requirements** in your own words. If there is a stated time limit (many are "no more than 4 hours"), believe it and plan to finish inside it.
- **Note the constraints you were given** - language, library bans, input format, how it will be run. Follow them exactly. An unbeatable solution in the wrong language is a fail.
- **Scout the skeleton first.** If there is a starter repo, run it before you change anything and note what is broken or missing.
- **Decide what "done" means.** Write a short list: the core requirement, one nice-to-have you will attempt only if the core is solid, and one thing you will deliberately leave out with a note explaining why. Interviewers like a candidate who can scope.

## While building

1. **Get an end-to-end path working first** even if it is crude: input in, output out, one happy-path test. Commit early so your history shows a working increment.
2. **Use small, honest commits.** "Add parsing for malformed rows" beats one 900-line commit called "solution".
3. **Handle the obvious edge cases** - empty input, one item, duplicate keys, bad types, large input. You do not need to handle everything; you need to have *thought* about it.
4. **Write a few real tests.** One per requirement, plus one for a bug you found while writing it. Tests that only assert a 200 response will not earn points.
5. **Keep the README updated as you go:** how to run it, how to run the tests, assumptions you made. If you use an AI assistant, say what you used it for in your final note.

## Before you submit

- **Run it from a clean checkout**, exactly as the README describes. Delete local state that is not committed.
- **Read your own diff.** Look for leftover debug prints, commented-out experiments, and TODOs you left in the middle of a function.
- **Write a two-paragraph note to the reviewer.** What you built, how you would extend it with more time, and what you consciously traded away. This is the highest-leverage five minutes of the assignment: it shows your reasoning, which is what the team is actually evaluating.
- **Check the submission instructions.** Link, branch, zip, or email - and make sure the reviewer has access.

## Common ways candidates fail

- **Feature sprawl.** Six half-finished features in the time limit instead of one complete one.
- **No run instructions.** The reviewer tries for four minutes and moves on.
- **No tests, or tests that assert nothing.** The reviewer cannot tell what is supposed to work.
- **Silent assumptions.** You assumed input is sorted, or that timestamps are UTC, and never wrote it down.
- **Going over the time limit by hours.** The prompt says it is a signal about prioritisation; take it at its word.

## After you submit

Add the assignment to your prepared stories: what requirement you cut and why, what edge case surprised you, and what you would do differently. Interviewers almost always ask "tell me about your take-home", and a candidate who can talk about it as a small engineering decision beats one who just defends the code.
