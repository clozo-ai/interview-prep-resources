# Design a stock exchange matching engine: a system design interview breakdown

A stock exchange looks like a trading app problem until the interviewer says "match the orders". After that, the whole question is about ordering: two orders from the same symbol have to be seen by one sequencer, or two participants buy the same share.

## Requirements

- Place, cancel and amend orders for a symbol.
- Match buys against sells by price-time priority: best price first, and at the same price, whoever arrived first.
- Publish trades and order-book updates to every connected participant.
- Survive a crash without losing an acknowledged order or double-filling one.

Out of scope unless asked: clearing and settlement, short selling rules, cross-exchange routing.

## The one sentence that drives the design

**One symbol, one sequencer.** Every order for a symbol is streamed into a single in-memory matching engine that applies orders in a deterministic order. Different symbols get different engines and scale horizontally. This is the decision to say out loud, because every follow-up comes from it.

## The order book

For each symbol keep two sorted maps:

- `bids`: price -> FIFO queue of resting buy orders
- `asks`: price -> FIFO queue of resting sell orders

An incoming limit order walks the opposite side while it crosses (buy price >= best ask), matching level by level and filling the oldest order at each level. What is left rests in its own side. Cancels are O(1) if each order holds a pointer to its node in the price level queue - the classic reason interviewers ask "how do you cancel in constant time?".

The data structures to name: a balanced tree or array-backed price ladder for levels (bounded tick range), and an intrusive doubly linked list per level for time priority.

## The idempotency trap

A trader's client sends an order, the network drops the ack, it retries. Without a client-supplied `order_id` the exchange now has two real orders. Rules:

- The gateway assigns a monotonically increasing sequence number per symbol when it accepts the order, and echoes it in the ack.
- `POST` is idempotent on the client order id: a replay returns the original sequence number instead of a new order.
- The ack is sent after the order is durably logged, not before. A trade-off worth stating: ack-after-append is slower but never loses an order.

## Durability: log, then apply

Before the engine applies an order it appends it to a write-ahead log (or a replicated log such as Kafka with `acks=all` per partition keyed by symbol). On restart, the engine replays the log. Snapshots of the book every N events keep replay short. Say the boundary clearly: **the in-memory book is a derived view of the log.** The log is the truth.

If the interviewer asks for high availability: replicate the log across three nodes and elect one owner of the sequencer per symbol (Raft-style). Failover means a new leader drains the replicated log before it accepts new orders - no two sequencers for one symbol at the same time.

## Publishing

- Trade events and top-of-book changes go to a fan-out bus. Participants subscribe to the symbols they trade.
- Send deltas (level updates), not the whole book, and a periodic snapshot so a reconnecting client can rebuild: snapshot with sequence number N, then apply deltas > N.
- Conflate for slow consumers (keep only the latest price per level) rather than buffering unbounded.

## Numbers to volunteer

- Throughput: a single symbol sequencer can do low hundreds of thousands of events per second in memory; most exchanges are latency-bound, not throughput-bound.
- Latency: p99 in the tens of microseconds to a millisecond inside the engine; the matching number to quote is the engine time, separate from network time.
- Order book size: typically thousands of levels per symbol, not millions - memory is not the constraint.

## Follow-ups you will get

- **Market orders and IOC/FOK:** a market order has no resting price; IOC fills what it can and cancels the rest; FOK either fills completely or does nothing. The point: all three are execution instructions on the same sequencer.
- **Price bands / circuit breakers:** reject orders outside a band around the last trade; on a big move, halt the symbol for a minute. Cheap because the engine already sees every trade.
- **Auction at open and close:** orders accumulate without crossing, then one uncrossing price maximises matched volume. Different mode, same book.
- **Fairness across participants:** FIFO at the gateway per session, and sequence numbers explained in the ack so clients can tell their own ordering.
- **Why not a relational database per symbol?** You can, but every match becomes a transaction round-trip; the in-memory engine plus an append-only log is faster and easier to reason about. Say the DB is for settlement, not matching.

## The 30-second version

One sequencer per symbol, price-time priority in a sorted ladder with FIFO queues, idempotent client order ids, write-ahead log before the ack, and deltas to participants from a snapshot plus sequence number. The trade-off to name is latency of ack-after-log against never losing an order.

---

*More worked guides in the [README](README.md), including [ride-hailing](system-design-ride-hailing.md), [ticket booking](system-design-ticket-booking.md) and [a payment system](system-design-payment-system.md). Free question library: https://interview.clozo.ai/q/ (utm_source=github&utm_campaign=repo-guides).*
