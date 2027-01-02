# Design a medical imaging archive (PACS): the system design interview breakdown

**The prompt:** "A hospital network stores X-rays, CTs and MRIs from scanners and uploads them for radiologists to read and for patients to view later. Studies can be gigabytes. Design the archive."

The interview is about **very large immutable binary objects with strict metadata, long retention and regulated access**.

## 1. Clarify in one breath
- Actors: scanner/imaging device (writes a study), radiologist (reads, reports, adds annotations), referring doctor (views), patient (views via portal), retention and audit.
- Objects: `patient` (MRN), `study` (accession, modality, body part, study time, referring order), `series` (sequence of images), `instance` (one DICOM image file, sometimes thousands per study), `report` (text, signed by radiologist), `access log`.
- Targets: radiologist opening a study under a second for preview (thumbnails, key images); full download tolerant of slow connections; nothing lost for 7-10 years; every access audited.

## 2. DICOM structure and why it shapes the storage
- A study is a tree: study -> series -> instances. Each instance is a DICOM file (usually 0.5-20 MB, a full study can be 500 MB - 5 GB). The metadata inside DICOM carries patient, study and series identifiers, and is itself the index key.
- Store the DICOM files as immutable objects in object storage, addressed by a content hash or `(study_uid, series_uid, instance_uid)`. Object storage handles the size and the long tail of access well; keep a separate metadata database with the tree and searchable fields.
- Never rewrite an object. A corrected instance is a new version with a reason; a report is a separate versioned document. Radiology is a record: "what did the scanner produce that day" must be reproducible.

## 3. Ingest from scanners reliably
- The scanner (or a gateway on the hospital LAN) pushes instances over DICOM/C-STORE or uploads to an HTTPS endpoint. The ingest path writes the object first, records `pending` instance metadata keyed by StudyInstanceUID/SeriesInstanceUID/SOPInstanceUID (unique), then finalizes the study when all expected instances arrive or a timeout passes.
- Uploads are resumable and content-addressed so a retried upload of the same instance is a no-op. A scanner that resends the study rebuilds nothing.
- Back-pressure: an MRI can produce thousands of instances in a burst. Ingest writes to a queue, workers upload to object storage in parallel, the metadata DB is updated in batches, and the study is marked `available` as soon as the first series is complete so radiologists are not blocked by the last series.
- DICOM metadata is parsed at ingest (modality, body part, patient ids, acquisition time) so search works before anyone looks at the image; PHI stays tagged, never in logs.

## 4. Read path: preview fast, full fidelity on demand
- Radiologists scroll slices: the viewer requests thumbnails and a compressed version first, then the diagnostic-quality instances. Generate a compressed rendition per series (a transcoding job after ingest) and serve previews from a CDN; original DICOM is fetched from object storage through the viewer's backend.
- A manifest endpoint returns the study tree with instance ids and URLs so the viewer can prefetch the next series while the radiologist reads the current one.
- Cache hot studies at the edge for the working day; the same study is read by the radiologist, then the referring doctor, then the patient - all in the same week.
- Display must carry the right windowing and orientation; that is in the DICOM tags and a bit of rendering metadata, not a re-encode of the pixels.

## 5. Access control, audit and consent
- Every read is authorized against the patient-doctor relationship (who is treating this patient, which site, break-glass for emergencies) and logged with user, study, purpose and time. Logs are append-only and queryable ("who saw this patient's images last month") for compliance.
- Patient portal access is time-boxed and separate: signed URLs with short expiry for specific studies, rate limited, no listing of other patients.
- De-identification for research and AI training is a pipeline that removes or hashes the right DICOM tags, replaces ids with a study-specific pseudonym and re-writes a new DICOM object; keep the mapping in a controlled table.

## 6. Retention, lifecycle and availability
- Retention policies by study type (adult 7+ years, paediatric longer) drive storage tiers: hot for the first 30 days, warm after, cold/archive after a year - the metadata stays hot so search still works, and a cold object is fetched on demand with a small delay and a pre-fetch job for scheduled appointments.
- Immutability means the archive is the source of truth; a second copy in another region or offline tape is the disaster plan. Restore time is a stated number, not a hope.
- Integrity: checksum each object at ingest and verify on read or in a slow scrub job; a mismatched checksum marks the object degraded and restores from replica.

## 7. What the interview is really checking
- DICOM tree modelled as study/series/instance with object storage for pixels and a metadata DB for search.
- Idempotent, resumable, content-addressed ingest with a queue and early availability.
- Preview renditions and CDN vs full-fidelity originals for the diagnostic read.
- Access control with break-glass, audit logs, signed URLs for patients.
- Lifecycle tiers, retention, replication, integrity scrubs, de-identification for secondary use.

**Trade-offs to name:** object storage (cheap, durable, slower per file) vs block/file store (faster, expensive at scale); store original DICOM plus renditions (fidelity, double storage) vs recompress (smaller, lossy risk); immediate availability on first series (fast reading) vs wait for the full study (cleaner manifest, delay); hot cache at the edge (fast reads) vs privacy risk from copies outside the controlled zone.

## 8. Follow-up that separates candidates
"A 3,000-instance CT study is interrupted at 80% upload, the scanner reconnects and resends the whole study overnight, and a radiologist wants to read it now." Answer: instances are content-addressed and keyed by SOPInstanceUID so the resend is a no-op for the 2,400 already stored; the study is marked available when the last series currently expected is complete; the radiologist reads previews of the complete series already there while the remaining ones trickle in, and the manifest updates live as each series finalizes.

## 9. The 60-second summary
Pixels live as immutable DICOM objects in object storage keyed by study/series/instance, with a metadata DB for the tree and search; scanners ingest through a queue with idempotent, resumable, content-addressed uploads and the study becomes readable as soon as the first series is complete; readers get compressed renditions via CDN and originals on demand through a manifest; every access is authorized and audited, patient links are short-lived signed URLs; retention tiers, replication and checksum scrubs protect a decade-old record.
