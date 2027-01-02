# Design a music streaming service: the system design interview breakdown

**The prompt:** "Design a Spotify-like service: users browse a catalogue of 100 million tracks, build playlists, stream audio on phone and desktop, and get recommendations. Artists must be paid per stream. Design it."

The interview is about **streaming from the edge**, **playlists as small relational objects**, and **a per-stream event stream that has to add up to money**.

## 1. Clarify in one breath
- **Metadata** (tracks, albums, artists, playlists) is small and read constantly.
- **Audio** is large, immutable, and served from a CDN in several bitrates.
- **Playback** is a session that reports progress; a stream is a billable event.
- Recommendations are a separate offline system that reads behaviour, not the hot path.

## 2. Catalogue metadata
- A track row holds title, artist ids, album id, duration, ISRC, release date, and the list of audio asset URLs (one per bitrate/codec). Tracks change rarely; key by `track_id` and cache aggressively.
- The catalogue document (album with its tracks) is versioned and served from a CDN; a new edition is a new version, no invalidation needed.
- Search over 100 million tracks is an index of title/artist/album text plus popularity, served by a search engine, updated by a change stream from the catalogue writes.

## 3. Audio delivery: CDN plus signed URLs
- Upload once, transcode to HLS/DASH segments at a few bitrates in a worker, store in object storage, serve through the CDN. The player adapts bitrate to bandwidth by switching segment quality — that is why you segment.
- Access control: a short-lived signed URL (or token) minted per session by the API, carrying user id and expiry, so the CDN can serve without calling back. Subscriber-only tracks check the entitlement when the token is minted, not per segment.
- Hot tracks (a new album release at midnight) are pre-warmed on the CDN; request coalescing at the origin prevents a thundering herd when a segment is requested a million times at once.

## 4. Playlists and library
- `playlist(playlist_id, owner_id, title, visibility, updated_at, version)` and `playlist_track(playlist_id, position, track_id, added_at, added_by)`. A playlist is small (hundreds of rows), read as one document, and cached.
- Edit conflicts (two devices reordering) are handled by an ordered insert key or by versioned replace — state which. Position as a float or a gap-strategy integer avoids rewriting a whole list on every insert.
- The user library (saved albums, followed artists, liked songs) is a small per-user set, sharded by `user_id`.

## 5. Playback sessions and the stream event
- The client asks for a playback session: `(session_id, user_id, device_id, queue, started_at)`. It reports progress every N seconds and on pause/stop.
- A **stream counts** when a track has played past a threshold (the product rule, e.g. 30 seconds) — one `stream_event` per `(user_id, track_id, session_id, started within window)`, deduplicated by that key so a resume does not double-pay.
- Stream events go to a log (Kafka-style) and are consumed by: royalty accounting (aggregate per artist per month), recommendations (listening history), and analytics (top tracks). The playback request path only appends the event; it never waits on any of these consumers.
- Licence rules (streaming in country X only, 30-day window) are checked when a session is created and when the queue is built.

## 6. Royalties: aggregates that must reconcile
- Per-stream payout is a big-number division (revenue pool × artist share) done in a monthly batch, not per stream. The stream log aggregated per `(artist_id, month)` at low resolution and per-track detail kept for disputes.
- Pro-rata vs user-centric payouts is a business rule you should name; both are just different group-bys over the same event log.
- The batch reads from the warehouse, never the production stream table; numbers are snapshotted per month and frozen.

## 7. Home screen and recommendations
- Home is a per-user document composed from several sources: recently played (per-user table), made-for-you playlists (precomputed nightly), new releases from followed artists (fan-out on release or computed on read — at 100M tracks, compute on read from a small follow graph).
- Recommendations are an offline job over listening history producing a ranked list per user per day; the app reads the snapshot. Do not put a recommender on the read path.

## 8. Offline and downloads
- A downloaded track is a decrypted file with a licence record (expiry, device) stored locally; the server keeps a `download(user_id, track_id, device_id, expires_at)` row to enforce device limits. Refresh happens on a schedule when the app is online.

## 9. What the interviewer is listening for
- "Metadata through a CDN, audio as segmented HLS from a CDN with signed URLs."
- "Streams are events with a dedupe key and a play threshold, consumed asynchronously by royalties and recommendations."
- "Playback never waits on analytics or accounting."
- "Royalties are a monthly batch over an append-only log, snapshotted and frozen."
