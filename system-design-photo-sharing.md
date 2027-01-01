# Design a photo sharing app: the system design interview breakdown

**The prompt:** "Design a photo sharing app: users upload photos, follow accounts, and see a feed. The app is read-heavy."

The trap is drawing a CDN and stopping. The interviewer wants the **upload pipeline** (where you resize before you serve), **what is stored where**, and how the **feed is assembled** for a user who follows 500 people.

## 1. Clarify in one breath
- Photos, with captions and tags; the feed is reverse-chronological (ranking is a follow-up, not the core).
- Read:write ratio is heavy (100:1); a single photo can be fetched a million times.
- The original file is stored forever; the feed sees small variants.
- Scale targets we will say out loud: 100M uploads/day is out; use ~10M uploads/day, average file 2–3 MB.

## 2. The upload pipeline
1. Client asks the API for an **upload slot**; API returns a presigned URL (direct to object storage) plus a photo id. The API *never* proxies the bytes.
2. Client uploads to object storage. Storage emits an event (put notification) to a queue.
3. **Media workers** pull the event: virus scan, read EXIF, strip location unless the user allowed it, generate variants (thumbnail 200px, feed 1080px, full) in WebP/AVIF, write variants back to storage, then update the photo metadata row to `status=ready`.
4. The photo appears in the feed only when `ready`. Until then the feed shows the previous state — never a broken image.

## 3. Read path
- **CDN** serves every variant. URLs include the variant and a content hash: `cdn.photos/{userId}/{photoId}_feed.jpg`, so a republish changes the URL and cache-busts naturally. Upload never overwrites in place.
- The API returns **metadata + CDN URLs**, no bytes.
- **EXIF and original**: original only behind signed URL to the owner; hotlinking others' originals is bandwidth you don't need.

## 4. The feed
- The fan-out question: push at write time (write into every follower's feed cache) or pull at read time (the reader's request gathers the latest posts from the 500 followees).
- At this scale the standard answer is **hybrid**: push for normal accounts (a small list of post ids per follower, in a sorted store), pull for **celebrities** — those with millions of followers where write fan-out would be absurd. A reader merges their pushed list with the latest posts from any celebrity followees.
- Store the feed as ids only (photo ids + timestamps) and hydrate metadata at read time from a cache; that keeps fan-out cheap and lets edits (caption change, deleted photo) reflect without rewriting feeds.
- **Pagination**: cursor on (timestamp, photoId), not offset. Offset pagination breaks when new posts land at the top.

## 5. What they push on
- **"A photo is deleted."** Fan-out is id-only so deletion is a tombstone on the metadata row; reads filter ids whose metadata says deleted. No mass rewrite.
- **"Celebrity with 100M followers."** Pull path: at read time fetch the celebrity's last N posts from a per-author cache and merge. Also the limit of any push design.
- **"A popular photo gets 1M views in a minute."** That's the CDN's job; origin sees one fetch per edge. If the CDN misses, a per-photo cache and range requests on object storage absorb it.
- **"Uploads spike."** The queue absorbs it; workers are a pool you scale independently of the API. The user's experience is "photo is processing", not a failed upload.

## The 30-second close
Presigned direct upload to object storage, async media workers producing variants and marking ready, CDN-cached immutable variant URLs with content hashes, and a hybrid feed — push to follower lists for normal accounts, pull for celebrities, ids only, cursor pagination.

## What interviewers mark you down for
- API proxying the image bytes. Presigned URLs or nothing.
- Fan-out on write to followers for every author including celebrities.
- Serving the original in the feed and resizing on the fly per request.
- No costs: name the storage tiers (hot CDN, warm object tier, cold archive) since the photos never get deleted.
