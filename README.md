# Chemistry Unlocked engineering audit

**December 2026 · Public summary.** Chemistry Unlocked supports school administration, teaching, assessment and tutoring. The audit recommendation was to hold production sign-off pending remediation and an end-to-end retest. The review documented findings without changing application code.

## What was reviewed

The review covered the application source, repository history, public registration and booking journeys, and eight portal roles. Local checks exercised authenticated application requests against disposable data. A successful page load was counted separately from a successful save, assignment or ticket transition. Production deployment, browser behaviour and external mail and payment delivery require separate verification.

## Portal findings

| Role | Results from the local audit |
|---|---|
| Super Admin | The review covered content, schools, students, availability, settings and support. Some listings ignored search terms, and several forms accepted invalid values. |
| School Admin | Creating and renaming a classroom worked. Creating teachers or students failed with the supplied local schema. |
| Teacher Manager | Existing school work could be reviewed. Creating new work failed, and the roster displayed a fixed student progress value. |
| Teacher | Assigned classrooms and rosters opened. A new homework submission failed before any assignments were saved. |
| Cover Manager | Notified homework could be opened. Search returned an unrelated record, and an overdue assignment was counted as zero. |
| Cover Teacher | Course content and quiz previews opened. The account page offered a password change that the role could not complete. |
| Student | Assigned work and quiz start worked with test records. Quiz resumption failed, and dashboard and progress views disagreed on scores. |
| Support | Queue filtering, priority, replies and closure worked on open tickets. After an agent replied, the pending ticket lost its resolution and closure controls. |

## Booking, security and handover

The demo booking path displayed confirmation without persisting a reservation. Paid tutoring relies on payment confirmation, meeting creation, calendar updates and email. Acceptance should verify each result against a single booking and include a retry. The security review also identified a critical authentication finding requiring remediation and independent retesting. Technical evidence is held in the restricted client report.

Four media files accounted for about 259 MiB of the roughly 350 MiB tracked checkout. The recorded Git pack was about 406 MiB. A reproducible installation, supported database schema and role-specific regression tests are outstanding handover requirements.

## System architecture

One Laravel application serves the public website and all eight roles. Web requests, payment callbacks and scheduled commands enter separately. Application services use relational data, file storage, provider APIs and queued email. The diagram describes the source revision reviewed. It does not establish the production hosting topology.

![Application architecture showing Laravel entry points, storage, provider APIs and mail](system-architecture.svg)
