# SQL interview questions and answers for software engineers

SQL questions in a backend or data interview are rarely about syntax trivia. They usually test three things: can you write a correct join, do you know why a query is slow, and do you know what a transaction guarantees.

## Query writing

### "Find the second highest salary per department"

The classic window-function answer:

```sql
SELECT department_id, salary
FROM (
  SELECT department_id, salary,
         DENSE_RANK() OVER (PARTITION BY department_id ORDER BY salary DESC) AS rnk
  FROM employees
) ranked
WHERE rnk = 2;
```

The follow-up is always: why `DENSE_RANK` and not `ROW_NUMBER`? Because `ROW_NUMBER` skips tied salaries, so two people on the top salary makes the "second highest" a third person. Say that out loud - it is the point of the question.

### "Find customers who have never placed an order"

```sql
SELECT c.customer_id
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE o.customer_id IS NULL;
```

Then mention the alternative `NOT EXISTS`, which the planner can turn into an anti-join and which behaves predictably when the join key can be NULL. Note that `NOT IN (SELECT ...)` returns no rows if the subquery returns any NULL - a great follow-up to bring up yourself.

### "For each user, the date of their most recent order"

```sql
SELECT user_id, MAX(created_at) AS last_order_at
FROM orders
GROUP BY user_id;
```

Or with a lateral join if you need whole rows:

```sql
SELECT o.*
FROM users u
JOIN LATERAL (
  SELECT * FROM orders o WHERE o.user_id = u.id ORDER BY created_at DESC LIMIT 1
) o ON true;
```

## Indexing and performance

**"Why is this query slow?"** Answer in order:

1. `EXPLAIN ANALYZE` - look for a sequential scan on a large table, and compare estimated and actual rows.
2. Is there an index whose leading column matches the `WHERE` equality filters? A composite index `(tenant_id, created_at)` serves `WHERE tenant_id = ? ORDER BY created_at DESC`; an index on `created_at` alone does not.
3. Is the function on the column wrapping it (`WHERE date(created_at) = ...`) so the index cannot be used? Rewrite as a range.
4. `SELECT *` on a wide table defeats covering indexes.
5. Offset pagination on page 5000 reads and discards 5000 rows - keyset pagination (`WHERE id < ? ORDER BY id DESC LIMIT 50`) fixes it.

**"What does a covered index mean?"** The query needs only columns in the index, so the engine never touches the table. In Postgres, `INCLUDE` columns help; in MySQL, every column used is in the key.

## Transactions and isolation

- **What does a transaction guarantee?** Atomicity, consistency, isolation, durability - then give a concrete example of each rather than reciting the words.
- **Read committed vs repeatable read**: in read committed each statement sees a fresh snapshot, so a `SELECT` followed by an `UPDATE` in the same transaction can see two different versions of a row. Repeatable read freezes the snapshot at transaction start (Postgres) and raises serialization errors instead of losing updates.
- **A lost update**: two transactions read a counter, both write `counter + 1`, one increment is lost. Fix with `UPDATE ... SET counter = counter + 1` (atomic in the row lock), a `SELECT ... FOR UPDATE`, or optimistic concurrency with a version column.
- **What is a deadlock?** Two transactions lock rows in a different order. Fix: lock in a consistent order, keep transactions short.

## Data modelling

- When would you denormalise? Read-heavy path, when the join is the bottleneck and the data can tolerate a lag - and say who updates it.
- What is the N+1 query problem? One query for a list plus one per row for its children; fix with a join, a batch `WHERE id IN (...)`, or a dataloader.
- How do you store money? Integer minor units, or a numeric decimal type - never a float.

## How to answer in the interview

State the shape of the query in words before you type it, name the tie-handling you chose, and say what index would make it fast. That is the difference between a correct answer and a senior one.

Free worked interview questions: [interview.clozo.ai/q](https://interview.clozo.ai/q/?utm_source=github&utm_medium=organic&utm_campaign=50ch&utm_content=IC-2026-12-31-35)
