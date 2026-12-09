# ADR-001: Three services split by data ownership

- **Status:** Proposed (to be accepted by the team at review)
- **Date:** 3 December 2026
- **Related:** CON-01, FR-01 to FR-36

## Context

The manual allows exactly three domain services. The SRS has registration state, a read-heavy results path, and money and notices that behave very differently under failure.

## Decision

Registration owns exam sessions, the student roster and registrations. Results owns result batches, publication, lookups and corrections. Fees-and-Notification owns fee schedules, invoices, payments, receipts, notices and the central audit view. Each service owns its own database. Notices and audit live inside Fees-and-Notification. The wallet and SMS simulators are external systems, not services.

## Consequences

**Positive.** Results can be scaled and cached on its own (E2). All money logic sits in one place. No shared tables.

**Negative.** Fees-and-Notification is the largest service and carries two concerns: payments (consistency-first) and notices (availability-first). We keep them in separate packages, thread pools and queues. Registration is called by both other services.

## Alternatives considered

- Split by technical layer: rejected, nothing owns its data.
- Notifications as a fourth service: not permitted by the counting rule (manual 13.2).
- Payments separate from notices: would make four services.
- Merge Results into Registration: rejected, the load profile, scaling and failure rules differ.
