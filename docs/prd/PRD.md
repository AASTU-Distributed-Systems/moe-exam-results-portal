# Product Requirements Document (PRD)

**MoE Examination Registration and Results Portal**  
AASTU — SWEG5111 Advanced Distributed Systems (Section C, Group 7)

| Field | Value |
|---|---|
| **Document** | Product Requirements Document (PRD) |
| **Product** | MoE Examination Registration and Results Portal |
| **Domain Pair** | `A6` National Examination Results & School Registration + `A2` Mobile Money & Wallet Payments |
| **Repository Path** | `docs/prd/PRD.md` |
| **Status** | v1.0 Baseline (aligned with `SRS.md` v0.1 & `ARCHITECTURE.md` v0.1) |
| **Related Docs** | [SRS](../srs/SRS.md) · [Architecture](../architecture/ARCHITECTURE.md) · [Design Goals](../design-goals.md) · [ADRs](../adr/) |

---

## 1. Executive Summary & Vision

### 1.1 Problem Statement
During national examination registration windows and results-day publication, thousands of students and school registrars access the same portal concurrently:
- **Results-day read spikes:** When results go live, students repeatedly refresh lookups. A single uncached service instance quickly hits its knee point (`p95 > 1 s`), causing timeouts and unavailability.
- **Duplicate & uncertain payments:** Under slow mobile-wallet networks, students retry payment requests after timeouts, risking double debits if payments are not idempotent and reconciled.
- **Data sensitivity & insider risk:** Marks, phone numbers, and wallet references are confidential. Cross-student leaks, un-audited staff lookups, or confidential fields leaking into events/SMS notices are unacceptable.
- **Channel unreliability:** SMS gateways and message brokers can experience outages; notifications must never be silently lost or duplicated, and SMS outages must never block registration or result lookups.

### 1.2 Product Vision
Build a resilient, observable, three-service distributed web portal where:
1. **Students** can register for open exam sessions, pay fees once from a simulated mobile wallet, receive English/Amharic notices, and view their own published marks quickly even at peak load.
2. **School Registrars** can register and manage students belonging strictly to their own school.
3. **Exam Officers** can define exam sessions, upload/validate result batches, publish results atomically, and issue audited mark corrections.
4. **Administrators** can monitor payment reconciliation, replay failed notices, and search an immutable audit trail without viewing student marks.

### 1.3 Success Metrics & Product Goals

| Goal | Objective | Measurable Target | Verification |
|---|---|---|---|
| **G-1** | Fast results-day lookups | `p95 <= 500 ms` at 250 concurrent users; cache hit ratio `>= 90%` | `E1` (`NFR-01`, `NFR-03`, `NFR-08`) |
| **G-2** | Zero double charges | 200 duplicate payment requests → `1` debit; unknown outcomes resolved via reconciliation (`<= 120 s`) | `E6` (`FR-16`, `FR-17`, `NFR-15`) |
| **G-3** | Strict student privacy | `0` cross-student result reads in 1,000 randomized attempts (including cached hits) | `E7` (`FR-24`, `NFR-23`) |
| **G-4** | Fault survival | Stopping 1 of 3 Results replicas leaves `>= 99%` success; 60 s broker outage loses `0` events | `E5` (`NFR-09`, `NFR-12`, `NFR-13`) |
| **G-5** | Reliable notifications | 10,000 notices dispatched `<= 60 s`; `0` lost or duplicate notices across SMS outages | `E3`, `E5` (`FR-29`, `FR-31`, `NFR-06`) |
| **G-6** | One-command reproducibility | Clean clone starts full stack and passes smoke test within `10` minutes | Gate `G2` (`NFR-35`) |

---

## 2. Target Users, Personas & RBAC

### 2.1 User Personas & Actors

