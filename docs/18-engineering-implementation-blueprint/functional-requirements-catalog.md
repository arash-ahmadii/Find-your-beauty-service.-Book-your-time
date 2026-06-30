# Functional Requirements Catalog — Engineering Implementation Blueprint

**Status:** `DECIDED` (catalog format)  
**ID Prefix:** `FR-ENG-`  
**Domain:** `18-engineering-implementation-blueprint`

---

## FR-ENG-001 — Modular Monolith Ownership

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Modular Monolith  
**Primary Actor:** System  
**Supporting Actors:** Engineering  
**Scope:** Core Backend

### Requirement
The system must implement marketplace business rules in one Core Backend modular monolith codebase with explicit module boundaries.

### Engineering Purpose
Single source of truth for domain logic.

### Preconditions
Repository structure defined.

### Trigger
Feature implementation.

### Expected Outcome
No duplicated domain logic across services.

### Rules and Constraints
No default microservices.

### Data, Security, Consistency and Audit Implications
Module map MOD-ENG-001–018 governs ownership.

### Related Scenarios
SCN-ENG-001

### Source References
Domain 18 confirmed decisions

---

## FR-ENG-002 — Separate API and Worker Process

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Runtime split  
**Primary Actor:** System  
**Supporting Actors:** DevOps  
**Scope:** Core Backend runtime

### Requirement
The system must run API and Worker as separate operational processes sharing domain code.

### Engineering Purpose
Isolation of sync vs async workloads.

### Preconditions
Deployment topology defined.

### Trigger
Process start.

### Expected Outcome
API handles REST; Worker handles outbox and jobs.

### Rules and Constraints
Worker not exposed as public REST.

### Data, Security, Consistency and Audit Implications
Separate scaling and failure domains.

### Related Scenarios
SCN-ENG-010; SCN-ENG-011

### Source References
Domain 18

---

## FR-ENG-003 — PostgreSQL Source of Truth

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Persistence  
**Primary Actor:** System  
**Supporting Actors:** Engineering  
**Scope:** Data layer

### Requirement
PostgreSQL must be the authoritative source of truth for marketplace operational data.

### Engineering Purpose
Consistency and auditability.

### Preconditions
Database available.

### Trigger
Any state change.

### Expected Outcome
Committed state in PostgreSQL.

### Rules and Constraints
No client direct access.

### Data, Security, Consistency and Audit Implications
All modules persist via PG.

### Related Scenarios
SCN-ENG-001; SCN-ENG-034

### Source References
Domain 18

---

## FR-ENG-004 — Redis Non-Authoritative Role

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Redis  
**Primary Actor:** System  
**Supporting Actors:** Engineering  
**Scope:** Cache and coordination

### Requirement
Redis must not be the final source of truth for bookings, payments, roles, moderation outcomes or audit history.

### Engineering Purpose
Prevent split-brain.

### Preconditions
Redis available.

### Trigger
Cache or lock use.

### Expected Outcome
Recovery from PG on Redis loss.

### Rules and Constraints
Booking truth always from PG.

### Data, Security, Consistency and Audit Implications
Locks are optimisation only.

### Related Scenarios
SCN-ENG-034

### Source References
Domain 18

---

## FR-ENG-005 — No Direct Client Database Access

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Client boundary  
**Primary Actor:** Customer; Provider; Internal  
**Supporting Actors:** System  
**Scope:** All clients

### Requirement
Customer App, Provider App and Platform Operations Module must access marketplace data only through authorised Core Backend APIs.

### Engineering Purpose
Security and rule centralisation.

### Preconditions
Client configured with API base URL only.

### Trigger
Data access need.

### Expected Outcome
No PG/Redis/queue/storage direct access.

### Rules and Constraints
Host preserved as API client.

### Data, Security, Consistency and Audit Implications
Network and credential isolation.

### Related Scenarios
SCN-ENG-001; SCN-ENG-003; SCN-ENG-004

### Source References
Domain 14; Domain 17

---

