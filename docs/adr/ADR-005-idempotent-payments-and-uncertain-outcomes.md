# ADR-005: Idempotent payments and uncertain outcomes

- **Status:** Proposed (to be accepted by the team at review)
- **Date:** 3 December 2026
- **Related:** FR-14 to FR-17, NFR-15, NFR-19

## Context

A payment can time out after the wallet applied the debit. A student who sees a hang will pay again.

## Decision

Every write has an Idempotency-Key, stored with a hash of the request in idempotency_keys (unique per user and key). The payment ID is the wallet reference. Transaction 1 stores the payment as INITIATED before the wallet call. The wallet call times out after 900 ms. An unknown outcome becomes PENDING_VERIFICATION. A reconciliation job runs every 15 s on payments older than 10 s: it asks the wallet by reference; APPLIED completes the payment; NOT FOUND after 60 s triggers a void request and then FAILED. A duplicate that arrives while the first is running waits up to 600 ms, then returns the stored response, or 202 with the same payment ID.

## Consequences

**Positive.** No double debit, and no guessing. A crash between the wallet call and transaction 2 is covered by the same job (INITIATED payments older than 30 s).

**Negative.** A student may see 'being verified' for up to about 90 seconds. The wallet must support lookup by reference and void; our simulator does.

## Alternatives considered

- Retry the debit on timeout: safe only if the wallet is idempotent, and hides the problem.
- Treat a timeout as failed: can take money without a payment.
- A distributed lock: does not survive crashes and adds a dependency.
