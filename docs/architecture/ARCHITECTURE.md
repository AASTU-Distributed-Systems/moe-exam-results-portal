# Architecture Design Document

**MoE Examination Registration and Results Portal**  
SWEG5111 Advanced Distributed Systems, Section C, Addis Ababa Science and Technology University  
Version 0.1 draft, 3 December 2026

|   |   |
|---|---|
| **Document** | Architecture Design Document |
| **Project** | MoE Examination Registration and Results Portal (working title) |
| **Course** | SWEG5111 Advanced Distributed Systems, Section C, Addis Ababa Science and Technology University |
| **Domain pair** | A6 National examination results and school registration + A2 Mobile money and wallet payments |
| **Version and status** | 0.1, draft for team review. Every ADR is Proposed until the team accepts it. |
| **Date** | 3 December 2026 |
| **Builds on** | Software Requirements Specification v0.1 (docs/srs/SRS.md) and the team charter (F-01) |
| **Repository path** | docs/architecture/ARCHITECTURE.md, with diagrams in docs/c4/, decisions in docs/adr/ and the goal mapping in docs/design-goals.md |

**Contents**

- 1. Introduction
- 2. Architecture drivers
- 3. Architecture principles
- 4. System context (C4 level 1)
- 5. Containers (C4 level 2)
- 6. Components (C4 level 3)
- 7. Runtime views
- 8. Data architecture
- 9. Communication design
- 10. Security architecture
- 11. Resilience and failure handling
- 12. Deployment
- 13. Observability and runbook
- 14. Design goals mapping (F-07)
- 15. Traceability to the SRS
- 16. Risks, open issues and next steps
- Appendix A. Architecture decision records (F-05)


## 1. Introduction


### 1.1 Purpose

This document describes the architecture the team will build for the MoE Examination Registration and Results Portal: the parts, how they talk, where data lives, and why each major choice was made. It answers the SRS. It is the input for the OpenAPI and event contracts (gate G3), for the implementation, and for the experiments E1 to E7.


### 1.2 What is in it

- **Structure.** C4 levels 1 to 3 (context, containers, components), then runtime views of the four flows that matter most, with state diagrams.
- **Detail.** Data per service, synchronous calls with their timeouts, the event catalogue and broker layout, the API surface, security, failure behaviour, deployment and observability.
- **Decisions.** Twelve architecture decision records in the manual's F-05 form (Appendix A), and the design-goal table in the F-07 form (section 14).
- **Links back.** Section 15 traces the SRS to the architecture; section 16 lists what the architecture changes in the SRS.


### 1.3 Basis and assumptions

- The manual's reference architecture and standards (sections 13.1 to 13.12), and its recommended stack (13.5). If your G2 infrastructure baseline already uses other components, update section 5 and ADR-011; the rest still holds.
- The SRS thresholds are initial targets. This design aims at them and says where it expects trouble (section 16).
- Sizes, pool values and memory limits are planning values. They are tuned after the first E1 run.
- Nothing here is built yet. File paths are the planned repository layout (section 12.5).


## 2. Architecture drivers

These are the requirements that shape the design the most, and the part of the architecture that answers each one.

| ID | Driver (SRS) | Why it matters | Main response |
|---|---|---|---|
| D-1 | Read-heavy peak: p95 of 500 ms at 250 users with 90% cache hits (NFR-01, NFR-08) | Results day puts all the load on one read path. | Stateless Results service with 3 replicas, Redis cache-aside (ADR-006) |
| D-2 | No double charge and no guessing on unknown payments (FR-16, FR-17, NFR-15) | A timeout after the debit is the dangerous case. | Idempotency table, payment state machine, reconciliation (ADR-005) |
| D-3 | No lost or duplicated effects across services (NFR-12, NFR-13, NFR-17, NFR-18) | A registration, an invoice and a payment span two services. | Outbox, inbox and choreographed saga (ADR-004) |
| D-4 | Marks stay private (FR-24, NFR-23, NFR-27) | A wrong disclosure cannot be undone. | Claims-based ownership checks at gateway and service; no marks in events or notices (ADR-007, ADR-009) |
| D-5 | Survive faults (NFR-09 to NFR-14) | E5 injects at least five kinds of fault. | Replicas, timeouts, breakers, dead-letter queues, fail-closed rules (section 11) |
| D-6 | Fair use under load (NFR-24, NFR-29, NFR-30) | One user or one service must not starve the rest. | Gateway rate-limit classes, namespace budgets in Redis, queue dashboards |
| D-7 | Observable and reproducible (NFR-33 to NFR-36) | Evidence is the grade. | Micrometer, Prometheus, Grafana, correlation ID, Compose, CI |
| D-8 | Course constraints (CON-01 to CON-12) | Exactly three services, a database each, gateway only. | ADR-001, ADR-008, ADR-007 |

When goals conflict, the order is: consistency and security first (money and marks must never be wrong), then dependability, then speed, then convenience. The SRS section 9 choices follow from that order.


## 3. Architecture principles

- **Each service owns its data.** No shared tables, no cross-service keys, no joins across services.
- **Call only when you must wait.** A synchronous call exists only where the caller cannot continue without the answer (ADR-002). Everything else is an event.
- **Every write and every consumer is idempotent.** A repeat has no second effect.
- **Never write to the database and the broker in two steps.** Use the outbox (ADR-004).
- **Decide the failure behaviour first.** Money and access are consistency-first; reads and notices are availability-first.
- **Trust nothing.** The gateway and every service check the token. Services are reachable only inside the network.
- **Keep confidential data out of events, logs and notices.**
- **Make it measurable.** Every flow has a metric, a dashboard panel and a test.
- **Keep it small.** No fourth service, and no tool without an ADR.


## 4. System context (C4 level 1)

The portal serves four kinds of user and depends on two external systems, both simulated: a mobile wallet and an SMS gateway. The identity provider is part of the portal (infrastructure), so it does not appear as an external system.

```mermaid
flowchart TB
  classDef person fill:#1f3864,stroke:#14264a,color:#ffffff
  classDef system fill:#2f5496,stroke:#14264a,color:#ffffff,stroke-width:2px
  classDef ext fill:#7f7f7f,stroke:#595959,color:#ffffff

  student(["<b>Student</b><br/>Registers, pays the fee,<br/>reads own result"]):::person
  registrar(["<b>School registrar</b><br/>Registers and lists<br/>own school's students"]):::person
  officer(["<b>Exam officer</b><br/>Defines sessions, loads,<br/>publishes, corrects results"]):::person
  admin(["<b>Administrator</b><br/>Watches payments, failed<br/>notices, audit trail"]):::person

  portal["<b>MoE Examination Registration<br/>and Results Portal</b><br/>[Software system]<br/>Exam registration, fee payment,<br/>result publication, notices"]:::system

  wallet["<b>Mobile wallet</b><br/>[External system, simulated]<br/>Debits a synthetic wallet"]:::ext
  sms["<b>SMS gateway</b><br/>[External system, simulated]<br/>Delivers text notices"]:::ext

  student -->|"HTTPS"| portal
  registrar -->|"HTTPS"| portal
  officer -->|"HTTPS"| portal
  admin -->|"HTTPS"| portal
  portal -->|"HTTPS / JSON<br/>debit, status query"| wallet
  portal -->|"HTTPS / JSON<br/>send message"| sms
  sms -.->|"SMS notice"| student
```

*Figure 1. System context: users and external systems. Source: docs/c4/c4-1-context.mmd*

| External party | What the portal exchanges | Failure it must survive |
|---|---|---|
| Mobile wallet (simulated) | Debit requests, status queries by reference, void requests (HTTPS and JSON). | Slow reply, error, debit applied but reply lost, repeated request (FR-16, FR-17). |
| SMS gateway (simulated) | Send-message requests (HTTPS and JSON). | Error, slow reply, down, same message accepted twice (FR-31). |
| Users | Web pages and JSON over HTTPS through one public URL. | Slow networks and repeated refreshes (C1, C2). |


## 5. Containers (C4 level 2)


### 5.1 Container diagram

Every box the manual's reference architecture asks for is here, with the protocol on every arrow. The domain services are the three dark boxes; everything else is infrastructure or an external simulator and does not count towards the three-service rule.

```mermaid
flowchart TB
  classDef person fill:#1f3864,stroke:#14264a,color:#ffffff
  classDef svc fill:#2f5496,stroke:#14264a,color:#ffffff,stroke-width:2px
  classDef infra fill:#d9e2f3,stroke:#2f5496,color:#1f3864
  classDef db fill:#fff2cc,stroke:#bf9000,color:#3b3b3b
  classDef ext fill:#7f7f7f,stroke:#595959,color:#ffffff

  users(["<b>Users</b><br/>Student · School registrar<br/>Exam officer · Administrator"]):::person

  subgraph portal["MoE Examination Registration and Results Portal (Docker Compose)"]
    direction TB
    gw["<b>API gateway</b><br/>[Spring Cloud Gateway]<br/>TLS · JWT · rate limit<br/>routing · circuit breaker"]:::infra
    web["<b>Web client</b><br/>[React + TypeScript, nginx]"]:::infra
    kc["<b>Authentication server</b><br/>[Keycloak, OIDC]"]:::infra
    subgraph domain["Three domain services"]
      direction LR
      reg["<b>Registration<br/>Service</b><br/>[Spring Boot]"]:::svc
      res["<b>Results Service</b><br/>x3 replicas<br/>[Spring Boot]"]:::svc
      fee["<b>Fees-and-Notification<br/>Service</b><br/>[Spring Boot]"]:::svc
    end
    resdb[("<b>res_db</b><br/>[PostgreSQL]")]:::db
    regdb[("<b>reg_db</b><br/>[PostgreSQL]")]:::db
    feedb[("<b>fee_db</b><br/>[PostgreSQL]")]:::db
    mq{{"<b>Message broker</b><br/>[RabbitMQ]"}}:::infra
    cache[("<b>Shared cache</b><br/>[Redis]")]:::db
    cfg["<b>Config and discovery</b><br/>[Spring Cloud Config + Eureka]"]:::infra
    mon["<b>Monitoring</b><br/>[Prometheus + Grafana]"]:::infra
  end

  wallet["<b>Wallet simulator</b><br/>[external]"]:::ext
  sms["<b>SMS simulator</b><br/>[external]"]:::ext

  users -->|"HTTPS (one public URL)"| gw
  gw -->|"HTTP: static files"| web
  gw -->|"HTTP: OIDC login, JWKS"| kc
  gw -->|"REST / JSON over HTTP<br/>JWT relayed"| domain
  gw -->|"RESP: rate-limit counters"| cache
  gw -.->|"HTTP: registry lookup"| cfg
  reg -->|"REST: fee quote, void invoice"| fee
  res -->|"REST: entitlement check"| reg
  fee -->|"REST: contact lookup"| reg
  reg ---|"JDBC"| regdb
  res ---|"JDBC"| resdb
  fee ---|"JDBC"| feedb
  domain ---|"AMQP: events"| mq
  res ---|"RESP: result cache"| cache
  domain -.->|"HTTP: register, config"| cfg
  mon -.->|"HTTP: scrape metrics"| domain
  fee -->|"HTTPS / JSON: debit, status"| wallet
  fee -->|"HTTPS / JSON: send"| sms
```

