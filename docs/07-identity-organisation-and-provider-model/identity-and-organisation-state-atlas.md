# Identity and Organisation State Atlas

**Status:** `DECIDED`  
**Related:** All concept documents in this domain

This atlas documents all state machines governing identity, organisation, membership, verification, and appointment recipients.

---

## SM-IDORG-001 — Account Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Govern Account usability from creation through closure |
| **States** | Unregistered, Active, Suspended, Deletion Requested, Anonymised, Closed |
| **Related requirements** | FR-IDORG-003, FR-IDORG-004 |
| **Related scenarios** | SCN-IDORG-002 |
| **Open decisions** | OQ-IDORG-001, OQ-IDORG-003 |
| **Risks** | RISK-IDORG-001, RISK-IDORG-012, RISK-IDORG-017 |

### States

| State | Description |
|-------|-------------|
| Unregistered | No Account; may browse publicly |
| Active | Account operational |
| Suspended | Platform-restricted access |
| Deletion Requested | Deletion initiated; grace period — `OPEN_DECISION` |
| Anonymised | PII removed per policy |
| Closed | Terminal state |

### Valid Transitions

```mermaid
stateDiagram-v2
    [*] --> Unregistered
    Unregistered --> Active: Register via OTP
    Active --> Suspended: Platform suspends
    Suspended --> Active: Reinstate
    Active --> DeletionRequested: User requests deletion
    DeletionRequested --> Anonymised: Deletion processed
    DeletionRequested --> Active: Cancel deletion - OPEN_DECISION
    Anonymised --> Closed
    Suspended --> Closed: Forced closure
```

| From | To | Actor | Audit |
|------|-----|-------|-------|
| Unregistered | Active | Person | Registration event |
| Active | Suspended | Platform | Yes |
| Active | Deletion Requested | Account holder | Yes |
| Deletion Requested | Anonymised | System/Platform | Yes |
| Anonymised | Closed | System | Yes |

### Blocked Transitions

| Transition | Reason |
|------------|--------|
| Unregistered → Anonymised | No Account to anonymise |
| Closed → Active | Terminal state |

### Downstream Effects

| Transition | Effect |
|------------|--------|
| Suspended | All sessions revoked; bookings policy — future domain |
| Anonymised | PII removed; historical records per retention policy |

### Data Retention Implication

