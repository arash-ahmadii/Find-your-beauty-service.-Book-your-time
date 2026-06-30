# Functional Requirements Catalog — Provider Operating System, Team Workflows and Daily Operations

**Status:** `DECIDED` (catalog format)  
**ID Prefix:** `FR-PROVOPS-`  
**Domain:** `13-provider-operating-system-team-workflows-and-daily-operations-model`

---

## FR-PROVOPS-001 — Provider Setup Mode

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Provider Setup Mode, Readiness Checklist  
**Primary Actor:** System  
**Supporting Actors:** Owner, Manager  
**Scope:** Non-Published Provider Organisation

### Requirement
The system must present Provider Setup Mode with a structured readiness checklist when a Provider Organisation is in Draft, Pending Verification or Changes Requested, and must not use an empty operational dashboard as the primary experience.

### Business Purpose
Guides providers through readiness before live operations.

### Preconditions
Provider Organisation in Draft, Pending Verification or Changes Requested.

### Trigger
Authorised user opens Provider App.

### Expected Outcome
Setup Mode with checklist and blockers; private verification hidden from unauthorised roles.

### Rules and Constraints
Mandatory for non-Published verification states; not empty — DECIDED.

### Operational, Privacy and Audit Implications
Role-scoped visibility; verification privacy; audit on progress.

### Related Scenarios
SCN-PROVOPS-001, SCN-PROVOPS-003

### Source References
SM-PROVOPS-001; provider-setup-readiness-and-live-operations-model.md; OQ-PROVOPS-001; RISK-PROVOPS-004

---

## FR-PROVOPS-002 — Readiness Checklist Tracking

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Readiness Checklist, Publication Readiness  
**Primary Actor:** System  
**Supporting Actors:** Owner, Manager  
**Scope:** Provider Setup Mode

### Requirement
The system must track readiness items: organisation profile, public details, Branch, team, Professional assignment, services, availability, schedules, booking policies, verification documents and publication readiness.

### Business Purpose
Makes incomplete setup visible and actionable.

### Preconditions
Organisation in Setup Mode.

### Trigger
Checklist item completed or reviewed.

### Expected Outcome
Each item has state; blockers surfaced; thresholds per OQ-PROVOPS-001 until decided.

### Rules and Constraints
Item list per confirmed decisions; completion rules OPEN_DECISION.

### Operational, Privacy and Audit Implications
Privacy on verification docs; role matrix for visibility.

### Related Scenarios
SCN-PROVOPS-001, SCN-PROVOPS-002

### Source References
SM-PROVOPS-001; OQ-PROVOPS-001, OQ-PROVOPS-002; RISK-PROVOPS-004

---

## FR-PROVOPS-003 — Live Operations Eligibility

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Live Operations Mode, Published Provider  
**Primary Actor:** System  
**Supporting Actors:** Owner  
**Scope:** Provider Organisation lifecycle

### Requirement
The system must enable Live Operations Mode only for Published Provider Organisations meeting live-entry conditions and must block public discovery for non-Published organisations.

### Business Purpose
Protects customers and separates setup from operations.

### Preconditions
Organisation state per Domain 07.

### Trigger
Organisation Published; user enters operations.

### Expected Outcome
Live Operations available when eligible; Setup Mode otherwise.

### Rules and Constraints
Published required; may be operationally incomplete — DECIDED; OQ-PROVOPS-002.

### Operational, Privacy and Audit Implications
Discovery boundary; audit on transition.

### Related Scenarios
SCN-PROVOPS-003, SCN-PROVOPS-004

### Source References
SM-PROVOPS-002; Domain 07; RISK-PROVOPS-005

---

## FR-PROVOPS-004 — One Role-adaptive Provider App

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Provider App, Role-adaptive Experience  
**Primary Actor:** System  
**Supporting Actors:** All Provider roles  
**Scope:** Provider App

### Requirement
The system must provide one Provider App adapting screens, data and actions to active Provider-side roles and scopes without separate per-role applications.

### Business Purpose
Unified operations with consistent permissions.

### Preconditions
User authenticated with Provider roles.

### Trigger
User opens Provider App.

### Expected Outcome
Single app; capabilities per role union with least privilege.

### Rules and Constraints
No separate apps; no platform admin — DECIDED.

### Operational, Privacy and Audit Implications
Scope enforcement; RISK-PROVOPS-003.

### Related Scenarios
SCN-PROVOPS-004, SCN-PROVOPS-007

### Source References
role-adaptive-provider-app-and-branch-scope-model.md

---

## FR-PROVOPS-005 — Owner Operational Visibility

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Owner Role, Today Operations  
**Primary Actor:** Owner  
**Supporting Actors:** System  
**Scope:** Authorised Organisation and Branch

### Requirement
The system must grant Owner access to authorised operational contexts including Today Operations, team, setup, services and finance within Owner authority.

### Business Purpose
Owners govern and operate the business.

