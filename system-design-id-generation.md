# Design a distributed unique ID generator: the system design interview breakdown

**The prompt:** "We need IDs for millions of new rows a second, across many machines, and the numbers show up in URLs and invoices."

That last clause is the whole question. If IDs were only internal, you'd say "UUID v7" in one sentence. Once an ID is user-visible you have to talk about **ordering, size, guessability, and whether the ID leaks your growth rate** — and those pull in opposite directions.

## 1. Clarify in one breath
- Throughput: ~500k IDs/sec across the fleet, no coordination round-trip on the hot path.
- Must be globally unique, even if a data centre fails mid-generation.
- Must be roughly sortable by time (so "latest first" is an index scan, not a sort).
- User-visible in URLs: short-ish, URL-safe, and not trivially guessable (otherwise id+1 enumerates your customers' invoices).

## 2. Options and what each one costs
- **Auto-increment**: simple, sortable, leaks volume (your competitor reads your order count), and a single bottleneck/database. Fails "many machines".
- **UUID v4**: zero coordination, 128 bits, random — but unsortable, and 36 chars in a URL. Fine for internal keys, bad for an invoice number.
- **UUID v7 / ULID**: time-ordered (48-bit ms timestamp + randomness), no coordination, 128/128 bits, 26 chars base32 for ULID. Usually the right default answer.
- **Snowflake-style integer**: `timestamp (41 bits) | machine id (10 bits) | sequence (12 bits)` = 64 bits, sortable, compact. One trade-off: needs unique machine ids, and clock moves backwards break ordering.
- **Segment/range allocator**: a coordinator hands each instance a block like "1,000,000–1,009,999"; instances serve IDs from memory and come back when low. Fewer round trips than per-ID coordination, and survives a coordinator outage until blocks run out.

## 3. The design that wins the interview: two ID types, not one
- **Internal primary key**: UUID v7 (or a Snowflake integer) — never changes, never leaked, used for foreign keys and joins.
- **Public identifier**: a separate short opaque id for URLs, e.g. base58 of a random 64-bit value or a ULID. This separates "unique row id" from "what the customer sees", so you can rotate, migrate, or hide volume without a migration.
Say this out loud: the candidate who uses one ID for both ends up rewriting it in year two, or leaking order counts to competitors on day one.

## 4. Coordination details
- Prefer timestamp + randomness (UUID v7) → no machine-id allocator at all.
- If you go Snowflake: assign machine ids from a small registry (ZooKeeper/etcd/lease table) with leases, so a restarted node reclaims or gets a new id. Include a sequence within the same millisecond; when the sequence overflows, **wait for the next millisecond** rather than borrow from the future.
- Clock skew is the classic failure: if the clock goes backwards, a node can mint an ID that collides with or sorts before one it already issued. Fixes: detect backward jumps and use the last timestamp, or stay on UUID v7 where duplicates only happen at random-bit collision (negligible).

## 5. Things that come up for "show up in URLs and invoices"
- Guessability: sequential ids let anyone fetch `/invoices/1001`, `/1002`. Either authorize per-request (never rely on unguessability) **or** use random public ids — ideally both.
- Base conversion: base58 (no `0OIl`) keeps IDs short and copy-paste safe.
- Don't use the timestamp prefix as a secret: it leaks creation time, which is usually fine, but say you know it does.

## 6. Failure modes worth naming
- **Machine-id collision** (two nodes think they are node 7) → duplicate IDs, at-least-once will not save you. Leases with fencing fix it; UUID v7 avoids it.
- **Clock rollback** → ordering breaks; keep last-issued timestamp per node.
- **Hot partition**: monotonic IDs concentrate writes at the end of an index on a single shard; a small random suffix or a hash prefix spreads the load.
- **Sequence overflow** within one millisecond → wait, never allocate into the future.
- **Exhaustion**: 41 bits of ms gives ~69 years from the epoch; fine, but choose the epoch deliberately (custom epoch = one you control).

## 7. Follow-ups the interviewer will ask
- *Why not just use the DB sequence?* One database is a bottleneck for 500k/sec, and the number reveals volume to anyone who reads it.
- *How do you get uniqueness across regions?* Add a region bit to the machine id, or rely on randomness (UUID v7). Don't assume one registry per globe.
- *How do you prove uniqueness?* You can't cheaply check globally; you rely on the construction (unique machine id + monotonic clock + sequence), and a nightly duplicate check as a backstop.
- *What about lexicographic ordering across machines?* Timestamp-prefixed IDs sort by time within the resolution you choose; ties at the same millisecond are broken by randomness, which is fine for "latest first".

## 8. The 60-second answer
"Use two ids. Internal primary key is UUID v7 or a 64-bit Snowflake integer — timestamp, machine id, sequence — so it's unique without coordination and sortable by time. Public id is a short base58 random value so URLs don't enumerate customers or leak order volume. If Snowflake, machine ids come from leased reservations with fencing and a small sequence per millisecond, waiting when it overflows; each node holds the last timestamp so a clock rollback can't mint a smaller id. Monotonic keys cluster at the end of the index, so add a little randomness or shard by hash. Uniqueness comes from construction plus a nightly duplicate backstop, and the two-id split means we can change the public one without a migration."