*Figure 2. Containers and their protocols. Source: docs/c4/c4-2-container.mmd*


### 5.2 Container catalogue

| Container | Technology | Responsibility | Rep. | State |
|---|---|---|---|---|
| web | React + TypeScript, built to static files, served by nginx | Browser interface for the four roles. Shows dates in EAT with the Ethiopian-calendar date beside them. Calls only /api and /auth on the public URL. | 1 | None |
| gateway | Spring Cloud Gateway, Resilience4j, Redis rate limiter | The only public entry point. TLS, JWT checks, rate limits, routing through Eureka, timeouts and circuit breakers, correlation ID, access log. Routes / (web), /api (services) and /auth (Keycloak). | 1 | Counters in Redis |
| keycloak + kc-db | Keycloak (OIDC), PostgreSQL | Sign-in, access tokens, roles and service accounts. The realm (clients, roles, seeded users) is imported at start. Infrastructure, not a domain service. | 1 | Users, clients (kc-db) |
| config-server | Spring Cloud Config (native files in infra/config) | External, versioned configuration for every service. | 1 | Files in git |
| eureka | Spring Cloud Netflix Eureka | Service registry. Services register at start; the gateway and clients look up replicas. | 1 | In-memory registry |
| reg-svc + reg-db | Java 21, Spring Boot 3, PostgreSQL 16 | Registration Service: exam sessions, student roster, registrations and their status, expiry, internal entitlement and contact lookups. | 1 | reg_db |
| res-svc + res-db | Java 21, Spring Boot 3, PostgreSQL 16 | Results Service: result batches, publication, own-result lookup, staff lookup, corrections, entitlement snapshot and result cache. | 3 | res_db |
| fee-svc + fee-db | Java 21, Spring Boot 3, PostgreSQL 16 | Fees-and-Notification Service: fee schedules, invoices, payments, receipts, reconciliation, notices, failed list, central audit view. | 1 | fee_db |
| rabbitmq | RabbitMQ with management and Prometheus plugins | Event delivery between the three services, notice retries, dead-letter queues. | 1 | Durable queues on a volume |
| redis | Redis 7 | Shared cache (namespaces res:, reg:) and rate-limit counters (rl:). maxmemory 400 MB, noeviction, namespace budgets enforced by the clients. | 1 | Volatile |
| wallet-sim | Small Spring Boot or Node app | Simulated mobile wallet: debit by reference, status by reference, void, balance. Fault modes: slow, error, debit applied but reply lost, repeated request. | 1 | In memory plus file |
| sms-sim | Small Spring Boot or Node app | Simulated SMS gateway: accepts and logs messages. Fault modes: error, slow, down, accepts the same message ID twice. | 1 | Delivery log |
| prometheus + grafana | Prometheus, Grafana | Metrics scraping, dashboards, alert rules. | 1 | Time series volume |
| toxiproxy | Toxiproxy (chaos profile only) | Injects latency or a cut on named hops during E4 and E5. | 1 | None |

> **Request path.** The browser calls only the gateway. The gateway checks the token and the rate limit, finds a replica through Eureka and forwards the request with the token. Domain services never talk to the browser, and the browser never sees an internal address.


## 6. Components (C4 level 3)

The manual asks for a component view of the most complex service. We show all three, because the same four patterns appear in each: filters, controllers, application services and an integration layer with an outbox relay.


### 6.1 Registration Service

```mermaid
flowchart TB
  classDef comp fill:#d9e2f3,stroke:#2f5496,color:#1f3864
  classDef xcut fill:#e2efda,stroke:#548235,color:#1f3864
  classDef store fill:#fff2cc,stroke:#bf9000,color:#3b3b3b
  classDef ext fill:#7f7f7f,stroke:#595959,color:#ffffff
  gw["API gateway"]:::ext
  res["Results Service"]:::ext
  fee["Fees-and-Notification<br/>Service"]:::ext
  mq{{"RabbitMQ"}}:::ext

  subgraph reg["Registration Service [Spring Boot]"]
    flt["<b>Filters</b><br/>JWT resource server · RBAC · ownership<br/>Idempotency-Key · correlation ID · audit"]:::xcut
    sc["SessionController"]:::comp
    rc["RegistrationController"]:::comp
    ic["InternalController<br/>entitlement, contacts"]:::comp
    ss["SessionService"]:::comp
    rs["RegistrationService<br/>state machine, duplicate rule"]:::comp
    ex["ExpiryJob<br/>scheduler"]:::comp
    fc["FeeClient<br/>quote, void (Resilience4j)"]:::comp
    bl["BillingEventListener<br/>inbox, idempotent"]:::comp
    orl["OutboxRelay<br/>publisher confirms"]:::comp
    db[("reg_db<br/>students, exam_sessions, registrations,<br/>idempotency_keys, outbox, inbox, audit_records")]:::store
  end

  gw --> flt
  flt --> sc
  flt --> rc
  res --> ic
  fee --> ic
  sc --> ss
  rc --> rs
  ic --> rs
  ex --> rs
  rs --> fc
  fc --> fee
  mq --> bl
  bl --> rs
  rs --> orl
  orl --> mq
  ss --> db
  rs --> db
  orl --> db
```

*Figure 3. Registration Service components. Source: docs/c4/c4-3-reg.mmd*

| Component | Responsibility | SRS |
|---|---|---|
| Filters | Validate the token again, apply role and ownership rules, handle the Idempotency-Key, set the correlation ID, write the audit record. | FR-34, FR-35, NFR-22 |
| SessionController, SessionService | Create and update exam sessions; publish exam-session.defined. | FR-01 |
| RegistrationController, RegistrationService | Registration lifecycle and the state machine; one active registration per student and session; window check; cancel. | FR-02 to FR-11 |
| FeeClient | Fee quote and invoice void calls with timeout, retry and breaker (S-2, S-3). | FR-05, FR-09 |
| BillingEventListener | Consume invoice and payment events through the inbox; confirm or keep open. | FR-10, FR-11 |
| ExpiryJob | Every 30 s: find unpaid registrations of closed sessions, ask Fees to void their invoices, expire those that were voided. | FR-12 |
| InternalController | Entitlement and contact lookups for Results and Fees (service token only). | FR-23, FR-29 |
| OutboxRelay | Publish outbox rows with publisher confirms. | NFR-12, NFR-18 |


### 6.2 Results Service

```mermaid
flowchart TB
  classDef comp fill:#d9e2f3,stroke:#2f5496,color:#1f3864
  classDef xcut fill:#e2efda,stroke:#548235,color:#1f3864
  classDef store fill:#fff2cc,stroke:#bf9000,color:#3b3b3b
  classDef ext fill:#7f7f7f,stroke:#595959,color:#ffffff
  gw["API gateway"]:::ext
  reg["Registration Service<br/>entitlement"]:::ext
  cache[("Redis<br/>namespace res:")]:::ext
  mq{{"RabbitMQ"}}:::ext

  subgraph res["Results Service [Spring Boot], 3 replicas"]
    flt["<b>Filters</b><br/>JWT resource server · RBAC · ownership<br/>Idempotency-Key · correlation ID · audit"]:::xcut
    bc["BatchController"]:::comp
    pc["PublishController"]:::comp
    rc["ResultController<br/>own lookup"]:::comp
    sc["StaffResultController<br/>CorrectionController"]:::comp
    bi["BatchIngestService<br/>validate rows, DRAFT"]:::comp
    pub["PublicationService<br/>atomic publish"]:::comp
    rq["ResultQueryService<br/>cache-aside, single-flight"]:::comp
    cs["CorrectionService"]:::comp
    es["EntitlementService<br/>snapshot, fail closed"]:::comp
    ec["EntitlementClient<br/>Resilience4j"]:::comp
    rcache["ResultCache<br/>TTL jitter, namespace budget"]:::comp
    orl["OutboxRelay"]:::comp
    db[("res_db<br/>result_batches, results, corrections,<br/>idempotency_keys, outbox, audit_records")]:::store
  end

  gw --> flt
  flt --> bc
  flt --> pc
  flt --> rc
  flt --> sc
  bc --> bi
  pc --> pub
  rc --> rq
  sc --> cs
  sc --> rq
  rq --> es
  es --> ec
  ec --> reg
  es --> rcache
  rq --> rcache
  cs --> rcache
  rcache --> cache
  bi --> db
  pub --> db
  cs --> db
  rq --> db
  pub --> orl
  cs --> orl
  orl --> db
  orl --> mq
```

*Figure 4. Results Service components. Source: docs/c4/c4-3-res.mmd*

| Component | Responsibility | SRS |
|---|---|---|
| Filters | As above. Ownership rule: the studentRef claim is the only identity used by the own-result lookup. | FR-24, NFR-23 |
| BatchController, BatchIngestService | Accept an upload (202), validate each row, store DRAFT rows and a per-row error report. | FR-21 |
| PublishController, PublicationService | One transaction: DRAFT to PUBLISHED, new publication version, outbox event. | FR-22, NFR-07 |
| ResultController, ResultQueryService | Own-result lookup: entitlement, then cache, then database with single-flight. | FR-23, FR-25, NFR-01 |
| EntitlementService, EntitlementClient | Entitlement snapshot in Redis (5 minutes); on a miss ask Registration; fail closed when unreachable. | FR-26 |
| StaffResultController, CorrectionService | Staff lookup with a reason code; correction with history; delete the cache key. | FR-27, FR-28, NFR-20 |
| ResultCache | Cache-aside with TTL jitter, negative entries and a key budget for the res: namespace. | NFR-01, NFR-30 |
| OutboxRelay | Publish results.published, result.corrected and audit.recorded. | NFR-12 |