| Actor | Description | Primary Jobs-to-be-Done |
|---|---|---|
| **Student** | Synthetic examination candidate authenticated via Keycloak JWT. | Register for open sessions, pay fees, view receipts/invoices, receive notices, view own published marks. |
| **School Registrar** | Staff member scoped to one school code. | Register students of their own school, list school registrations, cancel unpaid registrations. |
| **Exam Officer** | Ministry staff managing exam lifecycle. | Define/update exam sessions, upload CSV/batch results, publish results atomically, correct marks with reason, audited individual lookup. |
| **Administrator** | Operations staff (no access to marks). | View payment reconciliation reports, inspect/replay failed notices, search immutable audit log. |
| **Developer / Tester** | Engineering team member (not an in-app role). | Seed synthetic data (`100k` students, `600k` results), run k6 load/chaos/security suites. |

### 2.2 Role-Based Permission Matrix

> **Legend:** `Own` = caller's own records only · `School` = caller's school code only · `Yes` = all records · `-` = `403 Forbidden` (missing/invalid token = `401 Unauthorized`).

| Capability | Student | School Registrar | Exam Officer | Administrator | Requirement |
|---|:---:|:---:|:---:|:---:|---|
| Define / update exam session | - | - | Yes | - | `FR-01` |
| List exam sessions | Yes | Yes | Yes | Yes | `FR-01` |
| Register self for an exam | Own | - | - | - | `FR-03` |
| Register student on behalf | - | School | - | - | `FR-06` |
| View registrations | Own | School | - | - | `FR-07`, `FR-08` |
| Cancel unpaid registration | Own | School | - | - | `FR-09` |
| Pay invoice | Own | - | - | - | `FR-14` |
| View invoices, payments & receipts | Own | - | - | - | `FR-18`, `FR-19` |
| View payment reconciliation report | - | - | - | Yes | `FR-20` |
| Upload result batch | - | - | Yes | - | `FR-21` |
| Publish result batch | - | - | Yes | - | `FR-22` |
| Correct published result | - | - | Yes | - | `FR-27` |
| View own published result | Own | - | - | - | `FR-23` |
| View student result (reason required) | - | - | Yes | - | `FR-28` |
| View & replay failed notices | - | - | - | Yes | `FR-32` |
| Search audit log | - | - | - | Yes | `FR-35` |

---

## 3. Scope, Assumptions & Constraints

### 3.1 In Scope
- Three domain microservices: **Registration Service**, **Results Service**, and **Fees-and-Notification Service**.
- React + TypeScript web frontend (`web/`) behind a single public HTTPS API Gateway.
- Keycloak authentication & RBAC (short-lived JWTs `<= 15 min`), Redis cache & rate limiting, RabbitMQ async messaging, PostgreSQL database-per-service with Flyway migrations.
- Simulated external systems: **Wallet Simulator** and **SMS Simulator**.
- Full observability (Prometheus, Grafana, alerts `AL-1`–`AL-6`, correlation IDs) and chaos/load/security verification (`E1`–`E7`, `S1`–`S8`).

### 3.2 Out of Scope
- Real Ministry of Education systems, real payment gateways, or real telecom SMS networks.
- Real personal student data (100% synthetic roster only).
- Post-payment cancellations/refunds and wallet top-ups (`ASM-08`, `ASM-04`).
- Grading scales, pass/fail calculations, student rankings, appeals/re-marking, or certificates.
- USSD interfaces, native mobile apps, school analytics dashboards, or self-service sign-up/password reset.

