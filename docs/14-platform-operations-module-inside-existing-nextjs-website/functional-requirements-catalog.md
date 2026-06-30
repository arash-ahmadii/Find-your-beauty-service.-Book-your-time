# Functional Requirements Catalog — Platform Operations Module

**Status:** `DECIDED` (catalog format)  
**ID Prefix:** `FR-OPS-`  
**Domain:** `14-platform-operations-module-inside-existing-nextjs-website`

---

## FR-OPS-001 — Host Application Preservation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Host Application, Preservation  
**Primary Actor:** System  
**Supporting Actors:** Product governance  
**Scope:** Existing Next.js Host Application

### Requirement
The system must preserve all existing unrelated Host Application capabilities when the Platform Operations Module is introduced and must not remove, migrate, redesign or replace unrelated website features.

### Business Purpose
Protects existing website investment and users.

### Preconditions
Host Application deployed with existing features.

### Trigger
Module introduction planned or executed.

### Expected Outcome
Unrelated sections remain functionally unchanged; module is additive only.

### Rules and Constraints
No replacement of Host Application — DECIDED; unrelated features OUT_OF_SCOPE for redesign.

### Host Application, Privacy, Audit and Operations Implications
RISK-OPS-002; SCN-OPS-032.

### Related Scenarios
SCN-OPS-001, SCN-OPS-032

### Source References
host-application-and-platform-operations-module-boundary.md; RISK-OPS-002

---

## FR-OPS-002 — Platform Operations Module Bounded Integration

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Platform Operations Module, Bounded capability  
**Primary Actor:** System  
**Supporting Actors:** Next.js engineers  
**Scope:** Host Application

### Requirement
The system must integrate the Platform Operations Module as a bounded optional internal capability inside the Host Application without the module taking ownership of the entire application.

### Business Purpose
Keeps Marketplace operations isolated from unrelated site features.

### Preconditions
Host Application exists.

### Trigger
Module integrated as internal capability.

### Expected Outcome
Module accessible only to entitled users; does not force unrelated users into Marketplace workflows.

### Rules and Constraints
Module isolation — DECIDED; route integration OQ-OPS-001.

### Host Application, Privacy, Audit and Operations Implications
RISK-OPS-001, RISK-OPS-003.

### Related Scenarios
SCN-OPS-001, SCN-OPS-003

### Source References
host-application-and-platform-operations-module-boundary.md

---

## FR-OPS-003 — No Separate Operations Console or Dashboard

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** No separate repository  
**Primary Actor:** System  
**Supporting Actors:** Architecture governance  
**Scope:** Platform delivery

### Requirement
The system must not create a separate Operations Console repository, separate Next.js project or separate internal dashboard application for Marketplace operations.

### Business Purpose
Prevents shadow applications and split maintenance.

### Preconditions
Architecture decision recorded.

### Trigger
Operations capability requested.

### Expected Outcome
Single Host Application module only — DECIDED.

### Rules and Constraints
OUT_OF_SCOPE separate apps — DECIDED.

### Host Application, Privacy, Audit and Operations Implications
RISK-OPS-003.

### Related Scenarios
SCN-OPS-001

### Source References
host-application-and-platform-operations-module-boundary.md; RISK-OPS-003

---

## FR-OPS-004 — Core Backend API as Marketplace Source of Truth

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Core Backend API, Source of truth  
**Primary Actor:** Core Backend API  
**Supporting Actors:** Platform Operations Module  
**Scope:** Marketplace domain

### Requirement
The system must treat Core Backend API as the sole source of truth for Marketplace business logic, state transitions, permission decisions and audit-event creation.

### Business Purpose
Prevents split-brain logic between Host and backend.

### Preconditions
Core Backend API operational.

### Trigger
Any Marketplace state change or permission check.

### Expected Outcome
Backend owns outcomes; module displays and submits only.

### Rules and Constraints
Module is API client — DECIDED.

### Host Application, Privacy, Audit and Operations Implications
RISK-OPS-004, RISK-OPS-005.

### Related Scenarios
SCN-OPS-004, SCN-OPS-033

### Source References
core-backend-api-and-host-application-integration-boundary.md

---

## FR-OPS-005 — No Direct Marketplace Database Access

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Database boundary  
**Primary Actor:** Platform Operations Module  
**Supporting Actors:** Core Backend API  
**Scope:** Host Application integration

### Requirement
The Platform Operations Module must not directly access Marketplace PostgreSQL, Redis, object storage or worker queues.

### Business Purpose
Security and architectural integrity.

### Preconditions
Module deployed in Host Application.

### Trigger
Data or action needed.

### Expected Outcome
All access via authorised Core Backend APIs only — DECIDED.

### Rules and Constraints
Direct DB OUT_OF_SCOPE — DECIDED.

### Host Application, Privacy, Audit and Operations Implications
RISK-OPS-005, RISK-OPS-024.