### 6.3 Fees-and-Notification Service

```mermaid
flowchart TB
  classDef comp fill:#d9e2f3,stroke:#2f5496,color:#1f3864
  classDef xcut fill:#e2efda,stroke:#548235,color:#1f3864
  classDef store fill:#fff2cc,stroke:#bf9000,color:#3b3b3b
  classDef ext fill:#7f7f7f,stroke:#595959,color:#ffffff
  gw["API gateway"]:::ext
  reg["Registration Service"]:::ext
  wallet["Wallet simulator"]:::ext
  sms["SMS simulator"]:::ext
  mq{{"RabbitMQ"}}:::ext

  subgraph fee["Fees-and-Notification Service [Spring Boot]"]
    flt["<b>Filters</b><br/>JWT resource server · RBAC · ownership<br/>Idempotency-Key · correlation ID · audit"]:::xcut
    ic["InvoiceController<br/>ReceiptController"]:::comp
    pc["PaymentController"]:::comp
    ac["Admin controllers<br/>report, failed notices, audit"]:::comp
    nc["InternalController<br/>quote, void"]:::comp
    fs["FeeScheduleService<br/>InvoiceService"]:::comp
    ps["PaymentService<br/>idempotency, tx1 / wallet / tx2"]:::comp
    rj["ReconciliationJob"]:::comp
    wc["WalletClient<br/>Resilience4j"]:::comp
    nf["NoticeFanoutService<br/>resumable cursor"]:::comp
    cc["ContactClient<br/>batch, Resilience4j"]:::comp
    nd["NoticeDispatcher<br/>32 concurrent"]:::comp
    sc["SmsClient<br/>Resilience4j"]:::comp
    av["AuditViewService"]:::comp
    ev["Event listeners with inbox<br/>OutboxRelay with publisher confirms"]:::comp
    db[("fee_db<br/>fee_schedules, invoices, payments, notices, fanout_jobs,<br/>audit_view, idempotency_keys, outbox, inbox, audit_records")]:::store
  end

  gw --> flt
  flt --> ic
  flt --> pc
  flt --> ac
  reg --> nc
  ic --> fs
  nc --> fs
  pc --> ps
  ps --> wc
  rj --> wc
  wc --> wallet
  ac --> av
  mq --> ev
  ev --> mq
  ev --> fs
  ev --> nf
  ev --> av
  nf --> cc
  cc --> reg
  nf --> nd
  nd --> sc
  sc --> sms
  fs --> db
  ps --> db
  rj --> db
  nf --> db
  nd --> db
  av --> db
  ev --> db
```

*Figure 5. Fees-and-Notification Service components. Source: docs/c4/c4-3-fee.mmd*

| Component | Responsibility | SRS |
|---|---|---|
| Filters | As above. | FR-34, FR-35 |
| FeeScheduleService, InvoiceService | Fee schedule from exam-session.defined; fee quote; one invoice per registration; void when unpaid and no payment in progress. | FR-03, FR-09, FR-13 |
| PaymentController, PaymentService | The payment flow: idempotency record, transaction 1, wallet call, transaction 2, outbox. | FR-14 to FR-16 |
| WalletClient, ReconciliationJob | Wallet calls with timeouts and breaker; every 15 s settle INITIATED and PENDING_VERIFICATION payments. | FR-17, NFR-13 |
| ReceiptService | Receipt with UTC time and the Ethiopian-calendar date (own tested converter). | FR-18, NFR-37 |
| NoticeFanoutService, ContactClient | Fan-out job per publication, 500 recipients per page, resumable cursor. | FR-29 |
| NoticeDispatcher, SmsClient | 32 concurrent workers, delay queues, failed list, replay. | FR-31, FR-32, NFR-06 |
| Event listeners | Registration, result and audit events through the inbox. | FR-13, FR-27, FR-35 |
| AuditViewService, admin controllers | Central audit search, reconciliation report, failed notices. | FR-20, FR-32, FR-35 |


## 7. Runtime views


### 7.1 Register and pay

The happy path for UC-02 and UC-04. Registration and payment are separate requests; the invoice and the confirmation travel as events.

```mermaid
sequenceDiagram
  autonumber
  actor S as Student
  participant GW as Gateway
  participant REG as Registration
  participant FEE as Fees-and-Notification
  participant MQ as RabbitMQ
  participant W as Wallet simulator
  S->>GW: POST /registrations (JWT, Idempotency-Key)
  GW->>REG: validate JWT, rate limit RL-1, add X-Correlation-Id, route
  REG->>FEE: GET fee quote (service token, 500 ms timeout)
  FEE-->>REG: 200 amountETB
  Note over REG: One local transaction: registration PENDING_PAYMENT + outbox + audit
  REG-->>S: 201 registration reference, fee due
  REG-)MQ: registration.created
  MQ-)FEE: registration.created
  Note over FEE: Inbox check, then one transaction: invoice UNPAID + outbox + audit
  FEE-)MQ: invoice.issued
  MQ-)REG: invoice.issued (REG stores invoice number)
  S->>GW: POST /fees/payments (Idempotency-Key)
  GW->>FEE: route
  Note over FEE: tx1: payment INITIATED + idempotency record
  FEE->>W: POST /debits (reference = paymentId, 900 ms)
  W-->>FEE: 200 debit applied
  Note over FEE: tx2: payment COMPLETED, invoice PAID, receipt, outbox
  FEE-->>S: 200 COMPLETED, receipt number
  FEE-)MQ: payment.completed
  MQ-)REG: payment.completed
  Note over REG: Inbox check, registration CONFIRMED
```

*Figure 6. Register and pay. Source: docs/c4/seq-1-register-pay.mmd*

- Step 3 is the only synchronous dependency of registration (S-2). If it fails, no registration is created (FR-05).
- Steps 5 and 9 each use one local transaction with an outbox row. A crash between the change and the publish loses nothing.
- The student can pay only after the invoice exists. If the broker is slow, payment answers 409 INVOICE_NOT_READY with Retry-After.
- The wallet reference is the payment ID, so any later question about the debit can be answered from the wallet (ADR-005).


### 7.2 Own-result lookup

The hot path on results day (UC-07). The goal is that most requests end at the cache.

```mermaid
sequenceDiagram
  autonumber
  actor S as Student
  participant GW as Gateway
  participant RES as Results (1 of 3)
  participant C as Redis
  participant REG as Registration
  participant DB as res_db
  S->>GW: GET /results/me?examId (JWT)
  GW->>GW: validate JWT, rate limit RL-2 (10 per 10 s), route to a replica
  GW->>RES: request with studentRef claim
  RES->>C: GET entitlement snapshot (res:ent)
  alt snapshot present (valid 5 min)
    C-->>RES: confirmed
  else snapshot missing
    RES->>REG: GET entitlement (500 ms, breaker)
    alt Registration reachable
      REG-->>RES: confirmed or not registered
      RES->>C: SET snapshot (only if confirmed)
    else unreachable or breaker open
      RES-->>S: 503 with retry hint, no marks (fail closed)
    end
  end
  RES->>C: GET result (res:r)
  alt cache hit
    C-->>RES: result JSON
  else cache miss (single-flight per key)
    RES->>DB: SELECT published result
    DB-->>RES: rows
    RES->>C: SET result (TTL 60 s with jitter)
  end
  RES-->>S: 200 subjects, marks, publication version
```

*Figure 7. Own-result lookup with entitlement and cache. Source: docs/c4/seq-2-result-lookup.mmd*

- The identity is the studentRef claim in the token. There is no identifier in the request that a student could change (FR-24).
- Entitlement is checked first, so a student without a confirmed registration never reaches the result (FR-25).
- If Registration cannot be reached and there is no snapshot, the answer is 503 and no marks (FR-26).
- Only confirmed entitlements are cached, so a student who pays a minute later is not blocked by an old 'no'.


### 7.3 Publish and notify

UC-06 and UC-09. Publication is one fast transaction; the 10,000 notices are produced and sent afterwards.

```mermaid
sequenceDiagram
  autonumber
  actor O as Exam officer
  participant GW as Gateway
  participant RES as Results
  participant MQ as RabbitMQ
  participant FEE as Fees-and-Notification
  participant REG as Registration
  participant SMS as SMS simulator
  O->>GW: POST /results/publish (Idempotency-Key)
  GW->>RES: route
  Note over RES: One transaction: batch DRAFT to PUBLISHED, version n, outbox, audit
  RES-->>O: 202 Accepted, status link
  RES-)MQ: results.published
  MQ-)FEE: results.published
  Note over FEE: Create fan-out job (unique per session and version)
  loop pages of 500 confirmed registrations
    FEE->>REG: GET confirmed contacts (cursor, service token)
    REG-->>FEE: studentRef, language, phone
    Note over FEE: Insert notices (unique per type, student, session, version)
  end
  FEE-)MQ: notice work items (fee.notice.dispatch)
  MQ-)FEE: dispatch worker (32 concurrent)
  FEE->>SMS: send message (link only, no marks)
  alt delivered
    SMS-->>FEE: 200
    Note over FEE: notice SENT, phone purged
  else failed
    FEE-)MQ: retry queue 10 s, then 60 s, then 300 s
    MQ-)FEE: after 3 attempts: notice FAILED (failed list)
  end
```

*Figure 8. Publish results and send notices. Source: docs/c4/seq-3-publish-fanout.mmd*

- The officer gets 202 at once. Completion is visible on the batch status endpoint (NFR-07).
- The fan-out is idempotent (unique job per session and version) and resumable (cursor).
- Phone numbers are read from Registration in pages and kept in the notice only until the notice is final (ADR-009).


### 7.4 Unknown payment outcome

The case the whole payment design exists for (FR-17).

```mermaid
sequenceDiagram
  autonumber
  actor S as Student
  participant FEE as Fees-and-Notification
  participant W as Wallet simulator
  participant MQ as RabbitMQ
  participant REG as Registration
  S->>FEE: POST /fees/payments (key K)
  Note over FEE: tx1: payment INITIATED (reference = paymentId)
  FEE->>W: POST /debits (reference)
  W--xFEE: debit applied, reply lost (no answer in 900 ms)
  Note over FEE: tx2: payment PENDING_VERIFICATION + outbox
  FEE-->>S: 202 being verified (paymentId)
  FEE-)MQ: payment.verification-started
  MQ-)REG: registration shows "payment being verified", not expired
  S->>FEE: POST /fees/payments (same key K)
  FEE-->>S: 202 same paymentId, no second debit
  loop reconciliation every 15 s for payments older than 10 s
    FEE->>W: GET /debits/reference
    alt wallet says APPLIED
      W-->>FEE: APPLIED
      Note over FEE: payment COMPLETED, invoice PAID, receipt, outbox
      FEE-)MQ: payment.completed
      MQ-)REG: registration CONFIRMED
    else wallet says NOT FOUND after 60 s
      FEE->>W: POST /debits/reference/void
      Note over FEE: payment FAILED (WALLET_NO_DEBIT), outbox
      FEE-)MQ: payment.failed
    end
  end
```

