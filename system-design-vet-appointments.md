# Design a veterinary practice booking and records system: the system design interview breakdown

**The prompt:** "Design software for a chain of vet clinics: appointment booking, patient records, vaccinations and reminders. A pet is not a person, and the owner is not always the one who brings it in."

The interview is about **a patient record that belongs to an animal, not a human**, **multi-role access**, and **recurring reminders with legal weight**.

## 1. Clarify in one breath
- Actors: pet owner, receptionist, vet, vet nurse, clinic-group admin.
- Objects: `owner`, `pet` (species, breed, weight, microchip), `visit` (appointment or walk-in), `clinical_note`, `vaccination`, `prescription`, `reminder`.
- Targets: a vet sees the full history across every clinic in the group; a consult room is never double-booked; a rabies reminder fires on time because it is legally required in many places.

## 2. The pet is the patient, the owner is a contact
- A `pet` belongs to one or more `owner` contacts (a couple may share a dog), and a visit records who presented the animal and who pays. Do not collapse the two: a rehoming moves the pet's home, not its medical history.
- Merge duplicates on microchip number, the unique legal identifier. When two records match, offer a merge that reparents visits rather than copying them.

## 3. Scheduling with resources
- A visit needs a vet, a room and a duration that depends on the appointment type. Model it as booking a `resource_set` with a slot row per resource (the same conditional-unique approach as any booking system), so "vet free, room busy" is caught in one transaction.
- Emergency walk-ins jump the queue: they take the next free resource without a reserved slot, and the scheduler reflows the day by showing a live waiting list instead of silently pushing fixed appointments.

## 4. Clinical records that are append-only
- A `clinical_note` is written once and amended by an addendum. Weight, temperature and prescriptions are structured observations attached to the visit; the free-text note is immutable. That gives an audit trail and lets insurance claims be reconstructed.
- Access is scoped: a nurse can read records for pets currently in the clinic; the owner portal exposes a curated subset (vaccinations, visit summaries), not raw clinician notes unless the clinic releases them.

## 5. Vaccination schedules and reminders
- Each vaccine has a species-specific schedule (core vaccines at 8, 12 and 16 weeks, rabies annually). The schedule is a rule set per species and region, and the `vaccination` row stores `given_at`, `next_due_at`, `batch`, `administered_by`.
- A reminder job runs daily per clinic timezone, selects vaccinations due within a lead window (e.g. 30, 7, 1 days), and enqueues notifications. It is idempotent on `(vaccination_id, lead_day)` so retries never double-send. Owners can opt out of marketing texts but not of legally required rabies notices unless the clinic records delivery another way.

## 6. Money and stock
- Invoices attach to the visit and the paying owner; a split payment creates two ledger entries against one invoice.
- Drug stock is decremented on administration, not on invoice. Controlled substances need a witness field and a reconciliation report — that is the difference between a toy and a clinic system.

**Trade-offs to name:** slot rows per resource (simple correctness) vs a constraint solver (better utilisation, complex); append-only notes (audit) vs editable notes (vets fix typos, so addenda must be easy); owner-portal openness (engagement) vs privacy.

## 7. Follow-up that separates candidates
"A pet was treated at clinic A on Monday and clinic B on Wednesday; clinic B's vet did not know it was on an antibiotic." Answer: history is queried by `pet_id` across the group from a per-pet read model; cross-clinic notes propagate by event, and a medication-interaction check runs on the merged active-prescription list before the new prescription is signed.

Full breakdown in the repo: `system-design-vet-appointments.md`.