## FR-ENG-006 — No Next.js Duplicate Marketplace Logic

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Host boundary  
**Primary Actor:** System  
**Supporting Actors:** Internal  
**Scope:** Host Application

### Requirement
Existing Next.js Host Application must not duplicate booking, payment, permission, verification, moderation or finance decision logic.

### Engineering Purpose
Preserve single rule owner.

### Preconditions
Ops module integrated.

### Trigger
Internal action.

### Expected Outcome
API-mediated decisions only.

### Rules and Constraints
Module is API client.

### Data, Security, Consistency and Audit Implications
No marketplace ORM in Host.

### Related Scenarios
SCN-ENG-003; SCN-ENG-004

### Source References
Domain 14

---

## FR-ENG-007 — REST Versioning

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** API  
**Primary Actor:** System  
**Supporting Actors:** All clients  
**Scope:** Public API

### Requirement
Marketplace APIs must use REST conventions with version-one namespace /v1/.

### Engineering Purpose
Stable client contracts.

### Preconditions
API gateway or router.

### Trigger
Client request.

### Expected Outcome
Versioned routes.

### Rules and Constraints
Breaking changes require governance.

### Data, Security, Consistency and Audit Implications
Deprecation policy OQ-ENG-006.

### Related Scenarios
SCN-ENG-026

### Source References
Domain 18

---

## FR-ENG-008 — OpenAPI Contract Governance

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** OpenAPI  
**Primary Actor:** System  
**Supporting Actors:** All clients  
**Scope:** API contract

### Requirement
OpenAPI must be the shared contract source for Core Backend and all clients without exposing internal schema.

### Engineering Purpose
Contract-first integration.

### Preconditions
OpenAPI spec maintained in implementation phase.

### Trigger
API change.

### Expected Outcome
Contract review gate.

### Rules and Constraints
No OpenAPI files in this doc pass.

### Data, Security, Consistency and Audit Implications
Compatibility gate OQ-ENG-021.

### Related Scenarios
SCN-ENG-026

### Source References
Domain 18

---

## FR-ENG-009 — Consistent Error Contract

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Errors  
**Primary Actor:** System  
**Supporting Actors:** All clients  
**Scope:** API

### Requirement
API must return consistent error structure with stable codes, safe messages, correlation reference and retry/conflict direction.

### Engineering Purpose
Client recovery and support.

### Preconditions
Request received.

### Trigger
Error condition.

### Expected Outcome
Standard error body.

### Rules and Constraints
No internal detail leak.

### Data, Security, Consistency and Audit Implications
Error catalog OQ-ENG-004.

### Related Scenarios
SCN-ENG-025

### Source References
api-contract-conventions doc

---

## FR-ENG-010 — Actor Context Propagation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Auth context  
**Primary Actor:** System  
**Supporting Actors:** All clients  
**Scope:** API

### Requirement
Backend must receive and validate actor context including account, actor type, roles and scopes.

### Engineering Purpose
Authorisation foundation.

### Preconditions
Authenticated request.

### Trigger
API command or query.

### Expected Outcome
Populated actor context for domain layer.

### Rules and Constraints
Mechanism OQ-ENG-001.

### Data, Security, Consistency and Audit Implications
Context in audit records.

### Related Scenarios
SCN-ENG-002; SCN-ENG-018

### Source References
Domain 07

---

## FR-ENG-011 — Backend Authorisation Enforcement

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** AuthZ  
**Primary Actor:** System  
**Supporting Actors:** Engineering  
**Scope:** All API operations

### Requirement
Authorisation must be enforced inside Core Backend; UI visibility is not permission.

### Engineering Purpose
Prevent privilege escalation.

### Preconditions
Actor context loaded.

### Trigger
Protected operation.

### Expected Outcome
403 on denial without data leak.

### Rules and Constraints
Per operation catalog.

### Data, Security, Consistency and Audit Implications
MOD-ENG-004 enforcement.

### Related Scenarios
SCN-ENG-004; SCN-ENG-018

### Source References
Domain 07; Domain 17

---

