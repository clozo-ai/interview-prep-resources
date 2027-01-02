# Design a pet adoption platform: the system design interview breakdown

**The prompt:** "Design an app connecting shelters and adopters: shelters list pets, adopters search by area and breed, apply, and the shelter picks one applicant. Thousands of shelters, one pet can only go to one home."

The interview is about **a marketplace of one-of-a-kind items where the inventory is unique, the decision is human, and the same pet must not be promised to two families**.

## 1. Clarify in one breath
- Actors: shelter staff (post, review applications, mark adopted), adopter (search, apply, chat), volunteer/foster.
- Objects: `pet` (shelter_id, species, breed, age, sex, size, photos, status: draft|available|pending|adopted|hold), `application` (adopter, pet, status), `message_thread`.
- Targets: 50k pets live; search under 300ms; a pet's status change is visible everywhere within seconds; an adopter applies to at most N pets at once to avoid hoarding.

## 2. Listings and status lifecycle
- `pet.status` is the inventory: `available → pending (applications in review) → adopted`, plus `hold` (medical/foster), `removed`. Transitions are explicit and audited with who and when.
- A pet's page is served from a read model (denormalised: photos, shelter, summary) because browsing is 100x more frequent than writes. The shelter dashboard writes through to the event log that updates the read model.
- Photos are big: upload to object storage, store URLs and a generated thumbnail/medium variant; lazy-load in lists. Don't inline full-res images in search results.

## 3. Search
- Filters: distance (geospatial index on shelter coordinates), species/breed (normalised taxonomy — "lab mix" maps to Labrador; free-text breeds break filters), age range, size, good-with-kids/dogs/cats flags, and availability.
- Ranking should not be pure recency: an older pet in a high-kill shelter deserves prominence. A simple boost (days-listed × shelter urgency) beats a complex model early. Cache results per query signature briefly; invalidate on status change events for that shelter's pets.
- Full-text search on name/description with the geo filter applied post-index or in a combined engine; if two systems, be explicit about how you avoid returning adopted pets (filter status=available at read and accept tiny staleness, or join read model).

## 4. Applications and the single-winner rule
- An adopter applies to a pet with a short form and optional photo of their home; status per application: `submitted → shortlisted → approved | rejected | withdrawn`. The shelter reviews applicants side by side and approves one.
- Approving an application atomically transitions the pet `pending → adopted` **only if still available/pending** (conditional update, one winner). Other open applications for that pet are auto-closed as "pet adopted" — notify them, don't leave them hanging.
- An adopter limit (e.g. 3 open applications) prevents reserving five pets; a hold expiry (7 days) frees the pet if the shelter never decides. A pet "pending" for too long is a product bug — surface an SLA to the shelter.

## 5. Messaging and trust
- A thread per application so the shelter can ask questions; no separate inbox needed. Notifications are batched (a shelter with 20 applications gets one digest, not 20 pushes).
- Shelter verification: a verified badge on the shelter (email domain, documents) reduces fake listings; the adopter sees respond-rate and how long the shelter takes to reply.

## 6. What the interview is really checking
- Unique inventory: a conditional status transition so one pet → one home, with losing applications closed cleanly.
- Search denormalisation with filters incl. geospatial, and status changes propagating.
- Explicit lifecycle with holds and SLAs.
- Photo storage separation from search documents.

**Trade-offs to name:** read model (fast lists, staleness) vs direct DB (accurate, slow); auto-close losers (clean) vs let them re-apply elsewhere (extra path); caching search (fast, invalidation complexity); strict one-winner (safe) vs soft "pending" allowing multiple holds (risky double-promise).

## 7. Follow-up that separates candidates
"Two shelter staff click Approve on two different applicants for the same pet at the same second." Answer: the approval is a conditional update on the pet row (`... WHERE status IN ('available','pending')`); exactly one succeeds, the second gets 0 rows updated and the UI tells the staffer it was just adopted by a colleague, then closes the other applications.

## 8. The 60-second summary
Shelter writes pet → event → read model for search; geo + taxonomy filters on available pets; applications per pet with conditional approval (one winner) and auto-closed losers; application threads and batched notifications; holds with expiry and shelter SLAs.
