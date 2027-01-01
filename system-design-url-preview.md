# Design link previews (URL unfurling) for a chat app: the system design interview breakdown

**The prompt:** "When a user pastes a link into a message, everyone in the chat sees a card with the page title, a short description and a thumbnail — fast. Design it."

The simple version is "fetch the HTML, parse the og: tags, cache it". The interview is about the URL being an attacker-controlled input that your server will fetch.

## 1. Clarify in one breath
- A message can carry several links; the card is nice-to-have, not blocking the message from sending.
- One user can post one URL that thousands of chats share — cache hits are the norm.
- The URL is untrusted: it can point at `169.254.169.254`, an internal admin page, or a 10 GB file.
- Target: first fetch of a new link within ~1–2 s; a known link answers from cache in tens of ms.

## 2. The shape that survives the follow-ups
**Don't fetch in the request path of the message send.** When a message with a URL is stored, publish `message_created` to a queue. A **preview worker** fetches the page, extracts metadata, stores a `url_preview` row keyed by the canonical URL, and emits `preview_ready`; the chat updates the message in place. The message is never delayed by a slow third-party site.

**Cache by canonical URL, not raw string.** Lowercase host, strip the fragment, drop known tracking params (`utm_*`, `fbclid`), keep query params that select content (`?v=`, `?id=`). Store: title, description, site name, image URL (after you re-host/resize it), favicon, fetch status, fetched_at, TTL (hours for 200s, longer for 404s, short for failures).

**Extraction: only the head, only so much of it.** Stream the response with a hard cap (e.g. 512 KB of HTML), stop after `</head>`, parse `og:title/og:description/og:image`, `twitter:*`, then `<title>`/`meta[name=description]` as fallback. No headless browser by default — it is 10× the cost; use it only as a bounded fallback where the HTML is JS-only and the host is allowlisted.

**Thumbnails through your own image proxy.** Fetch the image server-side, enforce size and pixel caps, re-encode to JPEG/WebP in a couple of sizes, store in object storage + CDN. Never hand the client the page's raw image URL: it leaks who read the message to the third-party site and the image may be huge or slow.

## 3. The hard parts the interviewer is looking for
- **SSRF is the whole question.** The worker must refuse: non-http(s) schemes, private/loopback/link-local/CGNAT ranges (10/8, 172.16/12, 192.168/16, 127/8, 169.254/16, ::1, fc00::/7), and — the one people forget — **DNS rebinding**: resolve the hostname, check the IP, then connect to *that IP* (pinning it), or re-check after connect. Never follow redirects without re-validating each hop (max 3–5 hops). Caps: connect + read timeouts, max bytes, max redirects. Ignore proxy env vars pointing at internal hosts.
- **Politeness and isolation.** Per-host rate limit (e.g. 2 concurrent fetches per host), a shared User-Agent with contact URL, respect `robots.txt` where reasonable, and run fetches from a separate egress worker/proxy so a malicious host cannot hit your internal network. Filter to one preview per URL per room; dedupe in-flight fetches so a link posted in 500 rooms at once is fetched once (`SETNX url:lock`).
- **Failure is a valid state.** Timeout, 403, 404, a 60 MB PDF, a redirect loop: store `status=FAILED` with a short TTL so you don't hammer a dead domain on every re-render, and the chat simply shows the bare link.
- **Security of the content itself.** Titles and descriptions are attacker-controlled text — escape them on render (XSS), cap length, strip control characters. Don't render arbitrary HTML. Only fetch media over http(s). Avoid fetching anything from the user's own IP (a link to `192.168.x.x` is the classic SSRF probe).
- **Scale.** Most requests are cache hits: a CDN/KV read in front of the DB. The long tail of unique URLs is what the worker queue absorbs. Size the queue by URLs/hour, not messages/hour.

## 4. Follow-ups to be ready for
- *"What about sites that render server-side blank and fill in via JS?"* — Meta tags are usually still in the initial HTML for link previews; fall back to a bounded headless fetch on allowlisted domains, cached the same way.
- *"How do you deal with a URL that returns different content to your bot?"* — You accept what the bot sees; optionally per-host overrides. Don't pretend to be a browser the site did not ask for.
- *"How do you keep previews fresh?"* — Not needed for chat: a preview is a snapshot at paste time. Re-fetch only after TTL on explicit re-share.
- *"What if the page is huge or streams forever?"* — Byte cap + read timeout on the socket; stop reading at the cap.
- *"Privacy?"* — Fetch from your servers with no user cookies, strip referer, and mention that requests reveal the *server's* IP to the third party, not the reader's.

## 5. What to say first
"Unfurl asynchronously: message stored → queue → worker fetches the head of the page with SSRF guards (scheme allowlist, private-IP block, DNS-pinned connect, redirect re-check, byte and time caps), extracts og tags, re-hosts and resizes the image, caches the preview by canonical URL, and pushes an update to the room. Cache hits are served from KV/CDN; failures are cached briefly as failures."