### 3.3 Key Assumptions & Constraints
- **Three-service boundary (`CON-01`, `CON-02`):** Exactly 3 domain services, each owning its private PostgreSQL database (`reg_db`, `res_db`, `fee_db`). No shared DBs, cross-service FKs, or 2PC.
- **Gateway-only ingress (`CON-03`):** Domain services expose no host ports; all client traffic enters via the API Gateway.
- **Contract-first REST & Events (`CON-04`–`CON-06`):** Versioned `/api/v1` REST + JSON with OpenAPI 3, mandatory `Idempotency-Key` on writes, `X-Correlation-Id` propagation, and past-tense versioned events with transactional outbox/inbox and DLQ after 3 attempts.
- **Time & localization (`ASM-06`, `NFR-37`, `NFR-38`):** Store/exchange timestamps in UTC (ISO 8601); display in EAT (`UTC+3`) alongside Ethiopian-calendar dates (including Pagume). Support English and Amharic notice templates.
- **Resilience (`CON-07`):** Inter-service timeouts `<= 1,000 ms`, bounded retries (`<= 3` with jitter on idempotent calls only), circuit breakers on slow dependencies.

---

## 4. Core User Journeys & Functional Requirements

### 4.1 Exam Sessions & Registration (`Registration Service`)
- **UC-01 — Define Exam Session (`FR-01`):** Exam officer creates/updates a session with name, year, open/close timestamps, and fee (ETB). Validation rejects `close <= open` or `fee < 0`. Emits `exam-session.defined`.
- **UC-02 / UC-03 — Register for Exam (`FR-02`–`FR-08`):**
  - Registrations are accepted **only** within `[open, close]` (`422 REGISTRATION_CLOSED` outside).
  - At most **one active registration** (`PENDING_PAYMENT` or `CONFIRMED`) per `(studentRef, sessionId)`. Different `Idempotency-Key` → `409 DUPLICATE_REGISTRATION`; same key → idempotent replay.
  - Synchronous fee quote from Fees-and-Notification is required before saving; if unavailable (`> 1,000 ms`), fail closed with `503 FEE_UNAVAILABLE` and create nothing (`FR-05`).
  - School registrars may register students only within their own `schoolCode` (`403` across schools, `FR-06`) and list their school's registrations paged (`<= 50/page`, `FR-08`).
  - Emits `registration.created` via outbox.
- **UC-05 — Cancel or Expire Unpaid Registration (`FR-09`, `FR-12`):**
  - Student or their school registrar can cancel `PENDING_PAYMENT` registrations (`CANCELLED`), triggering synchronous invoice voiding. Refuses `CONFIRMED` or payment-in-progress with `409`.
  - Background expiry job expires unpaid registrations `60 s` after session close (`EXPIRED`), skipping any with `PENDING_VERIFICATION` payments until resolved.

### 4.2 Fees, Payments & Receipts (`Fees-and-Notification Service`)
- **Invoice Issuance (`FR-13`):** Consuming `registration.created` creates exactly one `UNPAID` invoice and emits `invoice.issued`.
- **UC-04 — Pay Registration Fee (`FR-14`–`FR-19`):**
  - Student pays an `UNPAID` invoice via `POST /api/v1/fees/payments` with `Idempotency-Key`.
  - Reusing the same key with the same payload returns the original outcome (`200 duplicate storm` → `1` debit, `FR-16`); reusing the key with a different amount returns `422 IDEMPOTENCY_KEY_REUSED`.
  - Insufficient balance → `FAILED` (`INSUFFICIENT_FUNDS`), invoice stays `UNPAID` so student can retry (`FR-11`, `FR-15`).
  - **Uncertain outcome (`FR-17`):** If the wallet times out (`> 1,000 ms`), payment is recorded as `PENDING_VERIFICATION` (`202`), never `FAILED`. A reconciliation job polls the wallet ledger every `15 s` and settles it to `COMPLETED` or `FAILED` within `120 s`.
  - Completed payments generate a receipt (UTC + Ethiopian date, last 4 chars of wallet ref only, `FR-18`) and emit `payment.completed` → Registration transitions to `CONFIRMED` (`FR-10`).
- **UC-10 — Payment Reconciliation Report (`FR-20`):** Administrator views counts/ETB totals by state and any `PENDING_VERIFICATION` payments stuck `> 120 s` or mismatched with the wallet ledger.

