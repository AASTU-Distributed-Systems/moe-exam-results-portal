# ADR-010: Audit: local atomic write plus a central searchable view

- **Status:** Proposed (to be accepted by the team at review)
- **Date:** 3 December 2026
- **Related:** FR-35, NFR-25, NFR-27

## Context

Every write must be audited without loss, and an administrator must search across all three services.

## Decision

Each service writes an audit row in the same transaction as every write. It also publishes a summary event, audit.recorded (no reasons, marks or names). Fees-and-Notification keeps the audit_view table that the administrator searches. Details such as the old and new mark and the reason stay in the owning service for exam officers.

## Consequences

**Positive.** No write escapes the audit (NFR-25). One search for the administrator.

**Negative.** About one extra event per write. Writes are far fewer than reads, so the volume is small.

## Alternatives considered

- Aggregate at query time across three services: slow and couples availability.
- A central audit service: a fourth service, not permitted.
- Logs only: not atomic, not searchable.