### Related Scenarios
SCN-OPS-004

### Source References
core-backend-api-and-host-application-integration-boundary.md

---

## FR-OPS-006 — No Duplicate Marketplace Business Logic in Host Application

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Business logic boundary  
**Primary Actor:** Platform Operations Module  
**Supporting Actors:** Core Backend API  
**Scope:** Next.js Host Application

### Requirement
The Platform Operations Module must not independently calculate booking validity, payment state, Booking Credit balance, provider publication status, review eligibility, service eligibility or permission outcomes.

### Business Purpose
Single logic owner prevents inconsistent Marketplace behaviour.

### Preconditions
Module displays Marketplace data.

### Trigger
User views or acts on Marketplace entity.

### Expected Outcome
All calculations and decisions from Core Backend API — DECIDED.

### Rules and Constraints
No duplicate logic in Next.js — DECIDED.

### Host Application, Privacy, Audit and Operations Implications
RISK-OPS-004 detection via architecture review.

### Related Scenarios
SCN-OPS-004, SCN-OPS-033

### Source References
core-backend-api-and-host-application-integration-boundary.md; RISK-OPS-004

---

## FR-OPS-007 — Internal Role Scope Validation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Internal roles, Scope  
**Primary Actor:** Core Backend API  
**Supporting Actors:** Platform Operations Module  
**Scope:** Internal access

### Requirement
The system must validate internal role and scope on every Marketplace data request and action before returning data or applying state transitions.

### Business Purpose
Least-privilege internal access.

### Preconditions
User authenticated with Host and Marketplace entitlements.

### Trigger
API request from module.

### Expected Outcome
Authorised data or action only; denial without client-side override — DECIDED.

### Rules and Constraints
Platform roles separate from Provider roles — DECIDED.

### Host Application, Privacy, Audit and Operations Implications
RISK-OPS-006, RISK-OPS-026 detection via API denial tests.

### Related Scenarios
SCN-OPS-002, SCN-OPS-033

### Source References
internal-roles-scope-and-case-driven-access-model.md

---

## FR-OPS-008 — Generic Host User Module Exclusion

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Host user boundary  
**Primary Actor:** System  
**Supporting Actors:** Host Application  
**Scope:** Module visibility

### Requirement
The system must not expose the Platform Operations Module to generic existing Host Application users who lack Marketplace internal entitlements.

### Business Purpose
Prevents accidental operations access.

### Preconditions
Host user without internal role.

### Trigger
User navigates Host Application.

### Expected Outcome
Module entry hidden or denied.

### Rules and Constraints
Host entitlement bridge OQ-OPS-004.

### Host Application, Privacy, Audit and Operations Implications
RISK-OPS-006.

### Related Scenarios
SCN-OPS-002

### Source References
host-application-and-platform-operations-module-boundary.md

---

## FR-OPS-009 — Case-based Access Enforcement

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Case-driven access  
**Primary Actor:** Core Backend API  
**Supporting Actors:** Internal staff  
**Scope:** Assigned cases

### Requirement
The system must limit internal access to Marketplace customer, Provider and finance data to case-assigned or queue-authorised purpose unless a higher explicit role and workflow permits broader access.

### Business Purpose
Purpose-limited operations.

### Preconditions
Case or queue context exists.

### Trigger
Internal user requests entity data.

### Expected Outcome
Only case-relevant fields returned.

### Rules and Constraints
Not unrestricted admin panel — DECIDED.

### Host Application, Privacy, Audit and Operations Implications
RISK-OPS-007, RISK-OPS-025.

### Related Scenarios
SCN-OPS-014, SCN-OPS-015

### Source References
work-queues-case-management-and-assignment-model.md

---

## FR-OPS-010 — Queue Assignment

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Queue assignment  
**Primary Actor:** Internal staff  
**Supporting Actors:** System  
**Scope:** Operational queues

### Requirement
The system must support assignment of Cases to authorised owners within operational queues with auditable assignment history.

### Business Purpose
Clear ownership for operations work.

### Preconditions
Case in queue.

### Trigger
Assignment action.

### Expected Outcome
Owner recorded; history preserved.

### Rules and Constraints
Queue membership ≠ all actions — DECIDED; OQ-OPS-009.

### Host Application, Privacy, Audit and Operations Implications
SM-OPS-002.

### Related Scenarios
SCN-OPS-005, SCN-OPS-014

### Source References
work-queues-case-management-and-assignment-model.md

---

## FR-OPS-011 — Case Priority

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Case priority  
**Primary Actor:** System  
**Supporting Actors:** Internal staff  
**Scope:** Cases

### Requirement
The system must support Case priority classification for triage and escalation per open decision until exact levels are approved.

### Business Purpose
Operational triage.

### Preconditions
Case created or updated.

### Trigger
Priority set or derived.

### Expected Outcome
Priority visible in queue views.

