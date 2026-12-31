# What to say when you get stuck in a coding interview

You will get stuck. In a 45-minute round with an unfamiliar problem, almost everyone does at least once. What separates a pass from a reject is rarely the breakthrough — it is what you say during the two minutes when you have nothing.

## 1. Say the stuckness out loud, in one sentence

"We know a window works, but I do not yet know how to know when to move the left pointer."

Naming the sub-problem changes it from "I don't know how to solve this" into a smaller question. Interviewers help with small questions. They rarely rescue silence.

## 2. Drop to a smaller input

Take n = 4. Write the four items out. Solve it by hand as you talk.

"With [2, 7, 11, 15] and target 9, I'd look at 2, need 7, see 7 — so a map of needed value to index is enough."

Half of all stuck moments dissolve on the second example. The other half show you the shape of the thing you need to store.

## 3. State the invariant you already have

Every correct algorithm holds something true at every step. If you can say it, your hands usually find the next move.

"At the start of each loop, the window containing the maximum is the best valid window that ends at right."

Then ask what must be true after adding the next element — that is the update.

## 4. Say what you tried and why it failed

"I first tried storing the max, but the max can be removed when the window shrinks, so a plain variable is not enough — I need something ordered."

Walking through the failed attempt is useful signal to the interviewer even if you never finish. It shows you can debug your own reasoning.

## 5. Ask for permission to use a hint (once)

"I have stated the brute force, O(n²). Could I get a hint on whether an O(n) approach exists, or whether improving the constant is the point?"

That is a different question from "I'm lost". You show what you know and where the gap is. Most interviewers respect a single, specific ask more than five minutes of wandering.

## 6. When you start, make the first version obviously correct

An O(n²) version that runs and passes the examples beats an O(n) version you cannot finish. Then say:

"The clean version is O(n²). If I sort the array first, I can do a two-pointer sweep in O(n log n) because order stops mattering to the pair sum."

## A small script you can keep for the day

> "Let me restate… For this small input… I notice… I know this invariant… I don't yet know how to… I'll build the simple correct version first, then optimise."

Stuck is normal. Silent is the only thing you cannot recover from.