*Figure 9. Payment with a lost reply, settled by reconciliation. Source: docs/c4/seq-4-uncertain-payment.mmd*

- The student sees 'being verified' and cannot pay twice: a retry with the same key returns the same payment, and a new key meets an invoice that is not UNPAID.
- The void in the last branch closes the gap: if the debit arrives late after we gave up, the wallet refuses it.
- Registration shows the payment as being verified and does not expire it (FR-12).


### 7.5 State machines

```mermaid
stateDiagram-v2
  direction LR
  [*] --> PENDING_PAYMENT: registration created (FR-03)
  PENDING_PAYMENT --> CONFIRMED: payment.completed (FR-10)
  PENDING_PAYMENT --> CANCELLED: owner cancels, invoice voided (FR-09)
  PENDING_PAYMENT --> EXPIRED: window closed, invoice voided (FR-12)
  CONFIRMED --> [*]
  CANCELLED --> [*]
  EXPIRED --> [*]
```

*Figure 10. Registration status. Source: docs/c4/state-1-registration.mmd*

```mermaid
stateDiagram-v2
  direction LR
  [*] --> INITIATED: tx1 before the wallet call
  INITIATED --> COMPLETED: wallet applied the debit
  INITIATED --> FAILED: refused, e.g. INSUFFICIENT_FUNDS
  INITIATED --> PENDING_VERIFICATION: no reply in 900 ms, or crash
  PENDING_VERIFICATION --> COMPLETED: reconciliation finds APPLIED
  PENDING_VERIFICATION --> FAILED: not found after 60 s, then void
  COMPLETED --> [*]
  FAILED --> [*]
```

*Figure 11. Payment status. Source: docs/c4/state-2-payment.mmd*

```mermaid
stateDiagram-v2
  direction LR
  [*] --> PENDING: notice created
  PENDING --> SENT: SMS accepted, address purged
  PENDING --> PENDING: attempt 1 or 2 failed, retry in 10 s or 60 s
  PENDING --> FAILED: attempt 3 failed (300 s), failed list
  FAILED --> PENDING: administrator replays
  SENT --> [*]
```

*Figure 12. Notice status. Source: docs/c4/state-3-notice.mmd*

> **Cancel and pay at the same moment.** Cancellation asks Fees to void the invoice. Fees voids only an UNPAID invoice that has no payment in INITIATED or PENDING_VERIFICATION, checked in one transaction with a row lock on the invoice. The payment path takes the same lock. So exactly one of the two wins, and a paid registration is never cancelled.


## 8. Data architecture


### 8.1 Rules

- One database per service, in its own container (ADR-008). Flyway applies versioned migrations at start.
- UUID primary keys, except the human-facing invoice number and receipt number. Times are timestamptz in UTC. Money is NUMERIC(12,2).
- No foreign key crosses a service boundary. References to other services' records are plain identifiers (studentRef, registrationId, sessionId).
- Columns marked * are confidential (section 10.2 of the SRS). They are never copied into events, logs or notice texts.


### 8.2 Tables every service has

| Table | Key columns | Rule |
|---|---|---|
| outbox | id, event_id (unique), type, payload (jsonb), created_at, published_at | Written in the same transaction as the change. The relay publishes rows where published_at is null, then sets it. Rows older than 7 days are deleted. |
| inbox | event_id (primary key), consumer, consumed_at | A consumer inserts the event ID in the same transaction as its state change. A duplicate insert means the event is ignored. |
| idempotency_keys | principal, key (primary key), request_hash, status, response_status, response_body, created_at | Same key and same hash returns the stored response. Same key and a different hash answers 422 IDEMPOTENCY_KEY_REUSED. |
| audit_records | audit_id, actor_id, role, action, entity_type, entity_id, outcome, correlation_id, occurred_at, details (jsonb) | Written in the same transaction as every write. details never leaves the service. |


### 8.3 Registration database (reg_db)

| Table | Key columns | Constraints and indexes |
|---|---|---|
| students | student_ref, school_code, full_name*, phone*, preferred_language | Primary key student_ref. Seeded roster (ASM-01). |
| exam_sessions | session_id, name, year, opens_at, closes_at, declared_fee_etb, created_by, version | declared_fee_etb is a display copy. The Fees schedule is the authority for quotes and invoices. |
| registrations | registration_id, student_ref, session_id, status, fee_etb, submitted_by, confirmation_no, invoice_number, payment_status, created_at, updated_at, version | Unique (student_ref, session_id) where status is PENDING_PAYMENT or CONFIRMED. Indexes (session_id, status) and (student_ref). Optimistic locking on version. |


### 8.4 Results database (res_db)

| Table | Key columns | Constraints and indexes |
|---|---|---|
| result_batches | batch_id, session_id, status (UPLOADED, DRAFT, PUBLISHED, FAILED), uploaded_by, rows_valid, rows_invalid, publication_version | Index (session_id, status). |
| batch_row_errors | batch_id, row_no, reason | Primary key (batch_id, row_no). |
| results | session_id, student_ref, subject, mark*, state (DRAFT, PUBLISHED, SUPERSEDED), result_version, batch_id | Unique (session_id, student_ref, subject) where state is DRAFT or PUBLISHED. Lookup index (session_id, student_ref) where state is PUBLISHED. Publication is one UPDATE of a batch in one transaction. |
| corrections | id, session_id, student_ref, subject, old_mark*, new_mark*, reason*, officer_id, created_at, new_result_version | Detail record for FR-27. Not copied to events. |


### 8.5 Fees-and-Notification database (fee_db)

| Table | Key columns | Constraints and indexes |
|---|---|---|
| fee_schedules | session_id, amount_etb, version, updated_at | Primary key session_id. Updated from exam-session.defined. |
| invoices | invoice_number, registration_id, student_ref, session_id, amount_etb, status (UNPAID, PAID, VOID), issued_at | Unique registration_id, so one invoice per registration. Row lock when paying or voiding. |
| payments | payment_id, invoice_number, student_ref, amount_etb, status, reason_code, idempotency_key, receipt_number, created_at, completed_at | payment_id is the wallet reference. Partial index on status in (INITIATED, PENDING_VERIFICATION) for the reconciliation job. |
| notices | notice_id, type, student_ref, session_id, publication_version, language, address*, status (PENDING, SENT, FAILED), attempts, last_error, created_at, sent_at | Unique (type, student_ref, session_id, publication_version). address is cleared when the notice is SENT or FAILED. |
| fanout_jobs | job_id, session_id, publication_version, status, cursor, total, created_at | Unique (session_id, publication_version). |
| audit_view | audit_id, service, actor_id, role, action, entity_type, entity_id, outcome, correlation_id, occurred_at | Indexes on (entity_type, entity_id), actor_id and occurred_at. Fed by audit.recorded and by Fees' own audit rows. |


### 8.6 Cache design

| Key | Value | TTL | Invalidation | Budget (keys) |
|---|---|---|---|---|
| res:r:{sessionId}:{studentRef} | Result JSON, at most 2 KB | 60 s, plus or minus 20% | Deleted on correction; the TTL covers a lost delete | 100,000 (about 230 MB) |
| res:ent:{sessionId}:{studentRef} | Confirmed flag | 300 s | None; only confirmed entitlements are stored | 100,000 (about 20 MB) |
| reg:sessions | Exam session list | 60 s | Deleted on session change | 1,000 |
| rl:{class}:{sub}:{window} | Request counter | Window length | Expires | 50,000 (about 8 MB) |

Redis runs with maxmemory 400 MB and noeviction. Each client enforces its own namespace budget (a counter and an ordered index per namespace; when the budget is reached the client removes its own oldest keys). The budgets add up to about 260 MB, so Redis itself never has to evict, and filling one namespace cannot push out another (NFR-30). The sizes are estimates.


## 9. Communication design


### 9.1 Synchronous calls

Seven internal calls plus the gateway route. Each has a timeout of 1,000 ms or less, a service token, and a circuit breaker. Retries are only for idempotent calls and use backoff with jitter.

| ID | Call | Endpoint | Timeout | Retry | Breaker | When it fails |
|---|---|---|---|---|---|---|
| S-1 | Gateway to each service | REST, JWT relayed | 800 ms route timeout | Idempotent GET: 1 retry. No retry for writes. | Breaker per route: opens at 50% failures over 20 calls, stays open 10 s, then 5 probe calls | 503 structured error |
| S-2 | Registration to Fees: fee quote | GET /internal/v1/fee-quotes | 500 ms | 1 retry after 100 ms plus jitter (idempotent read) | Breaker as S-1 | 503 FEE_UNAVAILABLE within 1,500 ms; no registration is created (FR-05) |
| S-3 | Registration to Fees: void invoice | POST /internal/v1/invoices/void (single or batch of 200) | 800 ms | None; the call is idempotent by registrationId and is simply repeated by the caller | Breaker as S-1 | Cancel: 503 and nothing changes. Expiry job: skips and tries again at the next run |
| S-4 | Results to Registration: entitlement | GET /internal/v1/entitlements | 500 ms | 1 retry after 100 ms plus jitter | Breaker as S-1 | Fail closed: 503 ENTITLEMENT_UNAVAILABLE, no marks (FR-26) |
| S-5 | Fees to Registration: contacts for fan-out | GET /internal/v1/sessions/{id}/confirmed-contacts, 500 per page | 1,000 ms | Up to 3 retries with exponential backoff and jitter | Breaker as S-1 | The fan-out job pauses and resumes from its saved cursor |
| S-6 | Fees to wallet simulator: debit | POST /v1/debits, reference = paymentId | 900 ms | None; the outcome is settled by reconciliation (ADR-005) | Breaker as S-1 | Payment becomes PENDING_VERIFICATION, or 503 when the breaker is open |
| S-7 | Fees to wallet simulator: status, void | GET /v1/debits/{reference}, POST /v1/debits/{reference}/void | 500 ms | Up to 3 retries with backoff and jitter | Breaker as S-1 | Reconciliation tries again 15 s later |
| S-8 | Fees to SMS simulator: send | POST /v1/messages | 800 ms | None here; retries use the delay queues (10 s, 60 s, 300 s) | Breaker as S-1; while open, the message is delayed without using an attempt | Notice stays PENDING, then FAILED after the third attempt |


