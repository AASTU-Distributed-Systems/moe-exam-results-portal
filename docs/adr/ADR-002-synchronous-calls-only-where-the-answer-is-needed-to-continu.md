# ADR-002: Synchronous calls only where the answer is needed to continue

- **Status:** Proposed (to be accepted by the team at review)
- **Date:** 3 December 2026
- **Related:** CON-07, FR-05, FR-09, FR-26, NFR-11

## Context

The manual asks for at least one synchronous call and one event, and says to use a call only when the caller cannot go on without the answer.

## Decision

Seven internal synchronous calls (section 9.1, S-2 to S-8): fee quote, invoice void, entitlement check, contact lookup for fan-out, wallet debit, wallet status and void, SMS send. Everything else is an event. Every call has a timeout of 1,000 ms or less, a service token, and a circuit breaker.

## Consequences

**Positive.** Short, explicit dependency list. Each call has a defined failure behaviour and an experiment (E4, E5).

**Negative.** Registration is on the path of two other services. A call chain can fail as a whole; the fail-closed rules and breakers contain that.

## Alternatives considered

- Everything as events (event-carried entitlement table in Results): rejected for now because Registration stays the single authority for eligibility. Revisit if E1 shows the entitlement call is the bottleneck.
- Everything as REST: rejected, it couples the services and leaves E3 with nothing to compare.
- gRPC between services: rejected, the manual asks for OpenAPI and REST/JSON contracts.
