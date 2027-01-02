# Design a URL screenshot service: the system design interview breakdown

**The prompt:** "Design a service that returns a PNG screenshot of any URL, used for link previews and visual regression. Users submit a URL, the service renders the page in a real browser and stores the image. Traffic is 50 screenshots per second at peak."

The interview is about **an expensive, slow, untrusted workload behind a fast API: caching, isolation from hostile pages, and a queue between the request and the render**.

## 1. Clarify in one breath
- Actors: API client (link preview, CI job), render workers (headless browsers), cache, object storage, a URL-fetch policy (allow/deny lists).
- Objects: `job` (url, viewport, format, wait-for-selector, full-page flag), `render result` (image key, dimensions, render time, browser version), `cache key` (normalized url + options + browser version), `snapshot history` (for regression).
- Targets: cache hit <50ms; cold render ~1-3s; peak 50 rps with bursts; a hostile page cannot take down workers or exfiltrate internal data.

## 2. Normalize the URL and cache aggressively
- Normalize (lowercase host, strip fragment, sort query, drop tracking params) into a cache key. Most link previews repeat the same popular URLs, so the hit rate on a real workload is high; cache in a CDN/edge for public images with a content hash in the path.
- TTL policy: previews 24h (or 7 days for popular), regression snapshots immutable by content hash. A client may pass `fresh=1` to bypass cache; that request goes to the queue and is rate-limited per client.
- Store images in object storage and serve via CDN; the metadata (url, options, render time, dimensions, worker version) is a small DB row keyed by the cache key. If a re-render is needed (browser upgraded), bump the browser version in the key so old and new coexist.

## 3. The queue is the design
- The API accepts the job, returns `202 Accepted` with a job id and a polling/webhook for the result (or blocks up to a timeout and falls back to a placeholder). A queue (with per-client and per-tenant fairness) feeds a pool of render workers; workers are stateless and disposable.
- Concurrency control: each worker runs a bounded number of browser contexts, not unlimited tabs (memory). Backpressure: when the queue depth grows, reject `fresh=1` requests or lower priority of non-interactive clients; preview requests can wait for a cached older image.
- Deduplicate in-flight: if 500 clients ask for the same URL while it is rendering, one job runs and the others await the same result. This is a single-flight keyed by cache key.

## 4. Rendering safely
- The renderer is the boundary with the public internet, so treat it as untrusted: run browsers in containers with no access to internal networks (egress through a proxy with allow-list, DNS filtered to block `169.254.169.254` and private ranges), no cookies from our domains, a fresh profile per job, and memory/CPU limits.
- Block or limit heavy resources (autoplay video, oversized images) with a cap on total bytes and page load time; if the page is still spinning after a budget (say 10s), take the screenshot anyway.
- Wait strategy: `networkidle` or a `wait-for-selector` per option, with a hard timeout. For full-page shots, cap the height (e.g., 20,000px) to bound memory; downscale or tile beyond that.
- Determinism for regression: fixed viewport, device scale, disable animations and caret, freeze the clock if the page honors it, and pin the browser version. Store the browser version with the image so a diff can be attributed to the site or to an upgrade.

## 5. Storage, delivery and cost
- One object per image, content-addressed (hash), metadata in the DB. CDN caches the immutable objects; the API returns a signed CDN URL that expires.
- Cost control: workers are the expensive part (CPU/RAM per browser). Use a pool that scales on queue depth, with a floor for latency and a ceiling for cost; prefer fewer, larger workers with several contexts each over one browser per worker.
- Retention: previews expire by policy; regression history is kept per project with a cap, old versions pruned by age/count.

## 6. Failure handling
- Worker crash: the queue lease expires and the job is retried on another worker (bounded retries); a page that repeatedly crashes the browser is recorded as a `render_failed` with reason, cached for a short time to avoid a crash loop.
- Slow origin: per-job budget and a circuit per host so one slow site does not fill the queue; the request returns a placeholder plus a retry hint.
- Poison URLs: SSRF attempts (redirects to private IPs) are caught by re-validating the final URL after redirects against the allow policy.

## 7. What the interview is really checking
- Async queue between API and render, with in-flight dedupe and backpressure.
- Cache key normalization and versioning by browser version; CDN in front.
- Isolation of the renderer: network egress policy, SSRF guards, resource caps, per-job profile.
- Determinism for visual regression and clear failure states.
- Cost model of browser workers.

**Trade-offs to name:** sync response (simple client; blocks on slow pages) vs async + webhook (scales; client complexity); cache longer (cheap, stale previews) vs fresh renders (accurate; expensive); headless Chrome (accurate rendering; heavy) vs lighter renderers (cheap; wrong output); bigger workers with many contexts (density; blast radius on crash) vs one browser per worker (isolation; overhead).

## 8. Follow-up that separates candidates
"A tenant submits a URL that redirects to `http://169.254.169.254/latest/meta-data/` and the rendered page contains cloud credentials." Answer: the worker's egress proxy/DNS blocks private ranges and link-local addresses at every hop including redirects; validate the final URL; the browser runs without cloud instance credentials (no metadata route) and in a network namespace with no route to internal subnets; the screenshot is stored and served from CDN, so the only leak would be content on the page itself - which is expected for a public URL.

## 9. The 60-second summary
API normalizes the URL into a versioned cache key and returns cached CDN images instantly; misses enqueue a single-flight job to a pool of containerized headless browsers that render with pinned version, budgets and SSRF-safe egress; results are content-addressed in object storage behind CDN; metadata DB holds job state; retries are lease-based; regression renders are deterministic and immutable.
