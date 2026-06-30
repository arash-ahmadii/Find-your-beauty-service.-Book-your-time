# Scenario and Acceptance Catalog — Provider Operating System, Team Workflows and Daily Operations

**Status:** `DECIDED` (catalog format)  
**ID Prefix:** `SCN-PROVOPS-`  
**Domain:** `13-provider-operating-system-team-workflows-and-daily-operations-model`

---

## SCN-PROVOPS-001 — Independent Professional Enters Provider Setup Mode After Self-registration

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Independent Professional Owner  
**Supporting Actors:** System  
**Related Requirements:** FR-PROVOPS-001, FR-PROVOPS-002

### Goal
Complete initial provider setup after self-registration.

### Preconditions
User registered as independent Professional; Organisation in Draft.

### Trigger
User opens Provider App first time.

### Steps
1. System detects Draft state
2. System presents Setup Mode with checklist
3. User sees organisation profile and readiness items

### Expected Outcome
Setup Mode active with checklist; no Live Operations.

### Required Side Effects
SM-PROVOPS-001 In Progress; no public discovery.

### Negative Checks
Live Operations must not open; empty dashboard must not appear.

### Open Decisions
OQ-PROVOPS-001

### Source References
SM-PROVOPS-001; FR-PROVOPS-001

---

## SCN-PROVOPS-002 — Salon Owner Completes Enough Setup Work to Become Publication-ready

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Salon Owner  
**Supporting Actors:** System  
**Related Requirements:** FR-PROVOPS-002, FR-PROVOPS-003

### Goal
Reach publication readiness threshold.

### Preconditions
Salon Organisation in Setup Mode; verification progressing.

### Trigger
Owner completes checklist items.

### Steps
1. Owner completes profile, Branch, services, schedules
2. System marks items complete
3. System indicates publication readiness pending verification

### Expected Outcome
Ready for publication review when rules satisfied.

### Required Side Effects
Checklist progress audited; verification state unchanged until Domain 07.

### Negative Checks
Public discovery before Published must not occur.

### Open Decisions
OQ-PROVOPS-001, OQ-PROVOPS-002

### Source References
provider-setup-readiness-and-live-operations-model.md

---

## SCN-PROVOPS-003 — Provider Remains Pending Verification and Cannot Enter Public Discovery

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** exception path  
**Primary Actor:** Salon Owner  
**Supporting Actors:** System, Platform Operations  
**Related Requirements:** FR-PROVOPS-003

### Goal
Remain non-discoverable while pending verification.

### Preconditions
Organisation Pending Verification.

### Trigger
Customer search attempted — Domain 08.

### Steps
1. Organisation stays Pending Verification
2. Setup Mode remains primary
3. Public discovery excludes organisation

### Expected Outcome
Organisation not publicly discoverable.

### Required Side Effects
No map or search listing — Domain 08.

### Negative Checks
Live Operations must not imply public listing.

### Open Decisions
OQ-PROVOPS-002

### Source References
Domain 07; RISK-PROVOPS-005

---

## SCN-PROVOPS-004 — Published Salon Owner Opens Today Operations for Authorised Branch

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Salon Owner  
**Supporting Actors:** System  
**Related Requirements:** FR-PROVOPS-003, FR-PROVOPS-010, FR-PROVOPS-011

### Goal
View branch daily operational picture.

### Preconditions
Organisation Published; Branch authorised.

### Trigger
Owner selects Branch and opens Today Operations.

### Steps
1. Owner selects Branch
2. Opens Today Operations
3. System shows appointments, arrivals, conflicts per matrix

### Expected Outcome
Today Operations displays branch operational items.

### Required Side Effects
SM-PROVOPS-002 Operational; SM-PROVOPS-003 Selected.

### Negative Checks
Finance ledger must not appear; other Branch data hidden.

### Open Decisions


### Source References
today-operations-reception-desk-and-my-day-model.md

---

## SCN-PROVOPS-005 — Manager Switches Between Authorised Branch Contexts

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Manager  
**Supporting Actors:** System  
**Related Requirements:** FR-PROVOPS-006, FR-PROVOPS-010

### Goal
Operate multiple delegated Branches.

### Preconditions
Manager delegated to Branch A and B.

### Trigger
Manager switches Branch context.

### Steps
1. Manager on Branch A Today Operations
2. Manager selects Branch B
3. Data refreshes to Branch B scope

