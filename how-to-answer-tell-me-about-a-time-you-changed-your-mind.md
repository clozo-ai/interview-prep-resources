# "Tell me about a time you changed your mind": how to answer it

**The question:** "Tell me about a time you changed your mind about something at work."

Interviewers ask this because changing your mind is evidence you can be moved by data — and most people answer it by describing someone else changing *their* mind. The trap is the fake answer ("I used to think X, then I learned better") with no stakes, no decision, and no cost. They are listening for a real belief you held, the evidence that turned it, and what you did next.

## The shape: the old view, the evidence, the turn, the result
- **State the old view clearly and without apologising.** "For about two years I was convinced we should move every service to microservices."
- **Name the moment the evidence was hard to ignore.** A metric, a failed migration, a review, a customer incident. It has to be concrete enough that you could point to it.
- **Say what you did with the change** — who you told, what you reversed, what you wrote down.
- **Give the outcome and the lesson you still use.** The lesson should be about how you decide now, not a slogan.

## Worked example (platform engineer, 40-person company)

"I used to be one of the loudest voices for splitting our monolith. So when our team proposed a shared library across three services, I pushed back hard — I saw it as a hidden coupling. We argued for a week. Then the billing team's on-call rotation went through the new config module and showed me that the failures I was worried about had actually happened three times in *our* monolith in the previous quarter — and the shared library fixed exactly those. I was arguing for a problem that was already ours. I wrote up the decision with a 'what would change our mind' section, said so in the next team meeting, and we shipped the library. Six months later we had not had a single cross-service config incident. What I took from it — and I use it now — is to ask 'what evidence would change my mind?' before I argue, not after. If there is no answer to that question, I'm not arguing from data."

Why it works: the old belief was real, the evidence was specific and checkable, the change was public, and the lesson is about behaviour rather than a slogan.

## Three other situations that fit the question
- **A technical choice you reversed after a postmortem.** "We used to cache everything at the edge; one incident showed the cache was serving a deleted user's data, so we moved the auth check in front of the cache."
- **A process you thought was unnecessary until you counted.** "I thought our weekly design review was theatre, until I counted how many rework weeks it would have saved on the last two projects."
- **A hiring bar you were wrong about.** "I wanted to hire only people with a specific stack; the two best hires we made came without it. I changed our interview rubric afterwards."

## What to avoid
- **A story where you did not really change.** "I always try to stay open-minded" is not a change of mind.
- **The trivial version.** "I thought the date format was one way" has no stakes. Pick something you had a position on.
- **Making the old view sound foolish.** If you were an idiot then, they wonder what you are wrong about now. Present it as a reasonable position that got new information.
- **Blaming someone for changing it.** "My manager forced me to see" is someone else's story. It has to be your turn.
- **No follow-through.** They will ask "and what did you do differently after?" — have a real answer.

## Follow-ups they will ask
- *"What made you reconsider?"* Keep it to the single sharpest piece of evidence.
- *"Was anyone pushing you?"* Mention the influence, but own the decision.
- *"What would have changed your mind sooner?"* Good chance to show self-awareness: what signal you should have looked for.
- *"Tell me about a time you held your ground."* Have a second, shorter story ready where the evidence went your way.

## How to prepare in ten minutes
1. List two decisions you reversed in the last two years — technical or otherwise.
2. For the better one, write four lines: what you believed, the evidence, what you did, what you do differently now.
3. Trim to 60–75 seconds and say it out loud once.
4. Have the "what would change your mind?" line ready — it turns an answer into a signal about how you think.

## The interview lens
A good answer to "tell me about a time you changed your mind" makes the interviewer believe you can be moved by good evidence and that you will say so in front of the team. That is a more valuable signal than almost any claim of being data-driven — because it is the one that is easy to fake and hard to fake well.
