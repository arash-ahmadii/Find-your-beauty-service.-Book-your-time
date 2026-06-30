# Functional Requirements Catalog — Identity, Organisation and Provider Model

**Status:** `DECIDED` (catalog format)  
**ID Prefix:** `FR-IDORG-`

---

## FR-IDORG-001 — One Account Multiple Contexts

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Account, Person, Product Context  
**Primary Actor:** Account Holder  
**Supporting Actors:** —  
**Scope:** `ORGANISATION`, `PLATFORM`

### Requirement
The system must allow a single Account linked to one Person to hold multiple simultaneous product contexts (Customer, Provider Owner, Professional, Manager, Reception, Finance Access, Platform Team) without creating separate Accounts or Person records.

### Business Purpose
Prevents duplicate identity fragmentation and enables natural dual-role usage (e.g., customer who also owns a salon).

### Preconditions
- Person has registered an Account

### Trigger
- Person assumes an additional role (e.g., registers as provider, accepts team invitation, assigned platform role)

### Expected Outcome
- New context available under same Account
- Permissions evaluated per active context and scoped role

### Rules and Constraints
- No separate Account created per role
- Contexts are independent for authorization

### Failure or Blocked Conditions
- Attempt to create second Account with same verified mobile number must be blocked or merged per policy — OQ-IDORG-002

### Audit and Privacy Implications
- Role and context assignments audited

### Related Scenarios
SCN-IDORG-003

### Source References
ADR-014; identity-and-account-model.md; SM-IDORG-001

---

## FR-IDORG-002 — Public Browse Without Login

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Account, Customer Context, Public Marketplace Data  
**Primary Actor:** Unregistered Visitor  
**Supporting Actors:** —  
**Scope:** `NONE` (public)

### Requirement
The system must allow unauthenticated users to browse public marketplace content including map pins, public provider profiles, and public service listings.

### Business Purpose
Reduces discovery friction for new customers.

### Preconditions
- Provider Organisation is Published
- Branch is publicly eligible

### Trigger
- Visitor opens Customer App or public discovery surface without login

### Expected Outcome
- Public content displayed without Account

### Rules and Constraints
- No private account data exposed
- Rate limiting applies — technical foundation

### Failure or Blocked Conditions
- Draft, unapproved, or suspended providers not visible

### Audit and Privacy Implications
- No PII collected during anonymous browse

### Related Scenarios
SCN-IDORG-001

### Source References
ADR-013; FR-IDORG-002

---

## FR-IDORG-003 — Authenticated Actions Require Login

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Account, Session  
**Primary Actor:** Account Holder  
**Supporting Actors:** —  
**Scope:** `SELF`

### Requirement
The system must require authenticated session for bookings, favourites, reviews, payment or credit actions, consultation uploads, complaints, and private account data access.

### Business Purpose
Protects transactional and private customer data.

### Preconditions
- Action is in authenticated-required category

### Trigger
- Unauthenticated user attempts authenticated action

### Expected Outcome
- Action proceeds if valid session; otherwise login prompted

### Rules and Constraints
- Authentication via OTP primary method

### Failure or Blocked Conditions
- Suspended Account cannot authenticate

### Audit and Privacy Implications
- Login events logged without OTP value

### Related Scenarios
SCN-IDORG-002

### Source References
ADR-013, ADR-014

---

## FR-IDORG-004 — Linked Identity Methods

**Status:** `DECIDED`  
**Criticality:** medium  
**Related Concepts:** Account, Linked Identity  
**Primary Actor:** Account Holder  
**Supporting Actors:** —  
**Scope:** `SELF`

### Requirement
The system must support linking Sign in with Apple and verified email to an existing Account without creating a new Person record.

### Business Purpose
Provides optional convenience authentication methods.

### Preconditions
- Active Account exists
- User completes primary OTP verification before linking

### Trigger
- Account holder initiates link identity flow

### Expected Outcome
- Linked identity associated with existing Account

### Rules and Constraints
- Google Sign-In not available in V1
- Linked identity does not replace mobile as primary

### Failure or Blocked Conditions
- Apple identity already linked to different Account — blocked

### Audit and Privacy Implications
- Link/unlink events audited

### Related Scenarios
SCN-IDORG-002