### Expected Outcome
Only selected Branch data visible.

### Required Side Effects
Audit on context switch for high-risk actions.

### Negative Checks
Branch C data must not appear.

### Open Decisions
OQ-PROVOPS-014

### Source References
SM-PROVOPS-003; RISK-PROVOPS-021

---

## SCN-PROVOPS-006 — Reception Opens Reception Desk and Sees Next Arrivals

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Reception  
**Supporting Actors:** System  
**Related Requirements:** FR-PROVOPS-007, FR-PROVOPS-012

### Goal
Coordinate front-desk arrivals.

### Preconditions
Reception role for Branch; Published org.

### Trigger
Reception opens Reception Desk.

### Steps
1. Reception opens desk workspace
2. System shows next arrivals and queue
3. Customer contact context limited to purpose

### Expected Outcome
Arrivals and queue visible per policy.

### Required Side Effects
SM-PROVOPS-004 Upcoming items.

### Negative Checks
Settlement or ownership settings must not display.

### Open Decisions
OQ-PROVOPS-004

### Source References
RISK-PROVOPS-001

---

## SCN-PROVOPS-007 — Professional Opens My Day and Sees Only Own Appointments by Default

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Professional  
**Supporting Actors:** System  
**Related Requirements:** FR-PROVOPS-008, FR-PROVOPS-013, FR-PROVOPS-015

### Goal
View own daily schedule.

### Preconditions
Professional with appointments today.

### Trigger
Professional opens My Day.

### Steps
1. Professional opens My Day
2. System lists own appointments only
3. Service and customer context limited

### Expected Outcome
Own appointments visible; colleagues hidden.

### Required Side Effects
SM-PROVOPS-005 Visible for own appointments.

### Negative Checks
Other Professional calendars must not display.

### Open Decisions


### Source References
RISK-PROVOPS-002

---

## SCN-PROVOPS-008 — Finance Access Opens Finance Summary Without Gaining Team-management Access

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Finance Access user  
**Supporting Actors:** Owner, System  
**Related Requirements:** FR-PROVOPS-009, FR-PROVOPS-014

### Goal
View permitted finance summary.

### Preconditions
Finance Access granted by Owner.

### Trigger
User opens finance summary.

### Steps
1. User opens finance area
2. Summary displays per scope
3. User attempts team invite — denied

### Expected Outcome
Finance summary only; team management denied.

### Required Side Effects
Finance audit record.

### Negative Checks
Calendar, service edit, team invite must be denied.

### Open Decisions
OQ-PROVOPS-019

### Source References
RISK-PROVOPS-003

---

## SCN-PROVOPS-009 — Reception Checks In an Arriving Customer

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Reception  
**Supporting Actors:** Customer, System  
**Related Requirements:** FR-PROVOPS-017

### Goal
Record customer arrival.

### Preconditions
Confirmed appointment; customer arrived.

### Trigger
Reception performs Check-in.

### Steps
1. Reception locates appointment in desk
2. Performs Check-in
3. Attendance updates to Checked In

### Expected Outcome
Customer checked in with audit.

### Required Side Effects
SM-PROVOPS-007; Today/Reception views update.

### Negative Checks
Professional must not be required for check-in.

### Open Decisions
OQ-PROVOPS-005

### Source References
RISK-PROVOPS-007

---

## SCN-PROVOPS-010 — Professional Marks an Appointment In Service

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Professional  
**Supporting Actors:** System  
**Related Requirements:** FR-PROVOPS-018

### Goal
Start service delivery.

### Preconditions
Appointment checked in.

### Trigger
Professional marks In Service.

### Steps
1. Professional opens appointment in My Day
2. Records In Service
3. Status updates across operational views

### Expected Outcome
In Service state with audit.

### Required Side Effects
SM-PROVOPS-007; daily views show in progress.

### Negative Checks
Reception must not be sole authority for In Service.

### Open Decisions


### Source References
attendance-service-delivery-no-show-and-walk-in-operations-model.md

---

## SCN-PROVOPS-011 — Professional Marks an Appointment Completed

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Professional  
**Supporting Actors:** System  
**Related Requirements:** FR-PROVOPS-019

### Goal
Complete service delivery.

### Preconditions
Appointment in service.

### Trigger
Professional marks Completed.

### Steps
1. Professional records Completed
2. Attendance finalised
3. Review eligibility evaluated per Domain 12

