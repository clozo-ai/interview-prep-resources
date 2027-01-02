# Design a waitlist with referrals: the system design interview breakdown

**The prompt:** "A product launch opens a waitlist. 500,000 people sign up, each gets a queue position, and moving up by referring friends is the growth loop. Design it."

The interview is about **a position that is cheap to read and fair to change**, **counting referrals exactly once**, and **surviving a viral spike**.

## 1. Clarify in one breath
- Signup writes a row and returns a position plus a share link.
- Referrals credit both people: the referrer moves up, the referee lands ahead of the general queue.
- Positions are read constantly (every dashboard load), change rarely (on referral or admin bump).
- Launch day traffic is spiky and read-heavy; fraud by self-referral is expected.

## 2. Position is a rank, not a mutable integer
- `waiter(id, email, created_at, referral_code, referred_by, confirmed_at, priority)`.
- Do not store "position 41,203" and update 200,000 rows when someone jumps the queue. Compute position as a **rank over (priority, created_at)**: a referral adds to `priority` (a numeric bump), and rank is the count of waiters with a higher priority or an earlier timestamp at the same priority.
- With a composite index on `(priority DESC, created_at ASC)` the rank is a range count, which is fast enough at this scale; for a dashboard that shows a number to everyone, cache a snapshot every minute and interpolate locally.

## 3. Referrals are counted once, by construction
- A referral link carries the referrer's code; signup stores `referred_by` only if the email is new and the code is valid, in a single transaction with a unique constraint on the referee email.
- Credit is granted when the referee **confirms their email** (`confirmed_at` set) - not on signup - and only if `referred_by` is not already credited, enforced by a conditional update `SET priority = priority + 10 WHERE id=? AND referral_credited=false`.
- Because the credit is a conditional write, retries and duplicate webhook deliveries cannot double-credit.

## 4. Fraud controls
- Self-referral: same email domain plus same hashed device fingerprint, or same IP within a window, flagged for review rather than rejected.
- Disposable email domains get lower credit weight; a referee must be confirmed before the referrer moves.
- A hard cap on credited referrals per day per user keeps a single account from gaming the queue.

## 5. The signup spike
- Signup is a single insert plus a welcome email enqueue; keep it under a few hundred milliseconds and never compute a rank synchronously on the write path.
- Return the position asynchronously (first dashboard render), not in the signup response.
- Use a queue between signup and all the side effects (welcome email, analytics, invite code generation) so the front door stays fast.

## 6. Notifications and the dashboard
- The dashboard reads a cached rank snapshot plus the user's own row; "you moved up 340 places since yesterday" is a computed diff, not a new counter.
- Invite emails go out through the same queue with per-day caps; open tracking updates the referral's status.

## 7. Admin powers and fairness
- Admins can bump priority with a reason; every change is in an audit log with the actor. Bulk import from an earlier form export is a separate source with its own priority band, so imports never displace organic signups unfairly.

## 8. Trade-offs to name
- **Computed rank vs stored list:** computed rank needs no fan-out and is fair by construction; a stored linked list is O(1) to read but every jump costs writes and can deadlock.
- **Credit at signup vs after confirmation:** confirmation is slower but stops junk referrals.
- **Integer positions vs percentage:** "top 12%" ages better when the queue grows.

## What the interviewer listens for
- Position as rank over (priority, created_at), not an updated field.
- Referral credit as an idempotent conditional write gated on email confirmation.
- Side effects off the signup path.
- Fraud as an explicit, listed concern.

**A referral email is opened on the day the referee also signs up directly. Exactly one credit should exist - which line of the schema makes that true?**
