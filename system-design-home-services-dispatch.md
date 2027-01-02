# Design a home-services dispatch system: the system design interview breakdown

**The prompt:** "A marketplace sends plumbers, electricians and cleaners to homes. A customer requests a job with a time window; the system assigns a nearby available technician, who accepts, travels, works, and gets paid. Design it."

The interview is about **real-time dispatch under constraints**, **location as the core index**, and **a state machine that field actions must follow**.

## 1. Clarify in one breath
- Technicians have trades, a service area, a schedule and a live location while on shift.
- Jobs have a type, an address, a time window, a price and a lifecycle.
- Matching must respect trade, travel time and the tech's existing job queue.

## 2. A job is a state machine with an audit trail
- States: `requested -> offered -> accepted -> en_route -> arrived -> working -> completed -> paid`, plus `cancelled`/`reassigned` from any pre-working state.
- Every transition is appended to `job_event(job_id, from_state, to_state, actor, at, geo)`, and the `job` row holds the current state. Conditional updates (`WHERE state=?`) make double transitions harmless.
- Each transition sets a timer (e.g. "en_route but no arrival in 2x estimated travel" -> nudge), so the system notices stuck jobs.

## 3. Location is indexed for proximity
- Technician live locations land in a geospatial store updated every few seconds while on shift; index by geohash/S2 cell at a resolution that matches travel distance.
- Candidate techs for a job = techs whose cell is within radius AND trade matches AND free in the window AND inside their service area.
- Travel time uses a routing service (or a cached matrix between cells); dispatch is about ETA, not straight-line distance.

## 4. Offer-and-accept is a short lease
- The dispatcher offers a job to the top candidate with a 60-second expiry. A lease row `(job_id, tech_id, expires_at)` is claimed conditionally; if not accepted by expiry, offer to the next. The customer never sees "searching" forever - after N offers it widens radius or moves to a manual dispatch queue.
- Offers are pushed (mobile push/WS) to the tech app; accept is one conditional update on the lease.

## 5. Pricing and payments are snapshotted
- A quote is computed at request time from job type + distance + time window + demand multiplier and stored on the job with its inputs. If the tech finds extra work on site, that is an add-on line item approved by the customer in-app before work continues.
- Payment capture on `completed`, payout batched to the tech with fees itemised.

## 6. Trade-off to name
- **Greedy nearest-tech vs global batching**: assigning each job to the nearest available tech is fast but can strand the far customer; batching (every 30 s, solve a small assignment) is fairer but adds latency. Choose batching within the 2-minute dispatch window, greedy after.

Full breakdown in the repo: `system-design-home-services-dispatch.md`.

**The nearest technician accepts and then goes unresponsive after "en route". Which timers and state transitions move the job back to dispatch, and how does the customer find out?**