### Source References
ADR-014

---

## FR-IDORG-005 — Provider Self-Registration

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Provider Organisation, Owner Role  
**Primary Actor:** Account Holder  
**Supporting Actors:** —  
**Scope:** `ORGANISATION`

### Requirement
The system must allow an Account holder to self-register a new Provider Organisation in Draft state and receive Owner role assignment.

### Business Purpose
Enables provider supply onboarding without platform pre-provisioning.

### Preconditions
- Authenticated Account

### Trigger
- Account holder initiates provider registration

### Expected Outcome
- Provider Organisation created in Draft
- Registrant assigned Owner role at ORGANISATION scope
- No public visibility

### Rules and Constraints
- Independent Professional uses same organisation model
- Self-registration does not grant platform staff access

### Failure or Blocked Conditions
- Suspended Account cannot register

### Audit and Privacy Implications
- Organisation creation audited

### Related Scenarios
SCN-IDORG-004, SCN-IDORG-005

### Source References
ADR-015; SM-IDORG-002

---

## FR-IDORG-006 — Provider Draft State

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Provider Organisation, Draft  
**Primary Actor:** Owner  
**Supporting Actors:** —  
**Scope:** `ORGANISATION`

### Requirement
The system must keep Provider Organisations in Draft state non-discoverable on Map and Search until verification and publication requirements are met.

### Business Purpose
Prevents incomplete or unverified providers appearing publicly.

### Preconditions
- Organisation in Draft state

### Trigger
- Any public discovery query

### Expected Outcome
- Organisation excluded from public results

### Rules and Constraints
- Owner may edit draft profile

### Failure or Blocked Conditions
- Draft organisation cannot be Published directly

### Audit and Privacy Implications
- None for browse exclusion

### Related Scenarios
SCN-IDORG-006

### Source References
SM-IDORG-002; provider-onboarding-verification-and-publication-model.md

---

## FR-IDORG-007 — Provider Verification Submission

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Provider Verification, Pending Verification  
**Primary Actor:** Owner  
**Supporting Actors:** Verification Reviewer  
**Scope:** `ORGANISATION`

### Requirement
The system must allow Owner to submit Provider Organisation for verification, transitioning state to Pending Verification and queuing for manual platform review.

### Business Purpose
Initiates trust and compliance review before approval.

### Preconditions
- Organisation in Draft or Changes Requested
- Minimum profile and branch requirements met — ASSUMPTION

### Trigger
- Owner submits for verification

### Expected Outcome
- State → Pending Verification
- Verification review queue entry created

### Rules and Constraints
- Verification documents uploaded — exact types OPEN_DECISION

### Failure or Blocked Conditions
- Incomplete submission rejected with validation errors

### Audit and Privacy Implications
- Submission audited; documents classified as verification data

### Related Scenarios
SCN-IDORG-007

### Source References
ADR-015; SM-IDORG-006; OQ-IDORG-006

---

## FR-IDORG-008 — Provider Approval

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Approved State, Verification  
**Primary Actor:** Verification Reviewer  
**Supporting Actors:** Owner  
**Scope:** `PLATFORM`

### Requirement
The system must allow authorised platform reviewer to approve verification, transitioning Provider Organisation to Approved state when requirements are satisfied.

### Business Purpose
Confirms provider meets platform verification standards.

### Preconditions
- Organisation in Pending Verification
- Reviewer has Provider Verification Reviewer role

### Trigger
- Reviewer approves submission

### Expected Outcome
- State → Approved
- Owner notified
- Organisation still not publicly discoverable

### Rules and Constraints
- Approved ≠ Published

### Failure or Blocked Conditions
- Reviewer without role cannot approve

### Audit and Privacy Implications
- Approval audited with reviewer identity

### Related Scenarios
SCN-IDORG-009

### Source References
ADR-015; SM-IDORG-002, SM-IDORG-006

---

## FR-IDORG-009 — Approved Distinct From Published

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Approved, Published  
**Primary Actor:** Owner  
**Supporting Actors:** —  
**Scope:** `ORGANISATION`

### Requirement
The system must treat Approved and Published as separate states; Approved organisations must not appear on Map or Search until Owner explicitly publishes.