### Preconditions
User holds Owner role.

### Trigger
Owner opens operational areas.

### Expected Outcome
Owner capabilities per matrices; no platform admin.

### Rules and Constraints
Bounded by Organisation; distinct from platform roles — DECIDED.

### Operational, Privacy and Audit Implications
Audit on high-risk actions.

### Related Scenarios
SCN-PROVOPS-004, SCN-PROVOPS-017

### Source References
role-adaptive-provider-app-and-branch-scope-model.md

---

## FR-PROVOPS-006 — Manager Operational Visibility

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Manager Role, Delegation  
**Primary Actor:** Manager  
**Supporting Actors:** Owner  
**Scope:** Delegated Branch scope

### Requirement
The system must grant Manager only capabilities permitted by Owner delegation within authorised Branch scope.

### Business Purpose
Managers operate without default Owner-level risk.

### Preconditions
Manager role with delegation record.

### Trigger
Manager opens Provider App.

### Expected Outcome
Capabilities match delegation; no undelegated high-risk grants.

### Rules and Constraints
Delegation limits OQ-PROVOPS-014; RISK-PROVOPS-014.

### Operational, Privacy and Audit Implications
Scope audit; no Finance grant without Owner.

### Related Scenarios
SCN-PROVOPS-005, SCN-PROVOPS-024

### Source References
team-invitation-role-delegation-and-offboarding-model.md

---

## FR-PROVOPS-007 — Reception Operational Visibility

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Reception Desk, Reception Role  
**Primary Actor:** Reception  
**Supporting Actors:** Manager, Owner  
**Scope:** Assigned Branch

### Requirement
The system must grant Reception Desk for assigned Branch and withhold ownership, verification, settlement, unrestricted history and policy settings by default.

### Business Purpose
Reception coordinates without high-risk access.

### Preconditions
Reception role for Branch.

### Trigger
Reception opens daily workspace.

### Expected Outcome
Reception Desk available; restricted areas denied.

### Rules and Constraints
No default finance, ownership, verification, portfolio — DECIDED.

### Operational, Privacy and Audit Implications
RISK-PROVOPS-001; data minimisation.

### Related Scenarios
SCN-PROVOPS-006, SCN-PROVOPS-009

### Source References
today-operations-reception-desk-and-my-day-model.md

---

## FR-PROVOPS-008 — Professional Operational Visibility

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** My Day, Professional Role  
**Primary Actor:** Professional  
**Supporting Actors:** System  
**Scope:** Professional self scope

### Requirement
The system must grant My Day with own appointments and schedule by default and withhold unrelated calendars, org finance and unrelated customer history.

### Business Purpose
Service delivery with minimal data exposure.

### Preconditions
Professional role active.

### Trigger
Professional opens My Day.

### Expected Outcome
My Day scoped to own work; extra access from other roles only.

### Rules and Constraints
No default unrelated calendar or history — DECIDED.

### Operational, Privacy and Audit Implications
RISK-PROVOPS-002; Domain 03 alignment.

### Related Scenarios
SCN-PROVOPS-007, SCN-PROVOPS-022

### Source References
today-operations-reception-desk-and-my-day-model.md

---

## FR-PROVOPS-009 — Finance Access Visibility Boundary

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Finance Access, Finance Summary  
**Primary Actor:** Finance Access user  
**Supporting Actors:** Owner  
**Scope:** Assigned finance scope

### Requirement
The system must grant Finance Access summary finance per Domain 11 without default calendar, team, service or profile authority.

### Business Purpose
Finance visibility without operational admin.

### Preconditions
Finance Access granted by Owner.

### Trigger
User opens finance summary.

### Expected Outcome
Summary visible; admin actions denied.

### Rules and Constraints
Finance alone does not grant team/service authority — DECIDED.

### Operational, Privacy and Audit Implications
RISK-PROVOPS-003, RISK-PROVOPS-019; audit.

### Related Scenarios
SCN-PROVOPS-008, SCN-PROVOPS-025

### Source References
provider-finance-summary-and-role-scope-boundary.md

---

## FR-PROVOPS-010 — Selected Branch Scope

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Branch Scope, Branch Context  
**Primary Actor:** Provider user  
**Supporting Actors:** System  
**Scope:** Branch-scoped operations

### Requirement
The system must maintain selected Branch context for Branch-scoped work and filter data and actions to authorised Branch scope.

### Business Purpose
Prevents cross-branch leakage.

### Preconditions
User has Branch access.

### Trigger
User selects Branch or system assigns.

### Expected Outcome
Views filtered to Branch; unauthorised access denied.

### Rules and Constraints
Multi-branch future-compatible — DECIDED.

### Operational, Privacy and Audit Implications
RISK-PROVOPS-021; audit on context switch.

### Related Scenarios
SCN-PROVOPS-005, SCN-PROVOPS-006

### Source References
SM-PROVOPS-003

---

