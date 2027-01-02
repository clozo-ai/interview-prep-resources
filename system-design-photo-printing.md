# Design a photo printing service: the system design interview breakdown

**The prompt:** "Customers upload phone photos, pick print sizes, quantities and finishes, pay, and the lab prints and ships them within 48 hours. Design it."

The interview is about **big binary uploads, print-ready file processing with colour and resolution rules, and an order that fans out into physical items with a hard quality gate**.

## 1. Clarify in one breath
- Actors: customer (picks photos, crops, orders), lab operator (runs printers, checks jobs), print lab machines (printers, cutters, colour calibration), shipping carrier.
- Objects: `photo` (upload id, original object, exif, dominant colours), `print item` (order, photo, size, finish, crop, quantity, print-ready file, status), `order` (customer, address, payment, status), `lab job` (print batch: items for one printer/size/finish, sheet layout), `shipment`.
- Targets: upload of 50 photos from a phone over mobile data without pain; print-ready files accurate (resolution, colour profile, crop) before printing; order status visible; a reprint policy for lab errors.

## 2. Uploads: direct to object storage, resumable
- The photo never passes through the app server: the client asks the API for a presigned upload URL (multipart for large files), uploads to object storage directly, then confirms with the upload id. The server validates the object (exif, dimensions, checksum) asynchronously and creates the `photo` record.
- Resumable multipart with retry per part means a dropped mobile connection does not restart a 15 MB upload. Deduplicate by content hash per customer so the same photo uploaded twice (common on phones) is stored once and linked to both orders.
- EXIF orientation is applied to a canonical version; the original is kept (never recompressed) for reprints at larger sizes.

## 3. Print-ready processing is the quality gate
- A print item needs a file whose pixel dimensions meet the printer's required DPI for that size (e.g. 1800x1200 for 6x4 at 300 DPI). If the customer's crop is smaller than required, show a warning and a recommendation (smaller size) - do not silently upscale.
- Crop: the customer picks an aspect ratio on the phone; store the crop rectangle per print item, never overwrite the original. Processing is deterministic: original + crop rect + size + colour profile -> print-ready file. If the customer changes the crop, the generated file is versioned.
- Colour: convert to the lab's printer profile (sRGB to the printer ICC), optional auto-enhance applied as a separate step with a flag so the customer sees the print preview. Keep the print-ready file in object storage keyed by (print item, version).
- Processing is asynchronous on a queue; the item moves `uploaded` -> `processed` -> `ready_for_print` or `needs_action` (too small, corrupt). An order is printable only when all its items are ready or explicitly overridden.

## 4. Lab jobs: batching physical items
- The lab prints on sheets: multiple prints per sheet, by size, finish and printer. A lab job groups ready items for the same printer/size/finish into a sheet layout (imposition) - the operator or the scheduler builds it from the queue. Each sheet has a barcode printed in the margin; the packing station scans it to know the order contents.
- Lab machines report job status (queued, printing, done, jam/error) through a driver or a folder-watcher. The system maps back to print items; a jam means the sheet is reprinted and the items stay unshipped.
- Cut, sort, pack: each order has a packing list (photo, size, quantity, finish) and a bag per order; the packer scans the order QR to confirm the right set. Wrong-item errors are the most expensive per unit, so the scan gate matters.

## 5. Orders, pricing and status
- Price = sum over items of (size price + finish price) x quantity + shipping. Discounts and promo codes are line items with an authorisation. Prices live in a config versioned by date.
- Order status is derived from items: `awaiting_uploads` (if the client uploads later), `processing`, `in_lab`, `shipped`, `delivered`, `issue`. Customers see per-item status and a tracking link; the lab sees only its queue.
- Payment capture at order time; refunds or reprints for lab errors are exceptions with a reason, and the reprint creates a no-charge replacement order linked to the original (traceable, not a new sale).

## 6. Mistakes, reprints and volume spikes
- Reupload requests: a photo that fails the resolution gate gets a "needs a bigger file" state, not an instant refund; the order waits until the customer acts or the deadline passes.
- Spikes: holidays and give-away days (school photo season) mean tens of thousands of print items in a day. Queues with per-size workers and a lab capacity cap per printer; the customer-facing promise date is computed from capacity, not a flat 48h. Show the date honestly.
- Storage lifecycle: originals kept for reprints for a period (say 12 months, then archived to cold storage), print-ready files dropped after shipment (regenerable), old orders archived with their logs.

## 7. What the interview is really checking
- Direct resumable multipart uploads to object storage with server-side validation, content-hash dedupe, EXIF canon.
- A deterministic print-ready pipeline: DPI gate, crop rect on original, ICC conversion, versioned output.
- Lab batching by printer/size/finish with barcode-driven packing and jam/retry handling.
- Derived order status, capacity-aware promise dates, reprints as linked replacement orders.
- Storage lifecycle for originals vs regenerable print files; idempotent processing queue.

**Trade-offs to name:** original kept forever (reprints, storage cost) vs recompress on upload (cheap, quality loss); client-side crop rect (non-destructive) vs baked crop (simpler, loses options); auto-enhance by default (nicer prints, surprises) vs opt-in; batch by printer (efficiency) vs per-order (simpler, slower); promise 48h (simple) vs capacity-based date (honest, variable).

## 8. Follow-up that separates candidates
"A customer uploads a 2 MP photo from a 2009 phone and orders a 12x8 print, and the lab printer misprints 3 of the 20 prints on the sheet." Answer: the DPI gate computes that 2 MP cannot make 12x8 at 300 DPI and marks the item `needs_action` with a suggested size before anything is printed - the customer chooses a smaller size or picks another photo. For the misprint, the sheet row records which items were on it; the operator marks a print error on the items, a reprint job reuses the same versioned print-ready files without asking the customer anything, and the square prints at the right size on the next cut.

## 9. The 60-second summary
Uploads go straight to object storage as resumable multipart with hash dedupe and a server-side EXIF canon; print items carry a non-destructive crop and pass a DPI gate before an asynchronous deterministic pipeline produces versioned print-ready files in the printer's colour profile; lab jobs batch items by printer, size and finish with barcode-driven packing; order status derives from item states and the promise date from capacity; reprints are linked no-charge replacement orders, and storage lifecycle keeps originals for reprints while dropping regenerable files.