### Business Purpose
Gives Owner control over go-live timing after operational readiness.

### Preconditions
- Organisation in Approved state

### Trigger
- Public discovery query or Owner publish action

### Expected Outcome
- Approved + not Published → not discoverable
- Published → discoverable when operationally ready

### Rules and Constraints
- Owner initiates publication

### Failure or Blocked Conditions
- Cannot Publish from Draft or Pending Verification

### Audit and Privacy Implications
- Publication audited

### Related Scenarios
SCN-IDORG-009, SCN-IDORG-010

### Source References
SM-IDORG-007; provider-onboarding-verification-and-publication-model.md

---

## FR-IDORG-010 — Provider Publication

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Published, Map Pin  
**Primary Actor:** Owner  
**Supporting Actors:** —  
**Scope:** `ORGANISATION`

### Requirement
The system must allow Owner to publish an Approved Provider Organisation, making it publicly discoverable on Map and Search for eligible branches.

### Business Purpose
Activates marketplace presence.

### Preconditions
- Organisation Approved
- Operational readiness met (services, availability — future domains)
- At least one eligible branch

### Trigger
- Owner initiates publish

### Expected Outcome
- State → Published
- Map pins active for eligible branches

### Rules and Constraints
- Private home addresses never pinned

### Failure or Blocked Conditions
- Missing operational readiness blocks publication

### Audit and Privacy Implications
- Publication audited

### Related Scenarios
SCN-IDORG-010

### Source References
ADR-012, ADR-015; SM-IDORG-007

---

## FR-IDORG-011 — Platform Suspension With Future Bookings

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Suspended by Platform  
**Primary Actor:** Operations Admin  
**Supporting Actors:** Support Agent, Owner  
**Scope:** `PLATFORM`

### Requirement
The system must support platform suspension of a Provider Organisation, removing public visibility and blocking new public bookings while requiring explicit handling policy for existing future bookings.

### Business Purpose
Protects customers and platform integrity when provider violates policy.

### Preconditions
- Organisation Published or Paused
- Authorised platform staff

### Trigger
- Platform suspension action

### Expected Outcome
- State → Suspended by Platform
- Map pins hidden
- Future bookings flagged for escalation

### Rules and Constraints
- Historical and finance data preserved
- Reinstatement policy OPEN_DECISION

### Failure or Blocked Conditions
- Unauthorised staff cannot suspend

### Audit and Privacy Implications
- Suspension audited; customer communication required

### Related Scenarios
SCN-IDORG-012

### Source References
SM-IDORG-002; RISK-IDORG-008; OQ-IDORG-007

---

## FR-IDORG-012 — Organisation Growth Without Data Loss

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Provider Organisation, Branch, Growth Path  
**Primary Actor:** Owner  
**Supporting Actors:** —  
**Scope:** `ORGANISATION`

### Requirement
The system must allow a Provider Organisation to add branches, team members, and organisational complexity without losing booking history, reviews, customers, media, or financial records.

### Business Purpose
Supports business growth from independent professional to multi-branch salon.

### Preconditions
- Existing Provider Organisation with history

### Trigger
- Owner adds branch or team member

### Expected Outcome
- New branch or member added
- All historical data preserved and attributed correctly

### Rules and Constraints
- Organisation type label may change — ASSUMPTION
- Independent Professional is same model as Salon

### Failure or Blocked Conditions
- None for growth operations

### Audit and Privacy Implications
- Structural changes audited

### Related Scenarios
SCN-IDORG-005, SCN-IDORG-018

### Source References
provider-organisation-and-branch-model.md

---

## FR-IDORG-013 — Branch Public Visibility

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Branch, Map Pin, Public Location  
**Primary Actor:** Owner  
**Supporting Actors:** —  
**Scope:** `BRANCH`

### Requirement
The system must display a public Map Pin only for branches that are Active, publicly eligible, belong to a Published organisation, and represent fixed bookable locations—not private residences or individual professionals.

### Business Purpose
Ensures map accurately represents bookable salon/studio locations.

### Preconditions
- Organisation Published
- Branch Active with valid public address

### Trigger
- Map or search query

### Expected Outcome
- Eligible branch appears as pin
- Ineligible locations excluded