## FR-ENG-012 — Internal Case Scope Enforcement

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Case scope  
**Primary Actor:** Internal staff  
**Supporting Actors:** System  
**Scope:** Operations API

### Requirement
Sensitive internal operations must require valid Case assignment or workflow context where policy mandates.

### Engineering Purpose
Least privilege for evidence.

### Preconditions
Internal entitlement.

### Trigger
Case operation.

### Expected Outcome
Scoped data only.

### Rules and Constraints
Break-glass per Domain 15.

### Data, Security, Consistency and Audit Implications
Audit mandatory.

### Related Scenarios
SCN-ENG-016; SCN-ENG-030

### Source References
Domain 14; Domain 15

---

## FR-ENG-013 — Idempotent Booking Creation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Idempotency  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Booking API

### Requirement
Booking creation and confirmation commands must be idempotent using client-provided request identity.

### Engineering Purpose
Prevent duplicate bookings on retry.

### Preconditions
Valid idempotency key.

### Trigger
Retry after network failure.

### Expected Outcome
Same booking outcome returned.

### Rules and Constraints
Key format OQ-ENG-005.

### Data, Security, Consistency and Audit Implications
ENT-ENG-051 records.

### Related Scenarios
SCN-ENG-005; SCN-ENG-006

### Source References
Domain 10

---

## FR-ENG-014 — Atomic Booking Confirmation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Booking transaction  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Scope:** MOD-ENG-008

### Requirement
Booking confirmation must occur in one atomic database transaction including reservation, snapshots and outbox write.

### Engineering Purpose
Consistency.

### Preconditions
Confirm request valid.

### Trigger
Customer confirms.

### Expected Outcome
All or nothing commit.

### Rules and Constraints
Rollback on any validation failure.

### Data, Security, Consistency and Audit Implications
PG transaction boundary.

### Related Scenarios
SCN-ENG-007; SCN-ENG-010

### Source References
Domain 10

---

## FR-ENG-015 — Final Availability Revalidation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Availability  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Scope:** Booking confirm

### Requirement
Availability must be revalidated immediately before reservation creation inside confirm transaction.

### Engineering Purpose
Prevent stale slot confirmation.

### Preconditions
Confirm requested.

### Trigger
Transaction start.

### Expected Outcome
Fresh validation result.

### Rules and Constraints
Indicative view not sufficient.

### Data, Security, Consistency and Audit Implications
MOD-ENG-006 + MOD-ENG-008 coordination.

### Related Scenarios
SCN-ENG-008; SCN-ENG-023

### Source References
Domain 10

---

## FR-ENG-016 — Double Booking Prevention

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Concurrency  
**Primary Actor:** System  
**Supporting Actors:** Engineering  
**Scope:** Booking

### Requirement
Backend must prevent double booking via database-authoritative conflict protection; Redis lock is not final authority.

### Engineering Purpose
Capacity integrity.

### Preconditions
Concurrent confirm attempts.

### Trigger
Overlapping slot confirm.

### Expected Outcome
At most one succeeds.

### Rules and Constraints
Strategy OQ-ENG-007.

### Data, Security, Consistency and Audit Implications
Transaction + constraints.

### Related Scenarios
SCN-ENG-007; SCN-ENG-009

### Source References
Domain 10

---

## FR-ENG-017 — Historical Booking Snapshots

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Snapshots  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Scope:** Booking

### Requirement
Booking confirmation must create immutable price, duration, policy and assignment snapshots separate from current offering values.

### Engineering Purpose
Historical accuracy.

### Preconditions
Successful confirm.

### Trigger
Commit.

### Expected Outcome
Snapshots linked to booking.

### Rules and Constraints
Snapshots not updated in place.

### Data, Security, Consistency and Audit Implications
ENT-ENG-025–027.

### Related Scenarios
SCN-ENG-021; SCN-ENG-022

### Source References
Domain 09; Domain 11

---

## FR-ENG-018 — Append-Only Audit Event

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Audit  
**Primary Actor:** System  
**Supporting Actors:** Internal  
**Scope:** MOD-ENG-016