### Rules and Constraints
OQ-OPS-008.

### Host Application, Privacy, Audit and Operations Implications
SM-OPS-001.

### Related Scenarios
SCN-OPS-011, SCN-OPS-012

### Source References
work-queues-case-management-and-assignment-model.md

---

## FR-OPS-012 — Case Ownership

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Case ownership  
**Primary Actor:** Internal staff  
**Supporting Actors:** System  
**Scope:** Assigned cases

### Requirement
The system must maintain a single assigned owner per active Case with assignment history and support reassignment per policy.

### Business Purpose
Accountability for resolution.

### Preconditions
Case assigned.

### Trigger
Work in progress.

### Expected Outcome
Owner visible; reassignment audited.

### Rules and Constraints
OQ-OPS-009.

### Host Application, Privacy, Audit and Operations Implications
SM-OPS-001.

### Related Scenarios
SCN-OPS-014

### Source References
work-queues-case-management-and-assignment-model.md

---

## FR-OPS-013 — Case Resolution Outcome

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Case resolution  
**Primary Actor:** Internal staff  
**Supporting Actors:** Core Backend API  
**Scope:** Cases

### Requirement
The system must require a recorded resolution outcome before a Case moves to Closed state.

### Business Purpose
Prevents unresolved case closure.

### Preconditions
Case investigated.

### Trigger
Resolver completes work.

### Expected Outcome
Outcome recorded; case closable.

### Rules and Constraints
Historical traceability — DECIDED.

### Host Application, Privacy, Audit and Operations Implications
SCN-OPS-035.

### Related Scenarios
SCN-OPS-014, SCN-OPS-035

### Source References
work-queues-case-management-and-assignment-model.md

---

## FR-OPS-014 — Provider Verification Review

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Provider verification  
**Primary Actor:** Provider Verification Reviewer  
**Supporting Actors:** Core Backend API  
**Scope:** Verification queue

### Requirement
The system must allow Provider Verification Reviewer to review provider verification evidence and record verification decisions within authorised scope via Core Backend API.

### Business Purpose
Controlled provider onboarding governance.

### Preconditions
Provider in Pending Verification.

### Trigger
Reviewer opens verification case.

### Expected Outcome
Verification approved, changes requested or rejected; not published automatically.

### Rules and Constraints
Reviewer cannot publish — DECIDED; OQ-OPS-011.

### Host Application, Privacy, Audit and Operations Implications
Evidence visibility limited — RISK-OPS-011.

### Related Scenarios
SCN-OPS-005, SCN-OPS-006

### Source References
provider-verification-publication-and-location-governance-model.md; SM-OPS-003

---

## FR-OPS-015 — Verification Approval Non-publication

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Verification versus publication  
**Primary Actor:** Core Backend API  
**Supporting Actors:** Provider Verification Reviewer  
**Scope:** Verification workflow

### Requirement
The system must not transition a Provider to public discovery or published state as a direct result of verification approval alone.

### Business Purpose
Separates identity review from go-live.

### Preconditions
Verification approved.

### Trigger
Approval recorded.

### Expected Outcome
Provider remains unpublished until publication workflow — DECIDED.

### Rules and Constraints
Verification and publication separate processes — DECIDED.

### Host Application, Privacy, Audit and Operations Implications
RISK-OPS-010 state transition tests.

### Related Scenarios
SCN-OPS-006

### Source References
SM-OPS-003, SM-OPS-005

---

## FR-OPS-016 — Provider Publication Readiness Review

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Publication readiness  
**Primary Actor:** Operations Admin  
**Supporting Actors:** System  
**Scope:** Publication readiness queue

### Requirement
The system must allow Operations Admin to review publication readiness checklist items before publication action.

### Business Purpose
Ensures operational completeness before discovery.

### Preconditions
Verification approved; readiness data available.

### Trigger
Ops Admin reviews readiness case.

### Expected Outcome
Readiness state visible; blockers identified.

### Rules and Constraints
OQ-OPS-012.

### Host Application, Privacy, Audit and Operations Implications
Domain 13 setup alignment.

### Related Scenarios
SCN-OPS-007, SCN-OPS-009

### Source References
SM-OPS-004; provider-verification-publication-and-location-governance-model.md

---

## FR-OPS-017 — Provider Publication Action

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Provider publication  
**Primary Actor:** Operations Admin  
**Supporting Actors:** Core Backend API  
**Scope:** Publication workflow

### Requirement
The system must allow Operations Admin to publish an eligible Provider Organisation and public Branch only when publication conditions are satisfied via Core Backend API validation.

### Business Purpose
Controlled go-live to marketplace discovery.

### Preconditions
Readiness and verification rules met.

### Trigger
Ops Admin publishes.

### Expected Outcome
Published state; discovery eligible per Domain 08.

### Rules and Constraints
Ops Admin only — DECIDED.

