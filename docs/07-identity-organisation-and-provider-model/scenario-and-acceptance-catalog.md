# Scenario and Acceptance Catalog — Identity, Organisation and Provider Model

**Status:** `DECIDED` (catalog format)  
**ID Prefix:** `SCN-IDORG-`

---

## SCN-IDORG-001 — Customer Browses Map Without Login

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Unregistered Visitor  
**Supporting Actors:** —  
**Related Requirements:** FR-IDORG-002

### Goal
Discover nearby beauty providers on the map without creating an account.

### Preconditions
- At least one Published Provider Organisation with eligible branch exists
- Visitor has Customer App installed

### Trigger
Visitor opens map view without logging in.

### Steps
1. Visitor opens Customer App
2. Visitor navigates to map without authentication
3. System displays public map pins for Published branches only
4. Visitor taps a pin and views public provider profile

### Expected Outcome
- Public pins and profiles visible
- No Account required
- No private customer data exposed

### Required Side Effects
- None for identity domain

### Negative Checks
- Draft or suspended providers not visible
- Private home addresses not shown as pins
- Individual professionals not shown as separate pins

### Open Decisions
None

### Source References
ADR-013; FR-IDORG-002; SM-IDORG-002

---

## SCN-IDORG-002 — Customer Creates Booking-Ready Account

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Visitor  
**Supporting Actors:** —  
**Related Requirements:** FR-IDORG-003, FR-IDORG-004

### Goal
Register an Account to enable booking and private customer actions.

### Preconditions
- Visitor has valid mobile number

### Trigger
Visitor attempts a login-required action or initiates registration.

### Steps
1. Visitor enters mobile number
2. System sends OTP
3. Visitor enters valid OTP
4. System creates Account and Person in Active state
5. Visitor may optionally link Apple identity

### Expected Outcome
- Active Account created
- Customer context available
- Session established

### Required Side Effects
- Registration audit event
- OTP delivery via SMS adapter — future

### Negative Checks
- Invalid OTP rejected
- No duplicate Person for same verified mobile — per OQ-IDORG-002

### Open Decisions
OQ-IDORG-002

### Source References
ADR-014; SM-IDORG-001; FR-IDORG-003

---

## SCN-IDORG-003 — One Person as Customer and Provider Owner

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Account Holder  
**Supporting Actors:** —  
**Related Requirements:** FR-IDORG-001, FR-IDORG-005

### Goal
Same person uses platform as customer and as salon owner without separate accounts.

### Preconditions
- Active Account with customer context
- Person not yet a provider

### Trigger
Account holder registers as provider while remaining a customer.

### Steps
1. Account holder books a service as customer (Customer App)
2. Account holder registers Provider Organisation (Provider App)
3. System assigns Owner role under same Account
4. Account holder switches between Customer App and Provider App contexts

### Expected Outcome
- Single Account, single Person
- Both customer and owner contexts active
- Permissions independent per app/context

### Required Side Effects
- Organisation creation audit
- No second Account created

### Negative Checks
- Owner context does not grant platform staff access
- Customer context does not grant provider management access

### Open Decisions
None

### Source References
FR-IDORG-001; identity-and-account-model.md

---

## SCN-IDORG-004 — Independent Professional Creates Organisation

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Account Holder  
**Supporting Actors:** —  
**Related Requirements:** FR-IDORG-005, FR-IDORG-014

### Goal
Solo beauty professional establishes provider presence as Independent Professional organisation.

### Preconditions
- Authenticated Account

### Trigger
Account holder selects independent professional registration.

### Steps
1. Account holder initiates provider registration
2. Selects Independent Professional organisation type
3. Enters organisation and branch (studio) details
4. System creates Provider Organisation in Draft with Owner assignment
5. Account holder may also assign self Professional role — ASSUMPTION

### Expected Outcome
- Draft organisation created
- Not publicly visible
- Same model as salon organisation type

