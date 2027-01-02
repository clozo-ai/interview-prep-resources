# Design airport baggage tracking: the system design interview breakdown

**The prompt:** "Design a system that tracks a checked bag from the counter to the carousel and tells the passenger where it is when it is late."

The interview is about **many low-quality scanners in a hostile environment**, **a bag wrongly routed to another plane**, and **reconciliation against the aircraft's load sheet**.

## 1. Clarify in one breath
- Actors: check-in agent, baggage handling system (conveyors, sorters, scanners), airline ops, the arriving passenger, customs.
- Objects: `bag_tag` (10-digit barcode), `passenger_itinerary`, `scan_event` (location, device, time), `flight`, `load_manifest`, `exception`.
- Targets: every scan at every node is a durable event; a misrouted bag is detected before the aircraft door closes; a passenger sees the last known location.

## 2. Events, not state
- Every scanner emits `(bag_tag, location_id, time, device_id, read_quality)`. There are thousands of scanners and they lose reads constantly, so the raw stream is the truth and a bag's current state is a projection: latest scan, route progress, expected next node.
- Ingest is idempotent, keyed by `hash(device_id, sequence)` for buffered devices; sorters double-read, so collapse reads within a short window per node.
- Barcodes fail to read more often than people expect. A read of an unknown tag is stored as `unmatched`, not dropped, because the bag gets found by a manual scan later.

## 3. Routing and the connection
- A bag's route comes from the itinerary: origin, hub, destination, with flight numbers and minimum connection times. The expected node sequence comes from the routing plan; every scan is compared against it, and an out-of-sequence scan raises a `misroute` exception.
- The hard deadline is close-out: bags for a flight must be in the container before a timestamp. The load manifest is the set of tags scanned into the container. A reconciliation job compares the expected set (checked-in passengers with bags on this flight) against the loaded set — discrepancies become rush bags or offloads.

## 4. An honest passenger-facing view
- The passenger view is a coarse projection: "checked in", "in transit through X", "on the carousel at Y", "delayed — report here". Never expose raw scanner noise, and never say "your bag is on the plane" from a sorter scan, only from a container load scan.
- Late bags at destination get a claim: last known location, the scan chain, and a tracking reference opened automatically if there is no carousel scan within N minutes of landing. That triggers tracing: query the tag's history globally.

## 5. Cost and retention
- Raw scans are high volume; keep the last 72 hours hot per airport (the tracing window) and archive the rest partitioned by day, because loss claims arrive up to 21 days later.
- Scanner and sorter configurations are effective-dated records; a recalibrated scanner or re-routed sorter changes how a read should be interpreted.

**Trade-offs to name:** raw event log plus projections (replayable, storage cost) vs mutable state (cheap, hard to trace); proactive auto-claim on carousel delay (better service, some false alarms) vs waiting for a human report.

## 7. Follow-up that separates candidates
"A bag that flew to the wrong hub keeps showing its last scan at the origin, and passengers see stale data." Answer: staleness is a first-class state — the passenger view says "no scan since 09:12 at LHR", and the missing scan triggers an expected-node watchdog that raises a misroute after the node's dwell time.

Full breakdown in the repo: `system-design-baggage-tracking.md`.