### Expected Outcome
Completed with audit; review rules apply.

### Required Side Effects
SM-PROVOPS-007; payment context per Domain 11.

### Negative Checks
False completion without delivery path must be auditable.

### Open Decisions


### Source References
Domain 10, Domain 12

---

## SCN-PROVOPS-012 — Reception Flags a Suspected Customer No-show

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** exception path  
**Primary Actor:** Reception  
**Supporting Actors:** Manager, System  
**Related Requirements:** FR-PROVOPS-020

### Goal
Escalate absent customer without finalising.

### Preconditions
Appointment past arrival window.

### Trigger
Reception flags no-show.

### Steps
1. Reception flags suspected no-show
2. Item enters review queue
3. Status remains not finalised

### Expected Outcome
Flag recorded; awaiting Manager/Owner.

### Required Side Effects
SM-PROVOPS-008 Flagged.

### Negative Checks
Reception must not finalise Customer No-show by default.

### Open Decisions
OQ-PROVOPS-006

### Source References
RISK-PROVOPS-008

---

## SCN-PROVOPS-013 — Manager Finalises Customer No-show

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Manager  
**Supporting Actors:** System, Customer  
**Related Requirements:** FR-PROVOPS-021

### Goal
Record customer no-show officially.

### Preconditions
No-show flagged or review open.

### Trigger
Manager finalises.

### Steps
1. Manager reviews flag
2. Finalises Customer No-show
3. Notifications per Domain 12

### Expected Outcome
Customer No-show state with audit.

### Required Side Effects
SM-PROVOPS-008 Finalised; no V1 auto-punishment.

### Negative Checks
Reception-only finalise must not succeed by default.

### Open Decisions
OQ-PROVOPS-006

### Source References
Domain 10, Domain 12

---

## SCN-PROVOPS-014 — Owner Records Provider No-show with Audit Context

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Owner  
**Supporting Actors:** System  
**Related Requirements:** FR-PROVOPS-022

### Goal
Record provider delivery failure.

### Preconditions
Provider cannot deliver service.

### Trigger
Owner records Provider No-show.

### Steps
1. Owner documents context
2. Finalises Provider No-show
3. Audit and notifications triggered

### Expected Outcome
Provider No-show finalised.

### Required Side Effects
SM-PROVOPS-009; complaint path available.

### Negative Checks
Reception or Professional finalise must be denied.

### Open Decisions
OQ-PROVOPS-007

### Source References


---

## SCN-PROVOPS-015 — Reception Creates Walk-in Appointment with Valid Professional and Capacity

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Reception  
**Supporting Actors:** System  
**Related Requirements:** FR-PROVOPS-023, FR-PROVOPS-024, FR-PROVOPS-025

### Goal
Serve walk-in customer.

### Preconditions
Professional available; capacity free.

### Trigger
Reception creates walk-in.

### Steps
1. Reception initiates walk-in
2. System validates capacity and Professional
3. Walk-in created with Walk-in source

### Expected Outcome
Walk-in on calendar with source indicator.

### Required Side Effects
SM-PROVOPS-006 Created; audit.

### Negative Checks
Double booking must not occur.

### Open Decisions
OQ-PROVOPS-008

### Source References
RISK-PROVOPS-006

---

## SCN-PROVOPS-016 — Reception Attempts to Create Walk-in Without Valid Capacity

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** negative test  
**Primary Actor:** Reception  
**Supporting Actors:** System  
**Related Requirements:** FR-PROVOPS-024

### Goal
Prevent invalid walk-in.

### Preconditions
No capacity or Professional unavailable.

### Trigger
Reception attempts walk-in.

### Steps
1. Reception enters walk-in details
2. Validation fails
3. Creation rejected with reason

### Expected Outcome
No walk-in created.

### Required Side Effects
Conflict not hidden.

### Negative Checks
Silent bypass of availability must not occur.

### Open Decisions


### Source References
RISK-PROVOPS-006

---

## SCN-PROVOPS-017 — Owner Changes Professional on a Confirmed Booking

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Owner  
**Supporting Actors:** Customer, System  
**Related Requirements:** FR-PROVOPS-026, FR-PROVOPS-027, FR-PROVOPS-028

### Goal
Reassign Professional with customer visibility.

### Preconditions
Confirmed Booking exists.

### Trigger
Owner changes assigned Professional.