### Required Side Effects
- Owner role at ORGANISATION scope
- Draft state audit

### Negative Checks
- Not treated as separate "independent" system entity
- No public map pin

### Open Decisions
None

### Source References
provider-organisation-and-branch-model.md; FR-IDORG-005

---

## SCN-IDORG-005 — Salon Owner Creates Organisation With One Branch

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Account Holder  
**Supporting Actors:** —  
**Related Requirements:** FR-IDORG-005, FR-IDORG-012, FR-IDORG-013

### Goal
Salon owner establishes multi-professional business with one initial branch.

### Preconditions
- Authenticated Account

### Trigger
Salon owner completes provider registration as Salon type.

### Steps
1. Owner registers Provider Organisation type Salon
2. Owner creates Branch with public salon address
3. Organisation remains Draft
4. Owner may invite professionals later

### Expected Outcome
- Salon organisation with one branch in Draft
- Data model supports additional branches without migration

### Required Side Effects
- Organisation and branch creation audited

### Negative Checks
- Branch pin not public until Published
- Organisation not conflated with single professional pin

### Open Decisions
None

### Source References
FR-IDORG-012; provider-organisation-and-branch-model.md

---

## SCN-IDORG-006 — Organisation Remains Draft and Not Publicly Visible

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** negative check  
**Primary Actor:** Owner  
**Supporting Actors:** Unregistered Visitor  
**Related Requirements:** FR-IDORG-006

### Goal
Confirm incomplete provider setup does not appear in public discovery.

### Preconditions
- Provider Organisation in Draft
- Owner has not submitted verification

### Trigger
Visitor searches map or marketplace.

### Steps
1. Owner edits draft profile
2. Visitor browses public map and search
3. System evaluates organisation state

### Expected Outcome
- Draft organisation excluded from all public discovery

### Required Side Effects
None

### Negative Checks
- No map pin
- No search result
- No booking possible for public customers

### Open Decisions
None

### Source References
FR-IDORG-006; SM-IDORG-002

---

## SCN-IDORG-007 — Provider Submits Verification Enters Pending

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Owner  
**Supporting Actors:** Verification Reviewer  
**Related Requirements:** FR-IDORG-007

### Goal
Submit provider for platform verification review.

### Preconditions
- Organisation in Draft
- Minimum profile complete — ASSUMPTION
- Verification documents uploaded — types OPEN_DECISION

### Trigger
Owner submits for verification.

### Steps
1. Owner completes profile and branch details
2. Owner uploads verification documents
3. Owner submits for review
4. System transitions to Pending Verification
5. Item appears in reviewer queue

### Expected Outcome
- Pending Verification state
- Still not publicly discoverable

### Required Side Effects
- Submission audit
- Reviewer notification — future notifications domain

### Negative Checks
- Cannot publish while Pending
- Public discovery still blocked

### Open Decisions
OQ-IDORG-006, OQ-TECH-021

### Source References
FR-IDORG-007; SM-IDORG-006

---

## SCN-IDORG-008 — Platform Reviewer Requests Changes

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** alternate path  
**Primary Actor:** Verification Reviewer  
**Supporting Actors:** Owner  
**Related Requirements:** FR-IDORG-024

### Goal
Reviewer returns submission for corrections without full rejection.

### Preconditions
- Organisation Pending Verification
- Reviewer identifies issues

### Trigger
Reviewer requests changes.

### Steps
1. Reviewer opens verification submission
2. Reviewer documents required corrections
3. Reviewer requests changes
4. System transitions to Changes Requested
5. Owner receives feedback

### Expected Outcome
- Changes Requested state
- Owner can edit and resubmit

### Required Side Effects
- Review action audited
- Owner notification

### Negative Checks
- Not automatically rejected
- Not approved without resubmission

### Open Decisions
None

### Source References
FR-IDORG-024; SM-IDORG-006

---

