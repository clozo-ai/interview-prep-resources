# Design a video streaming service (YouTube-style): a system design interview breakdown

The question is not "how do you store videos". It is "how do you get the first frame playing in under a second for a viewer in Jakarta while the uploader is still in Berlin, and how do you pay for it".

## Requirements

- Users upload videos (up to tens of minutes to a few hours), a processing step runs, then the video is watchable.
- Viewers get adaptive playback that starts fast on any connection.
- Reads dominate: a popular video is watched millions of times; uploads are comparatively rare.

## Step 1 - the write path (upload to playable)

1. **Upload**: client asks for a resumable upload slot; the file goes to object storage in chunks (S3 multipart or similar). Resumable matters: a 2 GB upload from a phone drops.
2. **Job**: on upload completion, enqueue a transcode job - one job per video, parallel per rendition.
3. **Transcode**: fan out to workers that produce HLS/DASH renditions (240p to 1080p/4K) and split them into 2-6 second segments. Thumbnails and a sprite sheet for scrub previews are produced in the same pass.
4. **Manifest**: write an HLS master playlist pointing to per-rendition playlists; flip the video's status to `ready` and publish an event.

Say the boundary: transcoding is CPU-heavy and asynchronous; the upload API returns quickly and the video is "processing" until the manifest exists.

## Step 2 - the read path (why CDN is the whole answer)

- Segments are immutable files. Immutable files are the easiest thing in the world to cache.
- The player fetches the manifest (small, short TTL) and then segment files (long TTL, cache forever).
- Serve segments from a CDN edge close to the viewer; the origin (object storage) sees only misses. For a viral video, the hit ratio is near 100% after the first few minutes.
- **Adaptive bitrate** is the client's job: it measures bandwidth per segment and switches rendition. Do not over-engineer server-side: the player's ABR algorithm does the work; the server just needs renditions and correct content types.

## Step 3 - the metadata service

Everything that changes and must be fresh lives in a regular service:

- video record (title, owner, status, duration, renditions), view counts, likes, comments.
- Fan-out: the homepage feed and "up next" lists are separate reads from the video metadata service; they can be stale by seconds.
- Counters (views, likes): increment in a fast store and flush to the database on a schedule; exact-at-all-times is not required. State that explicitly - it is the "what can be eventually consistent?" question.

## Step 4 - the transcoding fleet

- Queue with priority: large channels and short ads jump the line.
- Chunk work: a 2-hour video splits into 60-second chunks transcoded in parallel, then stitched - better than one worker on one file.
- Checkpoint per chunk so a crashed worker does not restart the whole file.
- Autoscale on queue depth; the fleet is the only place costs scale with uploads.

## Numbers to volunteer

- One 10-minute 1080p video might be 6 renditions x ~30 segments each = ~180 files; total storage a few hundred MB.
- CDN bandwidth is the dominant cost; egress per view for 1080p ~ a few MB per minute. That is why ABR and caching are the economics, not the database.
- Metadata reads: ~100x segment reads per view; the metadata service stays small because it is cached and sharded by video id.

## Follow-ups you will get

- **Live streaming:** segments are produced continuously; the manifest is a sliding window (last 3-5 segments); latency is a function of segment length.
- **Recommendations:** offline batch scoring into a KV store, served with a capped candidate list; not part of this design.
- **Copyright and takedowns:** a per-video flag checked at manifest time and a CDN purge - simple once segments are immutable.
- **Why not stream through your own servers?** You can, until one video is popular. The CDN answer is the scale answer; say the cost trade-off.
- **Upload from a mobile network that drops:** resumable chunked upload with per-chunk checksums and a server-side offset.

## The 30-second version

Chunked upload to object storage, an async transcode fan-out into HLS/DASH renditions plus thumbnails, an immutable segment store behind a CDN, and a small metadata service with eventually consistent counters. ABR is the client's job; CDN hit ratio is the metric that decides whether this is cheap.

---

*More worked guides in the [README](README.md), including [a news feed](system-design-news-feed.md), [a notification service](system-design-notification-service.md) and [a collaborative editor](system-design-collaborative-editing.md). Free question library: https://interview.clozo.ai/q/ (utm_source=github&utm_campaign=repo-guides).*
