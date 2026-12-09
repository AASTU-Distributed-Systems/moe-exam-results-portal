# ADR-007: Authentication and authorisation with Keycloak and JWT

- **Status:** Proposed (to be accepted by the team at review)
- **Date:** 3 December 2026
- **Related:** FR-34, NFR-21 to NFR-26, CON-03, CON-08

## Context

The manual requires a short-lived signed token, at least three roles, a gateway as the only way in, and tests S1 to S8.

## Decision

Keycloak with OIDC. The web client uses the authorisation code flow with PKCE. Access tokens last 15 minutes and carry roles, studentRef or schoolCode, and the audience portal-api. The gateway checks signature (cached signing keys), expiry, audience and the role allowed on the route. Every service checks the token again and applies ownership rules (the studentRef claim must match the record). Calls between services use client-credentials tokens with scopes. Domain services publish no host ports.

## Consequences

**Positive.** Defence in depth: a call that skips the gateway still needs a valid token (S7). Existing tokens survive a short Keycloak outage.

**Negative.** Every call validates a token twice (cheap, no network call). Test accounts must be seeded (section 12.6).

## Alternatives considered

- A custom token service: more code, more risk.
- Opaque tokens with introspection: an extra network call per request, bad for p95.
- Trust the gateway only: one mistake exposes everything.