### Host Application, Privacy, Audit and Operations Implications
Audit; customer discovery effect.

### Related Scenarios
SCN-OPS-008

### Source References
SM-OPS-005

---

## FR-OPS-018 — Branch Public-location Review

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Public location governance  
**Primary Actor:** Operations Admin  
**Supporting Actors:** Core Backend API  
**Scope:** Location governance queue

### Requirement
The system must support review of Branch and public-location accuracy, privacy and map eligibility before and after publication.

### Business Purpose
Prevents private-location exposure — RISK-OPS-011.

### Preconditions
Branch location submitted.

### Trigger
Location governance case opened.

### Expected Outcome
Location approved, corrected or blocked per rules.

### Rules and Constraints
Domain 08 alignment.

### Host Application, Privacy, Audit and Operations Implications
RISK-OPS-011.

### Related Scenarios
SCN-OPS-008, SCN-OPS-009

### Source References
provider-verification-publication-and-location-governance-model.md

---

## FR-OPS-019 — Provider Pause

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Provider pause  
**Primary Actor:** Operations Admin  
**Supporting Actors:** Core Backend API  
**Scope:** Provider governance

### Requirement
The system must support authorised Provider or Branch pause actions with documented reason and audit via Core Backend API.

### Business Purpose
Temporary operational restriction.

### Preconditions
Ops Admin authorised.

### Trigger
Pause requested.

### Expected Outcome
Pause state applied; discovery/booking impact per policy.

### Rules and Constraints
OQ-OPS-013.

### Host Application, Privacy, Audit and Operations Implications
SM-OPS-006.

### Related Scenarios
SCN-OPS-010

### Source References
provider-pause-suspension-reinstatement-and-archival-model.md

---

## FR-OPS-020 — Provider Suspension

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Provider suspension  
**Primary Actor:** Operations Admin  
**Supporting Actors:** Core Backend API  
**Scope:** Suspension workflow

### Requirement
The system must support Provider suspension only by authorised Operations Admin with documented reason, audit trail and customer-protection assessment when future confirmed bookings exist.

### Business Purpose
Platform safety with customer protection.

### Preconditions
Suspension case opened.

### Trigger
Ops Admin suspends.

### Expected Outcome
Suspended state; protection case if bookings exist — DECIDED.

### Rules and Constraints
No auto-suspend from one complaint — DECIDED.

### Host Application, Privacy, Audit and Operations Implications
SCN-OPS-011, SCN-OPS-012.

### Related Scenarios
SCN-OPS-011, SCN-OPS-012

### Source References
SM-OPS-007; RISK-OPS-009

---

## FR-OPS-021 — Provider Reinstatement

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Provider reinstatement  
**Primary Actor:** Operations Admin  
**Supporting Actors:** Core Backend API  
**Scope:** Reinstatement workflow

### Requirement
The system must support reinstatement only after readiness conditions are revalidated and must not automatically restore public visibility without validation.

### Business Purpose
Safe return to marketplace.

### Preconditions
Provider suspended.

### Trigger
Reinstatement review completed.

### Expected Outcome
Active state with validated readiness.

### Rules and Constraints
OQ-OPS-014.

### Host Application, Privacy, Audit and Operations Implications
SM-OPS-008.

### Related Scenarios
SCN-OPS-013

### Source References
provider-pause-suspension-reinstatement-and-archival-model.md

---

## FR-OPS-022 — Provider Archival

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Provider archival  
**Primary Actor:** Operations Admin  
**Supporting Actors:** Core Backend API  
**Scope:** Archival workflow

### Requirement
The system must support Provider archival that stops future operations while preserving historical booking, financial, audit and case records.

### Business Purpose
Business closure without data loss.

### Preconditions
Archival case authorised.

### Trigger
Ops Admin archives.

### Expected Outcome
Archived state; records preserved — DECIDED.

### Rules and Constraints
Historical retention mandatory — DECIDED.

### Host Application, Privacy, Audit and Operations Implications
SM-OPS-009 archival audit.

### Related Scenarios
SCN-OPS-035

### Source References
provider-pause-suspension-reinstatement-and-archival-model.md

---

## FR-OPS-023 — Provider Suspension Customer-protection Case

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Customer protection  
**Primary Actor:** System  
**Supporting Actors:** Operations Admin, Support Agent  
**Scope:** Suspension with bookings

### Requirement
The system must create a customer-protection operational case when suspension affects future confirmed bookings instead of silently cancelling those bookings.

### Business Purpose
Protects customer commitments — DECIDED.

### Preconditions
Suspension with future confirmed bookings.

### Trigger
Suspension applied.

### Expected Outcome
Protection case created; bookings not silently cancelled.

### Rules and Constraints
No silent cancellation — DECIDED.

### Host Application, Privacy, Audit and Operations Implications
RISK-OPS-009, RISK-OPS-021 booking impact monitoring.

### Related Scenarios
SCN-OPS-012