Deletion and anonymisation rules: `OPEN_DECISION` — [OQ-IDORG-001](identity-organisation-open-decisions.md#oq-idorg-001--account-deletion-policy).

---

## SM-IDORG-002 — Provider Organisation Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Govern provider business from registration through archival |
| **States** | Draft, Pending Verification, Changes Requested, Approved, Published, Paused by Owner, Suspended by Platform, Rejected, Archived |
| **Related requirements** | FR-IDORG-005 through FR-IDORG-011 |
| **Related scenarios** | SCN-IDORG-004 through SCN-IDORG-012, SCN-IDORG-024 |
| **Open decisions** | OQ-IDORG-007, OQ-IDORG-009 |
| **Risks** | RISK-IDORG-006, RISK-IDORG-007, RISK-IDORG-008 |

### State Diagram

See [provider-onboarding-verification-and-publication-model.md](provider-onboarding-verification-and-publication-model.md#onboarding-and-publication-state-diagram).

### Blocked Transitions

| Transition | Reason |
|------------|--------|
| Draft → Published | Must pass Approved |
| Draft → Approved | Must pass Pending Verification |
| Rejected → Published | Must reapply — `OPEN_DECISION` |
| Archived → Published | Must create new organisation — `ASSUMPTION` |

### Downstream Effects

| State | Discovery | Bookings | Finance |
|-------|-----------|----------|---------|
| Published | Visible | Accepted (if ready) | Active |
| Paused by Owner | Hidden | No new public | Active |
| Suspended by Platform | Hidden | Escalation | Frozen — `ASSUMPTION` |
| Archived | Hidden | None | Historical only |

---

## SM-IDORG-003 — Branch Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Govern individual bookable location operational state |
| **States** | Draft, Pending Review, Active, Paused, Closed, Archived |
| **Related requirements** | FR-IDORG-012 |
| **Related scenarios** | SCN-IDORG-005, SCN-IDORG-010 |
| **Open decisions** | OQ-IDORG-010 |
| **Risks** | RISK-IDORG-007 |

### State Diagram

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> PendingReview: Submit with org verification
    PendingReview --> Active: Approved with org
    Active --> Paused: Owner/Manager pauses
    Paused --> Active: Resume
    Active --> Closed: Close branch
    Closed --> Archived: Archive
    Paused --> Closed: Close
```

### Actor Transitions

| From | To | Actor | Audit |
|------|-----|-------|-------|
| Draft | Pending Review | Owner | Yes |
| Active | Paused | Owner, Manager | Yes |
| Active | Closed | Owner | Yes |
| Closed | Archived | Owner or Platform | Yes |

### Downstream Effects

| Transition | Map Pin | Bookings at Branch |
|------------|---------|-------------------|
| Active → Paused | Hidden | No new |
| Active → Closed | Hidden | Policy — future domain |
| → Archived | Removed | None |

---

## SM-IDORG-004 — Membership Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Govern team member relationship to Provider Organisation |
| **States** | Invited, Active, On Leave, Deactivated, Removed |
| **Related requirements** | FR-IDORG-014, FR-IDORG-016 |
| **Related scenarios** | SCN-IDORG-013, SCN-IDORG-023 |
| **Open decisions** | OQ-IDORG-012, OQ-IDORG-018 |
| **Risks** | RISK-IDORG-002, RISK-IDORG-013 |

### State Diagram

See [professional-membership-and-assignment-model.md](professional-membership-and-assignment-model.md#membership-lifecycle-state-diagram).

### Downstream Effects

| Transition | Role Assignments | Access |
|------------|-----------------|--------|
| → Removed | Revoked | None |
| → Deactivated | Suspended | None |
| Invited → Expired | None created | `OPEN_DECISION` |

---

## SM-IDORG-005 — Professional Assignment Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Govern professional service delivery linkage to branch |
| **States** | Invited, Active, On Leave, Deactivated, Removed |
| **Related requirements** | FR-IDORG-018, FR-IDORG-019, FR-IDORG-020 |
| **Related scenarios** | SCN-IDORG-016, SCN-IDORG-017, SCN-IDORG-018 |
| **Open decisions** | OQ-IDORG-013, OQ-IDORG-014, OQ-IDORG-015 |
| **Risks** | RISK-IDORG-009, RISK-IDORG-014, RISK-IDORG-016 |

### Blocked Transitions

| Transition | Reason |
|------------|--------|
| Removed → Active | Requires new assignment |
| Active without Active membership | Membership prerequisite |

### Downstream Effects

| Transition | Public Discovery | Historical Bookings |
|------------|------------------|---------------------|
| → Deactivated | Removed | Preserved |
| → Removed | Removed | Preserved |

---

## SM-IDORG-006 — Provider Verification Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track verification submission review within Pending Verification |
| **States** | Not Submitted, Submitted, Under Review, Changes Requested, Approved, Rejected |
| **Related requirements** | FR-IDORG-007, FR-IDORG-008 |
| **Related scenarios** | SCN-IDORG-007, SCN-IDORG-008 |
| **Open decisions** | OQ-IDORG-006 |
| **Risks** | RISK-IDORG-006 |

### State Diagram

```mermaid
stateDiagram-v2
    [*] --> NotSubmitted
    NotSubmitted --> Submitted: Owner submits
    Submitted --> UnderReview: Reviewer claims
    UnderReview --> ChangesRequested: Request changes
    ChangesRequested --> Submitted: Owner resubmits
    UnderReview --> Approved: Approve
    UnderReview --> Rejected: Reject
```

### Downstream Effects

| Outcome | Organisation State |
|---------|-------------------|
| Approved | → Approved |
| Rejected | → Rejected |
| Changes Requested | → Changes Requested |

---

## SM-IDORG-007 — Provider Publication Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track publication visibility within Approved/Published boundary |
| **States** | Not Published, Published, Paused, Suspended |
| **Related requirements** | FR-IDORG-009, FR-IDORG-010 |
| **Related scenarios** | SCN-IDORG-009, SCN-IDORG-010, SCN-IDORG-011 |
| **Open decisions** | OQ-IDORG-007 |
| **Risks** | RISK-IDORG-007, RISK-IDORG-008 |

### State Diagram

```mermaid
stateDiagram-v2
    [*] --> NotPublished
    NotPublished --> Published: Owner publishes
    Published --> Paused: Owner pauses
    Paused --> Published: Owner resumes
    Published --> Suspended: Platform suspends
    Suspended --> Published: Reinstate - OPEN_DECISION
```

### Distinction from SM-IDORG-002

SM-IDORG-002 is the authoritative organisation lifecycle. SM-IDORG-007 models the publication sub-concern for clarity in requirements traceability. Implementation may use single state machine.

---

## SM-IDORG-008 — Appointment Recipient Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Govern dependent recipient records managed by Account holder |
| **States** | Active, Archived |
| **Related requirements** | FR-IDORG-021, FR-IDORG-022 |
| **Related scenarios** | SCN-IDORG-019, SCN-IDORG-020 |
| **Open decisions** | OQ-IDORG-004, OQ-IDORG-016 |
| **Risks** | RISK-IDORG-011 |

### State Diagram

```mermaid
stateDiagram-v2
    [*] --> Active
    Active --> Archived: Guardian archives
    Archived --> [*]
```

### Blocked Transitions

| Transition | Reason |
|------------|--------|
| Archived → Active | Requires new recipient record — `ASSUMPTION` |

### Data Retention

Archived recipients: historical booking snapshots preserved; active profile not selectable for new bookings.

---

## State Machine Index

| ID | Name | State Count |
|----|------|-------------|
| SM-IDORG-001 | Account Lifecycle | 6 |
| SM-IDORG-002 | Provider Organisation Lifecycle | 9 |
| SM-IDORG-003 | Branch Lifecycle | 6 |
| SM-IDORG-004 | Membership Lifecycle | 5 |
| SM-IDORG-005 | Professional Assignment Lifecycle | 5 |
| SM-IDORG-006 | Provider Verification Lifecycle | 6 |
| SM-IDORG-007 | Provider Publication Lifecycle | 4 |
| SM-IDORG-008 | Appointment Recipient Lifecycle | 2 |
| **Total** | **8 state machines** | **43 states** |
