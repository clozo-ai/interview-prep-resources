# Design podcast hosting: the system design interview breakdown

**The prompt:** "A creator uploads an episode, it gets processed, shows up in every podcast app with a stable feed, and downloads are counted — even though podcast apps fetch the audio directly. Design it."

The interview is about **ingest and transcoding**, **a feed that other companies poll and cache**, and **counting downloads when you do not control the player**.

## 1. Clarify in one breath
- Upload an episode (mp3/wav, sometimes video), show notes, cover art.
- Process: normalise loudness, transcode, store, publish.
- Serve: an RSS feed per show that Apple Podcasts, Spotify, Overcast poll; audio bytes served from a CDN.
- Analytics: downloads per episode, per app, per country — with the caveat that "download" means something loose.
- Constraints: audio is large (50-200 MB), downloads are heavy, the feed is public and heavily cached by third parties.

## 2. Ingest is an asynchronous pipeline
- Client requests a **pre-signed upload URL**, uploads straight to object storage (S3), then calls `POST /episodes/{id}/complete`.
- A queue message kicks off processing workers: validate/probe (ffprobe), loudness normalise (-16 LUFS), transcode to mp3 (and optional formats), extract duration, generate waveform/peaks.
- `episodes(id, show_id, state, asset_keys, duration, published_at)` with states `uploaded → processing → ready → published → failed`. The creator sees the state; publish is blocked until `ready`.
- **Idempotent workers**: each step writes by `(episode_id, step)`; retries re-run safely. ffmpeg segfaults happen; the job must be retryable.

## 3. The feed is the contract — and it is cached by strangers
- Each show has one **stable RSS URL forever** (`/shows/{slug}/feed.xml`). Podcast apps poll it on their own schedule (hourly to daily). Apple caches it; you cannot purge Apple.
- Feed is generated from the show + published episodes and served from a CDN with `ETag`/`Last-Modified` and a short TTL (5-15 min), regenerated on publish. Keep generation fast: pre-render the XML on publish to object storage and serve that file; do not build from DB per request.
- **GUID stability**: each episode has an immutable `guid` (a UUID) set once. Changing guid or enclosure URL re-imports the episode as new in every app. Episode audio URLs are also immutable — never overwrite an MP3 in place; new file, new URL.
- Feed size: Apple reads the latest ~100-300 items; keep the feed bounded (latest 500) and use a paged feed (`?page=2`) for older episodes.

## 4. Serving audio and counting it honestly
- Audio is a plain file on CDN with `Accept-Ranges: bytes` (players seek by byte range). Downloads are huge and cheap on CDN — never proxy audio through your app servers.
- **Counting**: prefix the enclosure URL with a tracking redirect (`/track/{episode_id}?u=<cdn>`); the redirect logs and 302s to the CDN file with a signed/opaque query. But players do byte-range requests and re-download on resume, so the redirect fires many times per real listen.
- Deduplicate in the stream: keep a small Redis set of `(episode_id, ip_hash, user_agent_hash, day)` for a few hours; count first hit, ignore the rest. Classify the user agent (Apple Podcasts, Spotify, Overcast, web player) for the analytics split.
- **Numbers are directional, not exact** — say that in the interview. Industry uses "IAB-style" filtering: unique IP+UA per 24h, drop known bots and head requests, ignore range requests after the first. A second honest metric is a client-side beacon when the player allows it (Spotify does; RSS-only apps do not).

## 5. Search and discovery (light)
- Episode list per show is a DB read; full-text search across shows and episodes goes to a search index (titles, descriptions, transcripts).
- Transcripts: ASR pipeline produces a text file + timestamps; store it, serve it, feed search. This also doubles as a growth feature for the show's SEO pages.

## 6. Failure and edge cases
- **Upload stalls at 90%**: resumable multipart upload to S3; the complete call is idempotent.
- **Bad file** (no audio track, 3-hour silence): probe rejects it, state `failed` with reason, creator re-uploads.
- **Feed republished while Apple is mid-poll**: because feed and audio are immutable files behind CDN, a poll reads either old or new file, never a torn mix.
- **A million downloads in an hour (a big show)**: CDN absorbs it; the redirect layer must be stateless and cache-friendly (a 302 with short cache or no-cache with edge computing). The Redis dedupe set is keyed and TTL'd; if Redis is down, fall back to sampling.
- **Changing the show's slug**: old feed URL must keep working with a 301, or every subscriber is lost.

## 7. What separates a strong answer
You separate the three planes — upload/transcode (async, idempotent), the feed (pre-rendered immutable file, stable GUIDs), and the audio (CDN with range support) — and you are honest that download counting is approximate and dedupe by IP+UA per day. Knowing that podcast clients poll the feed themselves is the detail that proves you have thought about the outside world.