## FR-PROVOPS-011 — Today Operations

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Today Operations, Owner, Manager  
**Primary Actor:** Owner, Manager  
**Supporting Actors:** System  
**Scope:** Authorised Branch

### Requirement
The system must provide Today Operations for Owner and Manager showing upcoming appointments, arrivals, in-progress and completed services, cancellations, no-shows, conflicts and consultation work where authorised, distinguishing actionable, informational and completed events.

### Business Purpose
Branch-level operational command for leadership.

### Preconditions
Published Organisation; Branch selected.

### Trigger
Owner or Manager opens Today Operations.

### Expected Outcome
Operational picture per matrix; not a finance ledger or CRM — DECIDED.

### Rules and Constraints
Event taxonomy DECIDED; priority OQ-PROVOPS-003.

### Operational, Privacy and Audit Implications
High-risk actions auditable.

### Related Scenarios
SCN-PROVOPS-004

### Source References
today-operations-reception-desk-and-my-day-model.md; SM-PROVOPS-004

---

## FR-PROVOPS-012 — Reception Desk Workspace

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Reception Desk  
**Primary Actor:** Reception  
**Supporting Actors:** Manager, Owner  
**Scope:** Assigned Branch

### Requirement
The system must provide Reception Desk with next arrivals, check-in queue, walk-in entry, booking changes within policy and Pay at Venue recording where authorised.

### Business Purpose
Front-desk daily coordination.

### Preconditions
Reception role; Branch context.

### Trigger
Reception opens Reception Desk.

### Expected Outcome
Desk features per matrix; restrictions enforced.

### Rules and Constraints
No Customer No-show finalise by default — DECIDED; late arrival OQ-PROVOPS-004.

### Operational, Privacy and Audit Implications
Customer context purpose-limited; audit on check-in.

### Related Scenarios
SCN-PROVOPS-006, SCN-PROVOPS-009, SCN-PROVOPS-015

### Source References
SM-PROVOPS-004; Domain 11 Pay at Venue

---

## FR-PROVOPS-013 — My Day Workspace

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** My Day, Professional  
**Primary Actor:** Professional  
**Supporting Actors:** System  
**Scope:** Professional scope

### Requirement
The system must provide My Day with own appointments, service details, valid customer contact, status, schedule and authorised portfolio context.

### Business Purpose
Professional daily delivery workspace.

### Preconditions
Professional role.

### Trigger
Professional opens My Day.

### Expected Outcome
Own work visible; unrelated data hidden.

### Rules and Constraints
Additional access from other roles only — DECIDED.

### Operational, Privacy and Audit Implications
Privacy minimisation for customer data.

### Related Scenarios
SCN-PROVOPS-007, SCN-PROVOPS-010, SCN-PROVOPS-011

### Source References
SM-PROVOPS-004

---

## FR-PROVOPS-014 — Finance Summary Boundary

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Finance Summary  
**Primary Actor:** Finance Access user, Owner  
**Supporting Actors:** System  
**Scope:** Finance scope

### Requirement
The system must present summary-oriented finance in Provider App per Domain 11 and must not present full accounting, payroll or settlement operations.

### Business Purpose
Keeps Provider App within finance boundaries.

### Preconditions
Finance Access or Owner finance permission.

### Trigger
User opens finance area.

### Expected Outcome
Summary only; detailed rules in Domain 11.

### Rules and Constraints
Not full accounting — DECIDED; metrics OQ-PROVOPS-019.

### Operational, Privacy and Audit Implications
RISK-PROVOPS-019, RISK-PROVOPS-020.

### Related Scenarios
SCN-PROVOPS-008

### Source References
provider-finance-summary-and-role-scope-boundary.md; Domain 11

---

## FR-PROVOPS-015 — Role-based Calendar Visibility

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Provider Calendar, Visibility  
**Primary Actor:** System  
**Supporting Actors:** All Provider roles  
**Scope:** Calendar views

### Requirement
The system must enforce calendar visibility: Professional own calendar default; Reception Branch where authorised; Manager/Owner per scope; Finance no calendar by default.

### Business Purpose
Prevents unauthorised schedule surveillance.

### Preconditions
Appointments exist in Branch.

### Trigger
User opens calendar.

### Expected Outcome
Visibility per matrix.

### Rules and Constraints
No unrelated staff calendar for Professional — DECIDED.

### Operational, Privacy and Audit Implications
RISK-PROVOPS-002.

### Related Scenarios
SCN-PROVOPS-007, SCN-PROVOPS-022

### Source References
provider-calendar-booking-context-and-operational-visibility-model.md; SM-PROVOPS-005

---

## FR-PROVOPS-016 — Appointment Operational Context

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Appointment Context, Calendar  
**Primary Actor:** System  
**Supporting Actors:** Provider roles  
**Scope:** Appointment records