## SCN-IDORG-009 — Provider Approved But Not Published

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Verification Reviewer  
**Supporting Actors:** Owner, Visitor  
**Related Requirements:** FR-IDORG-008, FR-IDORG-009

### Goal
Confirm approval does not automatically make provider publicly discoverable.

### Preconditions
- Organisation Pending Verification
- Requirements met

### Trigger
Reviewer approves submission.

### Steps
1. Reviewer approves verification
2. System transitions to Approved
3. Owner notified
4. Visitor searches public map

### Expected Outcome
- Approved state
- Not on map or search
- Owner may prepare operational readiness

### Required Side Effects
- Approval audit

### Negative Checks
- No map pin
- No public booking until Published

### Open Decisions
None

### Source References
FR-IDORG-009; provider-onboarding-verification-and-publication-model.md

---

## SCN-IDORG-010 — Provider Published Appears on Map

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Owner  
**Supporting Actors:** Visitor  
**Related Requirements:** FR-IDORG-010, FR-IDORG-013

### Goal
Owner goes live and branch appears on public map.

### Preconditions
- Organisation Approved
- Services and availability configured — future domains
- Eligible branch Active

### Trigger
Owner publishes organisation.

### Steps
1. Owner confirms operational readiness
2. Owner initiates publish
3. System transitions to Published
4. Visitor opens map
5. Branch pin visible; professionals listed on branch page

### Expected Outcome
- Published state
- Map pin for branch (not per professional)
- Public search discovery enabled

### Required Side Effects
- Publication audit
- Discovery index update — future domain

### Negative Checks
- Professional not shown as separate pin
- Private addresses not pinned

### Open Decisions
None

### Source References
ADR-012; FR-IDORG-010; SM-IDORG-007

---

## SCN-IDORG-011 — Owner Pauses Provider Preserving History

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Owner  
**Supporting Actors:** —  
**Related Requirements:** FR-IDORG-023

### Goal
Temporarily stop public bookings without losing business history.

### Preconditions
- Organisation Published

### Trigger
Owner pauses organisation.

### Steps
1. Owner initiates pause
2. System transitions to Paused by Owner
3. Map pins hidden
4. New public bookings blocked
5. Owner reviews historical bookings and reviews — still accessible

### Expected Outcome
- Paused state
- Historical records intact
- Owner may resume later

### Required Side Effects
- Pause audit
- Discovery removal — future domain

### Negative Checks
- Historical bookings not deleted
- Finance records not deleted

### Open Decisions
None

### Source References
FR-IDORG-023; SM-IDORG-002

---

## SCN-IDORG-012 — Platform Suspends Provider With Future Bookings

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** exception path  
**Primary Actor:** Operations Admin  
**Supporting Actors:** Owner, Support Agent, Customer  
**Related Requirements:** FR-IDORG-011

### Goal
Platform restricts provider with policy violation while addressing customer impact.

### Preconditions
- Organisation Published
- Future confirmed bookings exist
- Policy violation identified

### Trigger
Operations Admin suspends provider.

### Steps
1. Admin initiates platform suspension with reason
2. System transitions to Suspended by Platform
3. Map pins hidden; new bookings blocked
4. Future bookings flagged for escalation
5. Support Agent assigned to customer communication cases

### Expected Outcome
- Suspended state
- Existing future bookings require explicit handling policy
- Historical and finance data preserved

### Required Side Effects
- Suspension audit
- Support cases created — future domain

### Negative Checks
- Provider cannot self-resume from platform suspension — ASSUMPTION
- Unrelated customer data not exposed to support beyond cases

### Open Decisions
OQ-IDORG-007

### Source References
FR-IDORG-011; RISK-IDORG-008

---

## SCN-IDORG-013 — Owner Invites Professional

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Owner  
**Supporting Actors:** Invitee  
**Related Requirements:** FR-IDORG-015, FR-IDORG-016, FR-IDORG-018

### Goal
Add a service professional to salon team.

