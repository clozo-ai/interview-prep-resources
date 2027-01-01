# Design a zero-downtime database migration: the system design interview breakdown

**The prompt:** "Your `orders` table has 400 million rows. Add a `status_v2` column, backfill it from the old one, and start reading from it. No deploy window, no downtime, no lost writes."

Microsoft-style questions hide in here: not "design a system" but "change a live one safely". The answer is a sequence with a rollback at every step, not a single `ALTER TABLE`.

## 1. Clarify in one breath
- 400M rows, Postgres (or MySQL) primary + replicas, continuous traffic (a few thousand writes/sec), one deploy per hour allowed.
- We can't lock the table for longer than a second; writes must never fail.
- Success: after the migration, new code reads `status_v2` only, the old column is dropped, and we can prove no row was missed.

## 2. The pattern: expand → migrate → contract
1. **Expand (additive, backwards-compatible)**: add the new column **nullable with no default** — on modern Postgres a nullable column with no default is metadata-only (Postgres 11+ even a constant default is instant). Create any new index **concurrently** (`CREATE INDEX CONCURRENTLY`), never in the same transaction as other DDL if you want it online. Deploy code that **writes both** columns (reads the old one), so old code still works during a rolling deploy.
2. **Backfill in batches, not in one statement**: a job walks the table by primary key (`WHERE id > last_id AND id <= last_id + 10000 ORDER BY id LIMIT ...`), updating rows where `status_v2 IS NULL`. Sleep a few ms between batches so replication lag stays under a budget; watch lag and throttle. Mark progress in a `migration_progress` table so a restart resumes from the last id, and the job is idempotent (only touch rows still null). Use `FOR UPDATE SKIP LOCKED` or a tight id range so the backfill doesn't fight across workers.
3. **Dual-write window**: because the app writes both columns already, rows changed during the backfill are correct — the backfill only fills rows the app hasn't touched. Track "rows updated after the backfill started" vs the watermark so you can prove nothing was missed.
4. **Switch reads**: deploy code that reads `status_v2`, writes both. Verify with a shadow comparison (sample rows: `status = map(status_v2)` should hold) or a dual-read mismatch metric.
5. **Contract (later, separate deploy)**: stop writing the old column, then drop it (`ALTER TABLE ... DROP COLUMN` is fast) and drop the old index. Dropping is the only irreversible step — do it days after the read switch, not in the same deploy.

## 3. The hard parts the interviewer is looking for
- **Locks**: `ALTER TABLE ADD COLUMN ... DEFAULT` historically rewrote the table and took an `ACCESS EXCLUSIVE` lock. Know which operations are instant on your engine (nullable, no default; constant default on PG 11+; `NOT NULL` without a `CHECK` still needs a rewrite/validation — add `CHECK (status_v2 IS NOT NULL) NOT VALID`, then `VALIDATE CONSTRAINT` which is a lighter lock).
- **Replication lag**: a 400M-row single `UPDATE` writes 400M WAL records, fills the WAL disk, and stalls replicas. Batches with throttling and a lag budget ("pause if lag > 5s") is the answer.
- **Long transactions / bloat**: a batched `UPDATE` on the same rows repeatedly bloats; `VACUUM` can't keep up under continuous writes. Leave headroom (fill factor), tune autovacuum for the table during the migration.
- **Index creation**: always `CONCURRENTLY` for big tables; remember it can fail and leave an `INVALID` index — check `pg_index.indisvalid` and drop/retry.
- **Rollback at every step**: expand is additive (safe); backfill is idempotent (safe to stop); switch reads is a code revert; contract is the only point of no return. That sentence alone answers most of the question.
- **Writes from old code during the rolling deploy**: if the deploy is rolling, some instances still write only the old column — the backfill catches those rows, and the dual-write window covers anything written after. Or use a DB trigger (slower but works for any writer, including a legacy service you don't control).
- **Online schema change tools**: `pt-online-schema-change` / `gh-ost` on MySQL copy the table and swap it with a trigger; name the tool, the trigger overhead, and the cut-over lock they still take briefly.

## 4. What a strong answer sounds like in 60 seconds
"Expand, backfill, switch, contract. Add the column nullable — instant in Postgres. Deploy dual-writes. Backfill in 10k-row batches by primary key with throttling on replica lag, resumable via a progress table. Switch reads, compare samples, then drop the old column in a later deploy. Every step is reversible except the drop."

**Follow-ups to expect:** how do you add a NOT NULL column without a rewrite (`CHECK ... NOT VALID` then `VALIDATE`); how do you re-index a table that's being written to continuously; how do you migrate a type change (`text` → `enum`/`integer`) — expand to new column, backfill, switch, contract; what happens if the backfill hits a deadlock (retry the batch, smaller batches, jittered backoff).