### Requirement
Audit events for high-risk actions must be append-only with actor, scope, action, target, reason and correlation.

### Engineering Purpose
Investigation and compliance.

### Preconditions
Sensitive action attempted.

### Trigger
Action commit path.

### Expected Outcome
Audit row in same transaction where required.

### Rules and Constraints
No in-place audit edit.

### Data, Security, Consistency and Audit Implications
ENT-ENG-048.

### Related Scenarios
SCN-ENG-019; SCN-ENG-020

### Source References
Domain 15

---

## FR-ENG-019 — Transactional Outbox Creation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Outbox  
**Primary Actor:** System  
**Supporting Actors:** Worker  
**Scope:** MOD-ENG-016

### Requirement
Outbox event must be written in the same database transaction as successful business change.

### Engineering Purpose
Reliable async processing.

### Preconditions
Business transaction open.

### Trigger
State change success.

### Expected Outcome
Outbox row committed with state.

### Rules and Constraints
No outbox without commit.

### Data, Security, Consistency and Audit Implications
ENT-ENG-050.

### Related Scenarios
SCN-ENG-010; SCN-ENG-035

### Source References
Domain 18

---

## FR-ENG-020 — Idempotent Worker Consumption

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Worker  
**Primary Actor:** System  
**Supporting Actors:** Worker  
**Scope:** Worker process

### Requirement
Worker handlers must process outbox and jobs idempotently without duplicate side effects.

### Engineering Purpose
Safe retries.

### Preconditions
Outbox or job claimed.

### Trigger
Worker execute.

### Expected Outcome
At-most-once business side effect.

### Rules and Constraints
Deduplication policy OQ-ENG-009.

### Data, Security, Consistency and Audit Implications
Consumer keys.

### Related Scenarios
SCN-ENG-011; SCN-ENG-035

### Source References
Domain 18

---

## FR-ENG-021 — Background Reminder Processing

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Reminders  
**Primary Actor:** System  
**Supporting Actors:** Worker  
**Scope:** Worker

### Requirement
Appointment and routine reminders must be processed by Worker from scheduled jobs without bypassing domain rules.

### Engineering Purpose
Timely notifications.

### Preconditions
Booking or routine exists.

### Trigger
Schedule fires.

### Expected Outcome
Notification outbox or delivery orchestration.

### Rules and Constraints
Job idempotent.

### Data, Security, Consistency and Audit Implications
JOB-ENG-002; JOB-ENG-003.

### Related Scenarios
SCN-ENG-012

### Source References
Domain 12

---

## FR-ENG-022 — Public Private Media Separation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Media classes  
**Primary Actor:** System  
**Supporting Actors:** All clients  
**Scope:** MOD-ENG-015

### Requirement
Public Portfolio media and private media classes must remain logically and physically separated with distinct access policies from day one.

### Engineering Purpose
Privacy and safety.

### Preconditions
Upload requested.

### Trigger
Media register.

### Expected Outcome
Class-appropriate storage and access.

### Rules and Constraints
No public URL for private classes.

### Data, Security, Consistency and Audit Implications
Separate buckets/prefixes direction.

### Related Scenarios
SCN-ENG-013; SCN-ENG-033

### Source References
Domain 15

---

## FR-ENG-023 — Temporary Upload Authorisation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Upload  
**Primary Actor:** Customer; Provider; Internal  
**Supporting Actors:** System  
**Scope:** Media API

### Requirement
Direct-to-storage upload must use temporary backend-issued authorisation after purpose and scope validation.

### Engineering Purpose
Prevent arbitrary upload.

### Preconditions
Upload API called.

### Trigger
Grant issued.

### Expected Outcome
Time-limited upload permission.

### Rules and Constraints
Complete registration after upload.

### Data, Security, Consistency and Audit Implications
ENT-ENG-054.

### Related Scenarios
SCN-ENG-013

### Source References
Domain 15

---