### Rules and Constraints
- One pin per public branch
- Professionals discovered within branch page

### Failure or Blocked Conditions
- Private studio without public visibility authorisation excluded

### Audit and Privacy Implications
- Private addresses never exposed

### Related Scenarios
SCN-IDORG-010

### Source References
ADR-012, ADR-018; RISK-IDORG-007

---

## FR-IDORG-014 — Organisation Owner Assignment

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Owner Role, Membership  
**Primary Actor:** System  
**Supporting Actors:** Account Holder  
**Scope:** `ORGANISATION`

### Requirement
The system must assign Owner role at ORGANISATION scope to the Account holder who creates a Provider Organisation via self-registration.

### Business Purpose
Establishes clear organisational authority from creation.

### Preconditions
- Successful provider self-registration

### Trigger
- Organisation creation

### Expected Outcome
- Creator has Owner role
- At least one Owner exists per organisation

### Rules and Constraints
- Ownership transfer OUT_OF_SCOPE V1

### Failure or Blocked Conditions
- Organisation cannot exist without Owner

### Audit and Privacy Implications
- Initial Owner assignment audited

### Related Scenarios
SCN-IDORG-004, SCN-IDORG-005

### Source References
roles-permissions-and-scope-model.md

---

## FR-IDORG-015 — Team Invitation

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Membership, Invited State  
**Primary Actor:** Owner  
**Supporting Actors:** Invitee  
**Scope:** `ORGANISATION`

### Requirement
The system must allow Owner to invite a person (by mobile number or Account lookup) to join Provider Organisation team, creating Membership in Invited state.

### Business Purpose
Enables team growth for salons and studios.

### Preconditions
- Owner authenticated in organisation context
- Invitee not already Active member

### Trigger
- Owner sends invitation

### Expected Outcome
- Membership → Invited
- Invitee notified

### Rules and Constraints
- Invitation expiry OPEN_DECISION — OQ-IDORG-012

### Failure or Blocked Conditions
- Non-Owner cannot invite unless delegated — ASSUMPTION

### Audit and Privacy Implications
- Invitation audited

### Related Scenarios
SCN-IDORG-013

### Source References
SM-IDORG-004

---

## FR-IDORG-016 — Scoped Role Assignment

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Role, Scope  
**Primary Actor:** Owner  
**Supporting Actors:** —  
**Scope:** `ORGANISATION`, `BRANCH`

### Requirement
The system must assign roles with explicit scope (ORGANISATION or BRANCH) and must not grant permissions outside assigned scope.

### Business Purpose
Prevents unauthorised cross-branch and cross-organisation access.

### Preconditions
- Active membership
- Owner performing assignment

### Trigger
- Role assignment action

### Expected Outcome
- Role recorded with scope
- Permissions enforced per scope

### Rules and Constraints
- Role assignment valid only within assigned scope
- Professional role uses ASSIGNED_PROFESSIONAL for booking data

### Failure or Blocked Conditions
- Assignment without scope rejected

### Audit and Privacy Implications
- All assignments audited — FR-IDORG-028

### Related Scenarios
SCN-IDORG-013, SCN-IDORG-016

### Source References
roles-permissions-and-scope-model.md; RISK-IDORG-002

---

## FR-IDORG-017 — Finance Access Delegation

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Finance Access Role  
**Primary Actor:** Owner  
**Supporting Actors:** Finance Access Member  
**Scope:** `ORGANISATION`

### Requirement
The system must allow Owner to grant and revoke Finance Access role to team members; only Owner may grant or revoke Finance Access.

### Business Purpose
Separates financial visibility from operational roles.

### Preconditions
- Active membership of target member
- Owner performing action

### Trigger
- Owner grants or revokes Finance Access

### Expected Outcome
- Finance Access role added or removed at ORGANISATION scope

### Rules and Constraints
- Reception does not receive Finance Access by default
- Finance Access is not a separate app

### Failure or Blocked Conditions
- Manager cannot grant Finance Access

### Audit and Privacy Implications
- Grant/revoke audited — FR-IDORG-028

### Related Scenarios
SCN-IDORG-014, SCN-IDORG-023

### Source References
roles-permissions-and-scope-model.md; RISK-IDORG-013

---