### Steps
1. System detects material change
2. Customer-visible event created
3. Notification sent; acceptance if required

### Expected Outcome
Change workflow completed per policy.

### Required Side Effects
Audit; Domain 12 notification.

### Negative Checks
Silent reassignment must not occur.

### Open Decisions
OQ-PROVOPS-009, OQ-PROVOPS-011

### Source References
RISK-PROVOPS-009

---

## SCN-PROVOPS-018 — Manager Attempts to Change Appointment Time Without Customer-visible Event

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** negative test  
**Primary Actor:** Manager  
**Supporting Actors:** System  
**Related Requirements:** FR-PROVOPS-027

### Goal
Block silent time change.

### Preconditions
Confirmed Booking exists.

### Trigger
Manager changes time without workflow.

### Steps
1. Manager attempts direct time edit
2. System blocks or forces change workflow
3. No silent apply

### Expected Outcome
Change not applied silently.

### Required Side Effects
Material change detection.

### Negative Checks
Customer-visible event must be created for material change.

### Open Decisions
OQ-PROVOPS-011

### Source References
RISK-PROVOPS-009

---

## SCN-PROVOPS-019 — Professional Attempts to Change Branch for a Confirmed Booking

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** negative test  
**Primary Actor:** Professional  
**Supporting Actors:** System  
**Related Requirements:** FR-PROVOPS-026, FR-PROVOPS-028

### Goal
Prevent unauthorised material change.

### Preconditions
Confirmed Booking at Branch A.

### Trigger
Professional attempts Branch change.

### Steps
1. Professional attempts Branch change
2. System denies or escalates to authorised workflow
3. No silent change

### Expected Outcome
Branch unchanged without proper authority and workflow.

### Required Side Effects
Authority enforcement.

### Negative Checks
Silent Branch change must not succeed.

### Open Decisions
OQ-PROVOPS-009, OQ-PROVOPS-010

### Source References


---

## SCN-PROVOPS-020 — Owner Creates Booking-specific Operational Note with Valid Purpose

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Owner  
**Supporting Actors:** System  
**Related Requirements:** FR-PROVOPS-031

### Goal
Record delivery-relevant note.

### Preconditions
Active booking.

### Trigger
Owner adds operational note.

### Steps
1. Owner enters booking-specific note
2. System validates purpose
3. Note saved with author and timestamp

### Expected Outcome
Note visible to scoped roles.

### Required Side Effects
SM-PROVOPS-014 Active.

### Negative Checks
Invalid profiling content must not save.

### Open Decisions
OQ-PROVOPS-012

### Source References
customer-context-operational-notes-and-data-minimisation-model.md

---

## SCN-PROVOPS-021 — Reception Attempts to Create Subjective Free-form Customer Profiling Note

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** negative test  
**Primary Actor:** Reception  
**Supporting Actors:** System  
**Related Requirements:** FR-PROVOPS-031

### Goal
Block profiling notes.

### Preconditions
Active booking.

### Trigger
Reception enters subjective label note.

### Steps
1. Reception enters profiling content
2. System rejects note
3. User informed of policy

### Expected Outcome
Note not saved.

### Required Side Effects
No CRM profiling created.

### Negative Checks
Discriminatory or subjective labels must not persist.

### Open Decisions
OQ-PROVOPS-012

### Source References
RISK-PROVOPS-012

---

## SCN-PROVOPS-022 — Professional Attempts to View Unrelated Customer History

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** negative test  
**Primary Actor:** Professional  
**Supporting Actors:** System  
**Related Requirements:** FR-PROVOPS-030

### Goal
Enforce customer data boundaries.

### Preconditions
Customer booked with colleague.

### Trigger
Professional searches unrelated history.

### Steps
1. Professional requests broad customer history
2. System returns only permitted scope
3. Unrelated history withheld

### Expected Outcome
Only permitted context visible.

### Required Side Effects
Access control enforced.

### Negative Checks
Cross-Professional unrelated history must not display.

### Open Decisions


### Source References
RISK-PROVOPS-002, RISK-PROVOPS-013

---

## SCN-PROVOPS-023 — Owner Invites Professional to One Branch

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Owner  
**Supporting Actors:** Professional invitee, System  
**Related Requirements:** FR-PROVOPS-032

### Goal
Add team member to Branch.

### Preconditions
Owner active.

### Trigger
Owner sends invitation.