### Source References
SM-OPS-007; Domain 10

---

## FR-OPS-024 — Protection of Existing Confirmed Bookings After Suspension

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Booking protection  
**Primary Actor:** Core Backend API  
**Supporting Actors:** Operations Admin  
**Scope:** Confirmed bookings

### Requirement
The system must not silently delete or cancel existing confirmed bookings as a direct automatic effect of Provider suspension.

### Business Purpose
Customer trust and Domain 10 alignment.

### Preconditions
Confirmed bookings exist at suspension.

### Trigger
Suspension applied.

### Expected Outcome
Bookings remain until explicit policy-compliant resolution.

### Rules and Constraints
DECIDED; OQ-OPS-014 customer recovery policy.

### Host Application, Privacy, Audit and Operations Implications
RISK-OPS-009.

### Related Scenarios
SCN-OPS-012

### Source References
provider-pause-suspension-reinstatement-and-archival-model.md

---

## FR-OPS-025 — Support Case Access Limitation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Support Agent, Access limitation  
**Primary Actor:** Core Backend API  
**Supporting Actors:** Support Agent  
**Scope:** Assigned support cases

### Requirement
The system must limit Support Agent access to booking, account, Provider and complaint context necessary for the assigned Case and must withhold unrelated history, verification documents, settlement data and broad financial data by default.

### Business Purpose
Privacy and least privilege.

### Preconditions
Support case assigned.

### Trigger
Support Agent opens case.

### Expected Outcome
Case-scoped context only.

### Rules and Constraints
Default denials — DECIDED.

### Host Application, Privacy, Audit and Operations Implications
RISK-OPS-007.

### Related Scenarios
SCN-OPS-014, SCN-OPS-015

### Source References
support-complaint-and-operational-incident-management-model.md

---

## FR-OPS-026 — Complaint Case Handling

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Complaint case  
**Primary Actor:** Support Agent  
**Supporting Actors:** Core Backend API  
**Scope:** Complaint queue

### Requirement
The system must handle Complaint cases respecting Domain 12 privacy and visibility boundaries with historically traceable resolution.

### Business Purpose
Customer trust in complaint process.

### Preconditions
Complaint escalated to platform.

### Trigger
Support case opened.

### Expected Outcome
Resolution per Domain 12; internal notes separate.

### Rules and Constraints
No unrestricted chat — DECIDED.

### Host Application, Privacy, Audit and Operations Implications
RISK-OPS-025.

### Related Scenarios
SCN-OPS-014, SCN-OPS-019

### Source References
Domain 12; SM-OPS-010

---

## FR-OPS-027 — Internal-note Privacy

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Internal notes  
**Primary Actor:** Core Backend API  
**Supporting Actors:** Internal staff  
**Scope:** Cases

### Requirement
The system must keep internal structured notes separate from customer-visible and Provider-visible communication and limit note visibility by role and case scope.

### Business Purpose
Prevents sensitive leakage.

### Preconditions
Case active.

### Trigger
Internal note created.

### Expected Outcome
Note scoped and auditable; not public chat.

### Rules and Constraints
No unrestricted chat in cases — DECIDED.

### Host Application, Privacy, Audit and Operations Implications
RISK-OPS-025 note visibility audits.

### Related Scenarios
SCN-OPS-014

### Source References
work-queues-case-management-and-assignment-model.md

---

## FR-OPS-028 — Public-content Moderation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Content moderation  
**Primary Actor:** Content and Review Moderator  
**Supporting Actors:** Core Backend API  
**Scope:** Moderation queue

### Requirement
The system must support moderation of public Provider profile, Branch, Portfolio, Service display integrity and verified Reviews with auditable decisions via Core Backend API.

### Business Purpose
Public marketplace trust.

### Preconditions
Content flagged or queued.

### Trigger
Moderator reviews.

### Expected Outcome
Decision recorded with reason; original preserved where required.

### Rules and Constraints
OQ-OPS-015.

### Host Application, Privacy, Audit and Operations Implications
SM-OPS-011.

### Related Scenarios
SCN-OPS-017, SCN-OPS-018

### Source References
review-content-portfolio-and-public-profile-moderation-model.md

---

## FR-OPS-029 — Review Moderation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Review moderation  
**Primary Actor:** Content and Review Moderator  
**Supporting Actors:** Core Backend API  
**Scope:** Public reviews

### Requirement
The system must not silently alter public Reviews without policy-defined auditable reason and must preserve original content history where policy requires.

### Business Purpose
Review integrity — DECIDED.

### Preconditions
Review in moderation queue.

### Trigger
Moderator acts.

### Expected Outcome
Auditable outcome; no silent edit.

### Rules and Constraints
OQ-OPS-016.

### Host Application, Privacy, Audit and Operations Implications
RISK-OPS-017.

### Related Scenarios
SCN-OPS-018

### Source References
SM-OPS-011

