# ADR-011: Technology stack and deployment

- **Status:** Proposed (to be accepted by the team at review)
- **Date:** 3 December 2026
- **Related:** CON-11, CON-12, NFR-35, NFR-36

## Context

The manual's recommended stack (13.5) matches the team's proposal. The lab runs everything on one host.

## Decision

Java 21 with Spring Boot 3, Spring Cloud Gateway, Config and Eureka, Resilience4j, Micrometer. React with TypeScript. PostgreSQL, RabbitMQ, Redis, Keycloak, Prometheus, Grafana, k6, Toxiproxy. Docker Compose with profiles (core, sim, obs, chaos) and GitHub Actions. Versions are pinned in docker-compose.yml and pom.xml. No deviation from the manual's defaults.

## Consequences

**Positive.** Known tools with course support. One command to start.

**Negative.** About 9 GB of container memory limits (section 12.3). A smaller host needs fewer replicas or smaller heaps.

## Alternatives considered

- Node or Python services: no course examples to follow.
- Kubernetes: no measured need, heavier for a lab.
- A service mesh: out of scope.
