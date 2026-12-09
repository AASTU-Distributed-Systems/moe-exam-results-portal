# ADR-003: RabbitMQ as the message broker

- **Status:** Proposed (to be accepted by the team at review)
- **Date:** 3 December 2026
- **Related:** CON-06, NFR-12, NFR-17, NFR-29

## Context

The services need reliable asynchronous delivery, visible queue depth and a dead-letter queue.

## Decision

One RabbitMQ node. One durable topic exchange, portal.events. One durable queue per consuming group. A dead-letter exchange, portal.dlx. Consumers acknowledge after the database commit and give up after 3 delivery attempts, which dead-letters the message. Notice retries use TTL delay queues (ADR-009).

## Consequences

**Positive.** Queue depth and consumer lag come from the broker's own metrics. Dead-lettering is built in.

**Negative.** A single node is a single point of failure. We accept this and test the outage (E5). There is no replay of history; it is not needed.

## Alternatives considered

- Kafka: heavier to run, replay not needed.
- Redis Streams: weaker delivery guarantees and tooling.
- NATS: less familiar tooling for the team.