## FR-IDORG-018 — Professional Assignment

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Professional Assignment, Profession  
**Primary Actor:** Owner  
**Supporting Actors:** Professional  
**Scope:** `BRANCH`, `ORGANISATION`

### Requirement
The system must allow assignment of a Professional to organisation and branch with explicit status, role scope, service scope, and availability scope.

### Business Purpose
Ensures customers book valid professional-branch-service combinations.

### Preconditions
- Member has Professional role or will receive it
- Branch exists

### Trigger
- Owner creates or updates professional assignment

### Expected Outcome
- Assignment Active with defined scopes

### Rules and Constraints
- Profession labels assigned separately from role
- Map pin does not represent professional

### Failure or Blocked Conditions
- Assignment without branch scope rejected for branch-specific services

### Audit and Privacy Implications
- Assignment changes audited

### Related Scenarios
SCN-IDORG-013, SCN-IDORG-018

### Source References
professional-membership-and-assignment-model.md; SM-IDORG-005

---

## FR-IDORG-019 — Customer Sees Scoped Services Only

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Service Scope, Professional Assignment  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Scope:** `NONE` (public/authenticated customer)

### Requirement
The system must present bookable services, availability, and portfolio content only for the selected professional and branch combination where the professional assignment and service scope are valid.

### Business Purpose
Prevents booking invalid service-professional-branch combinations.

### Preconditions
- Published organisation
- Customer viewing branch/professional profile

### Trigger
- Customer browses services or availability

### Expected Outcome
- Only in-scope services and slots shown

### Rules and Constraints
- Cross-branch professional services filtered by assignment

### Failure or Blocked Conditions
- Deactivated professional not shown in discovery

### Audit and Privacy Implications
- None

### Related Scenarios
SCN-IDORG-016

### Source References
professional-membership-and-assignment-model.md

---

## FR-IDORG-020 — Historical Booking Preservation on Departure

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Professional Assignment, Booking History  
**Primary Actor:** System  
**Supporting Actors:** Owner, Professional  
**Scope:** `ORGANISATION`

### Requirement
The system must preserve historical booking records with correct professional attribution when a professional is deactivated or removed from organisation or branch.

### Business Purpose
Maintains audit trail, reviews, and customer history integrity.

### Preconditions
- Professional has historical bookings
- Deactivation or removal triggered

### Trigger
- Professional assignment → Deactivated or Removed

### Expected Outcome
- Historical bookings unchanged
- Professional removed from new discovery

### Rules and Constraints
- No deletion of booking history on departure

### Failure or Blocked Conditions
- Orphaned bookings without professional reference forbidden — RISK-IDORG-009

### Audit and Privacy Implications
- Departure audited

### Related Scenarios
SCN-IDORG-017

### Source References
SM-IDORG-005; RISK-IDORG-009

---

## FR-IDORG-021 — Child Appointment Recipient

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Appointment Recipient, Child  
**Primary Actor:** Customer Account Holder (Guardian)  
**Supporting Actors:** —  
**Scope:** `SELF`

### Requirement
The system must allow a parent or legal guardian to create an appointment recipient record for a child and book appointments for that recipient without creating an independent Account for the child.

### Business Purpose
Supports family bookings for children's beauty services.

### Preconditions
- Authenticated customer Account
- Guardian relationship declared

### Trigger
- Guardian creates recipient and books

### Expected Outcome
- Recipient record created
- Booking distinguishes creator and recipient
- No child Account created

### Rules and Constraints
- Minimum necessary child data only
- Guardian verification OPEN_DECISION — OQ-IDORG-005

### Failure or Blocked Conditions
- Service age restriction may block — ASSUMPTION

### Audit and Privacy Implications
- Child data classified as customer personal data; access scoped

### Related Scenarios
SCN-IDORG-019

### Source References
customer-and-appointment-recipient-model.md; RISK-IDORG-011

---

## FR-IDORG-022 — Booking for Another Person Policy

**Status:** `OPEN_DECISION`  
**Criticality:** medium  
**Related Concepts:** Appointment Recipient, Adult  
**Primary Actor:** Customer Account Holder  
**Supporting Actors:** —  
**Scope:** `SELF`

### Requirement
The system must enforce a defined policy for booking appointments for another adult recipient; until decided, adult non-self bookings must be blocked or flagged per product decision.