### Requirement
The system must present appointment operational context including Organisation, Branch, Professional, Customer, services, add-ons, duration, source, Reservation, Attendance, payment summary where authorised, change status and conflict flags.

### Business Purpose
Calendar as operational truth not decoration.

### Preconditions
Appointment exists.

### Trigger
User views appointment in calendar or daily view.

### Expected Outcome
Context fields per role visibility.

### Rules and Constraints
State separation Domains 09, 10, 11 — DECIDED.

### Operational, Privacy and Audit Implications
Customer data purpose-limited.

### Related Scenarios
SCN-PROVOPS-004, SCN-PROVOPS-007

### Source References
provider-calendar-booking-context-and-operational-visibility-model.md

---

## FR-PROVOPS-017 — Check-in Authority

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Check-in, Attendance  
**Primary Actor:** Reception, Manager, Owner  
**Supporting Actors:** System  
**Scope:** Branch appointments

### Requirement
The system must allow Check-in only by Owner, Manager or Reception and must record auditable attendance transition per Domain 10.

### Business Purpose
Controlled front-desk arrival handling.

### Preconditions
Appointment scheduled; actor authorised.

### Trigger
Authorised user performs Check-in.

### Expected Outcome
Attendance moves to Checked In with audit.

### Rules and Constraints
Professional not default Check-in — DECIDED; window OQ-PROVOPS-005.

### Operational, Privacy and Audit Implications
Audit; false check-in RISK-PROVOPS-007.

### Related Scenarios
SCN-PROVOPS-009

### Source References
SM-PROVOPS-007; attendance-service-delivery-no-show-and-walk-in-operations-model.md

---

## FR-PROVOPS-018 — In Service Authority

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** In Service, Attendance  
**Primary Actor:** Professional, Manager, Owner  
**Supporting Actors:** System  
**Scope:** Active appointments

### Requirement
The system must allow In Service recording by Professional, Manager or Owner per authority matrix.

### Business Purpose
Marks service delivery start.

### Preconditions
Appointment checked in or per policy.

### Trigger
Authorised user records In Service.

### Expected Outcome
Attendance state updated with audit.

### Rules and Constraints
Domain 10 state model — DECIDED.

### Operational, Privacy and Audit Implications
Audit trail.

### Related Scenarios
SCN-PROVOPS-010

### Source References
SM-PROVOPS-007

---

## FR-PROVOPS-019 — Completion Authority

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Completed, Attendance  
**Primary Actor:** Professional, Manager, Owner  
**Supporting Actors:** System  
**Scope:** In-service appointments

### Requirement
The system must allow Completed recording by Professional, Manager or Owner and must support review eligibility linkage per Domains 10 and 12.

### Business Purpose
Closes service delivery loop.

### Preconditions
Appointment in service or per policy.

### Trigger
Authorised user records Completed.

### Expected Outcome
Completed state with audit; review rules apply.

### Rules and Constraints
Domain 10/12 — DECIDED.

### Operational, Privacy and Audit Implications
Audit; payment and review side effects per domains.

### Related Scenarios
SCN-PROVOPS-011

### Source References
SM-PROVOPS-007

---

## FR-PROVOPS-020 — Customer No-show Flagging

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Customer No-show, Flag  
**Primary Actor:** Reception, Manager, Owner  
**Supporting Actors:** System  
**Scope:** Absent customers

### Requirement
The system must allow Reception, Manager and Owner to flag suspected Customer No-show for review without Reception finalising by default.

### Business Purpose
Escalation path before final no-show.

### Preconditions
Appointment past arrival context.

### Trigger
Reception flags no-show.

### Expected Outcome
Flag enters review lifecycle; not finalised by Reception default.

### Rules and Constraints
Reception flag only — DECIDED; process OQ-PROVOPS-006.

### Operational, Privacy and Audit Implications
Audit; misuse RISK-PROVOPS-008.

### Related Scenarios
SCN-PROVOPS-012

### Source References
SM-PROVOPS-008

---

## FR-PROVOPS-021 — Customer No-show Finalisation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Customer No-show  
**Primary Actor:** Owner, Manager  
**Supporting Actors:** Reception  
**Scope:** Review queue

### Requirement
The system must allow Customer No-show finalisation only by Owner or Manager per Domain 10.

### Business Purpose
High-impact attendance outcome requires leadership.

### Preconditions
No-show flagged or review initiated.

### Trigger
Owner or Manager finalises.

### Expected Outcome
Customer No-show recorded with audit; V1 no auto-punishment — DECIDED.

### Rules and Constraints
Notification per Domain 12; OQ-PROVOPS-006.

### Operational, Privacy and Audit Implications
Audit; dispute boundary Domain 12.

### Related Scenarios
SCN-PROVOPS-013

### Source References
SM-PROVOPS-008; RISK-PROVOPS-008

---

## FR-PROVOPS-022 — Provider No-show Finalisation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Provider No-show  
**Primary Actor:** Owner, Manager  
**Supporting Actors:** System  
**Scope:** Provider failure to deliver