### Preconditions
- Published or Approved organisation — ASSUMPTION: any Active org
- Invitee has or will create Account

### Trigger
Owner sends team invitation.

### Steps
1. Owner enters invitee mobile number
2. Owner assigns Professional role and branch scope
3. Owner assigns Profession labels
4. System creates Invited membership
5. Invitee accepts and membership becomes Active
6. Professional assignment becomes Active

### Expected Outcome
- Team member with scoped Professional role
- Assignment with service and availability scope

### Required Side Effects
- Invitation and acceptance audited
- Role assignment audit

### Negative Checks
- Invitee does not receive Owner role by default
- No organisation-wide access beyond assigned scope

### Open Decisions
OQ-IDORG-012

### Source References
FR-IDORG-015, FR-IDORG-018; SM-IDORG-004, SM-IDORG-005

---

## SCN-IDORG-014 — Owner Assigns Finance Access

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Owner  
**Supporting Actors:** Team Member  
**Related Requirements:** FR-IDORG-017, FR-IDORG-028

### Goal
Delegate financial visibility to trusted team member.

### Preconditions
- Active team membership
- Owner authenticated

### Trigger
Owner grants Finance Access.

### Steps
1. Owner selects team member
2. Owner grants Finance Access at ORGANISATION scope
3. System records role assignment
4. Team member accesses financial dashboard in Provider App

### Expected Outcome
- Finance Access active
- Member views settlement and financial reports

### Required Side Effects
- Audit event for Finance Access grant

### Negative Checks
- Manager cannot grant without Owner
- Finance Access does not grant ownership settings

### Open Decisions
None

### Source References
FR-IDORG-017; roles-permissions-and-scope-model.md

---

## SCN-IDORG-015 — Reception Attempts Restricted Financial Access

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** negative check  
**Primary Actor:** Reception Operator  
**Supporting Actors:** —  
**Related Requirements:** FR-IDORG-029

### Goal
Confirm reception cannot access sensitive finance and verification data.

### Preconditions
- Reception role at BRANCH scope only
- No Finance Access granted

### Trigger
Reception navigates to financial or verification section.

### Steps
1. Reception operator logs into Provider App
2. Operator attempts to open financial dashboard
3. Operator attempts to open settlement report
4. Operator attempts to open verification documents
5. System evaluates permissions

### Expected Outcome
- All attempts denied
- Operator retains booking and check-in capabilities

### Required Side Effects
- Denied access may be logged — ASSUMPTION

### Negative Checks
- No settlement data exposed
- No verification documents exposed

### Open Decisions
None

### Source References
FR-IDORG-029; RISK-IDORG-004; access-responsibility-matrix.md

---

## SCN-IDORG-016 — Professional Sees Assigned Bookings Only

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** negative check  
**Primary Actor:** Professional  
**Supporting Actors:** Other Professional  
**Related Requirements:** FR-IDORG-030

### Goal
Confirm professional has minimum necessary booking visibility.

### Preconditions
- Two professionals at same branch with assigned bookings
- Actor has Professional role only

### Trigger
Professional opens booking list.

### Steps
1. Professional A logs in
2. Professional A views booking list
3. System filters to ASSIGNED_PROFESSIONAL scope
4. Professional A attempts to open Professional B's booking by identifier

### Expected Outcome
- Only Professional A's bookings visible
- Professional B's booking access denied

### Required Side Effects
None

### Negative Checks
- No organisation-wide booking list for Professional role
- No customer history across unrelated bookings

### Open Decisions
None

### Source References
FR-IDORG-030; RISK-IDORG-003

---

## SCN-IDORG-017 — Professional Leaves Branch Historical Bookings Valid

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Owner  
**Supporting Actors:** Professional, Customer  
**Related Requirements:** FR-IDORG-020

### Goal
Professional departure preserves customer history and review integrity.

### Preconditions
- Professional with completed and future bookings at branch
- Owner initiates removal

### Trigger
Owner deactivates or removes professional assignment.

