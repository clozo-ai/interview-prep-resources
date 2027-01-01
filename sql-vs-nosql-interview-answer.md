# "SQL or NoSQL - which would you pick?" the answer interviewers want to hear

Every system design interview hits this fork, usually around minute ten. The weak answer is "it depends". The strong answer is "it depends, and here is exactly what it depends on, and here is what I would pick for this system".

## Start with the access pattern, not the database

Say out loud what the read and write paths look like before naming a store:

- What is the primary key of almost every query? (user id, order id, tenant id)
- Are reads point lookups, range scans, or full-text?
- How big is a row, and how many rows per query?
- What consistency does the business need - a balance, or a timeline?
- Is the data relational by nature: many-to-many, joins, transactions across tables?

That list is the actual answer. The database is downstream of it.

## When relational (Postgres / MySQL) is the default

- **Multi-row transactions matter.** Payments, inventory, bookings. "Deduct stock and insert the order or neither" is the relational sweet spot; remember `SELECT ... FOR UPDATE` or a unique constraint to make idempotency work.
- **The relationships are real and evolving.** Orders, line items, users, addresses. Joins beat hand-maintained duplicate copies when the shape changes in the interview itself.
- **Schema changes are part of the plan.** A migration is a deploy; say you would keep it online, or at least say you know that is the hard part.
- **Scale answer:** a single primary handles low thousands of writes a second; then read replicas, then partition by tenant or time. Do not pretend Postgres stops at one machine.

## When a non-relational store earns its place

- **Massive write volume with a simple access pattern:** a key-value or wide-column store (Cassandra, DynamoDB) for a feed, session store, time series by sensor id. Every query is a partition key, so modelling is "design the table per query".
- **Documents with changing shapes:** a CMS or a product catalogue where the schema varies by item type; a JSON column in Postgres will get you a long way before a document store does.
- **Search:** a dedicated inverted index (see the search engine guide). SQL `LIKE '%x%'` at scale is not search.
- **Graph traversal:** "friends of friends" a few hops deep; otherwise adjacency tables in SQL are fine.

## The trade-off sentences that score points

- "With NoSQL I lose joins and multi-row transactions; I get linear write scale and a schema that follows the query. For an order system I would not make that trade; for a click stream I would."
- "The cost of the document store is modelling: every new access pattern is a new index or a new table. I'd only pick it if the access patterns are known and few."
- "I could start relational with JSON columns and revisit." Say this - it is what a seasoned engineer actually does, and it shows you are not an ideologue.
- "Polyglot is allowed: Postgres for the orders, a KV store for the session, an index for search, kept in sync with an outbox and a consumer."

## A worked example

"For a ride-hailing app: trips and payments in Postgres (transactions, joins), live driver locations in memory with a per-city geohash, trip events to Kafka, a time-series store for analytics. The trip record is the source of truth; everything else is derived and can be rebuilt."

Listen for what makes that answer strong: a store per access pattern, a stated source of truth, and a rebuild path.

## What not to say

- **"NoSQL is faster."** It is faster for one thing, and you have not said which.
- **"SQL doesn't scale."** Say how it scales or you will be asked to.
- **A vendor name with no reason.** "MongoDB" alone is a snacks answer, not a design.

Practise this one out loud with a timer. If you want to check your answer against the follow-ups an interviewer actually asks, the free question library at [interview.clozo.ai/q](https://interview.clozo.ai/q?utm_source=github&utm_medium=organic&utm_campaign=50ch) has the breakdowns, and Interview Clozo is the real-time AI interview copilot for Mac and Windows that maintains this repository.