### 9.2 Event standard

Every message uses the manual's envelope. Delivery is at least once; every consumer is idempotent.

| Field | Content |
|---|---|
| eventId | UUID, unique per event. Consumers store it in the inbox. |
| type | Past-tense name, domain.verb (for example payment.completed). |
| version | Integer schema version, starts at 1. |
| occurredAt | UTC, ISO 8601. |
| correlationId | Copied from the request that caused the event. |
| producer | Name of the producing service. |
| data | Business payload. Never contains marks, names, phone numbers or wallet references. |

Example, for the first step of the registration flow:

```
{
  "eventId": "0b9d3f4e-6c1a-4e8f-9d52-3f1a7c2e5b10",
  "type": "registration.created",
  "version": 1,
  "occurredAt": "2026-12-14T10:32:11Z",
  "correlationId": "c-7f3a9e12",
  "producer": "registration-service",
  "data": {
    "registrationId": "7a2c1d90-3b4e-4f60-8a1b-5c6d7e8f9a0b",
    "studentRef": "S-004217",
    "sessionId": "EX-2026-A",
    "amountETB": 300.00
  }
}
```


### 9.3 Event catalogue

| Event | From | To | Data (no confidential fields) | Effect | SRS |
|---|---|---|---|---|---|
| exam-session.defined | Registration | Fees-and-Notification | sessionId, feeETB, version | Creates or updates the fee schedule. | FR-01 |
| registration.created | Registration | Fees-and-Notification | registrationId, studentRef, sessionId, amountETB | Issues the invoice. | FR-03, FR-13 |
| invoice.issued | Fees-and-Notification | Registration | registrationId, invoiceNumber, amountETB, issuedAt | Registration stores the invoice number and shows the fee due. | FR-07, FR-13 |
| payment.completed | Fees-and-Notification | Registration | paymentId, registrationId, invoiceNumber, amountETB, receiptNumber | Registration becomes CONFIRMED. | FR-10 |
| payment.failed | Fees-and-Notification | Registration | paymentId, registrationId, reasonCode | Registration stays open and shows the reason. | FR-11 |
| payment.verification-started | Fees-and-Notification | Registration | paymentId, registrationId | Registration shows 'being verified' and is not expired. | FR-12, FR-17 |
| results.published | Results | Fees-and-Notification | sessionId, publicationVersion, publishedAt | Starts the notice fan-out. | FR-22, FR-29 |
| result.corrected | Results | Fees-and-Notification | sessionId, studentRef, resultVersion | Creates a correction notice. | FR-27 |
| audit.recorded | Registration, Results | Fees-and-Notification | auditId, service, actorId, role, action, entityType, entityId, outcome, occurredAt, correlationId | Feeds the central audit view. No reasons or marks. | FR-35 |

> **Three flows the manual counts.** registration.created to invoice.issued (Registration and Fees), payment.completed or payment.failed to the registration status (Fees and Registration), and results.published to notices (Results and Fees). The others support them.


### 9.4 Broker layout

```mermaid
flowchart LR
  classDef svc fill:#2f5496,stroke:#14264a,color:#ffffff,stroke-width:2px
  classDef ex fill:#fce4d6,stroke:#c55a11,color:#3b3b3b
  classDef q fill:#d9e2f3,stroke:#2f5496,color:#1f3864
  classDef dlq fill:#f8cbad,stroke:#c00000,color:#3b3b3b

  reg["<b>Registration</b>"]:::svc
  res["<b>Results</b>"]:::svc
  fee["<b>Fees-and-Notification</b>"]:::svc

  ex{{"<b>portal.events</b><br/>topic exchange"}}:::ex

  qreg["reg.events.billing<br/>invoice.issued<br/>payment.completed<br/>payment.failed<br/>payment.verification-started"]:::q
  qfeereg["fee.events.registration<br/>exam-session.defined<br/>registration.created"]:::q
  qfeeres["fee.events.results<br/>results.published<br/>result.corrected"]:::q
  qfeeaud["fee.events.audit<br/>audit.recorded"]:::q
  dlx{{"<b>portal.dlx</b><br/>after 3 delivery attempts"}}:::dlq
  dl["*.dlq queues<br/>(alert when depth above 0)"]:::dlq

  reg -->|"publish"| ex
  res -->|"publish"| ex
  fee -->|"publish"| ex
  ex --> qreg --> reg
  ex --> qfeereg --> fee
  ex --> qfeeres --> fee
  ex --> qfeeaud --> fee
  qreg -.-> dlx
  qfeereg -.-> dlx
  qfeeres -.-> dlx
  qfeeaud -.-> dlx
  dlx --> dl

  subgraph notice["Notice delivery inside Fees-and-Notification"]
    direction LR
    nd["fee.notice.dispatch"]:::q
    r1["retry 10 s"]:::q
    r2["retry 60 s"]:::q
    r3["retry 300 s"]:::q
    nf["fee.notice.failed<br/>(failed list)"]:::dlq
    nd -->|"attempt 1 fails"| r1 -->|"TTL, back to dispatch"| nd
    nd -->|"attempt 2 fails"| r2 -->|"TTL"| nd
    nd -->|"attempt 3 fails"| r3 -->|"TTL"| nd
    r3 -->|"still failing"| nf
  end
```

*Figure 13. Exchanges, queues, dead-letter queues and notice retry queues. Source: docs/c4/events-topology.mmd*

| Queue | Consumer | Bindings or content | After final failure |
|---|---|---|---|
| reg.events.billing | Registration | invoice.issued, payment.completed, payment.failed, payment.verification-started | reg.events.billing.dlq |
| fee.events.registration | Fees-and-Notification | exam-session.defined, registration.created | fee.events.registration.dlq |
| fee.events.results | Fees-and-Notification | results.published, result.corrected | fee.events.results.dlq |
| fee.events.audit | Fees-and-Notification | audit.recorded | fee.events.audit.dlq |
| fee.notice.dispatch | Fees-and-Notification (workers) | Work items {noticeId}, 32 concurrent consumers, prefetch 20 | retry queues, then fee.notice.failed |
| fee.notice.retry.10s / .60s / .300s | Fees-and-Notification | Delay queues with message TTL, dead-letter back to fee.notice.dispatch | fee.notice.failed after the third failure |

Consumers acknowledge only after their database transaction commits. A message that fails 3 times is rejected without requeue and dead-lettered. An alert fires when any dead-letter queue holds a message for a minute (NFR-29).


### 9.5 Public API summary

This is the input for the OpenAPI files. Paths are versioned under /api/v1. 'Required' means the Idempotency-Key header is mandatory. RL-1 to RL-3 are the gateway rate-limit classes in section 9.6.

**Registration Service**

| Endpoint | Who | Key | RL | Answers | SRS |
|---|---|---|---|---|---|
| POST /api/v1/exam-sessions | Exam officer | Yes | RL-1 | 201. 422 validation | FR-01 |
| PUT /api/v1/exam-sessions/{id} | Exam officer | Yes | RL-1 | 200. 404, 422 | FR-01 |
| GET /api/v1/exam-sessions | Any signed-in role | - | RL-3 | 200, paged | FR-01 |
| POST /api/v1/registrations | Student (own), registrar (own school) | Required | RL-1 | 201. 409 DUPLICATE_REGISTRATION, 422 REGISTRATION_CLOSED, 503 FEE_UNAVAILABLE | FR-02 to FR-06 |
| GET /api/v1/students/{id}/registrations | Student (id is own studentRef or 'me') | - | RL-3 | 200. 403 | FR-07 |
| GET /api/v1/registrations | School registrar | - | RL-3 | 200, paged, at most 50 | FR-08 |
| GET /api/v1/registrations/{id} | Owner, or registrar of the school | - | RL-3 | 200. 404 | FR-07 |
| POST /api/v1/registrations/{id}/cancel | Owner, or registrar of the school | Required | RL-1 | 200. 409 (paid or payment in progress), 503 | FR-09 |

Internal, service token only, not routed by the gateway:

| Endpoint | Caller | Answer | SRS |
|---|---|---|---|
| GET /internal/v1/entitlements?studentRef&sessionId | Results (service token) | 200 {confirmed, registrationRef} | FR-23, FR-26 |
| GET /internal/v1/sessions/{id}/confirmed-contacts?cursor&limit | Fees (service token) | 200 page of {studentRef, language, phone} | FR-29 |
| GET /internal/v1/students/{studentRef}/contact | Fees (service token) | 200 {language, phone} | FR-27, FR-30 |

**Results Service**

| Endpoint | Who | Key | RL | Answers | SRS |
|---|---|---|---|---|---|
| POST /api/v1/results/batches (multipart, at most 20 MB) | Exam officer | Required | RL-1 | 202 {batchId}. 422 | FR-21 |
| GET /api/v1/results/batches/{id} | Exam officer | - | RL-3 | 200 status and row errors, paged | FR-21 |
| POST /api/v1/results/publish | Exam officer | Required | RL-1 | 202 and a status link. 409 if not DRAFT | FR-22 |
| GET /api/v1/results/me?examId= | Student | - | RL-2 | 200. 404 RESULT_NOT_PUBLISHED, 403 NOT_REGISTERED, 503 ENTITLEMENT_UNAVAILABLE | FR-23 to FR-26 |
| GET /api/v1/results/{examId}/{studentRef}?reason= | Exam officer | - | RL-1 | 200. 422 REASON_REQUIRED | FR-28 |
| POST /api/v1/results/corrections | Exam officer | Required | RL-1 | 201 | FR-27 |

**Fees-and-Notification Service**

