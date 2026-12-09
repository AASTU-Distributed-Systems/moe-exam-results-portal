# ADR-012: Contract-first APIs and event schemas

- **Status:** Proposed (to be accepted by the team at review)
- **Date:** 3 December 2026
- **Related:** CON-04, NFR-32

## Context

G3 freezes the contracts, and the three services are built in parallel.

## Decision

Write the OpenAPI 3 files (one per service) and the JSON Schema for each event first, in docs/openapi and docs/events. Lint them in CI. Tag v1-contracts at G3. A breaking change needs a new path version or event version.

## Consequences

**Positive.** Parallel work, generated stubs and clients, contract tests.

**Negative.** Some design effort before code.

## Alternatives considered

- Generate the specification from code: drift between code and contract.
- AsyncAPI for events: may be added later, JSON Schema is enough for now.