### Requirement
The system must allow Provider No-show finalisation only by Owner or Manager with auditable context.

### Business Purpose
Records provider delivery failure.

### Preconditions
Provider cannot deliver booked service.

### Trigger
Owner or Manager records Provider No-show.

### Expected Outcome
State finalised with audit; evidence OQ-PROVOPS-007.

### Rules and Constraints
V1 no auto-punishment — DECIDED.

### Operational, Privacy and Audit Implications
Customer notification; complaint linkage.

### Related Scenarios
SCN-PROVOPS-014

### Source References
SM-PROVOPS-009

---

## FR-PROVOPS-023 — Walk-in Creation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Walk-in Appointment  
**Primary Actor:** Reception, Manager, Owner  
**Supporting Actors:** System  
**Scope:** Branch floor

### Requirement
The system must allow Walk-in creation by Owner, Manager or Reception with valid Branch, Professional, service and capacity.

### Business Purpose
Supports walk-in business without bypassing rules.

### Preconditions
Actors authorised; Branch operational.

### Trigger
User initiates walk-in.

### Expected Outcome
Walk-in created or validation fails visibly.

### Rules and Constraints
Authority matrix — DECIDED.

### Operational, Privacy and Audit Implications
Audit on creation.

### Related Scenarios
SCN-PROVOPS-015

### Source References
SM-PROVOPS-006

---

## FR-PROVOPS-024 — Walk-in Capacity Validation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Walk-in, Capacity  
**Primary Actor:** System  
**Supporting Actors:** Reception, Manager, Owner  
**Scope:** Walk-in creation

### Requirement
The system must validate Professional availability and capacity before Walk-in creation and must reject invalid walk-ins.

### Business Purpose
Prevents hidden double booking.

### Preconditions
Walk-in proposed.

### Trigger
Validation runs on create.

### Expected Outcome
Created only if capacity valid; else rejected.

### Rules and Constraints
No bypass of availability — DECIDED.

### Operational, Privacy and Audit Implications
RISK-PROVOPS-006.

### Related Scenarios
SCN-PROVOPS-015, SCN-PROVOPS-016

### Source References
SM-PROVOPS-006; RISK-PROVOPS-006

---

## FR-PROVOPS-025 — Walk-in Source Tracking

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Walk-in, Booking Source  
**Primary Actor:** System  
**Supporting Actors:** Reception, Manager, Owner  
**Scope:** Walk-in appointments

### Requirement
The system must mark Walk-in appointments with Walk-in source indicator and retain consistent history with Domain 10 and 12.

### Business Purpose
Distinguishes walk-in from online bookings.

### Preconditions
Walk-in created.

### Trigger
Creation succeeds.

### Expected Outcome
Source indicator present; history consistent.

### Rules and Constraints
Identification OQ-PROVOPS-008.

### Operational, Privacy and Audit Implications
Review eligibility per domains.

### Related Scenarios
SCN-PROVOPS-015

### Source References
SM-PROVOPS-006; Domain 10

---

## FR-PROVOPS-026 — Material Confirmed Booking Change Detection

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Material Change, Confirmed Booking  
**Primary Actor:** System  
**Supporting Actors:** Owner, Manager  
**Scope:** Confirmed bookings

### Requirement
The system must detect material changes to Confirmed Bookings: Professional, date, time, Branch, service composition, material duration.

### Business Purpose
Protects customer commitment.

### Preconditions
Confirmed Booking exists.

### Trigger
Provider proposes change.

### Expected Outcome
Material change identified before apply.

### Rules and Constraints
Material definition — DECIDED.

### Operational, Privacy and Audit Implications
Triggers customer-visible workflow.

### Related Scenarios
SCN-PROVOPS-017, SCN-PROVOPS-018, SCN-PROVOPS-019

### Source References
confirmed-booking-change-and-customer-commitment-policy.md; RISK-PROVOPS-009

---

## FR-PROVOPS-027 — Customer-visible Booking Change Event

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Customer-visible Change  
**Primary Actor:** System  
**Supporting Actors:** Owner, Manager  
**Scope:** Material booking changes

### Requirement
The system must create customer-visible change event, audit event and notification pathway for every material Confirmed Booking change.

### Business Purpose
Customer transparency on commitment changes.

### Preconditions
Material change detected.

### Trigger
Change submitted.

### Expected Outcome
Events and notifications created.

### Rules and Constraints
No silent material change — DECIDED; timing OQ-PROVOPS-011.

### Operational, Privacy and Audit Implications
Domain 12 notifications.

### Related Scenarios
SCN-PROVOPS-017, SCN-PROVOPS-018

### Source References
RISK-PROVOPS-009

---

## FR-PROVOPS-028 — No Silent Professional Reassignment

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Professional Reassignment  
**Primary Actor:** System  
**Supporting Actors:** Owner, Manager  
**Scope:** Confirmed bookings

