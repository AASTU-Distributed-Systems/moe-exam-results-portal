# ADR-006: Results read path: Redis cache-aside

- **Status:** Proposed (to be accepted by the team at review)
- **Date:** 3 December 2026
- **Related:** FR-23, FR-26, NFR-01, NFR-08, NFR-20, NFR-30

## Context

Results day concentrates reads on one kind of data, and students refresh.

## Decision

Cache-aside in the shared Redis. Result key res:r:{sessionId}:{studentRef}, TTL 60 s with plus or minus 20% jitter, deleted on correction. Single-flight per key (a lock inside the replica and a Redis SET NX lock of 2 s across replicas). Negative answers cached for 5 s. Entitlement snapshot res:ent:{sessionId}:{studentRef} for 5 minutes, only for confirmed students. If Redis is down, read the database through a bulkhead of 20 concurrent reads per replica.

## Consequences

**Positive.** Most lookups never touch the database (target 90% hit ratio). A correction is visible within 60 s even if the delete is lost.

**Negative.** A shared Redis needs a quota rule (section 8.6). A 60 s TTL means one database read per key per minute.

## Alternatives considered

- No cache and database read replicas: more infrastructure and slower.
- In-process cache only: three replicas disagree, no shared quota.
- Precompute and warm all keys at publication: possible later as an optimisation.
- A CDN: wrong for private data.
