# Design a learning management system (LMS): the system design interview breakdown

**The prompt:** "A university and corporate training platform runs 20,000 courses for 5 million learners. Instructors publish assignments, learners submit files, graders grade, and courses have enrollment, deadlines and grades. Design it."

The interview is about **role-scoped access**, **submissions that are immutable artefacts**, and **deadlines that vary by timezone**.

## 1. Clarify in one breath
- Roles: admin, instructor, learner, grader/TA. A course has sections; a section has an instructor and enrolled learners.
- Content is a versioned curriculum (modules -> lessons -> assignments).
- Graded submissions are the heart of the system; everything else is CRUD-heavy.

## 2. Authorization is membership plus role
- `enrollment(user_id, course_id, role, section_id, status)` with a unique key on `(user_id, course_id)`. Every read and write checks membership for the course; the cache holds `user -> courses -> role`.
- The same course can be taken by the same person twice in different terms: make `term_id` part of the enrollment key so a retake does not overwrite old grades.
- Access to anything (lesson, submission, grade) is resolved through the enrollment, never through a URL parameter alone.

## 3. Submissions are immutable and versioned
- `submission(id, enrollment_id, assignment_id, submitted_at, file_key, attempt_no, status)`; a resubmission is a new row with the next `attempt_no`, and the assignment policy says whether the latest, the best or the first counts.
- Files go to object storage with a key derived from ids; the database row is the source of truth for what was handed in when.
- Grade is separate from submission: `grade(submission_id, grader_id, score, rubric_json, feedback, graded_at, released_at)`. `released_at` lets grades be held until everyone is graded.

## 4. Deadlines are stored in UTC with the course timezone
- `assignment.due_at_utc` is computed from the course's timezone when the instructor sets "Friday 11:59 pm". A late flag is computed at submission time (`submitted_at > due_at_utc + grace`), not by a job.
- Extensions are per-learner overrides (`deadline_override(enrollment_id, assignment_id, due_at_utc)`), which is why you never store the deadline only on the course.

## 5. Scale and the heavy paths
- Most traffic is reads of course content: CDN + cache by `(course_id, content_version)`.
- Grading and submission listings can be large: index `(assignment_id, submitted_at)` and paginate by keyset.
- Notifications (new assignment, grade released, deadline soon) are queue jobs with dedupe per (user, event).

## 6. Trade-off to name
- **Flexible content model vs fixed schema**: a block-based content tree (each lesson is a list of typed blocks) copes with every course type but needs versioning and validation; a rigid table per type is simpler but every new content type is a migration. Choose blocks with versioned content and a publish step.

Full breakdown in the repo: `system-design-lms.md`.

**A learner submits five minutes before the deadline, the file upload takes two minutes, and the due date is 11:59 pm in the course's timezone. Which timestamps decide "late"?**