### Requirement
The system must block silent Professional reassignment on Confirmed Bookings including post-confirmation substitution under Any Suitable Professional.

### Business Purpose
Customer chose or accepted assignment context.

### Preconditions
Reassignment proposed on confirmed booking.

### Trigger
Change attempted.

### Expected Outcome
Workflow required or change blocked.

### Rules and Constraints
Any Suitable Professional rule — DECIDED.

### Operational, Privacy and Audit Implications
Customer acceptance OQ-PROVOPS-009.

### Related Scenarios
SCN-PROVOPS-017

### Source References
confirmed-booking-change-and-customer-commitment-policy.md

---

## FR-PROVOPS-029 — No Silent Schedule-caused Cancellation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Schedule Conflict, Confirmed Booking  
**Primary Actor:** System  
**Supporting Actors:** Owner, Manager, Professional  
**Scope:** Schedule and leave changes

### Requirement
The system must not silently cancel Confirmed Bookings due to schedule, leave or blocked-time changes and must create operational conflict records instead.

### Business Purpose
Protects customers from hidden cancellations.

### Preconditions
Schedule change overlaps confirmed booking.

### Trigger
Leave or schedule saved.

### Expected Outcome
Conflict record created; booking intact until explicit resolution.

### Rules and Constraints
Explicit resolution — DECIDED; automated reassignment OUT_OF_SCOPE V1.

### Operational, Privacy and Audit Implications
Customer notification on resolution; RISK-PROVOPS-010.

### Related Scenarios
SCN-PROVOPS-027, SCN-PROVOPS-028

### Source References
SM-PROVOPS-013; schedule-leave-availability-and-operational-conflict-model.md

---

## FR-PROVOPS-030 — Customer Context Visibility Limitation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Customer Context, Data Minimisation  
**Primary Actor:** System  
**Supporting Actors:** All Provider roles  
**Scope:** Customer data access

### Requirement
The system must limit Provider customer access to purpose-defined contexts per role and must block cross-provider history, platform risk records and private Complaint notes.

### Business Purpose
Privacy and trust.

### Preconditions
Customer has booking relationship.

### Trigger
Provider user requests customer data.

### Expected Outcome
Only permitted fields visible.

### Rules and Constraints
Matrices — DECIDED; Domain 03/12 alignment.

### Operational, Privacy and Audit Implications
RISK-PROVOPS-012, RISK-PROVOPS-013.

### Related Scenarios
SCN-PROVOPS-022, SCN-PROVOPS-034

### Source References
customer-context-operational-notes-and-data-minimisation-model.md

---

## FR-PROVOPS-031 — Purpose-limited Operational Notes

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Operational Notes  
**Primary Actor:** Owner, Manager, Reception, Professional  
**Supporting Actors:** System  
**Scope:** Booking-specific notes

### Requirement
The system must allow only purpose-limited operational notes that are booking-specific, delivery-relevant, attributable and timestamped, and must reject invalid profiling patterns.

### Business Purpose
Operational context without CRM profiling.

### Preconditions
Active booking.

### Trigger
User creates note.

### Expected Outcome
Valid note saved; invalid rejected.

### Rules and Constraints
No unrestricted profiling V1 — DECIDED; retention OQ-PROVOPS-012.

### Operational, Privacy and Audit Implications
RISK-PROVOPS-012; scope visibility.

### Related Scenarios
SCN-PROVOPS-020, SCN-PROVOPS-021

### Source References
SM-PROVOPS-014

---

## FR-PROVOPS-032 — Team Invitation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Team Invitation  
**Primary Actor:** Owner, delegated Manager  
**Supporting Actors:** Invitee  
**Scope:** Provider Organisation

### Requirement
The system must support team invitations including Organisation, Branch scope, role, permission scope, invited-by, status and expiration boundary.

### Business Purpose
Controlled team growth.

### Preconditions
Owner or delegated Manager.

### Trigger
Invitation sent.

### Expected Outcome
Invitation record created; Reception cannot invite by default — DECIDED.

### Rules and Constraints
Expiry OQ-PROVOPS-013.

### Operational, Privacy and Audit Implications
Audit on invite.

### Related Scenarios
SCN-PROVOPS-023

### Source References
SM-PROVOPS-010

---

## FR-PROVOPS-033 — Role Delegation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Role Delegation, Manager  
**Primary Actor:** Owner  
**Supporting Actors:** Manager  
**Scope:** Provider Organisation

### Requirement
The system must allow Owner to delegate limited operational roles to Manager within defined limits and must block undelegated high-risk grants.

### Business Purpose
Scalable operations governance.

### Preconditions
Owner active.

### Trigger
Delegation configured.

### Expected Outcome
Manager permissions updated with audit.

### Rules and Constraints
High-risk roles defined — DECIDED; limits OQ-PROVOPS-014.

### Operational, Privacy and Audit Implications
RISK-PROVOPS-014.