### Steps
1. Owner deactivates professional assignment
2. System updates assignment to Deactivated/Removed
3. Professional removed from public discovery
4. Customer views past booking history
5. Past booking still shows correct professional name

### Expected Outcome
- Historical bookings preserved with snapshot
- Professional not bookable
- No orphaned booking records

### Required Side Effects
- Departure audit
- Future booking policy for assigned slots — future Booking domain

### Negative Checks
- Booking history not deleted
- Reviews not deleted

### Open Decisions
OQ-IDORG-018

### Source References
FR-IDORG-020; RISK-IDORG-009; SM-IDORG-005

---

## SCN-IDORG-018 — Professional at Multiple Branches Future-Compatible

**Status:** `DECIDED`  
**Criticality:** medium  
**Scenario Type:** happy path  
**Primary Actor:** Owner  
**Supporting Actors:** Professional  
**Related Requirements:** FR-IDORG-018, FR-IDORG-019, FR-IDORG-012

### Goal
Same professional serves at two branches with independent scopes.

### Preconditions
- Organisation with two Active branches
- Professional member with assignments at both

### Trigger
Owner assigns professional to second branch with branch-specific service scope.

### Steps
1. Owner assigns Professional to Branch A with Service Set X
2. Owner assigns same Professional to Branch B with Service Set Y
3. Customer views Branch A — sees only Service Set X for professional
4. Customer views Branch B — sees only Service Set Y for professional

### Expected Outcome
- Independent scopes per branch assignment
- Correct filtered services per branch context

### Required Side Effects
- Assignment audit for each branch

### Negative Checks
- Services from Branch A not bookable at Branch B incorrectly
- No duplicate map pins for professional

### Open Decisions
OQ-IDORG-013

### Source References
professional-membership-and-assignment-model.md; FR-IDORG-019

---

## SCN-IDORG-019 — Parent Books Child Appointment

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Customer Account Holder (Guardian)  
**Supporting Actors:** Professional  
**Related Requirements:** FR-IDORG-021

### Goal
Guardian books children's beauty appointment without child Account.

### Preconditions
- Authenticated customer Account
- Published provider with child-appropriate service — ASSUMPTION

### Trigger
Guardian initiates booking for child.

### Steps
1. Guardian creates or selects child appointment recipient record
2. Guardian selects branch, professional, service
3. Guardian completes booking
4. Booking record stores creator (guardian) and recipient (child) separately
5. Professional sees child name on assigned booking only

### Expected Outcome
- Booking created with recipient distinction
- No child Account created
- Minimum child data on booking

### Required Side Effects
- Booking snapshot includes recipient — future Booking domain

### Negative Checks
- Child does not receive independent login
- Professional cannot see unrelated child records

### Open Decisions
OQ-IDORG-005, OQ-IDORG-016

### Source References
FR-IDORG-021; RISK-IDORG-011; SM-IDORG-008

---

## SCN-IDORG-020 — Customer Attempts Booking for Another Adult

**Status:** `OPEN_DECISION`  
**Criticality:** medium  
**Scenario Type:** policy pending  
**Primary Actor:** Customer Account Holder  
**Supporting Actors:** —  
**Related Requirements:** FR-IDORG-022

### Goal
Document behaviour until adult third-party booking policy is decided.

### Preconditions
- Authenticated customer
- Recipient is adult other than account holder
- OQ-IDORG-004 unresolved

### Trigger
Customer attempts to book for another adult.

### Steps
1. Customer initiates booking
2. Customer specifies recipient other than self
3. System evaluates policy

### Expected Outcome
- Until OQ-IDORG-004 resolved: implementation blocked OR explicit policy enforced
- Documented options: block, allow with recipient record, require invite

### Required Side Effects
- Depends on policy decision

### Negative Checks
- Must not silently book without consent policy
- Recipient not automatically given Account

### Open Decisions
OQ-IDORG-004