### Business Purpose
Clarifies consent and data handling for third-party bookings.

### Preconditions
- Authenticated customer
- Recipient is not self and not a registered child recipient

### Trigger
- Customer attempts booking for another adult

### Expected Outcome
- Per OQ-IDORG-004 decision: allow with recipient record, block, or require invitation

### Rules and Constraints
- Appointment recipient is not automatically a Customer Account

### Failure or Blocked Conditions
- Undefined policy → implementation blocked — OQ-IDORG-004

### Audit and Privacy Implications
- Third-party consent implications

### Related Scenarios
SCN-IDORG-020

### Source References
OQ-IDORG-004; customer-and-appointment-recipient-model.md

---

## FR-IDORG-023 — Provider Pause by Owner

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Paused by Owner  
**Primary Actor:** Owner  
**Supporting Actors:** —  
**Scope:** `ORGANISATION`

### Requirement
The system must allow Owner to pause a Published Provider Organisation, stopping new public bookings and hiding map pins while preserving historical records.

### Business Purpose
Temporary closure without losing business history.

### Preconditions
- Organisation Published

### Trigger
- Owner pauses

### Expected Outcome
- State → Paused by Owner
- Map pins hidden
- Historical data intact

### Rules and Constraints
- Owner may resume to Published

### Failure or Blocked Conditions
- Platform Suspended organisation may not self-resume — ASSUMPTION

### Audit and Privacy Implications
- Pause/resume audited

### Related Scenarios
SCN-IDORG-011

### Source References
SM-IDORG-002, SM-IDORG-007

---

## FR-IDORG-024 — Provider Verification Changes Requested

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Changes Requested, Verification  
**Primary Actor:** Verification Reviewer  
**Supporting Actors:** Owner  
**Scope:** `PLATFORM`

### Requirement
The system must allow Verification Reviewer to request changes on a pending submission, transitioning organisation to Changes Requested with reviewer feedback visible to Owner.

### Business Purpose
Enables iterative verification without full rejection.

### Preconditions
- Organisation Pending Verification

### Trigger
- Reviewer requests changes

### Expected Outcome
- State → Changes Requested
- Owner notified with feedback

### Rules and Constraints
- Owner may edit and resubmit

### Failure or Blocked Conditions
- Non-reviewer cannot request changes

### Audit and Privacy Implications
- Action audited

### Related Scenarios
SCN-IDORG-008

### Source References
SM-IDORG-006

---

## FR-IDORG-025 — Provider Organisation Archival

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Archived  
**Primary Actor:** Owner or Platform Staff  
**Supporting Actors:** —  
**Scope:** `ORGANISATION`

### Requirement
The system must support archival of Provider Organisation, terminating operational activity while permanently preserving historical booking, finance, and audit records.

### Business Purpose
Clean lifecycle end without data destruction.

### Preconditions
- No active operational requirement — ASSUMPTION
- Authorised actor

### Trigger
- Archive action

### Expected Outcome
- State → Archived
- No new bookings
- Historical records preserved

### Rules and Constraints
- Archival is not deletion

### Failure or Blocked Conditions
- Archived organisation cannot be Published without new entity — ASSUMPTION

### Audit and Privacy Implications
- Archival audited; retention policies apply

### Related Scenarios
SCN-IDORG-024

### Source References
SM-IDORG-002; RISK-IDORG-010

---

## FR-IDORG-026 — Platform Support Case-Scoped Access

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Support Agent, Platform Role  
**Primary Actor:** Support Agent  
**Supporting Actors:** Customer, Provider Owner  
**Scope:** `PLATFORM`

### Requirement
The system must restrict Support Agent access to customer, provider, and booking data to the scope of an assigned support case only.

### Business Purpose
Prevents platform support overreach and PII exposure.

### Preconditions
- Support Agent role
- Active support case with linked entities

### Trigger
- Agent opens case

### Expected Outcome
- Agent views only case-linked records

### Rules and Constraints
- No unrestricted organisation browsing

### Failure or Blocked Conditions
- Access outside case scope denied

### Audit and Privacy Implications
- Case access logged

### Related Scenarios
SCN-IDORG-021