| Endpoint | Who | Key | RL | Answers | SRS |
|---|---|---|---|---|---|
| GET /api/v1/fees/invoices, GET /api/v1/fees/invoices/{id} | Student (own) | - | RL-3 | 200, paged | FR-13, FR-19 |
| POST /api/v1/fees/payments | Student (own) | Required | RL-1 | 200 (COMPLETED or FAILED), 202 (PENDING_VERIFICATION). 409 INVOICE_NOT_READY or INVOICE_VOID, 422 IDEMPOTENCY_KEY_REUSED, 503 | FR-14 to FR-17 |
| GET /api/v1/fees/payments, GET /api/v1/fees/payments/{id} | Student (own) | - | RL-3 | 200, paged | FR-19 |
| GET /api/v1/receipts/{id} | Student (own) | - | RL-3 | 200. 404 | FR-18 |
| GET /api/v1/fees/reconciliation-report?from&to | Administrator | - | RL-3 | 200 | FR-20 |
| GET /api/v1/notices/failed | Administrator | - | RL-3 | 200, paged | FR-32 |
| POST /api/v1/notices/failed/replay | Administrator | Required | RL-1 | 202 | FR-32 |
| GET /api/v1/audit-records?entity&actor&from&to | Administrator | - | RL-3 | 200, paged, at most 50 | FR-35 |

Internal, service token only, not routed by the gateway:

| Endpoint | Caller | Answer | SRS |
|---|---|---|---|
| GET /internal/v1/fee-quotes?sessionId | Registration (service token) | 200 {amountETB, scheduleVersion}. 404 FEE_NOT_SET | FR-03, FR-05 |
| POST /internal/v1/invoices/void | Registration (service token) | 200 {voided[], notVoided[{id, reason}]} | FR-09, FR-12 |

Every service also answers /health and /ready (not routed by the gateway) and exposes metrics for Prometheus. Request bodies are limited to 64 KB, except the result batch upload (20 MB). Lists are paged, at most 50 per page.


### 9.6 Rate limits and errors

| Class | Applies to | Limit | Why |
|---|---|---|---|
| RL-1 | Writes and staff lookups: registration, payment, cancel, publish, batch upload, correction, staff result lookup, replay | 10 requests per minute per user | The manual's default for sensitive endpoints. The 11th request in a burst gets 429 (S6). |
| RL-2 | Own-result lookup | 10 requests per 10 seconds per user | Students refresh, so the limit is looser than RL-1, but the 11th request in 10 seconds still gets 429 (NFR-24). |
| RL-3 | Other reads | 60 requests per minute per user | Protects the services from scripts without affecting normal use. |

Counters live in Redis (namespace rl:) in fixed windows, keyed by the token's subject. Over the limit the answer is 429 with Retry-After. If Redis is down, each gateway instance falls back to its own in-memory counters.

Errors use one body: a code, a message, the correlation ID and, for validation, a list of fields. The codes the SRS relies on:

| Code | HTTP | Meaning |
|---|---|---|
| UNAUTHENTICATED | 401 | No, expired or invalid token. |
| FORBIDDEN | 403 | Role not allowed, or an ownership rule failed on a named identifier. |
| NOT_FOUND | 404 | Record does not exist, or is not yours (existence is not revealed). |
| VALIDATION_ERROR | 422 | Input failed validation. The body lists the fields. |
| REGISTRATION_CLOSED | 422 | Outside the registration window (FR-02). |
| DUPLICATE_REGISTRATION | 409 | An active registration already exists (FR-04). |
| FEE_UNAVAILABLE | 503 | The fee could not be determined (FR-05). Retry-After is set. |
| INVOICE_NOT_READY | 409 | The invoice has not been issued yet. Retry-After is set. |
| INVOICE_VOID | 409 | The registration was cancelled or expired (FR-09). |
| IDEMPOTENCY_KEY_REUSED | 422 | Same key, different request (FR-16). |
| RESULT_NOT_PUBLISHED | 404 | No published result, whether or not DRAFT rows exist (FR-25). |
| NOT_REGISTERED | 403 | No confirmed registration for the session (FR-25). |
| ENTITLEMENT_UNAVAILABLE | 503 | Entitlement could not be confirmed; no marks are shown (FR-26). |
| REASON_REQUIRED | 422 | Staff lookup without a reason code (FR-28). |
| RATE_LIMITED | 429 | Rate limit class exceeded. Retry-After is set. |


## 10. Security architecture


### 10.1 Identities, roles and tokens

| Item | Design |
|---|---|
| Roles | STUDENT, SCHOOL_REGISTRAR, EXAM_OFFICER, ADMIN (realm roles in Keycloak). The permission matrix is SRS section 3.2. |
| Sign-in | Authorisation code flow with PKCE from the web client. Seeded accounts only (ASM-01). |
| Access token | Signed JWT, lifetime 15 minutes. Claims: sub, roles, studentRef (students), schoolCode (registrars), aud = portal-api, iss, exp. |
| Service accounts | reg-svc, res-svc and fee-svc use the client-credentials flow. Scopes: reg:internal (entitlements, contacts) and fee:internal (quote, void). |
| Keys | Signing keys are fetched from Keycloak and cached, so tokens already issued keep working during a short Keycloak outage. |


### 10.2 Where each rule is enforced

| Layer | Checks | Answer when it fails |
|---|---|---|
| Network | Domain services, databases, broker and cache are on the internal network and publish no host ports. | Connection refused from outside (S7). |
| Gateway | TLS 1.2 or higher. Token signature, expiry and audience. Role allowed on the route. Rate limit class. Body size limit. Adds or keeps X-Correlation-Id. | 401, 403, 429, 413. |
| Service | Token checked again. Method-level role. Ownership (the studentRef or schoolCode claim must match the record). Input validation. Parameterised queries only. | 401, 403, 404, 422. |
| Data | One database user per service with rights on its own database only. Confidential columns marked. | No cross-service access exists. |
| Audit | Every write recorded in the same transaction (ADR-010). | A write without an audit record cannot commit. |


### 10.3 The eight mandatory tests

| Test | What the manual asks | Where the design stops it | Evidence |
|---|---|---|---|
| S1 | Expired token gets 401 and no downstream call | Gateway expiry check | Gateway log, empty service logs for the correlation ID |
| S2 | Tampered signature gets 401 | Gateway signature check | Request and response |
| S3 | Missing token gets 401 | Gateway: only / and /auth are public | Request and response |
| S4 | Student calling an administrator endpoint gets 403 | Gateway route role, repeated in the service | Request and response, both logs |
| S5 | Injection in a query parameter: no leak, 4xx, parameterised query | Validation and parameterised queries | Response, code reference |
| S6 | 50 requests in 10 s: 429 from the 11th | RL-1 or RL-2 | k6 output |
| S7 | Direct call to a domain service is refused | No host ports; token required inside the network | Connection refused, or 401 |
| S8 | Secret scan of the full history finds nothing | Secrets only in .env (not committed) and Compose secrets; scan in CI and as a pre-commit hook | Scan report |


### 10.4 Privacy and logging rules

- Logs are JSON with timestamp, level, service, correlationId, userId (the token subject) and an event name. They never contain marks, names, phone numbers, wallet references or tokens.
- Events carry only the fields in section 9.3. Notices carry a link or a reference. The contract tests in CI reject any schema that contains a confidential field (NFR-27).
- Staff access to an individual result requires a reason and is audited (FR-28).


### 10.5 Residual risks we accept

- Traffic between containers is plain HTTP inside the Compose network. Mutual TLS would be the next step. The risk is limited by the internal network and the token check.
- The gateway, the broker and Redis are single instances. E5 tests their outage and documents the behaviour.
- The Keycloak admin console is not routed through the gateway; it is reachable only on 127.0.0.1 of the lab host.


## 11. Resilience and failure handling


### 11.1 Pools, bulkheads and probes

| Item | Value | Purpose |
|---|---|---|
| Database connection pool | 20 per replica, wait 500 ms | Bounds database load. Saturation is on the dashboard. |
| Registration to Fees bulkhead | 20 concurrent | A slow Fees cannot use all of Registration's threads. |
| Results database fallback bulkhead | 20 concurrent per replica | Protects res_db when Redis is down. |
| Fees to wallet bulkhead | 30 concurrent | Bounds in-flight debits. |
| Notice dispatch | 32 consumers, prefetch 20 | About 300 messages per second at 100 ms per SMS call; the need is 167 per second (NFR-06). |
| Outbox relay | Batch of 100, poll every 100 ms, backoff up to 5 s on broker errors | Low delay, and safe when the broker is down. |
| Probes | Compose health check every 3 s, timeout 2 s, 3 failures; readiness includes the database | A stopped database shows as not-ready within 9 s (NFR-10). |

Timeouts, retries and breakers for each call are in section 9.1.


### 11.2 What happens when something fails

| ID | Fault | Behaviour | SRS | Experiment |
|---|---|---|---|---|
| F-1 | A Results replica is killed | The gateway marks it down after 3 failed health probes (interval 3 s) and stops routing to it; one retry on another replica for GET. At least 99% of requests succeed over the run. | NFR-09 | E5 instance crash |
| F-2 | RabbitMQ stopped for 60 s | Services keep committing into their outbox tables. New registrations cannot get an invoice, so payment for them answers 409 INVOICE_NOT_READY with Retry-After. After restart the relays drain every outbox within 120 s. Nothing is lost. | NFR-12, NFR-17 | E5 broker outage |
| F-3 | Wallet simulator slow (2,000 ms) | The 900 ms timeout fires; the payment becomes PENDING_VERIFICATION and is settled by reconciliation. When the breaker opens, new payments get a fast 503 instead of waiting. | FR-17, NFR-11 | E4 and E5 slow dependency (Toxiproxy) |
| F-4 | Debit applied but the reply is lost | Same path as F-3. A retry with the same key returns the same payment; reconciliation finds APPLIED and completes it. | FR-16, FR-17, NFR-15 | E5 and E6 |
| F-5 | SMS simulator down | Notices wait in the delay queues and are retried at 10 s, 60 s and 300 s, then go to the failed list. Registration, payment and result lookup are unaffected. | FR-31, NFR-14 | E5 dependency failure |
| F-6 | fee-db stopped | fee-svc reports not-ready within 10 s. Registration refuses new registrations with 503 FEE_UNAVAILABLE. Payments answer 503. Results and the other services keep working. | NFR-10, FR-05 | E5 database stop |
| F-7 | res-db stopped | Lookups are served from the cache until the entries expire (at most 60 s), then answer 503. Publication and corrections answer 503. Other services are unaffected. | NFR-10 | E5 database stop |
| F-8 | reg-db stopped | Registrations and entitlement checks fail. Results keeps serving students whose entitlement snapshot is still valid (5 minutes), then fails closed with 503. | FR-26 | E5 database stop |
| F-9 | Redis stopped | Results reads the database directly through a bulkhead of 20 concurrent reads per replica; more get 503. The gateway falls back to per-instance, in-memory rate limits. | NFR-01 (degraded) | Fault test |
| F-10 | Keycloak stopped | Tokens already issued stay valid until they expire (15 minutes) because the gateway and services cache the signing keys. New sign-ins fail. | NFR-26 | E5 auth outage (optional) |
| F-11 | Duplicate message | The inbox ignores the second delivery. No second invoice, confirmation or notice. | NFR-17 | E5 duplicate message |
| F-12 | Network cut between fee-svc and reg-svc | Fee quotes fail (FR-05) and cancel answers 503. The fan-out job pauses and resumes from its cursor. Events still flow through the broker. | FR-05, FR-29 | E5 network partition (Toxiproxy) |
| F-13 | fee-svc crashes between the wallet debit and the second transaction | The payment stays INITIATED. The reconciliation job picks up payments older than 30 s and settles them by wallet reference. | NFR-13, FR-17 | E5 instance crash |