---

## FR-OPS-030 — Portfolio Moderation

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Portfolio moderation  
**Primary Actor:** Content and Review Moderator  
**Supporting Actors:** Core Backend API  
**Scope:** Public portfolio

### Requirement
The system must support public Portfolio moderation without default access to private consultation media.

### Business Purpose
Separates public content from private consultation.

### Preconditions
Portfolio item queued.

### Trigger
Moderator reviews public item.

### Expected Outcome
Decision applied; private media not exposed by default — DECIDED.

### Rules and Constraints
Moderator scope public only — DECIDED.

### Host Application, Privacy, Audit and Operations Implications
RISK-OPS-008, RISK-OPS-012 access tests.

### Related Scenarios
SCN-OPS-017

### Source References
review-content-portfolio-and-public-profile-moderation-model.md

---

## FR-OPS-031 — Controlled Finance Dispute Review

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Finance dispute  
**Primary Actor:** Finance Operations  
**Supporting Actors:** Core Backend API  
**Scope:** Finance queue future

### Requirement
The system must support future finance dispute review cases through controlled workflow when Domain 11 capabilities are enabled, with case context and audit.

### Business Purpose
Financial integrity when enabled.

### Preconditions
Finance flow enabled; case escalated.

### Trigger
Finance Operations reviews.

### Expected Outcome
Decision via API only; queue disabled until approved — DECIDED.

### Rules and Constraints
OQ-OPS-019.

### Host Application, Privacy, Audit and Operations Implications
SM-OPS-012.

### Related Scenarios
SCN-OPS-016, SCN-OPS-020

### Source References
finance-operations-credit-adjustment-refund-and-dispute-boundary.md

---

## FR-OPS-032 — Controlled Booking Credit Adjustment Review

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Booking Credit adjustment  
**Primary Actor:** Finance Operations  
**Supporting Actors:** Core Backend API  
**Scope:** Finance adjustment future

### Requirement
The system must support future Booking Credit adjustment review only through authorised finance cases with reason and before-and-after context validated by Core Backend API.

### Business Purpose
Prevents unaudited credit changes.

### Preconditions
Adjustment case opened when enabled.

### Trigger
Finance reviews and submits.

### Expected Outcome
Adjustment applied only via API validation.

### Rules and Constraints
OQ-OPS-020.

### Host Application, Privacy, Audit and Operations Implications
RISK-OPS-008.

### Related Scenarios
SCN-OPS-020, SCN-OPS-021

### Source References
SM-OPS-012; Domain 11

---

## FR-OPS-033 — No Uncontrolled Balance Editing

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Balance editing prohibition  
**Primary Actor:** Core Backend API  
**Supporting Actors:** Finance Operations, Support Agent  
**Scope:** Financial records

### Requirement
The system must block Booking Credit, payment or balance changes without valid case, authorised role, documented reason and immutable audit event through Core Backend API.

### Business Purpose
Financial system integrity — DECIDED.

### Preconditions
Adjustment attempted.

### Trigger
User submits change.

### Expected Outcome
Change rejected or routed to valid workflow.

### Rules and Constraints
Support cannot edit — DECIDED.

### Host Application, Privacy, Audit and Operations Implications
RISK-OPS-008.

### Related Scenarios
SCN-OPS-021

### Source References
finance-operations-credit-adjustment-refund-and-dispute-boundary.md

---

## FR-OPS-034 — Taxonomy Lifecycle Action

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Service Taxonomy  
**Primary Actor:** Operations Admin  
**Supporting Actors:** Core Backend API  
**Scope:** Controlled administration

### Requirement
The system must support Service Taxonomy governance actions through versioned controlled workflow with audit.

### Business Purpose
Catalogue integrity.

### Preconditions
Taxonomy change proposed.

### Trigger
Ops Admin submits workflow.

### Expected Outcome
Versioned change pending or active.

### Rules and Constraints
OQ-OPS-021.

### Host Application, Privacy, Audit and Operations Implications
SM-OPS-018.

### Related Scenarios
SCN-OPS-022

### Source References
taxonomy-policy-feature-access-and-controlled-administration-model.md

---

## FR-OPS-035 — Policy Versioning

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Policy versioning  
**Primary Actor:** Operations Admin  
**Supporting Actors:** Core Backend API  
**Scope:** Policy configuration

### Requirement
The system must version operational and moderation policy changes with attribution and audit; high-risk changes require approval workflow.

### Business Purpose
Traceable policy evolution.

### Preconditions
Policy draft created.

### Trigger
Submitted for approval.

### Expected Outcome
Version active or rejected.

### Rules and Constraints
OQ-OPS-022.

### Host Application, Privacy, Audit and Operations Implications
SM-OPS-018.

### Related Scenarios
SCN-OPS-022

### Source References
taxonomy-policy-feature-access-and-controlled-administration-model.md

---

