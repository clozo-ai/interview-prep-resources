# Design car rental: the system design interview breakdown

**The prompt:** "A customer picks a city and dates and sees cars available to rent — compact, SUV, automatic. They book, pay, pick up at the lot, return the car, maybe late, maybe to a different city. Design it."

The interview is about **inventory that is time-shaped**, **a booking that moves units between states**, and **the things that happen at the counter**.

## 1. Clarify in one breath
- Search: city + pickup/drop dates → a list of cars (or classes) with price per day and availability.
- Book: hold a car for that window, pay, get a confirmation; cancel for free until 24 h before.
- Pickup: verify licence, take a deposit hold, hand over keys, note mileage and fuel.
- Return: mileage, late fees, damage, deposit release.
- Constraints: many days in the future, lots of them overlapping; a car is one unit; two customers can use the same car if their windows don't overlap.

## 2. A car is a unit; availability is by class
- Customers book a class (compact, SUV) and the lot assigns the exact car at pick-up. Keep `cars(id, class, home_city, status)`, and `bookings(id, class, city, pickup_at, dropoff_at, customer_id, state)`.
- **Availability = units of the class in the city − overlapping bookings − cars in maintenance.** The count query is the heart: `bookings WHERE city=? AND class=? AND pickup_at < :drop AND dropoff_at > :pick` with an index on `(city, class, pickup_at, dropoff_at)`.
- Add **a buffer** between bookings (car needs cleaning/refuel): treat a booking's effective window as `dropoff_at + 60 min`.
- **One-way rentals** break the simple count — a car dropped in a different city moves inventory. Store `pickup_city` and `dropoff_city` separately and count "cars ending up in this city" with the same overlap predicate plus an inflow/outflow view.

## 3. Booking is a hold and a payment, not one step
- On book: in one transaction lock the class/city availability counter row (`SELECT ... FOR UPDATE` on a per-`(city, class, day)` count bucket, or a serializable check), insert the booking `reserved` with an expiry (10 min), then take payment.
- Payment succeeds → `confirmed`; expiry or failure → `expired`, releasing the slot. **The expiry sweeper is essential**: abandoned checkouts must not hold a car forever.
- **Booking for overlapping days is a range**: a day-bucket design makes counting easy — one row per `(city, class, day)` with a `booked` count, increment on confirm and decrement on cancel, and a booking touches each day it overlaps. This is the trick most candidates miss; it turns a range-overlap query into N point updates with a constraint.
- **Idempotency**: the checkout request carries a key; a double submit returns the same booking.

## 4. At the counter and after
- **Pickup**: verify licence (document store with expiry alert), capture mileage/fuel, authorise a deposit hold (authorisation, not capture). If the car is not ready, that is an operational event on the booking, not a new booking.
- **Late return**: fees computed on return as `max(0, actual − booked) × rate`, tiered; the deposit hold is captured up to the total.
- **Cancel/no-show**: before the free-cancel cutoff → refund the payment and release days; no-show marks the booking `no_show` and may still charge one day.
- **Maintenance**: a car in the shop has `status = maintenance` for a window; it subtracts from availability for those days only, so the same day-bucket counter is decremented like a booking.

## 5. Pricing and search
- Price = f(class, city, day-of-week, lead time, season, demand) stored per `(city, class, day)` as a priced row, computed by a batch job daily and adjusted for "only 2 left" in real time. **Search reads prices; it does not compute them.**
- **Search caching**: cache search results per `(city, dates)` for a minute or two; the live confirmation re-checks availability under the lock, because a cached "available" can be stale.
- **Ranking**: cheapest, closest to the city centre, free cancellation; the front end sorts client-side over a short list.

## 6. Failure and edge cases
- **Oversold class**: two customers, last car. Never let search decide; the transaction that inserts the booking holds the counter lock and rejects the second with "no longer available", offering alternatives.
- **Double charge on retry**: the payment idempotency key is the booking id.
- **Car damaged in transit**: status changes to maintenance mid-window; the current booking's drop-off city gets a replacement from the same class or an upgrade, recorded as an amendment, not a cancellation and rebooking.
- **Time zones**: store UTC, display at the pickup city's timezone; a `pickup_at` typed as "10:00 in Rome" must be converted once, at input.

## 7. Follow-ups to be ready for
- *"How do you check availability for 1,000 cities at once?"* — Only if the destination is "anywhere": pre-aggregate per city per day (the day-bucket table is already that) and query counts, not bookings.
- *"How do you handle a car returned two days late into the middle of another booking's window?"* — The next booking may be impossible to honour; detect the conflict at return and re-accommodate (upgrade, refund, voucher) — the counter knows because the car's next booking's window starts before the return.
- *"What about dynamic prices?"* — Stored per day, re-priced by a batch job; the booking records the price lines it was sold at so a later re-price never changes a confirmed total.
- *"How do you test it?"* — A model-based test over a small city: concurrent bookings for the last unit yield one confirmed, and the day-bucket counts always equal the overlapping confirmed bookings.