### Related Scenarios
SCN-PROVOPS-024

### Source References
SM-PROVOPS-011

---

## FR-PROVOPS-034 — Finance Access Delegation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Finance Access  
**Primary Actor:** Owner  
**Supporting Actors:** Finance Access user  
**Scope:** Organisation finance scope

### Requirement
The system must allow only Owner to grant or revoke Finance Access with auditable record.

### Business Purpose
Finance visibility is high-risk.

### Preconditions
Owner active.

### Trigger
Grant or revoke requested.

### Expected Outcome
Finance Access updated; Manager cannot grant without delegation — DECIDED.

### Rules and Constraints
Owner-only grant — DECIDED.

### Operational, Privacy and Audit Implications
Audit required on grant and revoke.

### Related Scenarios
SCN-PROVOPS-025, SCN-PROVOPS-026

### Source References
SM-PROVOPS-011; provider-finance-summary-and-role-scope-boundary.md

---

## FR-PROVOPS-035 — Role Revocation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Role Revocation  
**Primary Actor:** Owner, delegated Manager  
**Supporting Actors:** Affected user  
**Scope:** Team membership

### Requirement
The system must support auditable role revocation stopping unauthorised access while preserving historical records.

### Business Purpose
Security on team changes.

### Preconditions
Active role assignment.

### Trigger
Revocation initiated.

### Expected Outcome
Access stopped; history preserved.

### Rules and Constraints
Audit — DECIDED.

### Operational, Privacy and Audit Implications
RISK-PROVOPS-015.

### Related Scenarios
SCN-PROVOPS-026

### Source References
SM-PROVOPS-011

---

## FR-PROVOPS-036 — Professional Offboarding

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Offboarding, Professional  
**Primary Actor:** Owner, delegated Manager  
**Supporting Actors:** Professional  
**Scope:** Team membership

### Requirement
The system must offboard Professionals by stopping future availability and access, preserving historical records, protecting confirmed bookings and creating conflicts where resolution required.

### Business Purpose
Safe departure without data loss.

### Preconditions
Removal initiated.

### Trigger
Offboarding workflow.

### Expected Outcome
Access stopped; bookings protected; conflicts surfaced.

### Rules and Constraints
No historical erasure — DECIDED.

### Operational, Privacy and Audit Implications
RISK-PROVOPS-016, RISK-PROVOPS-017.

### Related Scenarios
SCN-PROVOPS-032

### Source References
SM-PROVOPS-012

---

## FR-PROVOPS-037 — Schedule Management

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Schedule, Branch Operations  
**Primary Actor:** Owner, Manager  
**Supporting Actors:** System  
**Scope:** Branch and team schedules

### Requirement
The system must allow Owner and authorised Manager to manage Branch operational rules and team schedules; Professional manages own availability within boundaries.

### Business Purpose
Operational time governance.

### Preconditions
Roles assigned.

### Trigger
Schedule change submitted.

### Expected Outcome
Schedule updated per authority; Reception blocked by default — DECIDED.

### Rules and Constraints
Domain 10 conflict rules.

### Operational, Privacy and Audit Implications
Conflict detection; audit.

### Related Scenarios
SCN-PROVOPS-027, SCN-PROVOPS-028

### Source References
schedule-leave-availability-and-operational-conflict-model.md

---

## FR-PROVOPS-038 — Leave Management

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Leave, Professional Availability  
**Primary Actor:** Professional, Owner, Manager  
**Supporting Actors:** System  
**Scope:** Professional availability

### Requirement
The system must allow Professional leave and blocked time within authorised boundaries with conflict detection against Confirmed Bookings.

### Business Purpose
Time off without silent customer harm.

### Preconditions
Professional authorised.

### Trigger
Leave submitted.

### Expected Outcome
Leave recorded; conflicts if overlap.

### Rules and Constraints
No silent cancellation — DECIDED; approval OQ-PROVOPS-015.

### Operational, Privacy and Audit Implications
SM-PROVOPS-013.

### Related Scenarios
SCN-PROVOPS-027

### Source References
SM-PROVOPS-013

---

## FR-PROVOPS-039 — Operational Conflict Detection

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Operational Conflict  
**Primary Actor:** System  
**Supporting Actors:** Owner, Manager  
**Scope:** Schedule and bookings

### Requirement
The system must detect schedule-booking conflicts, surface them to authorised users and require explicit resolution.

### Business Purpose
Forces visible resolution.

### Preconditions
Overlap exists.

### Trigger
Schedule or leave saved.

### Expected Outcome
Conflict record visible; not auto-resolved by silent cancel.

### Rules and Constraints
Explicit resolution — DECIDED; actions OQ-PROVOPS-016.

### Operational, Privacy and Audit Implications
RISK-PROVOPS-011.

### Related Scenarios
SCN-PROVOPS-027, SCN-PROVOPS-028