### Source References
FR-IDORG-022; customer-and-appointment-recipient-model.md

---

## SCN-IDORG-021 — Support Agent Case-Scoped Access

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Support Agent  
**Supporting Actors:** Customer  
**Related Requirements:** FR-IDORG-026

### Goal
Support agent resolves complaint without unrestricted data access.

### Preconditions
- Support case linked to specific customer and booking
- Agent assigned to case

### Trigger
Agent opens case to investigate.

### Steps
1. Agent opens assigned support case
2. Agent views case-linked customer account and booking
3. Agent attempts to browse unrelated provider organisation
4. System denies unrelated access

### Expected Outcome
- Case-scoped data visible
- Unrelated organisations and customers not accessible

### Required Side Effects
- Case access audit log

### Negative Checks
- No organisation-wide provider finance access
- No bulk customer export

### Open Decisions
None

### Source References
FR-IDORG-026; RISK-IDORG-005

---

## SCN-IDORG-022 — Verification Reviewer Document Access Without Unrelated Customer Data

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Verification Reviewer  
**Supporting Actors:** Owner  
**Related Requirements:** FR-IDORG-027

### Goal
Reviewer completes verification without accessing unrelated PII.

### Preconditions
- Verification item in review queue
- Unrelated customers have bookings at this provider — ASSUMPTION

### Trigger
Reviewer opens verification submission.

### Steps
1. Reviewer opens assigned verification item
2. Reviewer views verification documents and organisation profile
3. Reviewer attempts to access customer booking list for organisation
4. System denies customer data access

### Expected Outcome
- Verification documents accessible
- Unrelated customer PII not accessible

### Required Side Effects
- Document access audit

### Negative Checks
- No customer personal data bulk access
- No finance settlement data

### Open Decisions
None

### Source References
FR-IDORG-027; platform-team-and-internal-access-model.md

---

## SCN-IDORG-023 — Owner Revokes Finance Access Audited

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Owner  
**Supporting Actors:** Former Finance Access Member  
**Related Requirements:** FR-IDORG-017, FR-IDORG-028

### Goal
Owner removes financial access and change is traceable.

### Preconditions
- Team member has Finance Access
- Owner authenticated

### Trigger
Owner revokes Finance Access.

### Steps
1. Owner revokes Finance Access from team member
2. System removes role assignment
3. Former member attempts financial dashboard access
4. Access denied
5. Auditor queries audit log for revocation event

### Expected Outcome
- Finance Access removed immediately
- Audit event with actor, target, timestamp

### Required Side Effects
- Immutable audit event

### Negative Checks
- Member does not retain cached finance access indefinitely — session refresh ASSUMPTION

### Open Decisions
None

### Source References
FR-IDORG-028; RISK-IDORG-013

---

## SCN-IDORG-024 — Organisation Archived Without Deleting Finance or Audit

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Owner or Operations Admin  
**Supporting Actors:** —  
**Related Requirements:** FR-IDORG-025

### Goal
End provider operations while preserving compliance records.

### Preconditions
- Organisation no longer operating
- No blocking active disputes — ASSUMPTION

### Trigger
Archive action initiated.

### Steps
1. Authorised actor initiates archival
2. System transitions to Archived
3. Map pins removed; bookings blocked
4. Finance team queries historical settlement records
5. Audit team queries historical audit events

### Expected Outcome
- Archived state
- Finance and audit records queryable
- No new operational activity

### Required Side Effects
- Archival audit

### Negative Checks
- Finance records not deleted
- Audit log not deleted
- Booking history not deleted

### Open Decisions
OQ-IDORG-009

### Source References
FR-IDORG-025; RISK-IDORG-010; SM-IDORG-002

---

## Catalog Summary

| Metric | Count |
|--------|-------|
| Total scenarios | 24 |
| DECIDED | 23 |
| OPEN_DECISION | 1 (SCN-IDORG-020) |
| Critical | 12 |
