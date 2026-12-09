# ADR-004: Transactional outbox, inbox and choreographed saga

- **Status:** Proposed (to be accepted by the team at review)
- **Date:** 3 December 2026
- **Related:** NFR-12, NFR-13, NFR-17, NFR-18, FR-10, FR-13

## Context

A registration, its invoice and its payment live in two services. There is no distributed transaction, and publishing after commit can lose events.

## Decision

Each service writes its events to an outbox table in the same transaction as the business change. A relay publishes them with publisher confirms and marks them sent. Each consumer records the event ID in an inbox table in the same transaction as its own state change. The registration and payment workflow is a choreography: no coordinator, and undoing means voiding the invoice or expiring the registration.

## Consequences

**Positive.** No lost events and no events for rolled-back changes. Duplicate delivery is harmless.

**Negative.** The relay adds about 100 ms of latency. Outbox tables grow, so sent rows are deleted after 7 days. A choreography is harder to see, so the sequence and state diagrams document it.

## Alternatives considered

- Publish after commit: a crash between the two steps loses events.
- Two-phase commit: forbidden by the manual.
- Change data capture with Debezium: extra infrastructure.
- Orchestrator with a coordinator: another component with no clear home among the three services.