### 11.3 How the experiments will use this design

| Exp. | Where it acts | How |
|---|---|---|
| E1 | Gateway, load profiles LP-1 to LP-3 | k6 on a separate machine, with tokens from the test identity pool (section 12.6). Dashboards for the four signals. |
| E2 | Results Service | Scale res-svc to 1, 2 and 3 replicas with the same load. Report scaling efficiency and the bottleneck (gateway, database pool or CPU). |
| E3 | Payment notice (FR-30) | Variant A sends the SMS inside the payment request. Variant B (default) puts it on the dispatch queue. Compare p95 and errors of the payment endpoint. |
| E4 | Registration to Fees quote (S-2) | Toxiproxy adds exactly 2,000 ms. Run with the breaker disabled by configuration, then enabled. |
| E5 | Six fault types | Instance crash (F-1), broker outage (F-2), slow dependency (F-3), database stop (F-6), duplicate message (F-11), network partition (F-12). Auth outage (F-10) is optional. |
| E6 | Payment and registration | 200 identical requests with one Idempotency-Key. Count debits, receipts, registrations, invoices and events. |
| E7 | Gateway and services | S1 to S8 with the evidence in section 10.3. |


## 12. Deployment


### 12.1 Topology

```mermaid
flowchart TB
  classDef pub fill:#fce4d6,stroke:#c55a11,color:#3b3b3b,stroke-width:2px
  classDef app fill:#2f5496,stroke:#14264a,color:#ffffff
  classDef infra fill:#d9e2f3,stroke:#2f5496,color:#1f3864
  classDef db fill:#fff2cc,stroke:#bf9000,color:#3b3b3b
  classDef ext fill:#7f7f7f,stroke:#595959,color:#ffffff

  browser(["Browser<br/>team machine or lab client"]):::ext
  k6(["k6 load generator<br/>separate machine"]):::ext

  subgraph host["Lab host: Docker Compose, project 'portal'"]
    gw["<b>Network edge (published to the host)</b><br/>gateway :443 HTTPS<br/>routes / (web), /api (services), /auth (Keycloak)"]:::pub
    app["<b>Network internal: application containers</b><br/>web (nginx) · reg-svc x1 · res-svc x3 · fee-svc x1<br/>wallet-sim · sms-sim<br/><i>no host ports, JWT required on every call</i>"]:::app
    data["<b>Network internal: data and messaging</b><br/>reg-db · res-db · fee-db · kc-db (PostgreSQL)<br/>rabbitmq · redis"]:::db
    plat["<b>Network internal: platform containers</b><br/>keycloak · config-server · eureka<br/>prometheus · grafana · toxiproxy (chaos profile)"]:::infra
  end

  browser -->|"HTTPS :443 (one public URL)"| gw
  k6 -->|"HTTPS :443"| gw
  gw -->|"HTTP"| app
  app -->|"JDBC, AMQP, RESP"| data
  app -.->|"register, config, metrics, login"| plat
```

*Figure 14. Deployment on one lab host with Docker Compose. Source: docs/c4/deployment.mmd*


### 12.2 Container sizes

| Container | Replicas | Memory limit (MB, each) | Host port |
|---|---|---|---|
| web | 1 | 64 | none |
| gateway | 1 | 768 | 443 (HTTPS), the only public port |
| keycloak + kc-db | 1 | 1024 | 127.0.0.1:8081 only (admin); the public path is /auth through the gateway |
| config-server | 1 | 512 | none |
| eureka | 1 | 512 | none |
| reg-svc + reg-db | 1 | 1024 | none |
| res-svc + res-db | 3 | 640 (+384 db) | none |
| fee-svc + fee-db | 1 | 1024 | none |
| rabbitmq | 1 | 512 | 127.0.0.1:15672 only (management) |
| redis | 1 | 512 | none |
| wallet-sim | 1 | 128 | none |
| sms-sim | 1 | 128 | none |
| prometheus + grafana | 1 | 512 | 127.0.0.1 only (9090, 3000) |
| toxiproxy | 1 | 64 | none |


### 12.3 Profiles, start order and capacity

- **Profiles.** core (the default: web, gateway, Keycloak, config, Eureka, the three services and their databases, RabbitMQ, Redis), sim (wallet-sim, sms-sim), obs (Prometheus, Grafana) and chaos (Toxiproxy). Start everything but chaos with: docker compose --profile sim --profile obs up -d
- **Start order.** Keycloak database, Keycloak, config server, Eureka, the three databases, the services, then the gateway and the web client, each waiting for its dependencies to be healthy.
- **Capacity (planning figure).** The memory limits add up to about 9.1 GB. Real use is lower, but a host below about 12 GB will struggle. Options if it does: run 2 Results replicas except during E2 and E5, set the JVM heap to 384 MB, and replace the config server with environment files (a one-line change to ADR-011).
- **Health checks.** Interval 3 s, timeout 2 s, 3 failures (section 11.1).


### 12.4 Test and chaos tooling

- **Load generator.** k6 on a separate machine, through the gateway on port 443.
- **Chaos.** In the chaos profile, the base URLs of FeeClient, WalletClient and SmsClient point at Toxiproxy listeners, so latency and cuts can be injected per hop. Outside the profile they point at the real hosts.
- **Simulator control.** wallet-sim and sms-sim expose a small admin endpoint to set a fault mode (slow, error, lost reply, down, duplicate) and to read what they received.


### 12.5 Repository layout (planned)

```
portal/
  docker-compose.yml  .env.example
  services/
    registration-service/   (Spring Boot, Flyway migrations, Dockerfile)
    results-service/
    fees-notification-service/
  web/                      (React + TypeScript)
  infra/
    gateway/  config-server/  eureka/  config/
    keycloak/realm-export.json   rabbitmq/definitions.json
    redis/  monitoring/{prometheus,grafana}  toxiproxy/
    simulators/{wallet-sim,sms-sim}
  docs/
    srs/SRS.md   architecture/ARCHITECTURE.md   c4/   adr/
    openapi/*.yaml   events/*.schema.json
    design-goals.md  risk-register.md  evidence-index.md  runbook.md
  experiments/              (k6 scripts, raw results, F-06 hypotheses)
  scripts/                  (seed-data, seed-identities, tokens, smoke-test,
                             trace, transparency-demo, scan-secrets)
  .github/workflows/ci.yml
```


### 12.6 Test data and identities

- **Roster.** scripts/seed-data creates 100,000 synthetic students, wallets, registrations and 600,000 result rows from a seed value, and prints a checksum (FR-36, NFR-41).
- **Identity pool.** Keycloak holds 5,000 seeded test users mapped to the first 5,000 students, plus a few staff accounts. Thousands of Keycloak users are slow to create, so the roster is larger than the account pool. k6 fetches their tokens before a run; tokens last 15 minutes, longer than a 7-minute test.
- **Why a pool.** Rate limits are per user, so a load test must spread its requests over many identities. One identity doing thousands of requests would (correctly) hit 429.


## 13. Observability and runbook


### 13.1 Signals

| Signal | Source | Where shown |
|---|---|---|
| Latency p50, p95, p99 | Micrometer http server request histograms, for the gateway and each service | Grafana overview, per service |
| Traffic | Request rate by route and status | Grafana overview |
| Errors | 5xx ratio, 429 count, breaker state, dead-letter depth | Grafana overview, messaging panel |
| Saturation | Connection pool use, JVM CPU and memory, thread pools, queue depth and consumer lag | Grafana overview, messaging panel |
| Cache | Hit ratio, namespace key counts, Redis memory | Cache panel |
| Business | Registrations, payments by status, notices by status, outbox oldest unsent age | Business panel |


### 13.2 Alerts

| Alert | Condition | Meaning |
|---|---|---|
| AL-1 | Error rate above 5% for 1 minute, per service | The NFR-33 alert (fires within 2 minutes of an injected fault). |
| AL-2 | Any dead-letter queue above 0 for 1 minute | A message failed 3 times (NFR-29). |
| AL-3 | An instance down for 30 seconds | Crash or failed health check. |
| AL-4 | Oldest unsent outbox row older than 60 seconds | Broker or relay problem. |
| AL-5 | A circuit breaker open for more than 1 minute | A dependency is unhealthy. |
| AL-6 | A queue holds more than 1,000 ready messages for 2 minutes | Consumers cannot keep up. |


### 13.3 Tracing a request

The gateway creates the X-Correlation-Id if the caller sent none. Services copy it into every log line, outgoing call and event envelope. scripts/trace takes an ID and searches the JSON logs of all containers, which is how NFR-34 is checked on 50 sampled requests.


### 13.4 Runbook starters

| ID | Failure | How we notice | Recovery |
|---|---|---|---|
| R-1 | A Results replica dies | AL-3, drop in replica count, 5xx spike for a few seconds | Compose restarts it. Check that it registered with Eureka and that the error rate is back under 1%. |
| R-2 | RabbitMQ is down | AL-4 and AL-2 later, queue panel empty | Start it. Watch the outbox age fall to zero within 120 s. Confirm no dead-letter messages and no missing invoices. |
| R-3 | Wallet is slow or lost replies | AL-5, payments in PENDING_VERIFICATION | Fix or restart the wallet. Reconciliation settles the payments. Check the report (FR-20) shows none older than 120 s. |
| R-4 | SMS gateway is down | Notices in the failed list, AL-2 | Restore it, then replay the failed list (FR-32). Check each notice was delivered once. |
| R-5 | A database stops | /ready fails within 10 s, AL-1 and AL-3 | Start it. The service becomes ready within 30 s. Run the outbox and inbox checks for that service. |


## 14. Design goals mapping (F-07)