### Steps
1. Owner specifies Branch, role Professional
2. Invitation sent with scope metadata
3. Status Sent

### Expected Outcome
Invitation record complete.

### Required Side Effects
SM-PROVOPS-010 Sent; audit.

### Negative Checks
Reception invite must not succeed by default.

### Open Decisions
OQ-PROVOPS-013

### Source References


---

## SCN-PROVOPS-024 — Manager Attempts to Grant Finance Access Without Delegated Authority

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** negative test  
**Primary Actor:** Manager  
**Supporting Actors:** System  
**Related Requirements:** FR-PROVOPS-033, FR-PROVOPS-034

### Goal
Prevent privilege escalation.

### Preconditions
Manager without Finance delegation.

### Trigger
Manager attempts Finance Access grant.

### Steps
1. Manager attempts grant
2. System denies
3. Audit records attempt

### Expected Outcome
Finance Access not granted.

### Required Side Effects
Security event logged.

### Negative Checks
Undelegated grant must not succeed.

### Open Decisions
OQ-PROVOPS-014

### Source References
RISK-PROVOPS-014

---

## SCN-PROVOPS-025 — Owner Grants Finance Access with Audit Record

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Owner  
**Supporting Actors:** Finance Access user, System  
**Related Requirements:** FR-PROVOPS-034, FR-PROVOPS-043

### Goal
Delegate finance visibility.

### Preconditions
Owner active.

### Trigger
Owner grants Finance Access.

### Steps
1. Owner grants role with scope
2. Audit record created
3. User gains finance summary only

### Expected Outcome
Finance Access active; operational admin denied.

### Required Side Effects
SM-PROVOPS-011 Active.

### Negative Checks
Calendar or team authority must not be granted.

### Open Decisions
OQ-PROVOPS-019

### Source References
RISK-PROVOPS-003

---

## SCN-PROVOPS-026 — Owner Revokes Finance Access

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Owner  
**Supporting Actors:** Finance Access user, System  
**Related Requirements:** FR-PROVOPS-035

### Goal
Remove finance visibility.

### Preconditions
User has Finance Access.

### Trigger
Owner revokes.

### Steps
1. Owner revokes Finance Access
2. Access stops immediately
3. Audit preserved

### Expected Outcome
User loses finance summary access.

### Required Side Effects
SM-PROVOPS-011 Revoked.

### Negative Checks
Continued finance access after revoke must not occur.

### Open Decisions


### Source References
RISK-PROVOPS-015

---

## SCN-PROVOPS-027 — Professional Submits Leave that Conflicts with Existing Confirmed Bookings

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** exception path  
**Primary Actor:** Professional  
**Supporting Actors:** Manager, System  
**Related Requirements:** FR-PROVOPS-038, FR-PROVOPS-039, FR-PROVOPS-029

### Goal
Submit leave with conflict surfacing.

### Preconditions
Confirmed bookings during proposed leave.

### Trigger
Professional submits leave.

### Steps
1. Professional submits leave period
2. System detects overlap
3. Conflict record created; bookings not silently cancelled

### Expected Outcome
Conflict visible; bookings protected.

### Required Side Effects
SM-PROVOPS-013 Detected.

### Negative Checks
Silent cancellation must not occur.

### Open Decisions
OQ-PROVOPS-015, OQ-PROVOPS-016

### Source References
RISK-PROVOPS-010, RISK-PROVOPS-011

---

## SCN-PROVOPS-028 — Manager Resolves Operational Schedule Conflict Without Silent Cancellation

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Manager  
**Supporting Actors:** Customer, System  
**Related Requirements:** FR-PROVOPS-029, FR-PROVOPS-039

### Goal
Resolve conflict explicitly.

### Preconditions
Conflict from leave overlaps booking.

### Trigger
Manager resolves conflict.

### Steps
1. Manager reviews conflict
2. Chooses explicit resolution path
3. Customer notified if booking changes

### Expected Outcome
Conflict Resolved; audit complete.

### Required Side Effects
SM-PROVOPS-013 Resolved; notification Domain 12.

### Negative Checks
Silent auto-cancel must not occur.

### Open Decisions
OQ-PROVOPS-016

### Source References
RISK-PROVOPS-011

---

## SCN-PROVOPS-029 — Reception Attempts to Modify Service Price or Client Eligibility

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** negative test  
**Primary Actor:** Reception  
**Supporting Actors:** System  
**Related Requirements:** FR-PROVOPS-040, FR-PROVOPS-042