## FR-OPS-036 — Controlled Feature Access

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Feature flags, Controlled access  
**Primary Actor:** Operations Admin  
**Supporting Actors:** Core Backend API  
**Scope:** Platform configuration

### Requirement
The system must restrict dangerous feature flags and financial configuration from broad untracked editing in V1 and require controlled workflow for high-risk settings.

### Business Purpose
Prevents catastrophic misconfiguration — DECIDED.

### Preconditions
Config change attempted.

### Trigger
User edits setting.

### Expected Outcome
Blocked or routed to workflow per risk class.

### Rules and Constraints
Financial and dangerous flags restricted V1 — DECIDED.

### Host Application, Privacy, Audit and Operations Implications
RISK-OPS-013 config audit alerts.

### Related Scenarios
SCN-OPS-023

### Source References
taxonomy-policy-feature-access-and-controlled-administration-model.md

---

## FR-OPS-037 — Account Recovery Workflow

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Account recovery  
**Primary Actor:** Operations Admin  
**Supporting Actors:** Core Backend API  
**Scope:** Identity queue

### Requirement
The system must handle account recovery through controlled case workflow with evidence requirements and API-mediated identity changes.

### Business Purpose
High-risk identity safety.

### Preconditions
Recovery request received.

### Trigger
Case opened.

### Expected Outcome
Recovery applied or denied with audit.

### Rules and Constraints
OQ-OPS-023.

### Host Application, Privacy, Audit and Operations Implications
SM-OPS-014.

### Related Scenarios
SCN-OPS-024

### Source References
account-recovery-merge-deletion-and-identity-change-workflow-model.md

---

## FR-OPS-038 — Account Merge Workflow

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Account merge  
**Primary Actor:** Operations Admin  
**Supporting Actors:** Core Backend API  
**Scope:** Identity queue

### Requirement
The system must handle account merge through controlled workflow with conflict detection and must not silently merge unrelated customer, Provider, finance or audit history.

### Business Purpose
Prevents data corruption — DECIDED.

### Preconditions
Merge request received.

### Trigger
Case reviewed.

### Expected Outcome
Merge applied via API or escalated on conflict.

### Rules and Constraints
OQ-OPS-024.

### Host Application, Privacy, Audit and Operations Implications
RISK-OPS-014.

### Related Scenarios
SCN-OPS-025

### Source References
SM-OPS-015

---

## FR-OPS-039 — Deletion-request Workflow

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Deletion request  
**Primary Actor:** Operations Admin  
**Supporting Actors:** Core Backend API  
**Scope:** Identity queue

### Requirement
The system must handle deletion requests with privacy, finance and audit retention review and must not destroy records requiring legal retention.

### Business Purpose
Legal and financial compliance — DECIDED.

### Preconditions
Deletion request received.

### Trigger
Case reviewed.

### Expected Outcome
Authorised deletion outcome applied; retained records preserved.

### Rules and Constraints
OQ-OPS-025.

### Host Application, Privacy, Audit and Operations Implications
RISK-OPS-015.

### Related Scenarios
SCN-OPS-026

### Source References
SM-OPS-016

---

## FR-OPS-040 — Read-only Analyst Data Minimisation

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Read-only Analyst, Analytics  
**Primary Actor:** Core Backend API  
**Supporting Actors:** Read-only Analyst  
**Scope:** Analytics reporting

### Requirement
The system must provide Read-only Analyst access to aggregated, anonymised or minimised reporting by default and withhold customer PII, private media, verification documents, payment detail and complaint evidence by default.

### Business Purpose
Analytics without surveillance.

### Preconditions
Analyst role granted.

### Trigger
Analyst opens reports.

### Expected Outcome
Aggregate metrics only unless explicit approved export policy.

### Rules and Constraints
OQ-OPS-026, OQ-OPS-027.

### Host Application, Privacy, Audit and Operations Implications
RISK-OPS-016.

### Related Scenarios
SCN-OPS-027, SCN-OPS-028

### Source References
read-only-analytics-reporting-and-data-minimisation-model.md

---

## FR-OPS-041 — Audit-event Creation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Audit events  
**Primary Actor:** Core Backend API  
**Supporting Actors:** Platform Operations Module  
**Scope:** High-risk actions

### Requirement
The system must create immutable audit events through Core Backend API for all high-risk internal actions with required attributes including actor, role context, action, target, reason where required, timestamp and case linkage.

### Business Purpose
Accountability and security review.

### Preconditions
High-risk action submitted.

### Trigger
API processes action.

### Expected Outcome
Audit record persisted.

### Rules and Constraints
DECIDED attribute list.

### Host Application, Privacy, Audit and Operations Implications
RISK-OPS-018.

### Related Scenarios
SCN-OPS-029, SCN-OPS-035

### Source References
audit-security-break-glass-and-internal-accountability-model.md

---