### Source References
SM-PROVOPS-013

---

## FR-PROVOPS-040 — Service Setting Authority

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Service Management  
**Primary Actor:** Owner, delegated Manager  
**Supporting Actors:** System  
**Scope:** Service catalogue

### Requirement
The system must restrict service price, duration, booking mode and client eligibility changes to Owner and delegated Manager; Reception denied by default.

### Business Purpose
Protects catalogue integrity.

### Preconditions
Service exists.

### Trigger
Change attempted.

### Expected Outcome
Permitted or denied per role.

### Rules and Constraints
Domain 09 rules — DECIDED.

### Operational, Privacy and Audit Implications
RISK-PROVOPS-018; audit on high-impact.

### Related Scenarios
SCN-PROVOPS-029

### Source References
SM-PROVOPS-015; provider-service-portfolio-and-public-profile-operations-model.md

---

## FR-PROVOPS-041 — Portfolio Authority

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Portfolio  
**Primary Actor:** Owner, Professional  
**Supporting Actors:** Manager when delegated  
**Scope:** Public portfolio content

### Requirement
The system must allow Owner organisation Portfolio and Professional own Portfolio within moderation rules; Reception denied by default.

### Business Purpose
Controlled public content.

### Preconditions
Portfolio item edited.

### Trigger
Submit or publish.

### Expected Outcome
Content per authority and moderation.

### Rules and Constraints
OQ-PROVOPS-017.

### Operational, Privacy and Audit Implications
RISK-PROVOPS-019.

### Related Scenarios
SCN-PROVOPS-030

### Source References
SM-PROVOPS-015

---

## FR-PROVOPS-042 — Reception Price and Policy Restriction

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Reception Restrictions  
**Primary Actor:** System  
**Supporting Actors:** Reception  
**Scope:** Service and policy settings

### Requirement
The system must deny Reception default access to modify prices, duration, booking mode, client eligibility, public Portfolio and public Provider profile.

### Business Purpose
Front desk cannot alter commercial terms.

### Preconditions
Reception role.

### Trigger
Modification attempted.

### Expected Outcome
Action denied.

### Rules and Constraints
Explicit restriction — DECIDED.

### Operational, Privacy and Audit Implications
RISK-PROVOPS-018.

### Related Scenarios
SCN-PROVOPS-029

### Source References
provider-service-portfolio-and-public-profile-operations-model.md

---

## FR-PROVOPS-043 — Finance Scope Auditability

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Finance Audit  
**Primary Actor:** System  
**Supporting Actors:** Finance Access user, Owner  
**Scope:** Finance summary access

### Requirement
The system must audit finance summary access and sensitive finance actions per Domain 11 within Provider App scope.

### Business Purpose
Detects finance data misuse.

### Preconditions
Finance action or view.

### Trigger
User accesses finance.

### Expected Outcome
Audit record created.

### Rules and Constraints
Scoped audit — DECIDED.

### Operational, Privacy and Audit Implications
RISK-PROVOPS-019, RISK-PROVOPS-022.

### Related Scenarios
SCN-PROVOPS-025

### Source References
provider-finance-summary-and-role-scope-boundary.md; Domain 11

---

## FR-PROVOPS-044 — Historical Operational Record Preservation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Audit, History  
**Primary Actor:** System  
**Supporting Actors:** Owner, Platform Operations  
**Scope:** All provider operations

### Requirement
The system must preserve historical booking, attendance, team, operational, financial and audit records across offboarding, role changes and Organisation archive.

### Business Purpose
Legal, dispute and business continuity.

### Preconditions
Operational event occurred.

### Trigger
Offboarding, archive or role change.

### Expected Outcome
Records retained and retrievable per policy.

### Rules and Constraints
No erasure on Professional removal — DECIDED.

### Operational, Privacy and Audit Implications
Archive scenario preserves audit — SCN-PROVOPS-033.

### Related Scenarios
SCN-PROVOPS-032, SCN-PROVOPS-033

### Source References
SM-PROVOPS-012; team-invitation-role-delegation-and-offboarding-model.md

---

## FR-PROVOPS-045 — Provider Organisation Archive with Record Preservation

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Organisation Archive  
**Primary Actor:** Owner  
**Supporting Actors:** Platform Operations  
**Scope:** Provider Organisation lifecycle

### Requirement
The system must support Owner-initiated Organisation archive that stops future operations while preserving audit and historical records accessible per policy.

### Business Purpose
Business closure without data destruction.

### Preconditions
Owner authorised; Organisation eligible for archive per Domain 07.

### Trigger
Archive requested.

### Expected Outcome
Operations stopped; history preserved.

### Rules and Constraints
Exact archive rules Domain 07; audit retained — DECIDED intent.

### Operational, Privacy and Audit Implications
Operations and finance historical access bounded.

### Related Scenarios
SCN-PROVOPS-033

### Source References
Domain 07; FR-PROVOPS-044

---