## FR-ENG-024 — Private Download Access Control

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Media access  
**Primary Actor:** System  
**Supporting Actors:** Authorised actors  
**Scope:** Media API

### Requirement
Private media download must require backend-authorised access grant; unauthorised access denied without leak.

### Engineering Purpose
Evidence protection.

### Preconditions
Download requested.

### Trigger
Access check.

### Expected Outcome
Signed short-lived access or denial.

### Rules and Constraints
Token lifetime OQ-ENG-013.

### Data, Security, Consistency and Audit Implications
Case scope for evidence.

### Related Scenarios
SCN-ENG-014; SCN-ENG-016; SCN-ENG-017

### Source References
Domain 15

---

## FR-ENG-025 — External Provider Adapter Isolation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Adapters  
**Primary Actor:** System  
**Supporting Actors:** Engineering  
**Scope:** MOD-ENG-017

### Requirement
External providers must integrate only through adapter boundary without provider SDK types in core domain or public API.

### Engineering Purpose
Replaceable providers.

### Preconditions
Adapter interface defined.

### Trigger
Outbound integration.

### Expected Outcome
Domain-level outcomes only.

### Rules and Constraints
Selection OQ-ENG-022.

### Data, Security, Consistency and Audit Implications
Failure mapping table.

### Related Scenarios
SCN-ENG-029

### Source References
Domain 05

---

## FR-ENG-026 — UTC and IANA Timezone Contract

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Time  
**Primary Actor:** System  
**Supporting Actors:** All clients  
**Scope:** API and persistence

### Requirement
Timestamps stored and transmitted in UTC; Branch timezone uses IANA; display conversion does not alter ordering truth.

### Engineering Purpose
Scheduling integrity.

### Preconditions
Schedule or booking data.

### Trigger
Read or write.

### Expected Outcome
Correct local display from UTC.

### Rules and Constraints
No local time as storage key.

### Data, Security, Consistency and Audit Implications
Branch timezone on ENT-ENG-009.

### Related Scenarios
SCN-ENG-021

### Source References
Domain 10

---

## FR-ENG-027 — Safe Money Representation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Money  
**Primary Actor:** System  
**Supporting Actors:** Engineering  
**Scope:** Finance API and persistence

### Requirement
Money amounts must use integer representation without floating-point in API or persistence.

### Engineering Purpose
Financial accuracy.

### Preconditions
Price or payment data.

### Trigger
Read/write money.

### Expected Outcome
Integer amount fields.

### Rules and Constraints
Unit OQ-ENG-016.

### Data, Security, Consistency and Audit Implications
Snapshots at booking confirm.

### Related Scenarios
SCN-ENG-021; SCN-ENG-022

### Source References
Domain 11

---

## FR-ENG-028 — Forward-Only Migration Policy

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Migrations  
**Primary Actor:** Engineering  
**Supporting Actors:** DevOps  
**Scope:** Database

### Requirement
Database changes must use forward-only controlled migrations; production must not use automatic ORM synchronisation.

### Engineering Purpose
Safe rollout.

### Preconditions
Schema change needed.

### Trigger
Migration apply.

### Expected Outcome
Versioned migration history.

### Rules and Constraints
Destructive requires review.

### Data, Security, Consistency and Audit Implications
Framework OQ-ENG-018.

### Related Scenarios
SCN-ENG-027; SCN-ENG-028

### Source References
Domain 18

---

## FR-ENG-029 — Reference Data Seed Governance

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Reference data  
**Primary Actor:** Engineering  
**Supporting Actors:** Product  
**Scope:** MOD-ENG-018

### Requirement
Reference Service Taxonomy seed data must be versioned, traceable and must not bypass production governance.

### Engineering Purpose
Catalogue integrity.

### Preconditions
Seed or update proposed.

### Trigger
Deploy reference data.

### Expected Outcome
Audited taxonomy version.

### Rules and Constraints
Dev fixtures separate.

### Data, Security, Consistency and Audit Implications
ENT-ENG-055 Policy Version.

### Related Scenarios
SCN-ENG-027