## FR-OPS-042 — Break-glass Access

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Break-glass  
**Primary Actor:** Super Admin  
**Supporting Actors:** Core Backend API, Security review  
**Scope:** Emergency access

### Requirement
The system must allow break-glass access only for Super Admin with mandatory reason, time limit, full session audit and security review visibility.

### Business Purpose
Emergency operations without routine overreach.

### Preconditions
Documented emergency.

### Trigger
Super Admin activates break-glass.

### Expected Outcome
Time-limited session; all actions audited.

### Rules and Constraints
OQ-OPS-028, OQ-OPS-029.

### Host Application, Privacy, Audit and Operations Implications
RISK-OPS-017.

### Related Scenarios
SCN-OPS-029, SCN-OPS-031

### Source References
SM-OPS-017

---

## FR-OPS-043 — Post-break-glass Review

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Post-incident review  
**Primary Actor:** Super Admin, Security review  
**Supporting Actors:** System  
**Scope:** Break-glass sessions

### Requirement
The system must require post-access review when a break-glass session expires or is revoked before the session is considered closed.

### Business Purpose
Detects misuse — DECIDED.

### Preconditions
Break-glass session ended.

### Trigger
Session expiry or revoke.

### Expected Outcome
Post-review record completed — OQ-OPS-030.

### Rules and Constraints
Post-review mandatory — DECIDED.

### Host Application, Privacy, Audit and Operations Implications
RISK-OPS-017 misuse detection.

### Related Scenarios
SCN-OPS-030

### Source References
SM-OPS-017

---

## FR-OPS-044 — Core Backend Denial Enforcement

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** API denial  
**Primary Actor:** Core Backend API  
**Supporting Actors:** Platform Operations Module  
**Scope:** Authorisation

### Requirement
The system must deny unauthorised internal Marketplace actions at Core Backend API even when the user can access the Host Application or module shell.

### Business Purpose
Prevents Host-session privilege escalation — DECIDED.

### Preconditions
User lacks API entitlement.

### Trigger
Action submitted.

### Expected Outcome
Denial returned; module shows denial without override.

### Rules and Constraints
No client-side authority escalation — DECIDED.

### Host Application, Privacy, Audit and Operations Implications
RISK-OPS-026 permission regression tests.

### Related Scenarios
SCN-OPS-033

### Source References
core-backend-api-and-host-application-integration-boundary.md

---

## FR-OPS-045 — Backend Outage Safe Degraded Mode

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Degraded mode  
**Primary Actor:** Platform Operations Module  
**Supporting Actors:** Core Backend API  
**Scope:** High-risk actions during outage

### Requirement
The system must block completion of high-risk internal actions when Core Backend API is unavailable while preserving Host Application stability for unrelated features.

### Business Purpose
Safe failure — DECIDED.

### Preconditions
API outage detected.

### Trigger
User attempts high-risk action.

### Expected Outcome
Action blocked with explicit message; Host stable.

### Rules and Constraints
OQ-OPS-032.

### Host Application, Privacy, Audit and Operations Implications
RISK-OPS-023.

### Related Scenarios
SCN-OPS-034

### Source References
core-backend-api-and-host-application-integration-boundary.md

---

## FR-OPS-046 — Host Application Integration Open-decision Tracking

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Open decisions, Integration  
**Primary Actor:** Product governance  
**Supporting Actors:** Engineering  
**Scope:** Domain governance

### Requirement
The system documentation and implementation planning must track unresolved Host Application integration decisions including routes, navigation, authentication bridge, entitlement bridge and feature-flag method as OPEN_DECISION or BLOCKER until approved.

### Business Purpose
Prevents unsafe assumptions about existing website.

### Preconditions
Domain 14 documented.

### Trigger
Implementation planning begins.

### Expected Outcome
Open decisions visible in register; no silent resolution.

### Rules and Constraints
OQ-OPS-001 through OQ-OPS-007, OQ-OPS-032.

### Host Application, Privacy, Audit and Operations Implications
BLOCKER OQ-OPS-001 inventory.

### Related Scenarios
SCN-OPS-001, SCN-OPS-003

### Source References
platform-operations-open-decisions.md

---

## FR-OPS-047 — Historical Record Preservation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Historical preservation  
**Primary Actor:** Core Backend API  
**Supporting Actors:** Platform Operations  
**Scope:** Cases and audit

### Requirement
The system must preserve historical Case, Provider, moderation, booking, finance and audit records after closure, archival or suspension workflows.

### Business Purpose
Disputes, legal and operations continuity.

### Preconditions
Operational event occurred.

### Trigger
Case closed or Provider archived.

### Expected Outcome
Records retained and retrievable per policy.

### Rules and Constraints
DECIDED.

### Host Application, Privacy, Audit and Operations Implications
SCN-OPS-035.

### Related Scenarios
SCN-OPS-035

### Source References
SM-OPS-001, SM-OPS-009

---

