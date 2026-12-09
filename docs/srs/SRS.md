# Software Requirements Specification

**MoE Examination Registration and Results Portal**  
SWEG5111 Advanced Distributed Systems, Section C, Addis Ababa Science and Technology University  
Version 0.1 draft, 2 December 2026

|   |   |
|---|---|
| **Document** | Software Requirements Specification (SRS) |
| **Project** | MoE Examination Registration and Results Portal (working title) |
| **Course** | SWEG5111 Advanced Distributed Systems, Section C, Addis Ababa Science and Technology University |
| **Domain pair** | A6 National examination results and school registration + A2 Mobile money and wallet payments |
| **Version and status** | 0.1, draft for team review |
| **Date** | 2 December 2026 |
| **Repository path** | docs/srs/SRS.md (the manual's Lab L2 deliverable); this Word file is the same content |
| **Prepared by** | The Section C project team. Lab L2 puts the Architect and the Backend Leads in charge of the SRS. |

| Version | Date | Change | By |
|---|---|---|---|
| 0.1 | 2 December 2026 | First full draft: 36 functional and 41 non-functional requirements, load profiles, partition choices, data classification. | Team |

**Contents**

- 1. Introduction
- 2. Problem statement and goals
- 3. Users, roles and permissions
- 4. Scope boundaries, assumptions and constraints
- 5. Use cases
- 6. Functional requirements
- 7. Non-functional requirements
- 8. Peak scenarios and load profiles
- 9. Behaviour during partitions
- 10. Data requirements
- 11. Operations used in measurements
- 12. Traceability
- 13. Open questions and next steps


## 1. Introduction


### 1.1 Purpose

This document states what the MoE Examination Registration and Results Portal must do, and how well it must do it. It is written for the six team members, the TA and the instructor. It follows the manual's Lab L2: functional requirements with an ID, an actor and a Given, When, Then acceptance statement; non-functional requirements that each name a metric, a threshold and a tool; a load profile for the peak scenario; and a consistency-first or availability-first choice for each service.

It describes behaviour only. How the system is built (components, technology, data stores, message flows) is decided later in the architecture design and the ADRs.


### 1.2 Scope

The portal lets a student register for a national examination session, pay the registration fee from a simulated mobile wallet, and see their own published results. School registrars help register students. Exam officers load, publish and correct results. Administrators watch payments, failed notices and the audit trail.

It is an academic prototype. All data is synthetic, and payments and SMS are simulated. The team charter splits the work into three domain services (Registration, Results, Fees-and-Notification). This document uses that split only to label requirements; it does not fix it.


### 1.3 How to read this document

- **IDs.** FR functional requirement, NFR non-functional requirement, UC use case, LP load profile, CON constraint, ASM assumption, OQ open question.
- **Priority.** M must (needed for the minimum acceptable system and the manual's gates), S should, C could. There are 36 functional requirements (24 M, 11 S, 1 C) and 41 non-functional requirements (29 M, 10 S, 2 C).
- **Functional requirements** give an actor, a shall-sentence and an acceptance statement. The acceptance statement is the acceptance test.
- **Non-functional requirements** carry a number, a measurement method and a tool. A requirement with no number is not accepted.
- **Targets are targets until measured.** The thresholds are the team's initial targets, partly taken from the manual's examples. They change only through the change log, with measured evidence.
- **Service labels are provisional.** Section 12 shows which service is expected to own each requirement. The architecture design may change that.


### 1.4 Definitions

| Term | Meaning |
|---|---|
| ADR | Architecture Decision Record: a short note of a design decision, the options considered and the reason. |
| Confirmed registration | A registration whose invoice has been paid (status CONFIRMED). |
| ETB | Ethiopian birr. |
| Failed list | Where a notice goes after 3 failed delivery attempts. Nothing in it is lost, and an administrator can replay it. |
| Given, When, Then | The form of an acceptance statement: the starting situation, the action, the expected result. |
| Idempotency-Key | A key sent by the caller so that repeating the same request returns the first result and has no second effect. |
| Knee point | The lowest load at which p95 latency exceeds 1 second or the error rate exceeds 1%. |
| p95 | The 95th percentile: 95% of requests are at least this fast. |
| Publication version | A number that grows each time a batch of results is published or corrected. |
| Reconciliation | Comparing payment records with the wallet ledger to settle a payment whose outcome was unknown. |
| Scaling efficiency | Throughput at 3 replicas divided by 3 times the throughput at 1 replica. |
| studentRef | A system-generated, pseudonymous reference to a synthetic student. It has no personal meaning. |
| Synthetic data | Invented data that does not describe real people. |
| UTC, EAT | Coordinated Universal Time; East Africa Time (UTC+3). |
| VU | Virtual user in a k6 load test. |


### 1.5 References

- AASTU Advanced Distributed Systems Project Manual, SWE/ADS/MAN/001: section 9.2 (challenges C1 to C15), section 10.4 (design goals), section 11.2 (areas A2 and A6), section 13 (standards), section 15 (experiments E1 to E7, security tests S1 to S8) and Lab L2.
- Team charter, Form F-01: members, roles, domain pair, services and the seven chosen challenges.
- MoE Exam Results Portal DS Project Proposal (the team's first proposal) and the ResultsDay design in the six-proposal guide.


## 2. Problem statement and goals


### 2.1 Problem statement

|   |   |
|---|---|
| **Domain** | National examination registration and result publication (A6), with fee payment from a mobile wallet (A2). |
| **Stakeholders** | Students and their families, school registrars, Ministry exam officers, system administrators. |
| **Friction** | On result day and during registration windows many students ask for the same data in the same hours. If every request reaches one application instance, response times grow and the portal can become unreachable. A student whose payment times out after the debit is tempted to pay again and is charged twice. (Engineering hypothesis. Public sources still have to be added to the G0 evidence table; no figure about real traffic is claimed here.) |
| **Hypothesis** | A replicated Results service with a cache, behind a gateway, together with idempotent payments, keeps lookups fast at peak and prevents double charges. A single uncached instance passes the knee point (p95 above 1 s) well before 250 users. To be shown by E1, E2 and E6. |
| **Target** | p95 lookup latency of at most 500 ms at 250 concurrent users with at least 90% cache hits (NFR-01); exactly 1 debit for 200 duplicate payment requests (NFR-15); 0 cross-student reads in 1,000 attempts (NFR-23). |


### 2.2 Goals and how we will know

| Goal | What we want | Measure | Requirements |
|---|---|---|---|
| G-1 | Results stay fast on result day | p95 at most 500 ms at 250 users, at least 90% cache hits | NFR-01, NFR-03, NFR-08 |
| G-2 | A student is never charged twice | 200 duplicate requests give 1 debit; unknown outcomes are verified, not retried blindly | FR-16, FR-17, NFR-15 |
| G-3 | Students see only their own marks | 0 cross-student reads in 1,000 attempts | FR-24, NFR-23 |
| G-4 | The portal survives faults | One of 3 replicas stopped leaves 99% success; a broker outage loses nothing | NFR-09, NFR-12, NFR-13 |
| G-5 | Notices arrive exactly once | No loss or duplicate across an SMS outage | FR-29, FR-31 |
| G-6 | Anyone can run it | One command from a clean clone, within 10 minutes | NFR-35 |


### 2.3 Challenges we address

The charter commits the team to seven challenges from the manual's list: C1 intermittent power and connectivity, C2 peak demand, C6 Ethiopian calendar and time, C8 feature phones and SMS, C9 duplicate and uncertain payments, C10 fraud and insider misuse, and C11 data protection. C2 and C9 are the two the manual requires. Section 12.2 shows which requirements cover each one.


## 3. Users, roles and permissions


### 3.1 Actors

| Actor | Who | Main goals |
|---|---|---|
| Student | A synthetic examination candidate with a signed-in account. | Register, pay the fee, see own result, invoices and receipts. |
| School registrar | A staff member of one school. | Register and list the students of their own school; cancel unpaid registrations. |
| Exam officer | Ministry staff running exam sessions. | Define sessions; load, publish and correct results. |
| Administrator | Operations staff. Cannot see marks. | Watch payments and failed notices, replay notices, read the audit log. |
| Developer or tester | A team member. Not a role inside the portal. | Generate test data and run the experiments. |
| Identity provider | Supporting system that issues short-lived signed tokens carrying the role and the student reference. | Sign-in for seeded accounts. Infrastructure, not a domain service. |


### 3.2 Permission matrix

| Operation | Student | School registrar | Exam officer | Administrator | FR |
|---|:---:|:---:|:---:|:---:|---|
| Define or update an exam session | - | - | Yes | - | FR-01 |
| Register for an exam | Own | - | - | - | FR-03 |
| Register a student on their behalf | - | School | - | - | FR-06 |
| View registrations | Own | School | - | - | FR-07, FR-08 |
| Cancel an unpaid registration | Own | School | - | - | FR-09 |
| Pay an invoice | Own | - | - | - | FR-14 |
| View own invoices, payments and receipts | Own | - | - | - | FR-18, FR-19 |
| Payment reconciliation report | - | - | - | Yes | FR-20 |
| Load a batch of results | - | - | Yes | - | FR-21 |
| Publish results | - | - | Yes | - | FR-22 |
| Correct a published result | - | - | Yes | - | FR-27 |
| View own result | Own | - | - | - | FR-23 |
| View an individual student's result (reason required) | - | - | Yes | - | FR-28 |
| See and replay failed notices | - | - | - | Yes | FR-32 |
| Search the audit log | - | - | - | Yes | FR-35 |

> **Own** means only records that belong to the signed-in user. **School** means only records of the user's own school. **Yes** means all records. **-** means not allowed (403). A caller with no valid token gets 401 for every operation.


## 4. Scope boundaries, assumptions and constraints


### 4.1 Out of scope

- Connection to any real Ministry of Education system, real payment provider or real SMS network.
- Real student data. Everything is synthetic.
- Cancelling or refunding a registration after payment, and wallet top-up.
- Grading scales, pass or fail decisions, ranking, appeals and re-marking, certificates.
- USSD, a mobile app, and analytics dashboards for schools.
- Self sign-up and password reset (handled by the identity provider).


### 4.2 Assumptions

| ID | Assumption | If it turns out wrong |
|---|---|---|
| ASM-01 | Students already exist in a synthetic roster and sign in with seeded accounts. | Add registration of student accounts (FR to be added). |
| ASM-02 | Each student has one phone number on record, used only to deliver notices. | Notice delivery rules (FR-29 to FR-31) need a fallback. |
| ASM-03 | Each exam session has one fee, the same for every student. | Fee rules (FR-01, FR-13) grow, for example waivers or instalments. |
| ASM-04 | A student pays from one simulated wallet that already holds money. | Add wallet top-up. |
| ASM-05 | A result is a mark from 0 to 100 per subject. The portal shows marks only. | Add grading rules to FR-21 and FR-23. |
| ASM-06 | Times are stored in UTC and shown in EAT with the Ethiopian-calendar date beside them. | NFR-37 changes. |
| ASM-07 | The load figures (250 users, 100,000 students and so on) are scale models for one lab host with the load generator on another machine. They are not estimates of national traffic. | Re-set the load profiles in section 8. |
| ASM-08 | A paid registration is final in this version. | Add refunds (FR-09 and the payment states change). |


### 4.3 Constraints from the course manual

| ID | Constraint | Manual |
|---|---|---|
| CON-01 | Exactly three domain services. Gateway, authentication server, configuration and discovery, message broker and monitoring are infrastructure and do not count. A fourth domain service is not permitted. | 10.1, 13.2 |
| CON-02 | Each domain service owns its database. No shared database, no cross-service foreign keys, no two-phase commit. | 13.4 |
| CON-03 | All outside traffic enters through the gateway; domain services are not reachable directly. | 13.1, S7 |
| CON-04 | Versioned REST paths under /api/v1, OpenAPI 3, standard status codes, X-Correlation-Id, /health and /ready, pagination, structured errors and documented payload limits. | 13.6, 13.7 |
| CON-05 | Every write accepts an Idempotency-Key. | 13.7, 10.4.7 |
| CON-06 | Events use the standard envelope and past-tense names, are delivered at least once, are consumed idempotently, and go to a failed queue after 3 delivery attempts. | 13.8 |
| CON-07 | Calls between services time out within 1,000 ms; at most 3 retries with backoff and jitter, only for idempotent calls; a circuit breaker protects slow dependencies. | 13.9 |
| CON-08 | TLS at the gateway, short-lived signed JWT, at least 3 roles, input validation, audit log of writes, no secrets in the repository. | 13.10 |
| CON-09 | Four golden signals per service, at least one alert, and a runbook with at least 3 failures. | 13.11 |
| CON-10 | Synthetic data only. External systems are simulators, not extra services. | 11.1 |
| CON-11 | One-command start from a clean clone, CI under 10 minutes per service, coverage 40% at G3 and 60% at G6. | 13.12 |
| CON-12 | Intended stack from the team's proposal: React with TypeScript, Java with Spring Boot, PostgreSQL. Final choices are recorded in ADRs. | 13.5 |


### 4.4 Simulated external systems

| Simulator | Normal behaviour | Faults it must be able to produce on demand | Used by |
|---|---|---|---|
| Wallet simulator | Debits a synthetic wallet and replies in 100 to 200 ms. Refuses a debit when the balance is too low. | Slow reply (2,000 ms or more); error reply; debit applied but reply lost; the same debit request repeated. | FR-14 to FR-17, NFR-05, NFR-11, NFR-19 |
| SMS simulator | Accepts a message, records it, replies in 50 to 150 ms. | Error reply; slow reply; connection refused (down); accepts the same message ID twice. | FR-29 to FR-32, NFR-06, NFR-14 |
| Identity provider | Issues short-lived signed tokens for seeded accounts. | Unavailable (authentication outage for E5). | FR-34, NFR-21, NFR-26 |


## 5. Use cases

| ID | Use case | Actor | Requirements |
|---|---|---|---|
| UC-01 | Define an exam session | Exam officer | FR-01 |
| UC-02 | Register for an exam | Student | FR-02, FR-03, FR-04, FR-05, FR-07, FR-13 |
| UC-03 | Register the students of a school | School registrar | FR-04, FR-06, FR-08 |
| UC-04 | Pay the registration fee | Student | FR-10, FR-11, FR-14, FR-15, FR-16, FR-17, FR-18, FR-19 |
| UC-05 | Cancel or expire an unpaid registration | Student, registrar, system | FR-09, FR-12 |
| UC-06 | Load and publish results | Exam officer | FR-21, FR-22 |
| UC-07 | View my result | Student | FR-23, FR-24, FR-25, FR-26 |
| UC-08 | Correct a result and review staff access | Exam officer | FR-27, FR-28 |
| UC-09 | Receive notices | Student (system sends) | FR-29, FR-30, FR-31, FR-33 |
| UC-10 | Monitor payments and failed notices | Administrator | FR-20, FR-32 |
| UC-11 | Review the audit trail | Administrator | FR-35 |
| UC-12 | Prepare test data | Developer or tester | FR-36 |

> FR-34 (role-based access) applies to every use case.


## 6. Functional requirements

Priority: M must, S should, C could. Each acceptance statement is the acceptance test for its requirement. Section 12.1 shows the service, use case, challenge and verification for each one.


### 6.1 Exam sessions and registration

| ID | Actor | Requirement | Acceptance (Given, When, Then) | Pri |
|---|---|---|---|:---:|
| FR-01 | Exam officer | The system shall let an exam officer create and update an exam session with a name, a year, registration opening and closing times, and a registration fee in ETB. | **Given** an authenticated exam officer<br>**When** they save a session whose closing time is after its opening time and whose fee is 0 or more<br>**Then** the session is stored and listed with the entered values; a session whose closing time is not after its opening time, or whose fee is negative, is rejected with a validation error and nothing is stored. | M |
| FR-02 | Student | The system shall accept registrations for an exam session only between its opening and closing times. | **Given** an exam session that closes at time T<br>**When** a student submits a registration at T plus 1 second, or before the opening time<br>**Then** the request is rejected with the error REGISTRATION_CLOSED and no registration or invoice is created. | M |
| FR-03 | Student | The system shall let a signed-in student register for an open exam session and shall tell the student the registration reference and the fee due. | **Given** an open exam session and a signed-in student with no active registration for it<br>**When** the student submits a registration with an Idempotency-Key<br>**Then** a registration with status PENDING_PAYMENT is created, the response shows the registration reference and the fee in ETB, and an invoice for that amount exists within 5 seconds. | M |
| FR-04 | Student; School registrar | The system shall allow at most one active registration (PENDING_PAYMENT or CONFIRMED) per student per exam session. | **Given** a student with an active registration for session E<br>**When** a second registration for E is submitted with a different Idempotency-Key<br>**Then** the system answers 409 Conflict with the existing registration reference and creates nothing new; the original request repeated with its own key returns the original response and also creates nothing new. | M |
| FR-05 | Student | The system shall not create a registration unless the fee for it can be determined. | **Given** the fee information is unavailable (a fault is injected for more than 1 second)<br>**When** a student submits a registration<br>**Then** the answer is 503 Service Unavailable with a retry hint within 1,500 ms, and afterwards no registration and no invoice exist for that request. | M |
| FR-06 | School registrar | The system shall let a school registrar register a student of their own school for an open exam session. | **Given** a registrar of school X and a student of school X<br>**When** the registrar submits the registration<br>**Then** it is created exactly as in FR-03 and records the registrar as the submitter; the same request for a student of school Y is rejected with 403 and creates nothing. | S |
| FR-07 | Student | The system shall show a student their own registrations with status, fee due and payment status. | **Given** student A with two registrations<br>**When** A opens their registration list<br>**Then** exactly those two registrations are returned with status, fee and payment status; a request by A for any registration of student B is answered 403 or 404 and reveals no data. | M |
| FR-08 | School registrar | The system shall let a registrar list the registrations of their own school, filtered by exam session and status. | **Given** a registrar of school X and registrations from schools X and Y<br>**When** the registrar lists registrations with a page size of 50<br>**Then** only school X registrations are returned, at most 50 per page with a link to the next page, and no school Y registration appears on any page. | S |
| FR-09 | Student; School registrar | The system shall let a student, or the registrar of their school, cancel a registration that has not been paid. | **Given** a PENDING_PAYMENT registration<br>**When** the student cancels it<br>**Then** its status becomes CANCELLED, its invoice is voided within 5 seconds, and a later payment attempt for that invoice is refused with 409; cancelling a CONFIRMED registration is refused with 409. | S |
| FR-10 | System | The system shall confirm a registration when its invoice has been paid. | **Given** a PENDING_PAYMENT registration whose invoice is paid<br>**When** the payment completes<br>**Then** within 5 seconds (in 95% of cases) the registration becomes CONFIRMED with a confirmation number; if the same payment outcome is delivered a second time, nothing changes and no second confirmation number is issued. | M |
| FR-11 | Student | The system shall keep a registration open for another payment attempt when a payment fails. | **Given** a PENDING_PAYMENT registration<br>**When** a payment attempt fails, for example with INSUFFICIENT_FUNDS<br>**Then** the registration stays PENDING_PAYMENT, the student sees the failure reason, and a new attempt with a new Idempotency-Key is accepted until the window closes. | M |
| FR-12 | System | The system shall expire registrations that are still unpaid when the registration window has closed. | **Given** PENDING_PAYMENT registrations and an exam session whose window closed 60 seconds ago<br>**When** the expiry check runs<br>**Then** those registrations become EXPIRED and their invoices are voided; a registration whose payment is still being verified (FR-17) is left unchanged until that payment is resolved. | S |


### 6.2 Fees and payments

| ID | Actor | Requirement | Acceptance (Given, When, Then) | Pri |
|---|---|---|---|:---:|
| FR-13 | System | The system shall issue exactly one invoice for each new registration. | **Given** a newly created registration<br>**When** the registration is saved<br>**Then** within 5 seconds (in 95% of cases) one invoice exists with a unique invoice number, the fee amount and status UNPAID, and the student can see it; if the same registration notice is delivered twice there is still one invoice. | M |
| FR-14 | Student | The system shall let a student pay an unpaid invoice from a simulated wallet. | **Given** an UNPAID invoice and a wallet whose balance is at least the invoice amount<br>**When** the student pays with an Idempotency-Key<br>**Then** the wallet is debited by exactly the invoice amount, the payment is COMPLETED, the invoice is PAID, and the new balance equals the old balance minus the amount. | M |
| FR-15 | Student | The system shall refuse a payment that the wallet cannot cover and shall leave the balance unchanged. | **Given** a wallet whose balance is below the invoice amount<br>**When** the student pays<br>**Then** the payment is FAILED with reason INSUFFICIENT_FUNDS, the balance is unchanged, and the invoice stays UNPAID. | M |
| FR-16 | Student | The system shall process a payment request only once, however many times it is repeated with the same Idempotency-Key. | **Given** a payment request with key K<br>**When** the same request is sent 200 times with K, including concurrent repeats<br>**Then** exactly one debit, one receipt and one completed-payment record exist, every response carries the original result, and a request with K but a different amount is rejected with 422. | M |
| FR-17 | System | The system shall treat a payment whose outcome is unknown as pending verification, never as failed, and shall resolve it automatically. | **Given** the wallet simulator applies a debit but its reply is lost (no reply within 1,000 ms)<br>**When** the student's payment is processed<br>**Then** the payment is PENDING_VERIFICATION and the student is told it is being verified; a retry does not create a second debit; within 120 seconds a reconciliation check sets the payment to COMPLETED or FAILED to match the wallet ledger. | M |
| FR-18 | Student | The system shall give a student a receipt for every completed payment. | **Given** a COMPLETED payment<br>**When** the student opens the receipt<br>**Then** it shows the receipt number, invoice number, registration reference, amount in ETB, payment time in UTC and as an Ethiopian-calendar date, and only the last 4 characters of the wallet reference; the same request by another student is refused with 403 or 404. | M |
| FR-19 | Student | The system shall let a student list their own invoices and payments, newest first. | **Given** a student with three invoices<br>**When** the student lists them with a page size of 2<br>**Then** the first page holds the two newest, the second page holds the third, and nothing belonging to another student appears. | S |
| FR-20 | Administrator | The system shall give an administrator a payment reconciliation report for a chosen period. | **Given** payments in the states COMPLETED, FAILED and PENDING_VERIFICATION within a period<br>**When** the administrator requests the report for that period<br>**Then** counts and ETB totals per state are shown, and every payment that has been PENDING_VERIFICATION for over 120 seconds, or whose record disagrees with the wallet ledger, is listed by payment ID. | S |


### 6.3 Results

| ID | Actor | Requirement | Acceptance (Given, When, Then) | Pri |
|---|---|---|---|:---:|
| FR-21 | Exam officer | The system shall let an exam officer load a batch of results for an exam session and shall report every invalid row. | **Given** a batch of 1,000 rows (student reference, subject, mark) in which 10 rows have an unknown student, a mark outside 0 to 100, or a repeated subject<br>**When** the officer uploads the batch<br>**Then** 990 rows are stored as DRAFT, the 10 invalid rows are returned with row number and reason, and no DRAFT row is visible to any student. | M |
| FR-22 | Exam officer | The system shall publish a loaded batch so that all of its results become visible at the same moment. | **Given** a DRAFT batch for an exam session<br>**When** the officer publishes it<br>**Then** the batch gets publication version n; a student looking up results during publication sees either no result or the complete published set, never part of it; publishing the same version again changes nothing. | M |
| FR-23 | Student | The system shall let a student see their own published result for an exam session in which they hold a CONFIRMED registration. | **Given** published results and student A with a CONFIRMED registration<br>**When** A requests their result<br>**Then** A receives each subject with its mark, the publication version and the publication time, and no data of any other student. | M |
| FR-24 | Student | The system shall never show a student another student's result. | **Given** students A and B who both have published results<br>**When** A requests B's result by changing the identifier in the request, including when B's result is already cached<br>**Then** A gets 403 or 404 with no marks or other personal data, and the attempt is recorded as a security event with A's identity. | M |
| FR-25 | Student | The system shall not reveal results before publication, or to a student without a confirmed registration. | **Given** an exam session whose results are still DRAFT, or a student without a CONFIRMED registration<br>**When** the student requests a result<br>**Then** the answer states RESULT_NOT_PUBLISHED or NOT_REGISTERED without any marks, and the answer is the same whether or not DRAFT rows exist. | M |
| FR-26 | Student | The system shall refuse to show a result when it cannot confirm that the student is entitled to see it. | **Given** the registration information is unreachable and the last confirmation for the student is missing or older than 5 minutes<br>**When** the student requests their result<br>**Then** the answer is 503 with a retry hint and no marks; when the last confirmation is 5 minutes old or less, the result is shown normally. | S |
| FR-27 | Exam officer | The system shall let an exam officer correct a published mark with a reason and shall keep the history. | **Given** a published result<br>**When** the officer corrects a mark and enters a reason<br>**Then** a new publication version is created; the student's lookups show the corrected mark within 60 seconds (in 99% of cases); the old value, new value, reason, officer and time are kept in the audit log; and the student receives a notice. | S |
| FR-28 | Exam officer | The system shall require a stated reason, and record it, whenever staff view an individual student's result. | **Given** an exam officer<br>**When** they request a student's result without a reason code<br>**Then** the request is refused with 422; with a valid reason code the result is shown and an audit record with officer, student reference, reason and time is written; an administrator requesting the same result gets 403. | S |


### 6.4 Notifications

| ID | Actor | Requirement | Acceptance (Given, When, Then) | Pri |
|---|---|---|---|:---:|
| FR-29 | System | The system shall send each registered student one notice when their results are published. | **Given** publication version n of session E and 10,000 CONFIRMED registrations that have a phone number on record<br>**When** publication completes (even if the publication message is delivered twice)<br>**Then** exactly one notice per student per version is created, and each notice contains a link or reference but no marks, name or full student reference. | M |
| FR-30 | System | The system shall tell a student when a payment has completed or failed. | **Given** a payment that completes or fails<br>**When** its outcome is recorded<br>**Then** the student receives one notice within 60 seconds (in 95% of cases) with the receipt number or a failure message, and without any wallet details. | S |
| FR-31 | System | The system shall keep notices that cannot be delivered, retry them, and deliver them once the channel recovers. | **Given** the SMS simulator is down while 1,000 notices become due<br>**When** it is restored, either within the retry period or after all 3 attempts (made after about 10 s, 60 s and 300 s) have failed<br>**Then** notices queued during an outage shorter than the retry period are delivered exactly once after recovery; notices still undelivered after 3 attempts are moved to the failed list; none is lost or sent twice. | M |
| FR-32 | Administrator | The system shall let an administrator see failed notices and replay them. | **Given** 20 notices in the failed list and the SMS simulator working again<br>**When** the administrator replays all of them<br>**Then** each is delivered exactly once, delivered notices leave the failed list, and replaying a notice that was already delivered sends nothing. | S |
| FR-33 | Student | The system shall send notices in the student's preferred language, English or Amharic. | **Given** a student whose preferred language is Amharic<br>**When** a notice is created for that student<br>**Then** it is produced from the Amharic template, and the Amharic text is stored and delivered without corrupted characters. | C |


### 6.5 Cross-cutting: access, audit and test data

| ID | Actor | Requirement | Acceptance (Given, When, Then) | Pri |
|---|---|---|---|:---:|
| FR-34 | All users | The system shall allow each operation only to the roles listed in the permission matrix (section 3.2). | **Given** the permission matrix in section 3.2<br>**When** each operation is called with a token of each role, and with no token<br>**Then** allowed roles get the normal result, other roles get 403, a missing or invalid token gets 401, and no refused response contains data. | M |
| FR-35 | Administrator | The system shall record every write operation in an audit log that administrators can search and nobody can edit. | **Given** a registration, a payment, a result load, a publication and a correction have been made<br>**When** the administrator searches the audit log by entity, actor and time window<br>**Then** five records are found, each with actor, role, action, entity, outcome, UTC time and correlation ID, in pages of at most 50, and no operation exists to change or delete a record. | M |
| FR-36 | Developer or tester | The system shall provide a repeatable way to generate synthetic test data. | **Given** empty databases and a seed value S<br>**When** the generator is run for 100,000 students<br>**Then** students, wallets, registrations and result rows are created with synthetic values only, and running it again with S produces an identical data set (same checksum). | M |


## 7. Non-functional requirements

Every requirement below names a number, a measurement method and the experiment, test or gate that checks it. The thresholds are initial targets; the first E1 run on the lab hardware will show which need adjusting.

> **Run rules for every performance requirement** (manual 15.2 to 15.4): write a numeric hypothesis in F-06 before the run; change one variable at a time; run the load generator on a different machine; exclude a 1-minute warm-up; keep at least 5 minutes of steady state; repeat at least 3 times; report the median of the per-run p95 values with the min-max range; commit the raw k6 output, scripts, hardware, container limits, data volume and commit hash.


### 7.1 Performance

| ID | Quality | Requirement | How it is measured | Checked by | Pri |
|---|---|---|---|---|:---:|
| NFR-01 | Performance | Own-result lookup: p95 latency is at most 500 ms at 250 concurrent users, with a cache hit ratio of at least 90%. | k6 through the gateway, load profile LP-1. 1-minute warm-up excluded, 5-minute steady state, at least 3 runs; report the median of the per-run p95 values and the min-max range. Hit ratio read from the cache metrics. | E1 | M |
| NFR-02 | Performance | Own-result lookup without cache benefit: p95 is at most 1,000 ms and the error rate below 1% at 100 concurrent users. | k6, LP-1b, cache emptied before each run; same run rules as NFR-01. | E1 | S |
| NFR-03 | Performance | The knee point of own-result lookup is not reached below 250 users. | E1 load ladder at 10, 50, 100 and 250 users (500 optional). Knee point = lowest load where p95 exceeds 1 s or the error rate exceeds 1%. | E1 | S |
| NFR-04 | Performance | Registration: p95 latency is at most 800 ms and the error rate below 1% at 100 concurrent users. | k6, LP-2, run rules as NFR-01; measured on the registration operation only. | E1 | M |
| NFR-05 | Performance | Payment request (answer of accepted, completed or pending): p95 is at most 800 ms at 100 concurrent users while the wallet simulator replies in 100 to 200 ms. | k6, LP-2, payment requests only; simulator latency set in its configuration. | E1 | M |
| NFR-06 | Performance | Notification fan-out: 10,000 result notices reach the SMS simulator within 60 s of publication, and own-result lookup p95 stays at most 800 ms at 100 users during the fan-out. | k6, LP-3. Time from publish confirmation to the last delivery timestamp in the simulator; lookup p95 measured over the same interval. Based on the manual's A4 fan-out example; recalibrate after the first E1 run. | E3 | S |
| NFR-07 | Performance | Publishing a batch of 100,000 result rows completes within 60 s, and the results become visible all at once. | Timed integration test from the publish request to status PUBLISHED; a concurrent reader polls and must never see a partial set. | Test | S |


### 7.2 Scalability

| ID | Quality | Requirement | How it is measured | Checked by | Pri |
|---|---|---|---|---|:---:|
| NFR-08 | Scalability | Scaling efficiency of the busiest service (expected: Results) is at least 0.5 at 3 replicas, or the shortfall is explained by a measured bottleneck. | Throughput at 1, 2 and 3 replicas under LP-1. Efficiency = throughput(3) divided by (3 x throughput(1)). CPU, memory and connection-pool graphs as evidence. | E2 | M |


### 7.3 Dependability

| ID | Quality | Requirement | How it is measured | Checked by | Pri |
|---|---|---|---|---|:---:|
| NFR-09 | Dependability | With 3 replicas of the Results service and 100 users on the LP-1 mix for 5 minutes, stopping one replica leaves at least 99% successful requests over the run, and traffic is rerouted within 10 s. | k6 plus a script that stops one container at minute 2. Success rate from k6; reroute time from gateway logs. | E5 | M |
| NFR-10 | Dependability | Every service answers /health and /ready; /ready reports not-ready within 10 s of its database being stopped and ready again within 30 s of the database restarting. | Polling script at 1-second intervals during a database stop and start; timestamps compared. | E5 | M |
| NFR-11 | Dependability | With 2,000 ms of latency injected into the fee-quote dependency, the registration p95 with the circuit breaker on is at most half of the p95 with it off, and the breaker opens within 10 s (engineering hypothesis, to be tested). | Toxiproxy latency of exactly 2,000 ms; k6 at 50 users; compare p95, error rate and time to open between breaker-off and breaker-on runs. | E4 | M |
| NFR-12 | Dependability | With the message broker stopped for 60 s while 50 users register and pay, no registration, payment or event is lost, and every pending event is delivered within 120 s of the broker restarting. | Stop and start script; compare database rows with processed events before and after (lost = 0); delivery time from outbox timestamps. | E5 | M |
| NFR-13 | Dependability | After an abrupt stop (kill -9) of any single service instance during LP-2, no committed registration or payment is lost. | For each of the three services: kill during the run; compare committed rows with the requests the client saw acknowledged (lost = 0). | E5 | M |
| NFR-14 | Dependability | While the SMS simulator is down, registrations, payments and result lookups keep an error rate below 1%. | k6 with the LP-1 and LP-2 mixes at 50 users with the SMS simulator stopped. | E5 | S |


### 7.4 Consistency of effects

| ID | Quality | Requirement | How it is measured | Checked by | Pri |
|---|---|---|---|---|:---:|
| NFR-15 | Consistency | 200 duplicate payment requests with one Idempotency-Key produce exactly 1 debit, 1 receipt and 1 completed-payment effect. | Script sends 200 concurrent requests with the same key; count ledger entries, receipts and published events. | E6 | M |
| NFR-16 | Consistency | 200 duplicate registration requests with one Idempotency-Key produce exactly 1 registration and 1 invoice. | Same script style as NFR-15; count registrations and invoices. | E6 | M |
| NFR-17 | Consistency | Delivering the same event (same event ID) 5 times changes state exactly once in every consuming service: 0 duplicate invoices, confirmations or notices. | Test harness re-publishes each event type twice; count duplicate invoices, confirmations and notices (must be 0). | E5 | M |
| NFR-18 | Consistency | No event is published for a rolled-back transaction: 0 events reach the broker in a test that forces 100 rollbacks. | Integration test forces 100 rollbacks after the business change; count events seen on the broker (must be 0). | Test | M |
| NFR-19 | Consistency | A wallet balance never goes below zero: 200 concurrent payments of different invoices against one wallet that covers only 10 of them give exactly 10 successes. | Concurrency test with distinct keys; check the final balance and the number of successes. | Test | S |
| NFR-20 | Consistency | A corrected result is shown to students within 60 s of the correction in at least 99% of 100 trials. | Script corrects a mark, then polls the lookup every second; record the time to the first corrected answer. | Test | S |


### 7.5 Security and privacy

| ID | Quality | Requirement | How it is measured | Checked by | Pri |
|---|---|---|---|---|:---:|
| NFR-21 | Security | All eight security tests S1 to S8 of manual section 15.5 pass, each with request, response and log evidence. | Run S1 to S8 exactly as listed in the manual; archive the outputs in the evidence folder. | E7 | M |
| NFR-22 | Security | For 100% of the (operation, role) pairs in the permission matrix, a role that is not allowed gets 403 and no data; a missing or invalid token gets 401. | Automated test generated from the matrix: every operation with every role and with no token; expect the stated codes. | E7 | M |
| NFR-23 | Security | No student can read another student's result: 0 successful reads in 1,000 randomised attempts, including attempts that would hit the cache. | Script signs in as random students and requests other students' references, half of them after the target was cached; count successes. | E7 | M |
| NFR-24 | Security | Per-user rate limit: from the 11th request within 10 s by one user to result lookup or payment, the answer is 429, while another user's requests still succeed in the same period. | S6 script (50 requests in 10 s) with a second user running in parallel. | E7 | M |
| NFR-25 | Security | 100% of write operations appear in the audit log with actor, role, time, entity and correlation ID. | Perform 100 mixed writes; match each to an audit record by correlation ID. | Inspection | M |
| NFR-26 | Security | Access tokens expire within 15 minutes; an expired token gets 401 and causes no call to another service. | S1 test plus a check of the token lifetime setting and the service logs. | E7 | S |
| NFR-27 | Privacy | 0 confidential fields (marks, names, phone numbers, wallet references, balances) appear in any event payload or notice text, across 100% of event types and message templates. | Automated check in CI: every event schema and message template is validated against the confidential-field list in section 10.2; plus 50 delivered notices read by hand. | CI | M |
| NFR-28 | Privacy | 100% of stored fields are listed in the data classification table (section 10.2) as public, internal or confidential. | Compare database column lists with the table before G4. | Inspection | S |


### 7.6 Resource sharing, transparency and openness

| ID | Quality | Requirement | How it is measured | Checked by | Pri |
|---|---|---|---|---|:---:|
| NFR-29 | Resource sharing | Queue depth, consumer lag and the failed-message count are visible on a dashboard during E1, and an alert fires when the failed-message count stays above 0 for 1 minute. | Dashboard screenshot during LP-1 and LP-3; inject a poison message and time the alert. | E1 | M |
| NFR-30 | Resource sharing | The shared cache is split into one namespace per service with a memory quota; filling one namespace to its quota evicts 0 keys of the other namespaces. | Fill namespace A to its quota while reading keys of namespace B; compare eviction counters. | Test | M |
| NFR-31 | Transparency | At least 3 of the 6 transparency types (access, location, relocation, replication, failure, concurrency) are demonstrated by a repeatable script, and the types not provided are stated. | Scripted demonstration with logs, for example location (one public URL), replication (3 replicas) and failure (stop a replica). | Demo | M |
| NFR-32 | Openness | 100% of public endpoints are described in OpenAPI 3 files that lint with 0 errors; every event type has a documented schema; a client generated from the specification calls 2 endpoints successfully. | OpenAPI linter in CI; schema folder check; log of the generated-client run. | CI | M |


### 7.7 Observability and maintainability

| ID | Quality | Requirement | How it is measured | Checked by | Pri |
|---|---|---|---|---|:---:|
| NFR-33 | Observability | Dashboards show latency (p50, p95, p99), traffic, errors and saturation for the gateway and each of the three services; at least one alert fires within 2 minutes of an injected fault; the runbook covers at least 3 failures with detection and recovery steps. | Inspect the dashboards; inject a 5% error rate for 1 minute and time the alert; review the runbook. | Inspection, E5 | M |
| NFR-34 | Observability | For 50 sampled requests, the same correlation ID appears in the gateway log and in the logs of every service and event consumer involved (100%). | Script samples 50 requests across registration, payment and publication; search the logs by ID. | Inspection | M |
| NFR-35 | Build and run | A clean clone starts all components with one command and the smoke test passes within 10 minutes; a team member who did not write the README reproduces the start-up. | Stopwatch on a clean machine or VM, with an observer's notes. | Gate G2 | M |
| NFR-36 | Build and run | Each service builds in CI in at most 10 minutes; unit-test coverage is at least 40% per service at G3 and 60% at G6; lint and OpenAPI lint report 0 errors; the secret scan reports 0 findings. | CI pipeline report and coverage tool output. | CI | M |


### 7.8 Localisation, usability and capacity

| ID | Quality | Requirement | How it is measured | Checked by | Pri |
|---|---|---|---|---|:---:|
| NFR-37 | Localisation | All timestamps are stored and exchanged in UTC (ISO 8601); the Ethiopian-calendar conversion used for display passes at least 20 reference date pairs, including the 13th month (Pagume) in leap and non-leap years; events are ordered by sequence, never by displayed time. | Unit tests against a reference table agreed with an independent source; an ordering test with out-of-order timestamps. | Test | M |
| NFR-38 | Localisation | At least 20 Amharic test strings pass unchanged through the API, the database and the notice templates. | Round-trip test comparing the bytes before and after. | Test | C |
| NFR-39 | Usability | The own-result response is at most 5 KB, and the portal's first page load transfers at most 300 KB (compressed). | k6 response-size check; browser developer tools or Lighthouse for the page load. | Test | S |
| NFR-40 | Usability | In a test with 5 first-time volunteers, at least 4 complete registration and fee payment unaided within 5 minutes. | Observed session with a stopwatch; record successes and sticking points. | Demo | C |
| NFR-41 | Capacity | Every performance and consistency requirement above holds with at least 100,000 synthetic students and 600,000 result rows loaded. | Seed the data with FR-36 before each experiment and record the data volume with each run. | E1, E2, E6 | M |


## 8. Peak scenarios and load profiles

The peak scenario for this project is results day: many students look up the same kind of data in the same hours, while registration and payment continue. The profiles below turn it into numbers the experiments can use. All figures are engineering assumptions (ASM-07).

| ID | Name and purpose | Users and duration | Request mix | Pass criteria |
|---|---|---|---|---|
| LP-1 | **Results day, warm.**<br>Peak read load right after publication. | 250 users. 1-minute ramp-up (excluded), 5-minute steady state, at least 3 runs. Each user thinks 1 to 3 s between requests. | 85% own-result lookup (90% of lookups repeat a result the same user already viewed, because students refresh), 10% own registration list, 5% invoice or receipt view. | NFR-01, NFR-03, NFR-08, NFR-09, NFR-24, NFR-29 |
| LP-1b | **Results day, cold.**<br>Worst case with no cache benefit. | 100 users, same run rules. Cache emptied before each run. | Each user looks up a different student's result once, with no refresh. | NFR-02 |
| LP-2 | **Registration window.**<br>Write-heavy peak with payments. | 100 users, same run rules. Wallet simulator replies in 100 to 200 ms. | 35% new registration (each with its own Idempotency-Key; 2% deliberately repeat an earlier key), 25% payment of an own unpaid invoice, 25% invoice or receipt view, 15% registration list. | NFR-04, NFR-05, NFR-12, NFR-13, NFR-14 |
| LP-3 | **Publication fan-out.**<br>Notices while students keep reading. | 100 users on the LP-1 mix. At minute 2 an exam officer publishes a batch for 10,000 confirmed registrations. | LP-1 mix plus one publish operation and the resulting 10,000 notices. | NFR-06, NFR-29 |
| LP-4 | **Duplicate storm.**<br>Repeated requests and repeated events. | A single burst: 200 identical payment requests (same key), then 200 identical registration requests, sent concurrently. Every event type is also delivered twice by the test harness. | Duplicates only. | NFR-15, NFR-16, NFR-17 |


## 9. Behaviour during partitions

When part of the system cannot reach another part, each service must choose between staying correct (consistency-first) and staying available (availability-first). The choices below are requirements on behaviour; the design that delivers them comes later.

| Service (provisional) | Choice | Why | What the user sees during the fault | Checked by |
|---|---|---|---|---|
| Registration | Consistency-first | A wrong or duplicated registration, or a false CONFIRMED, affects exam eligibility and money. | If the fee cannot be determined, a retryable 503 and no registration (FR-05). If the broker is down, registrations still commit and their events follow later (NFR-12). | FR-05, NFR-12 |
| Fees: payments | Consistency-first | Money must never be taken twice or lost. A guess would be worse than a wait. | An unknown outcome is shown as PENDING_VERIFICATION and settled by reconciliation (FR-17). Retries never create a second debit (FR-16). | FR-16, FR-17, NFR-15 |
| Fees: notices | Availability-first | A late notice is harmless; refusing registrations because SMS is down is not acceptable. | Registrations, payments and lookups carry on. Notices wait, retry and are replayed (FR-31, FR-32). | FR-31, NFR-14 |
| Results: reading published results | Availability-first | Published results change rarely. Serving a slightly old value is better than serving nothing on results day. | Lookups keep working from replicas and cache. A correction is visible within 60 s (FR-27, NFR-20). | NFR-09, NFR-20 |
| Results: deciding who may read | Consistency-first (fail closed) | Showing marks to the wrong person cannot be undone. | If entitlement cannot be confirmed within 5 minutes, a 503 with a retry hint and no marks (FR-26). | FR-26 |


## 10. Data requirements


### 10.1 Main entities

This is the logical content the system must hold. Table design, keys and ownership are architecture decisions and are not fixed here.

| Entity | Main attributes | Provisional owner |
|---|---|---|
| Student | studentRef, full name, phone number, school code, preferred language | Registration |
| Exam session | session ID, name, year, registration opening and closing times, fee (ETB) | Registration |
| Registration | registration reference, studentRef, session, status (PENDING_PAYMENT, CONFIRMED, CANCELLED, EXPIRED), submitter, confirmation number | Registration |
| Invoice | invoice number, registration reference, amount (ETB), status (UNPAID, PAID, VOID) | Fees-and-Notification |
| Wallet (simulated) | wallet reference, balance, ledger entries | Fees-and-Notification |
| Payment and receipt | payment ID, invoice, status (COMPLETED, FAILED, PENDING_VERIFICATION), reason, Idempotency-Key, receipt number, payment time (UTC) | Fees-and-Notification |
| Result | studentRef, session, subject, mark, status (DRAFT, PUBLISHED), publication version, publication time | Results |
| Notice | notice ID, studentRef, type, language, status, attempt count, delivery time | Fees-and-Notification |
| Audit record | actor, role, action, entity, outcome, UTC time, correlation ID | Every service |


### 10.2 Data classification

Classes: **public** may be shown to anyone; **internal** is shown only to signed-in users who need it; **confidential** is personal or sensitive and must not appear in events or notices (NFR-27).

| Field | Entity | Class | In events | In notices | Rule |
|---|---|---|:---:|:---:|---|
| studentRef | Student | Internal | Yes | No | Opaque and system-generated. |
| Full name | Student | Confidential | No | No | Shown only to the student. |
| Phone number | Student | Confidential | No | No | Used only to address a notice, never written into its text. |
| School code | Student | Internal | Yes | No | Needed for registrar scoping. |
| Preferred language | Student | Internal | Yes | No | Selects the notice template. |
| Session name, year, window, fee | Exam session | Public | Yes | Name only | No personal data. |
| Registration reference and status | Registration | Internal | Yes | Yes | Reference and status only. |
| Invoice number | Invoice | Internal | Yes | Yes | Number only; amount stays out of notices. |
| Amount (ETB) | Invoice, payment | Internal | Yes | No | Shown to the owner and on the receipt. |
| Wallet reference | Wallet | Confidential | No | No | Receipts show the last 4 characters only. |
| Wallet balance | Wallet | Confidential | No | No | Never leaves the payment component. |
| Payment status and reason code | Payment | Internal | Yes | Status only | Reason codes are shown in the portal, not in notices. |
| Receipt number | Receipt | Internal | Yes | Yes | May appear in a payment notice. |
| Subject and mark | Result | Confidential | No | No | Shown only to the owner and, with a reason, to exam officers. |
| Publication version and time | Result | Internal | Yes | Link only | A notice carries a link, not the numbers. |
| Correction reason | Audit record | Confidential | No | No | Visible to exam officers and in the audit log. |
| Notice status and attempts | Notice | Internal | Yes | No | Visible to administrators. |
| Audit fields (actor, role, action, correlation ID) | Audit record | Internal | No | No | Read by administrators; never edited. |


## 11. Operations used in measurements

The measurements in section 7 need named operations. The paths below are provisional; the real contract is fixed in the OpenAPI files (gate G3) and these names are then updated.

| ID | Operation | Provisional path | Used by |
|---|---|---|---|
| OP-01 | Own-result lookup (student) | GET /api/v1/results/me?examId={sessionId} | FR-23, NFR-01 to NFR-03, LP-1 |
| OP-02 | Result lookup with reason (exam officer) | GET /api/v1/results/{examId}/{studentRef} | FR-28 |
| OP-03 | Register | POST /api/v1/registrations | FR-03, FR-06, NFR-04, LP-2 |
| OP-04 | Own registrations | GET /api/v1/students/{id}/registrations | FR-07, LP-1 |
| OP-05 | Pay an invoice | POST /api/v1/fees/payments | FR-14 to FR-17, NFR-05 |
| OP-06 | Invoice and receipt | GET /api/v1/fees/invoices/{id}, GET /api/v1/receipts/{id} | FR-13, FR-18 |
| OP-07 | Load a results batch | POST /api/v1/results/batches | FR-21 |
| OP-08 | Publish results | POST /api/v1/results/publish | FR-22, NFR-07, LP-3 |
| OP-09 | Search the audit log | GET /api/v1/audit-records | FR-35 |


## 12. Traceability


### 12.1 Functional requirements

| FR | Service (provisional) | Use case | Challenge | Checked by |
|---|---|---|---|---|
| FR-01 | Registration | UC-01 | C6 | API test |
| FR-02 | Registration | UC-02 | C6 | API test (controlled clock) |
| FR-03 | Registration | UC-02 | C2, C9 | API test, E1 |
| FR-04 | Registration | UC-02, UC-03 | C9 | API test, E6 |
| FR-05 | Registration | UC-02 | C1 | Fault test (E4, E5) |
| FR-06 | Registration | UC-03 | C10 | API test |
| FR-07 | Registration | UC-02 | C10, C11 | API test |
| FR-08 | Registration | UC-03 | C10 | API test |
| FR-09 | Registration | UC-05 | C9 | API test |
| FR-10 | Registration | UC-04 | C9 | Integration test, E5 (duplicate message) |
| FR-11 | Registration | UC-04 | C1 | API test |
| FR-12 | Registration | UC-05 | C6 | Integration test |
| FR-13 | Fees-and-Notification | UC-02 | C9 | Integration test, E5 (duplicate message) |
| FR-14 | Fees-and-Notification | UC-04 | C9 | API test |
| FR-15 | Fees-and-Notification | UC-04 | - | API test |
| FR-16 | Fees-and-Notification | UC-04 | C9 | E6 |
| FR-17 | Fees-and-Notification | UC-04 | C9, C1 | Fault test (E5 slow dependency) |
| FR-18 | Fees-and-Notification | UC-04 | C6, C11 | API test |
| FR-19 | Fees-and-Notification | UC-04 | - | API test |
| FR-20 | Fees-and-Notification | UC-10 | C9 | API test |
| FR-21 | Results | UC-06 | C11 | API test |
| FR-22 | Results | UC-06 | C2 | Integration test |
| FR-23 | Results | UC-07 | C2, C10 | API test, E1, E2 |
| FR-24 | Results | UC-07 | C10, C11 | E7 (S4 and extension) |
| FR-25 | Results | UC-07 | C11 | API test |
| FR-26 | Results | UC-07 | C1, C10 | Fault test (E5) |
| FR-27 | Results | UC-08 | C10 | API test |
| FR-28 | Results | UC-08 | C10, C11 | API test |
| FR-29 | Fees-and-Notification | UC-09 | C8, C11 | E3, integration test |
| FR-30 | Fees-and-Notification | UC-09 | C8, C11 | Integration test |
| FR-31 | Fees-and-Notification | UC-09 | C8, C1 | Fault test (E5) |
| FR-32 | Fees-and-Notification | UC-10 | C8 | API test |
| FR-33 | Fees-and-Notification | UC-09 | - | API test |
| FR-34 | All services | all | C10 | E7, matrix test |
| FR-35 | All services | UC-11 | C10 | Inspection, API test |
| FR-36 | All services | UC-12 | - | Script test |


### 12.2 Challenge coverage

| Challenge | Meaning | Functional requirements | Non-functional requirements |
|---|---|---|---|
| C1 | Intermittent power and connectivity | FR-05, FR-11, FR-17, FR-26, FR-31 | NFR-09, NFR-10, NFR-11, NFR-12, NFR-13 |
| C2 | Peak demand events | FR-03, FR-22, FR-23 | NFR-01, NFR-02, NFR-03, NFR-04, NFR-06, NFR-07, NFR-08, NFR-20, NFR-24, NFR-29, NFR-30, NFR-39, NFR-41 |
| C6 | Ethiopian calendar and time conventions | FR-01, FR-02, FR-12, FR-18 | NFR-37 |
| C8 | Feature phones, SMS and USSD | FR-29, FR-30, FR-31, FR-32 | NFR-06, NFR-14 |
| C9 | Duplicate and uncertain payments | FR-03, FR-04, FR-09, FR-10, FR-13, FR-14, FR-16, FR-17, FR-20 | NFR-05, NFR-13, NFR-15, NFR-16, NFR-17, NFR-18, NFR-19 |
| C10 | Fraud, account takeover and insider misuse | FR-06, FR-07, FR-08, FR-23, FR-24, FR-26, FR-27, FR-28, FR-34, FR-35 | NFR-21, NFR-22, NFR-23, NFR-24, NFR-25, NFR-26 |
| C11 | Data protection and sovereignty | FR-07, FR-18, FR-21, FR-24, FR-25, FR-28, FR-29, FR-30 | NFR-27, NFR-28 |


### 12.3 Experiment and test coverage

| Experiment or check | Non-functional requirements |
|---|---|
| E1 Baseline load ladder | NFR-01, NFR-02, NFR-03, NFR-04, NFR-05, NFR-29, NFR-41 |
| E2 Horizontal scaling | NFR-08, NFR-41 |
| E3 Synchronous or asynchronous work | NFR-06 |
| E4 Circuit breaker on or off | NFR-11 |
| E5 Fault injection | NFR-09, NFR-10, NFR-12, NFR-13, NFR-14, NFR-17, NFR-33 |
| E6 Idempotency under duplicates | NFR-15, NFR-16, NFR-41 |
| E7 Security tests S1 to S8 | NFR-21, NFR-22, NFR-23, NFR-24, NFR-26 |
| Automated or scripted test | NFR-07, NFR-18, NFR-19, NFR-20, NFR-30, NFR-37, NFR-38, NFR-39 |
| Continuous integration check | NFR-27, NFR-32, NFR-36 |
| Inspection of evidence | NFR-25, NFR-28, NFR-33, NFR-34 |
| Demonstration | NFR-31, NFR-40 |
| Gate G2 smoke test | NFR-35 |


## 13. Open questions and next steps


### 13.1 Open questions

| ID | Question | Assumed until answered |
|---|---|---|
| OQ-01 | The team's first proposal let students look up results by student ID. Is signed-in access acceptable, given that the manual requires JWT and roles? | Signed-in access only (FR-23, FR-34). |
| OQ-02 | Are the school registrar functions needed (FR-06, FR-08, FR-09), or may the role be dropped? | Kept as Should. |
| OQ-03 | Should results show only marks per subject? | Marks only (ASM-05). |
| OQ-04 | Is it acceptable that a paid registration cannot be cancelled or refunded? | Yes (ASM-08). |
| OQ-05 | Phone numbers must not travel in events (NFR-27). How the notification component gets the number is an architecture decision. | Decided in the ADRs. |
| OQ-06 | Are the initial thresholds, especially NFR-03 (knee point at 250 users) and NFR-06 (60 s fan-out), realistic for the lab hardware? | Kept; revisit after the first E1 run. |
| OQ-07 | The manual's SRS date (30 Oct) and gate G1 (6 Nov) have passed. What does the instructor expect by G3 on Fri 4 Dec? | This draft is the SRS baseline. |


### 13.2 Next steps

- **Review.** Each role owner reads their part and sends changes before G3 (Fri 4 Dec): Architect, sections 5, 9, 11 and 12; Backend Leads, section 6; DevOps lead, sections 7.2, 7.3, 7.7 and 8; Security/QA lead, sections 3.2, 7.5 and 10.2; Documentation lead, sections 1, 2, 4 and 13 and the final layout.
- **Architecture design (next).** Sections 8 (load profiles), 9 (partition choices), 10 (data) and 11 (operations) are the inputs for the C4 diagrams, the ADRs, the OpenAPI files and the event schemas.
- **Calibrate.** After the first E1 run, adjust any threshold that the lab hardware cannot reach and record the change in the change log.
- **Commit.** Put the final text in the repository as docs/srs/SRS.md.