### 4.3 Results Upload, Publication, Lookup & Correction (`Results Service`)
- **UC-06 — Load & Publish Results (`FR-21`, `FR-22`):**
  - Exam officer uploads a batch (CSV/multipart up to `20 MB`). Valid rows save as `DRAFT` (never visible to students); invalid rows (unknown student, mark outside `0..100`, duplicate subject) are returned with row number and reason.
  - Publishing assigns a monotonic `publicationVersion` atomically so readers see either no results or the complete published set, never partial results (`NFR-07`). Emits `results.published`.
- **UC-07 — Own-Result Lookup (`FR-23`–`FR-26`):**
  - Student calls `GET /api/v1/results/me?examId=...`.
  - **Fail-closed entitlement (`FR-26`):** Results checks `CONFIRMED` registration against Registration (cached up to `5 min`). If unreachable and no valid confirmation `<= 5 min` exists, returns `503 ENTITLEMENT_UNAVAILABLE` with zero marks.
  - Uses Redis cache-aside (`res:` namespace) with TTL jitter, single-flight protection, and negative caching.
  - Cross-student access attempts return `403`/`404` with zero data and log a security event (`FR-24`). Unconfirmed or unpublished requests return `NOT_REGISTERED` (`403`) or `RESULT_NOT_PUBLISHED` (`404`) without leaking `DRAFT` existence (`FR-25`).
- **UC-08 — Corrections & Audited Staff Lookup (`FR-27`, `FR-28`):**
  - Exam officer corrects a published mark with a mandatory reason → new `publicationVersion`, cache invalidation (`<= 60 s` visibility), audit record, and `result.corrected` event.
  - Staff viewing an individual student's result must supply `?reason=` (`422 REASON_REQUIRED` if omitted), logged to the audit trail.

### 4.4 Notifications & Audit Trail (`Fees-and-Notification Service` + All Services)
- **UC-09 — Event-Driven Notices (`FR-29`–`FR-33`):**
  - `results.published` triggers cursor-paged contact lookup from Registration and fans out one notice per confirmed student per version (`32` concurrent workers).
  - `payment.completed` / `payment.failed` / `result.corrected` also dispatch notices in the student's preferred language (`en` or `am`).
  - Failed SMS deliveries retry via RabbitMQ TTL delay queues (`10 s`, `60 s`, `300 s`); after 3 failures, notices move to `fee.notice.failed` (the failed list).
  - **Privacy rule (`NFR-27`):** Notice payloads and event bodies never include marks, student names, phone numbers, or full wallet references.
- **UC-10 — Replay Failed Notices (`FR-32`):** Administrator inspects `fee.notice.failed` and replays failed notices idempotently.
- **UC-11 — Immutable Audit Log (`FR-35`):** Every write across all three services is written locally and emitted via `audit.recorded` to a central read-only audit view searchable by administrator (`<= 50/page`).
- **UC-12 — Deterministic Seed Data (`FR-36`):** Seed script generates `100,000` synthetic students, wallets, registrations, and `600,000` result rows from a seed with a verifiable checksum.

---

## 5. Non-Functional Requirements, Load Profiles & Partition Behaviour

### 5.1 Key SLA & Quality Targets
- **Performance (`NFR-01`–`NFR-07`):**
  - Own-result lookup (warm cache, `LP-1`, 250 VUs): `p95 <= 500 ms`, hit ratio `>= 90%`.
  - Own-result lookup (cold cache, `LP-1b`, 100 VUs): `p95 <= 1,000 ms`, errors `< 1%`.
  - Registration & Payment (`LP-2`, 100 VUs): `p95 <= 800 ms`, errors `< 1%`.
  - Fan-out (`LP-3`): `10,000` notices delivered `<= 60 s` while lookup `p95 <= 800 ms`.
