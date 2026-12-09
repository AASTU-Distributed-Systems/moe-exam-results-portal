# ADR-009: Notice delivery and contact lookup

- **Status:** Proposed (to be accepted by the team at review)
- **Date:** 3 December 2026
- **Related:** FR-29 to FR-32, NFR-06, NFR-27, OQ-05

## Context

10,000 notices must go out quickly after publication, retry when SMS fails, and carry no marks or phone numbers in events.

## Decision

On results.published, Fees-and-Notification creates a fan-out job (unique per session and version). It reads Registration's internal contacts API in pages of 500, with a saved cursor so it can resume. It inserts notices (unique per type, student, session and version) and copies the phone number into the notice only until the notice is in a final state, then clears it. Dispatch uses a RabbitMQ work queue with 32 concurrent consumers. A failed attempt goes to a delay queue of 10 s, then 60 s, then 300 s; after the third failure the notice is FAILED and appears on the failed list. Texts contain a link or reference only.

## Consequences

**Positive.** Phone numbers never travel in events. Queue depth and lag are visible. The failed list is complete and can be replayed.

**Negative.** Fan-out needs Registration to be up (it resumes if not). A phone number sits briefly in a second database.

## Alternatives considered

- Put the phone number in the event: breaks NFR-27.
- Look the phone up at send time for every notice: 10,000 calls and retries depend on Registration.
- A database scheduler polling for due notices: simpler, but queue depth and lag are less visible.
- Send inside the publish request: blocks the officer and fails NFR-06.