The plan for the manual's design-goal table. The verdict column is filled at the end (Met, Partly met, Not met); today every row is Planned. The last row covers consistency of effects and observability, which the manual treats as acceptance criteria next to the six goals.

| Goal | Design decision | Implementation evidence (planned path) | Test evidence | Verdict |
|---|---|---|---|---|
| Resource sharing | One RabbitMQ shared by all three services. One Redis shared by the gateway (rl:) and the services (res:, reg:), with an application-enforced key budget per namespace and noeviction, so one namespace cannot evict another. Per-user rate limits RL-1 to RL-3 at the gateway. | infra/rabbitmq/definitions.json, infra/gateway/src/main/resources/application.yml, services/results-service/.../cache/NamespaceBudget.java | NFR-24 (S6), NFR-29, NFR-30, E1, E3 | Planned |
| Distribution transparency | One public URL for web, API and login. Eureka lookup, so callers never use addresses. Three Results replicas behind the gateway. Scripted demonstration of access, location, replication and failure transparency; relocation and migration are stated as not provided. | docker-compose.yml, infra/gateway/src/main/resources/application.yml, scripts/transparency-demo.sh | NFR-31, E5 | Planned |
| Openness | OpenAPI 3 per service and JSON Schema per event under /api/v1, with one error format. REST and JSON only. | docs/openapi/*.yaml, docs/events/*.schema.json | NFR-32 (lint, generated client in CI) | Planned |
| Dependability | Replicas, health and readiness, timeouts of 1,000 ms or less, bounded retries, circuit breakers, outbox and inbox, dead-letter queues, fail-closed rules (sections 9.1 and 11). | services/*/src/main/resources/application.yml, docker-compose.yml, infra/rabbitmq/definitions.json | NFR-09 to NFR-14, E4, E5 | Planned |
| Security | TLS at the gateway, 15-minute signed tokens validated twice, four roles, ownership checks, service tokens, no host ports for domain services, audit log, secrets outside git. | infra/keycloak/realm-export.json, services/*/.../security/SecurityConfig.java, scripts/scan-secrets.sh | NFR-21 to NFR-26 (S1 to S8), E7 | Planned |
| Scalability | Stateless services, cache-aside reads, connection pools of 20, Results scaled to 3 replicas, notice dispatch with 32 concurrent consumers. | docker-compose.yml, services/results-service/.../cache/ResultCache.java | NFR-01 to NFR-08, E1, E2 | Planned |
| Consistency of effects | Idempotency-Key table, outbox and inbox, choreographed saga with void and expire as compensation, payment state machine with reconciliation. | services/*/src/main/resources/db/migration/, services/fees-notification-service/.../payment/ | NFR-15 to NFR-19, E6 | Planned |
| Observability and maintainability | Micrometer metrics to Prometheus, Grafana dashboards, alert rules, JSON logs with correlation ID, one-command start, CI per service. | infra/monitoring/, .github/workflows/ci.yml, docs/runbook.md | NFR-33 to NFR-36 | Planned |


## 15. Traceability to the SRS

| SRS requirements | Architecture elements | Decisions |
|---|---|---|
| FR-01 to FR-12 (sessions and registration) | Registration Service: SessionService, RegistrationService, ExpiryJob, FeeClient; events exam-session.defined and registration.created; invoice void call | ADR-001, ADR-002, ADR-004 |
| FR-13 to FR-20 (fees and payments) | Fees-and-Notification: InvoiceService, PaymentService, ReconciliationJob, ReceiptService; payment events | ADR-004, ADR-005 |
| FR-21 to FR-28 (results) | Results Service: BatchIngestService, PublicationService, ResultQueryService, EntitlementService, CorrectionService, ResultCache | ADR-006, ADR-007 |
| FR-29 to FR-33 (notices) | Fees-and-Notification: NoticeFanoutService, NoticeDispatcher, delay queues, failed list | ADR-003, ADR-009 |
| FR-34 (access control) | Gateway route roles, service-level checks, permission matrix, service tokens | ADR-007 |
| FR-35 (audit) | audit_records in each service, audit.recorded, audit_view | ADR-010 |
| FR-36 (test data) | scripts/seed-data, identity pool (section 12.6) | ADR-011 |
| NFR-01 to NFR-08 (performance, scaling) | Results x3, cache-aside, pools, dispatch concurrency | ADR-006, ADR-009 |
| NFR-09 to NFR-14 (dependability) | Probes, timeouts, breakers, outbox, delay queues, fail-closed rules (sections 9.1 and 11) | ADR-002, ADR-004 |
| NFR-15 to NFR-20 (consistency) | Idempotency table, inbox, outbox, payment states, cache TTL and delete | ADR-004, ADR-005, ADR-006 |
| NFR-21 to NFR-28 (security, privacy) | Section 10, event schemas without confidential fields | ADR-007, ADR-009, ADR-010 |
| NFR-29 to NFR-32 (sharing, transparency, openness) | Broker layout, Redis budgets, one public URL, OpenAPI and JSON Schema | ADR-003, ADR-006, ADR-012 |
| NFR-33 to NFR-36 (observability, build) | Section 13, CI, Compose | ADR-011, ADR-012 |
| NFR-37 to NFR-41 (localisation, usability, capacity) | UTC everywhere; Ethiopian-date converter in Fees and in the web client; payload limits; seed script | ADR-008, ADR-011 |


## 16. Risks, open issues and next steps


### 16.1 Architecture risks

| ID | Risk | Mitigation | Owner (role) | Link |
|---|---|---|---|---|
| AR-1 | The full stack needs about 9.1 GB of container memory limits and may not fit the lab host. | Two Results replicas outside E2 and E5, smaller heaps, config by environment files. | DevOps lead | Section 12.3 |
| AR-2 | Fees-and-Notification is the largest service for a small team. | Build payments first, notices second. Keep notice code in its own package. FR-30, FR-32 and FR-33 can slip (Should and Could). | Backend leads | ADR-001 |
| AR-3 | Notice fan-out depends on Registration being up. | Paged, resumable fan-out; the job simply waits. | Architect | ADR-009 |
| AR-4 | Rate limits throttle the load tests. | Test identity pool; limits are configuration, not code. | Security/QA lead | Section 12.6 |
| AR-5 | Choreography is hard to debug. | Correlation ID everywhere, scripts/trace, state diagrams, a smoke test that follows one registration end to end. | Documentation lead | Section 13.3 |
| AR-6 | Single gateway, broker and Redis. | Accepted for the lab. Tested by E5 and written up in the runbook. | Architect | Section 10.5 |
| AR-7 | G3 is tomorrow (Fri 4 Dec). | Write the OpenAPI and event schemas first; services can start from stubs. | Architect, backend leads | ADR-012 |


### 16.2 Changes this design asks for in the SRS (v0.2)

- **FR-21 and FR-22.** Upload and publish answer 202 with a status link. The acceptance statements are checked on the batch status once processing ends (1,000 rows within 10 s; publish of 100,000 rows within 60 s, NFR-07).
- **FR-09 and FR-12.** Cancel and expiry ask Fees to void the invoice and are refused when a payment is in progress. Say so in the acceptance statements.
- **LP-1 and LP-2.** Each request uses a different synthetic student identity from a pool of 5,000 accounts, because rate limits are per user.
- **FR-35.** The central audit search shows summaries. Reasons, marks and old values stay with the owning service.
- **SRS section 10.1.** Registration keeps a declared fee as a display copy; the Fees schedule is the authority.
- **OQ-05 is answered** by ADR-009: Fees reads contacts from Registration in pages and clears the address when a notice is final.
- **Rate limits.** RL-1 is the manual's default of 10 per minute; RL-2 is 10 per 10 seconds for own-result lookups. Both match NFR-24.


### 16.3 Next steps

- **Review and accept the ADRs.** Change each status to Accepted, or record the objection. Do this before the contracts are frozen.
- **Contracts (G3, Fri 4 Dec).** Turn section 9.5 into three OpenAPI 3 files and section 9.3 into JSON Schema files; lint them and tag v1-contracts.
- **Skeleton.** Compose file, service stubs with /health and /ready, Keycloak realm, RabbitMQ definitions, CI.
- **Build order.** Registration and payment with the outbox and idempotency (UC-02, UC-04), then Results (UC-06, UC-07), then notices, then hardening, then the experiments.
- **A shared code library is allowed.** A build-time module for the outbox, inbox, idempotency and audit patterns saves three copies of the same code. It holds no data and no business rules.


## Appendix A. Architecture decision records (F-05)

All twelve are Proposed. Each follows the manual's form: context, decision, consequences and the alternatives rejected.

| ADR | Title | Status |
|---|---|---|
| [ADR-001](../adr/ADR-001-three-services-split-by-data-ownership.md) | Three services split by data ownership | Proposed |
| [ADR-002](../adr/ADR-002-synchronous-calls-only-where-the-answer-is-needed-to-continu.md) | Synchronous calls only where the answer is needed to continue | Proposed |
| [ADR-003](../adr/ADR-003-rabbitmq-as-the-message-broker.md) | RabbitMQ as the message broker | Proposed |
| [ADR-004](../adr/ADR-004-transactional-outbox-inbox-and-choreographed-saga.md) | Transactional outbox, inbox and choreographed saga | Proposed |
| [ADR-005](../adr/ADR-005-idempotent-payments-and-uncertain-outcomes.md) | Idempotent payments and uncertain outcomes | Proposed |
| [ADR-006](../adr/ADR-006-results-read-path-redis-cache-aside.md) | Results read path: Redis cache-aside | Proposed |
| [ADR-007](../adr/ADR-007-authentication-and-authorisation-with-keycloak-and-jwt.md) | Authentication and authorisation with Keycloak and JWT | Proposed |
| [ADR-008](../adr/ADR-008-one-postgresql-container-per-service-flyway-migrations.md) | One PostgreSQL container per service, Flyway migrations | Proposed |
| [ADR-009](../adr/ADR-009-notice-delivery-and-contact-lookup.md) | Notice delivery and contact lookup | Proposed |
| [ADR-010](../adr/ADR-010-audit-local-atomic-write-plus-a-central-searchable-view.md) | Audit: local atomic write plus a central searchable view | Proposed |
| [ADR-011](../adr/ADR-011-technology-stack-and-deployment.md) | Technology stack and deployment | Proposed |
| [ADR-012](../adr/ADR-012-contract-first-apis-and-event-schemas.md) | Contract-first APIs and event schemas | Proposed |
