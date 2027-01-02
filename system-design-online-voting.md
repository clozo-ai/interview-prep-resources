# Design an online voting system: the system design interview breakdown

**The prompt:** "A union of 2 million members votes on a contract. Each member gets one ballot, can change their vote until the deadline, and the result is announced the moment voting closes. The result must be auditable. Design it."

The interview is about **exactly-once eligibility**, **a verifiable tally**, and **secrecy versus auditability** — the tension that makes this problem interesting.

## 1. Clarify in one breath
- **Eligibility** is a list: who may vote (2 million members), each with one ballot.
- A **vote** is a choice (or a ranking) that may be **changed** before the close. The last valid vote counts.
- The result is **final at the deadline** and must be **auditable**: anyone should be able to check that the count matches the ballots without learning how anyone voted.
- The load is not large; the correctness requirements are.

## 2. Eligibility: the roll
- `voter(voter_id, member_id, district, credential_hash, has_voted_at, ballot_id)` — the roll is imported and frozen before the election opens, with a published hash so later tampering is detectable.
- Authenticate with a per-election credential (or a signed link) mapped to one `voter_id`. One `voter_id` → at most one active ballot, enforced by a unique key, not by application logic.

## 3. Casting: one ballot per voter, changeable until close
- `ballot(ballot_id, voter_id, election_id, choice, cast_at, supersedes)` — or simpler: `vote(voter_id, election_id, choice, version, cast_at)` with a unique key on `(voter_id, election_id)` and a conditional update `WHERE version = ?`.
- A vote change is a new row version; the old one is retained as a superseded record so the audit trail shows the change without revealing which voter changed to what (if secrecy matters, keep only the change count).
- The **deadline is a server fact**: `cast_at` is the server's timestamp, checked in the same statement (`... AND now() < closes_at`). A client clock never decides whether a vote counts.
- Sharding by `voter_id` spreads a 2-million-vote burst (most people vote in the last hour) across shards, and the unique key stays local. This is the one place where the expected burst matters.

## 4. Secrecy and auditability: the part to get right
- Two things must both be true: the tally can be verified, and the ballot cannot be linked to a person.
- **Receipt**: when a voter votes, they get a receipt — a hash of the ballot content plus a random nonce they keep. The published tally includes the hash; the voter can find their hash in the published list and confirm their vote was counted, without anyone else being able to match the hash to a voter (the nonce is secret to them).
- **Separation**: the eligibility roll (who voted) and the ballot box (what was voted) are stored separately; only the count of `has_voted` in the roll links the two.
- Publish: the list of ballot hashes in an order that does not follow the voter id (shuffle with a seeded, published permutation), the tally, and a hash of the whole dataset — optionally anchored by a timestamp or a transparency log entry. Anyone can re-run the tally from the published list.
- Say clearly what you are **not** solving: coercion, malware on the voter's phone, and a compromised server that knows both tables. The interview rewards naming the boundary of your guarantee.

## 5. Closing and the result
- At `closes_at` the tally is computed by a worker from the ballot box: `GROUP BY choice` over a 2-million-row table is seconds, done on a read replica or the same shard map.
- **Freeze** the ballot box at close: flip `election.status = closed` in a transaction that also records the close timestamp; any late vote write checks the status in its conditional update and is rejected.
- The result is published as an immutable document (tally + hash + data file). Recomputing it later from the published file is the audit, not a re-run against live data.
- Ranked-choice (if in scope): the count is an instant-runoff loop — eliminate the lowest, transfer, repeat — over the same ballots in memory; 2 million rankings is a few hundred MB and seconds of CPU, so it is a single worker job, not a distributed system. Say that.

## 6. Who is allowed to do what
- Roles: roll importers, election admins (open/close, not see votes), observers (read the audit data). Admin actions are logged in an append-only admin log with actor and time, and the log is published with the tally.
- Admins must not be able to edit the roll after the freeze — the published hash is the check.

## 7. Edges worth naming
- **Re-elections and revoked voters**: a revoked voter is a new roll version, published before the close.
- **Duplicate credential use**: the unique key plus a per-voter `version` makes it impossible to have two active ballots; a stolen credential is a product problem, not a consistency one.
- **Availability in the last hour**: the read path (what's my current vote) is per-voter and cacheable; the write path is a point update; keep the server stateless behind a load balancer.
- **Denial of service**: a rate limit per credential is enough to stop a retry storm from the same phone.

## 8. What the interviewer is listening for
- "One ballot per voter is a unique key, and a *change* of vote is a conditional update; the server clock owns the deadline."
- "Hash-plus-nonce receipts let a voter verify inclusion without the server linking the hash to them."
- "The roll and the ballot box are separate; the result is frozen in a transaction at close and published with a hash."
- "The tally over 2 million votes is a single job; don't distribute it for no reason."
