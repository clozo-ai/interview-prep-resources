# Talk it through, then the code: how to handle a coding round out loud


Most coding interviews are not failed while typing. They are failed in the first 60 seconds, when the candidate goes quiet and starts writing code against a problem they have not said back yet.

The interviewer is scoring four things, in this order: did you understand the question, do you know the pattern, can you turn the pattern into correct code, and can you tell whether the code is correct. Every sentence you say out loud should be serving one of those.

Here is what that looks like on a classic sliding-window problem: **given a string, return the length of the longest substring without repeating characters.**

## 1. Restate the problem with an example (30 seconds)

Before any code, say the problem back in your own words and invent one tiny example:

> "So for a string like `abcabcbb` the answer is 3, for `bbbb` it is 1, and for an empty string it should be 0. Substrings are contiguous, so I can't reorder characters. Returning a length, not the substring itself — is that right?"

That single sentence does three jobs: it confirms the input/output contract, it names the edge cases the interviewer wanted to see you raise, and it buys you thinking time that sounds like work instead of silence.

## 2. Name the pattern and the complexity before writing anything

> "Brute force is all substrings, O(n²) or worse. With a sliding window I can keep a window `[left, right]` with all unique characters, grow it with `right`, and move `left` past the duplicate. Each character enters and leaves the window once, so that's O(n) time and O(min(n, alphabet)) space."

Saying the pattern first does more for your score than any micro-optimisation later. It tells the interviewer where you are going, and if you have picked the wrong approach they can nudge you before you spend ten minutes on it.

## 3. Code in small, named steps

Now the code writes itself, because the plan already exists:

```python
def longest_unique_substring(s: str) -> int:
    last_seen = {}          # char -> index where it last appeared
    left = 0
    best = 0

    for right, ch in enumerate(s):
        # If we've seen ch inside the current window, shrink from the left
        if ch in last_seen and last_seen[ch] >= left:
            left = last_seen[ch] + 1
        last_seen[ch] = right
        best = max(best, right - left + 1)

    return best
```

Three things worth narrating while you type:

- **Why we shrink only past the duplicate.** Moving `left` further never helps, because the previous window was already valid and longer. That is the proof the window never misses a better answer.
- **`last_seen[ch] >= left` is not optional.** Without it, a duplicate from outside the window would pull `left` backwards. You will see that bug in a lot of posted solutions.
- **The alternative.** Some interviewers want to see the set-based version, where you move `left` forward one step at a time while `s[left] != ch`. It is the same O(n) amortised argument, and it is easier to prove; the dict version is just faster to write.

## 4. Verify on something small, by hand

> "Let me trace `abba` quickly: `a` → best 1; `b` → window `ab`, best 2; next `b` is at index 2, `last_seen['b']=1`, so `left` becomes 2, best stays 2; last `a`, `last_seen['a']=0` which is less than `left`, so we don't move, best stays 2. Correct — the answer is 2 (`ab` or `ba`)."

Then name the edge cases you'd put in tests: empty string, one character, all characters identical, spaces and punctuation as characters, unicode.

## Common mistakes in this exact problem

1. **Starting to type before restating.** If your first output is a `for` loop, the interviewer cannot follow your reasoning and often cannot give you credit for it.
2. **Moving `left` to `right` on a duplicate.** That throws away most of the window; only the duplicate's position matters.
3. **Forgetting to update the max after shrinking.** The best window is measured after `left` has been fixed, not before.
4. **Claiming O(n) without saying why.** "Each index is visited by `right` once and by `left` at most once" is the sentence that earns the O(n).

## Follow-ups interviewers ask next

- **"What if I want the substring itself, not the length?"** Track `best_start` whenever `best` improves, and return `s[best_start:best_start + best]`.
- **"What if we allow at most k distinct characters?"** Same window, but shrink while the number of distinct characters in the window exceeds k (`at most k distinct` replaces `no repeats`).
- **"What if the input is a stream?"** The window approach becomes stateful: keep the last position of each character and the left boundary; you can report the longest window seen so far without storing the whole stream.
- **"Which solutions are wrong in practice?"** Anything that filters or sorts the string first breaks the contiguity requirement.

## The habit worth practising

Pick one problem you already know. Say the restatement, the pattern and the complexity out loud, timed, before you touch the keyboard. If the first two minutes hold together, the code is the easy part — and the interviewer hears your reasoning instead of guessing at it.

---

*Footer (adapt per platform): Written with AI assistance and reviewed before publishing. Free 2,500+ real interview questions with worked answers — https://interview.clozo.ai/q?utm_source=github&utm_medium=organic&utm_campaign=50ch&utm_content=IC-2026-12-31-10 · Realtime AI interview copilot for Mac and Windows: https://interview.clozo.ai/?utm_source=github&utm_medium=organic&utm_campaign=50ch&utm_content=IC-2026-12-31-10*

## Sources

- Python docs: `dict`, `enumerate` (docs.python.org).
- Classic sliding-window exercise: "Longest Substring Without Repeating Characters".
