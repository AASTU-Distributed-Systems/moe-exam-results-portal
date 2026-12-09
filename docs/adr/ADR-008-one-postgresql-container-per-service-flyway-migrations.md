# ADR-008: One PostgreSQL container per service, Flyway migrations

- **Status:** Proposed (to be accepted by the team at review)
- **Date:** 3 December 2026
- **Related:** CON-02, NFR-10, NFR-13

## Context

Each service owns its data, and the experiments must be able to stop one database.

## Decision

Three PostgreSQL 16 containers (reg-db, res-db, fee-db), plus a small one for Keycloak. Flyway applies versioned migrations at service start. Connection pool of 20 per replica; max_connections 200 on res-db. Money is NUMERIC(12,2); times are timestamptz in UTC; outbox payloads are JSONB.

## Consequences

**Positive.** Real isolation, and a database stop test that affects one service.

**Negative.** More containers and memory.

## Alternatives considered

- One PostgreSQL with three schemas: breaks isolation and the database-stop test.
- MongoDB: no benefit here, and money wants transactions.
- A shared database: forbidden.