### Source References
platform-team-and-internal-access-model.md; RISK-IDORG-005

---

## FR-IDORG-027 — Verification Reviewer Scoped Access

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Verification Reviewer, Verification Documents  
**Primary Actor:** Verification Reviewer  
**Supporting Actors:** —  
**Scope:** `PLATFORM`

### Requirement
The system must allow Verification Reviewer to access verification documents and organisation-under-review data only for assigned review queue items, without access to unrelated customer personal data.

### Business Purpose
Enables verification while protecting unrelated PII.

### Preconditions
- Reviewer role
- Item in review queue

### Trigger
- Reviewer opens verification item

### Expected Outcome
- Reviewer sees submission documents and profile under review only

### Rules and Constraints
- No bulk customer data access

### Failure or Blocked Conditions
- Unassigned submissions access policy — ASSUMPTION: queue-based

### Audit and Privacy Implications
- Document access audited

### Related Scenarios
SCN-IDORG-022

### Source References
RISK-IDORG-006; platform-team-and-internal-access-model.md

---

## FR-IDORG-028 — Audit Trail for Access Changes

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Audit, Role Assignment, Finance Access  
**Primary Actor:** Owner, Platform Staff  
**Supporting Actors:** —  
**Scope:** `ORGANISATION`, `PLATFORM`

### Requirement
The system must create immutable audit events for granting, revoking, or changing roles, Finance Access, and other high-risk access modifications.

### Business Purpose
Supports security investigation and compliance evidence.

### Preconditions
- High-risk access change occurs

### Trigger
- Role grant, revoke, scope change, Finance Access change, platform suspension

### Expected Outcome
- Audit event with actor, target, action, scope, timestamp

### Rules and Constraints
- Audit events not mutable or deletable by provider users

### Failure or Blocked Conditions
- System failure to audit must block or queue event — ASSUMPTION

### Audit and Privacy Implications
- Audit data retained per policy — OPEN_DECISION

### Related Scenarios
SCN-IDORG-023

### Source References
ADR-022; audit module baseline; RISK-IDORG-010

---

## FR-IDORG-029 — Reception Finance Data Denied

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Reception Role, Finance Data  
**Primary Actor:** Reception Operator  
**Supporting Actors:** —  
**Scope:** `BRANCH`

### Requirement
The system must deny Reception role access to financial reports, settlement data, payout settings, and provider verification documents by default.

### Business Purpose
Separation of duties; reduces finance data leakage risk.

### Preconditions
- Actor has Reception role only (no Finance Access)

### Trigger
- Reception attempts to access finance or verification areas

### Expected Outcome
- Access denied

### Rules and Constraints
- Reception may view booking payment status for checkout — ASSUMPTION

### Failure or Blocked Conditions
- Elevation requires Owner granting Finance Access

### Audit and Privacy Implications
- Denied access attempts may be logged — ASSUMPTION

### Related Scenarios
SCN-IDORG-015

### Source References
roles-permissions-and-scope-model.md; RISK-IDORG-004

---

## FR-IDORG-030 — Professional Assigned Bookings Only

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Professional Role, ASSIGNED_PROFESSIONAL Scope  
**Primary Actor:** Professional  
**Supporting Actors:** —  
**Scope:** `ASSIGNED_PROFESSIONAL`

### Requirement
The system must restrict Professional role to viewing and managing only bookings assigned to that professional within their branch assignment scope.

### Business Purpose
Minimum necessary customer data access for service delivery.

### Preconditions
- Professional role with Active assignment

### Trigger
- Professional accesses booking list or detail

### Expected Outcome
- Only assigned bookings visible

### Rules and Constraints
- No organisation-wide booking access for Professional role alone

### Failure or Blocked Conditions
- Cross-professional booking access denied

### Audit and Privacy Implications
- Booking access logged for sensitive fields — ASSUMPTION

### Related Scenarios
SCN-IDORG-016

### Source References
RISK-IDORG-003; access-responsibility-matrix.md

---

## Catalog Summary

| Metric | Count |
|--------|-------|
| Total functional requirements | 30 |
| DECIDED | 29 |
| OPEN_DECISION | 1 (FR-IDORG-022 pending OQ-IDORG-004) |
| Critical | 18 |