### Source References
Domain 09

---

## FR-ENG-030 — Client API Compatibility

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Compatibility  
**Primary Actor:** System  
**Supporting Actors:** Mobile; Host  
**Scope:** API evolution

### Requirement
API changes must support backward-compatible deployment independent of mobile client release where possible.

### Engineering Purpose
Decoupled releases.

### Preconditions
API change proposed.

### Trigger
New field or behaviour.

### Expected Outcome
Older clients safe degradation.

### Rules and Constraints
Deprecation OQ-ENG-006.

### Data, Security, Consistency and Audit Implications
Optional fields preferred.

### Related Scenarios
SCN-ENG-026

### Source References
migration-compatibility doc

---

## FR-ENG-031 — Host Application Integration Boundary

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Host  
**Primary Actor:** Internal staff  
**Supporting Actors:** System  
**Scope:** Host Application

### Requirement
Platform Operations Module must integrate as authorised API client with entitlement bridge; session bridge remains open decision.

### Engineering Purpose
Bounded internal ops.

### Preconditions
Host deployed.

### Trigger
Internal user action.

### Expected Outcome
API calls with internal actor context.

### Rules and Constraints
OQ-ENG-003.

### Data, Security, Consistency and Audit Implications
No Host marketplace ORM.

### Related Scenarios
SCN-ENG-003; SCN-ENG-030

### Source References
Domain 14

---

## FR-ENG-032 — Implementation Dependency Sequencing

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Build sequence  
**Primary Actor:** Engineering  
**Supporting Actors:** Product  
**Scope:** Delivery

### Requirement
Implementation must follow phased dependency graph: foundation, identity, services, booking, then CX/trust and client integration.

### Engineering Purpose
Reduce rework.

### Preconditions
Phase entry criteria met.

### Trigger
Sprint planning.

### Expected Outcome
Ordered module delivery.

### Rules and Constraints
No booking before scheduling.

### Data, Security, Consistency and Audit Implications
PH-ENG-A through H.

### Related Scenarios
SCN-ENG-007

### Source References
implementation-dependency-graph doc

---

## FR-ENG-033 — Idempotent Consultation Submission

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Consultation  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** MOD-ENG-009

### Requirement
Consultation submission and proposal acceptance must be idempotent.

### Engineering Purpose
Prevent duplicate consultations.

### Preconditions
Idempotency key present.

### Trigger
Retry.

### Expected Outcome
Single consultation record.

### Rules and Constraints
Acceptance revalidates availability.

### Data, Security, Consistency and Audit Implications
Linked to booking on accept.

### Related Scenarios
SCN-ENG-013; SCN-ENG-023

### Source References
Domain 09

---

## FR-ENG-034 — Idempotent Review Complaint Safety Submission

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Trust intake  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** MOD-ENG-012; MOD-ENG-013

### Requirement
Review, Complaint and Safety Report submission must be idempotent.

### Engineering Purpose
Prevent duplicate cases.

### Preconditions
Idempotency key.

### Trigger
Submit retry.

### Expected Outcome
Original submission returned on replay.

### Rules and Constraints
Separate Complaint and Safety workflows.

### Data, Security, Consistency and Audit Implications
Audit on intake.

### Related Scenarios
SCN-ENG-014

### Source References
Domain 12; Domain 15

---

## FR-ENG-035 — Walk-in Atomic Capacity Protection

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Walk-in  
**Primary Actor:** Provider  
**Supporting Actors:** System  
**Scope:** MOD-ENG-008

### Requirement
Walk-in creation must use same atomic capacity protection as online booking confirmation.

### Engineering Purpose
Shared capacity pool integrity.

### Preconditions
Walk-in authorised.

### Trigger
Reception creates walk-in.

### Expected Outcome
Transactionally valid walk-in or conflict.

### Rules and Constraints
Competes with online confirm.

### Data, Security, Consistency and Audit Implications
Same MOD-ENG-008 transaction rules.

### Related Scenarios
SCN-ENG-009

### Source References
Domain 13

---

