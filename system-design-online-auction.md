# Design an online auction: the system design interview breakdown

**The prompt:** "People bid on items that close at a fixed time. A bid at 0.9 seconds before the close counts; a bid at 1.1 seconds doesn't. Two people bid the same amount. Design it."

The interview is about **ordering events that arrive from everywhere**, **a single source of truth for the current price**, and **a close that is fair and provable**.

## 1. Clarify in one breath
- **Items** with a starting price, a reserve, a **close time**, and a bid increment (minimum next bid = current + increment).
- Bids carry **amount, bidder, receive timestamp** — and the order of arrival at the server, not at the bidder's device, decides.
- Snipe risk: a last-second bid can lock others out. Decide whether you allow **soft close** (any bid in the final minute extends the clock by a minute) and say so.
- Payment/settlement is after close; the question is the auction itself.

## 2. The one truth: the current price and the winning bid
- Per item, store `current_price`, `current_winner`, `bid_count`, `version`. Every accepted bid is a conditional update: **compare-and-set** where `amount >= current_price + increment` and `version = seen_version`.
- One row per item means **serialised contention per item**, and no contention between items. That's fine — hot items are single rows, and a single Postgres row can do hundreds of writes a second; a bid queue per item handles the rest.
- **Append every accepted bid to a bid log** (item, bidder, amount, server_time, seq). Current price is a projection of that log; the log is the audit trail that settles disputes and shows a bidder why they lost.
- "Same amount twice": the first accepted wins (CAS makes the second fail); tell the second bidder the new minimum.

## 3. Time and closing — the hard part
- **The server's clock decides**, never the client's. Store `closes_at` in UTC; a bid is valid if it is **processed** before `closes_at` (or before the extended time). Publish the rule in the UI.
- Close is **not a cron that flips a flag** at the same instant a bid lands: use the same conditional update — accept a bid only if `now < closes_at` (or extend), otherwise reject as late. Closing then is a no-op state change, safe to retry.
- **Soft close**: accepting a bid in the final window sets `closes_at = bid_time + extension`. Do this in the same transaction as the bid, so the extension and the bid are ordered together.
- **Clock skew and NTP** on the app servers: a tolerance of tens of milliseconds, and prefer accepting a borderline bid and re-checking over silently rejecting a fair one.
- **Many bid servers**: route all bids for an item to the same shard/partition (consistent hashing by item) so the CAS is local.

## 4. Watching an auction
- Bidders watch live. Push accepted bids over WebSocket from the bid log; a watcher who reconnects asks for "bid log after seq".
- **Read path is far hotter than the write path**: serve `current_price` from cache, invalidated by the accepted bid; the bid log for recent history is cached per item.
- Rate-limit reading too, and don't show a bidder's name to others if the item is private-bid.

## 5. Edges and anti-abuse
- **Reserve price**: if the final bid is below reserve, the item doesn't sell — say that clearly and store it on the item.
- **Bid retraction** is rare and policed; a retraction after close is not allowed.
- **Shill bidding & automated sniping**: per-bidder rate limits, a verified bidder flag, and a cap on bids per second per item.
- **Payment failure** by the winner: offer to the second-highest bidder (underbidder) within a window, with their bid still known from the log.

## 6. What separates a strong answer
Current price as a single conditional update per item with every accepted bid appended to a log, the server's clock plus a same-transaction soft-close extension as the fairness mechanism, item-keyed sharding so the compare-and-set is local, a pushed read path off the log, and explicit answers for reserve, retraction, same-amount bids and the failed winner.