### Goal
Block unauthorised catalogue edits.

### Preconditions
Reception role active.

### Trigger
Reception attempts price change.

### Steps
1. Reception opens service settings
2. Attempts price or eligibility edit
3. System denies

### Expected Outcome
No catalogue change.

### Required Side Effects
Authority enforcement.

### Negative Checks
Price, eligibility, portfolio edits must be denied.

### Open Decisions


### Source References
RISK-PROVOPS-018

---

## SCN-PROVOPS-030 — Professional Updates Eligible Own Portfolio Content Within Permitted Scope

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Professional  
**Supporting Actors:** System  
**Related Requirements:** FR-PROVOPS-041

### Goal
Maintain own public portfolio.

### Preconditions
Professional authorised for portfolio.

### Trigger
Professional updates portfolio item.

### Steps
1. Professional edits own portfolio content
2. Moderation/publication rules applied
3. Content submitted or published per policy

### Expected Outcome
Portfolio updated within scope.

### Required Side Effects
SM-PROVOPS-015 lifecycle.

### Negative Checks
Organisation-wide portfolio edit must not occur without role.

### Open Decisions
OQ-PROVOPS-017

### Source References
RISK-PROVOPS-019

---

## SCN-PROVOPS-031 — Owner Changes Branch Public Profile Information Requiring Policy-compliant Publication Handling

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Owner  
**Supporting Actors:** System, Platform Operations  
**Related Requirements:** FR-PROVOPS-040, FR-PROVOPS-041

### Goal
Update public Branch profile safely.

### Preconditions
Published Branch.

### Trigger
Owner edits public profile.

### Steps
1. Owner changes Branch public details
2. Publication/moderation rules evaluated
3. Change audited

### Expected Outcome
Profile change handled per Domain 09/07.

### Required Side Effects
SM-PROVOPS-015; audit.

### Negative Checks
Bypass of verification must not occur.

### Open Decisions
OQ-PROVOPS-017

### Source References


---

## SCN-PROVOPS-032 — Professional Leaves Branch and Future Availability Stops While Historical Bookings Remain Preserved

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Owner  
**Supporting Actors:** Professional, System  
**Related Requirements:** FR-PROVOPS-036, FR-PROVOPS-044

### Goal
Offboard Professional safely.

### Preconditions
Professional with future availability and history.

### Trigger
Owner initiates offboarding.

### Steps
1. Owner removes Professional from Branch
2. Future availability stops; access revoked
3. Historical bookings and service records preserved

### Expected Outcome
Offboarding complete; conflicts surfaced if needed.

### Required Side Effects
SM-PROVOPS-012; historical preservation.

### Negative Checks
Record erasure must not occur.

### Open Decisions
OQ-PROVOPS-014

### Source References
RISK-PROVOPS-016, RISK-PROVOPS-017

---

## SCN-PROVOPS-033 — Owner Archives Provider Organisation While Audit and Historical Records Remain Available

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Owner  
**Supporting Actors:** Platform Operations, System  
**Related Requirements:** FR-PROVOPS-045, FR-PROVOPS-044

### Goal
Close operations preserving records.

### Preconditions
Owner authorised; org eligible for archive.

### Trigger
Owner requests archive.

### Steps
1. Owner initiates archive
2. Future operations stop
3. Historical and audit records retained per policy

### Expected Outcome
Organisation archived; records preserved.

### Required Side Effects
SM-PROVOPS-002 Suspended or equivalent.

### Negative Checks
Data destruction must not occur.

### Open Decisions


### Source References
Domain 07

---

## SCN-PROVOPS-034 — Provider-side User Attempts to Access Internal Platform Notes or Private Complaint Evidence

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** negative test  
**Primary Actor:** Manager  
**Supporting Actors:** System  
**Related Requirements:** FR-PROVOPS-030

### Goal
Block internal data exposure.

### Preconditions
Complaint with internal notes exists.

### Trigger
Provider user searches complaint evidence.

### Steps
1. User attempts access to platform-only notes
2. System denies
3. Only permitted customer context shown

### Expected Outcome
Internal notes not visible.

### Required Side Effects
Access denial audited.

### Negative Checks
Private Complaint evidence and platform moderation records must not display.

### Open Decisions


### Source References
RISK-PROVOPS-013

---

