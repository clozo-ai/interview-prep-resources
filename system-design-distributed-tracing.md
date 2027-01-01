# Design distributed tracing: the system design interview breakdown

**The prompt:** "Design distributed tracing for a microservices company. Any request should be explainable: where did the time go and which service failed?"

The trap is answering "we use Jaeger". The interviewer wants the **data model** (trace, span, context propagation), where the **sampling** happens, and why **the collector must never sit in the request path**.

## 1. Clarify in one breath
- Thousands of services, tens of thousands of requests per second; 10–30 spans per request on average.
- Full retention is unaffordable: keep 100% of errors and slow traces, sample the rest.
- Query patterns: "show me this trace id", "p99 latency of service X endpoint Y", "which downstream call dominates this request".
- The trace backend is for debugging, not billing; a dropped span must never break a request.

## 2. The data model
- A **trace** is a tree of **spans**: `trace_id` (shared, 16 bytes), `span_id`, `parent_span_id`, service name, operation, start time, duration, status, and a small bag of attributes (http.status, db.statement hash, peer).
- Context is propagated across process boundaries in the **wire headers** — one header carrying trace id, span id and sampling flags. Every client library must inject it on the way out and extract it on the way in, including async boundaries and queues.
- Spans are emitted asynchronously: a per-process ring buffer flushed by a background task, so the hot path pays nanoseconds and never blocks on the network.

## 3. Emission and collection
1. Service emits spans over UDP gRPC/HTTP to a **local agent** (one per host), which batches and forwards to the **collector**. The collector validates, checks the **sampling decision already stamped on the trace** (sdk-level sampling, not collector-level) and writes to storage.
2. **Sampling**: head-based at the root (e.g. 1% probabilistic, plus "keep if error or > 1s latency" decided late via tail sampling at the collector for the sampled set), **never** sampling at the span level — you must keep whole traces or the tree is useless.
3. **Storage split**: the trace index (trace_id → spans, TTL hours to days, often object store + index) and the metrics derived from spans (per-service, per-endpoint latency histograms) kept much longer. If you keep only one thing, keep the aggregate latency data.

## 4. What they push on
- **"How do you find a slow trace?"** Retention of 100% for slow/error traces: the service buffers spans briefly; the collector re-decides with a tail-sampling policy (keep if any span > threshold, any error, any new route). Cost is bounded by the sample rate on the "everything is fine" path.
- **"The trace store is down."** Important: the agent buffers and drops, the request path is untouched. Say that out loud — traces are observability, not a dependency.
- **"Clock skew across hosts."** Span durations computed locally from monotonic clocks; parent-child timing tolerates skew. If you compute the critical path, be careful with clocks, use the reported durations not absolute timestamps.
- **"Cardinality."** Don't index high-cardinality attributes (user id) as tags that create a metric; keep them in the span payload only, and cap attribute count and size per span.

## 5. The 30-second close
A documented, propagated trace context in headers; async span emission via a local agent; head-based sampling at the root with tail-based exception for errors and slow traces; a collector that is fully out of the request path; and derived latency metrics stored separately from raw spans.

## Follow-ups you should pre-empt
- **"How do you trace async work like a queue?"** The producer injects the context into the message headers; the consumer starts a new span with that parent. A batch consumer gets a link, not a parent.
- **"How do you correlate logs and traces?"** Put trace_id and span_id into the structured log line; that one field is what makes a debug session fast.
- **"Cost at 10x traffic."** Sampling rate is the knob, not storage hardware; drop attribute bloat first, then lower the head rate, then shorten raw TTL and rely on derived metrics.

## What interviewers mark you down for
- Saying "OpenTelemetry" without the model. The tool is an implementation detail; the tree, the ids and the propagation headers are the answer.
- Sampling after the request has fanned out but only some services report — a broken trace tree.
- Putting the collector in the synchronous path "just to validate". If the collector is slow, your site goes down.
- Ignoring the cost answer. Every observability design question is a storage-cost question in disguise.