- **Scalability (`NFR-08`):** Results service scaling efficiency `>= 0.5` at 3 replicas.
- **Dependability (`NFR-09`–`NFR-14`):** `>= 99%` success when 1 of 3 Results replicas stops (`<= 10 s` reroute); `/health` & `/ready` probes; circuit breaker cuts registration `p95` by `>= 50%` under `2,000 ms` fault; `0` lost events across `60 s` broker outage; `< 1%` errors when SMS simulator is down.
- **Security & Privacy (`NFR-21`–`NFR-28`):** Pass `S1`–`S8`, `100%` RBAC matrix compliance, `0` cross-student reads, Redis rate limits (`RL-1`: 10/min, `RL-2`: 10/10s, `RL-3`: 60/min), `0` confidential fields in events/notices, `0` secrets in Git.
- **Observability & Build (`NFR-29`–`NFR-36`):** Four golden signals per service, `100%` correlation ID propagation, alerts fire `<= 2 min`, CI `< 10 min` per service (`>= 40%` coverage at `G3`, `>= 60%` at `G6`).

### 5.2 Partition & Consistency Choices

| Component / Flow | Choice | Behaviour During Partition / Fault |
|---|---|---|
| **Registration** | Consistency-first | Fails closed (`503`) if fee quote unavailable; commits locally & queues outbox if broker is down. |
| **Fees: Payments** | Consistency-first | Never guesses on timeout; marks `PENDING_VERIFICATION` and reconciles against wallet ledger. |
| **Fees: Notices** | Availability-first | SMS outages never block registration/payment/lookups; retries (`10s`/`60s`/`300s`) + admin replay. |
| **Results: Reading** | Availability-first | Serves from replicas & Redis cache during partial outages; corrections propagate `<= 60 s`. |
| **Results: Entitlement** | Consistency-first (fail closed) | Refuses marks (`503`) if entitlement cannot be confirmed within `5 min`. |

---

## 6. Release Gates & Verification Plan

| Gate | Target | Required Evidence |
|---|---|---|
| **G3** | Contracts & Skeletons | Frozen OpenAPI + JSON Schemas (`v1-contracts`), 3 services deployable with Flyway V1, `/health` & `/ready`, Compose core, green CI (`>= 40%` coverage). |
| **G4** | End-to-End Flows | Three async event flows working through gateway, `X-Correlation-Id` across all logs, Testcontainers integration tests passing. |
| **G5** | Hardening & Security | Circuit breakers, TLS, RBAC, rate limits (`RL-1`–`RL-3`), audit view, 3 Results replicas, security suite `S1`–`S8` passing. |
| **Data** | Experiments `E1`–`E7` | `LP-1`–`LP-4` & fault/idempotency runs executed 3× each with hypothesis sheets (`F-06`) and raw k6 outputs committed. |
| **G6** | Final Delivery | Clean-machine one-command reproduction, evidence index, final report, 5-minute demo video, contribution matrix (`>= 60%` coverage). |

---

## 7. Open Questions (Carried from SRS v0.1)

| ID | Question | Current Product Decision |
|---|---|---|
| **OQ-01** | Signed-in JWT access vs. unauthenticated student ID lookup? | Signed-in JWT access only (`FR-23`, `FR-34`). |
| **OQ-02** | Keep School Registrar functions (`FR-06`, `FR-08`, `FR-09`)? | Kept as Should-have (`S`). |
| **OQ-03** | Show marks only per subject (no pass/fail)? | Yes, marks `0`–`100` only (`ASM-05`). |
| **OQ-04** | Disallow post-payment cancellation/refunds? | Yes (`ASM-08`). |
| **OQ-05** | How Notification obtains phone numbers without putting them in events? | Internal service-token lookup to Registration (`ADR-09`). |
| **OQ-06** | Are `NFR-03` (`250` VUs) and `NFR-06` (`60 s` fan-out) realistic on lab hardware? | Baseline targets; recalibrate after first `E1` run. |
