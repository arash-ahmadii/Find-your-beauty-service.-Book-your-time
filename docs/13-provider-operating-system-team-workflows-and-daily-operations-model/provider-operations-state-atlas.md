# Provider Operations State Atlas

**Status:** `DECIDED`  
**Related:** All concept documents in this domain

---

## SM-PROVOPS-001 — Provider Setup Readiness Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track Provider Organisation setup progress toward publication and live operations |
| **States** | Not Started, In Progress, Blocked, Ready for Publication Review, Publication Ready, Incomplete Post-Publish |
| **Valid transitions** | Not Started → In Progress; In Progress → Blocked or Ready for Publication Review; Blocked → In Progress; Ready for Publication Review → Publication Ready when verification and checklist rules satisfied |
| **Blocked transitions** | Publication Ready → Not Started; Direct to Live Operations from Draft |
| **Authorised actor** | Owner; Manager when delegated; System on verification state change |
| **Customer visibility** | None until Published |
| **Provider visibility** | Checklist progress without private verification detail to unauthorised roles |
| **Operations visibility** | Verification documents per Domain 07 |
| **Audit requirements** | Checklist item completion; verification state changes |
| **Historical preservation** | Setup attempt history retained |
| **Open decisions** | OQ-PROVOPS-001, OQ-PROVOPS-002 |
| **Related requirements** | FR-PROVOPS-001, FR-PROVOPS-002, FR-PROVOPS-003 |
| **Related scenarios** | SCN-PROVOPS-001, SCN-PROVOPS-002, SCN-PROVOPS-003 |

```mermaid
stateDiagram-v2
    [*] --> NotStarted
    NotStarted --> InProgress: owner begins setup
    InProgress --> Blocked: missing required item
    Blocked --> InProgress: item completed
    InProgress --> ReadyForPublicationReview: checklist threshold met
    ReadyForPublicationReview --> PublicationReady: verification + publish
```

| Blocked | Reason |
|---------|--------|
| Draft → Live Operations | Must be Published |
| Public discovery before Published | Domain 07 rule |

---

## SM-PROVOPS-002 — Live Operations Readiness Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track whether a Published Provider can enter daily operational workspaces |
| **States** | Not Eligible, Eligible, Operational, Degraded, Suspended |
| **Valid transitions** | Not Eligible → Eligible on Published; Eligible → Operational on first live session; Operational → Degraded on unresolved critical conflicts; Degraded → Operational on resolution; Operational → Suspended per platform policy |
| **Blocked transitions** | Not Eligible → Operational without Published |
| **Authorised actor** | System; Owner; Platform Operations for Suspended |
| **Customer visibility** | Booking availability per Domain 08/10 |
| **Provider visibility** | Operational mode indicator |
| **Operations visibility** | Suspension and verification |
| **Audit requirements** | Mode transitions |
| **Historical preservation** | Operational session history |
| **Open decisions** | OQ-PROVOPS-002 |
| **Related requirements** | FR-PROVOPS-003 |
| **Related scenarios** | SCN-PROVOPS-004, SCN-PROVOPS-003 |

---

## SM-PROVOPS-003 — Selected Branch Operational Context Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track active Branch scope for multi-branch daily operations |
| **States** | Unselected, Selected, Invalidated |
| **Valid transitions** | Unselected → Selected when user picks authorised Branch; Selected → Invalidated when scope revoked; Invalidated → Unselected |
| **Blocked transitions** | Selected → Selected for unauthorised Branch |
| **Authorised actor** | Provider user with Branch scope |
| **Customer visibility** | N/A |
| **Provider visibility** | Selected Branch filters all daily views |
| **Operations visibility** | N/A |
| **Audit requirements** | Branch context switch for high-risk actions |
| **Historical preservation** | Context at time of action preserved in audit |
| **Open decisions** | — |
| **Related requirements** | FR-PROVOPS-010 |
| **Related scenarios** | SCN-PROVOPS-004, SCN-PROVOPS-005, SCN-PROVOPS-006 |

---

## SM-PROVOPS-004 — Provider-Side Daily Operational Item Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Classify items surfacing in Today Operations, Reception Desk, or My Day |
| **States** | Upcoming, Actionable, Informational, In Progress, Completed, Resolved, Dismissed |
| **Valid transitions** | Upcoming → Actionable or Informational; Actionable → In Progress or Resolved; In Progress → Completed; Informational → Dismissed or Resolved |
| **Blocked transitions** | Completed → Actionable without new event |
| **Authorised actor** | System; authorised Provider roles per item type |
| **Customer visibility** | Underlying booking state only |
| **Provider visibility** | Per role daily context |
| **Operations visibility** | Escalated conflicts |
| **Audit requirements** | Actionable resolution |
| **Historical preservation** | Completed items in operational history |
| **Open decisions** | OQ-PROVOPS-003 |
| **Related requirements** | FR-PROVOPS-011, FR-PROVOPS-012, FR-PROVOPS-013 |
| **Related scenarios** | SCN-PROVOPS-004 through SCN-PROVOPS-008 |

---

## SM-PROVOPS-005 — Appointment Visibility Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Control which appointments appear in role-scoped calendar and daily views |
| **States** | Hidden, Visible, Restricted Detail, Archived |
| **Valid transitions** | Hidden → Visible when in scope; Visible → Restricted Detail when role limits apply; Visible → Archived after completion retention period |
| **Blocked transitions** | Hidden → Visible for out-of-scope Professional calendar |
| **Authorised actor** | System per role and scope rules |
| **Customer visibility** | Own bookings per Customer App |
| **Provider visibility** | Per calendar visibility matrix |
| **Operations visibility** | Full for support when authorised |
| **Audit requirements** | Access to restricted appointment detail |
| **Historical preservation** | Archived appointments retained |
| **Open decisions** | — |
| **Related requirements** | FR-PROVOPS-015, FR-PROVOPS-016 |
| **Related scenarios** | SCN-PROVOPS-007, SCN-PROVOPS-022 |

---

## SM-PROVOPS-006 — Walk-in Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track walk-in appointment from creation through completion |
| **States** | Validation Pending, Rejected, Created, Checked In, In Service, Completed, Cancelled, No-show |
| **Valid transitions** | Validation Pending → Created or Rejected; Created → Checked In; Checked In → In Service → Completed; Created → Cancelled; appropriate paths to No-show per Domain 10 |
| **Blocked transitions** | Validation Pending → Created without capacity; Created without Walk-in source indicator |
| **Authorised actor** | Owner, Manager, Reception for create; attendance actors per authority matrix |
| **Customer visibility** | If customer linked — booking record per OQ-PROVOPS-008 |
| **Provider visibility** | Full in Branch calendar |
| **Operations visibility** | Audit on rejection |
| **Audit requirements** | Creation validation outcome; source = Walk-in |
| **Historical preservation** | Full walk-in history |
| **Open decisions** | OQ-PROVOPS-008 |
| **Related requirements** | FR-PROVOPS-023, FR-PROVOPS-024, FR-PROVOPS-025 |
| **Related scenarios** | SCN-PROVOPS-015, SCN-PROVOPS-016 |

```mermaid
stateDiagram-v2
    [*] --> ValidationPending
    ValidationPending --> Rejected: capacity fail
    ValidationPending --> Created: valid
    Created --> CheckedIn
    CheckedIn --> InService
    InService --> Completed
```

---

## SM-PROVOPS-007 — Attendance Action Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track attendance state changes on appointments |
| **States** | Scheduled, Checked In, In Service, Completed, No-show Pending Review, Customer No-show, Provider No-show |
| **Valid transitions** | Per Domain 10 attendance model and authority matrix |
| **Blocked transitions** | Reception → Customer No-show finalise by default; Unauthorised role attendance change |
| **Authorised actor** | Per attendance authority matrix |
| **Customer visibility** | Customer-facing attendance where applicable |
| **Provider visibility** | Full in operational context |
| **Operations visibility** | Dispute and audit |
| **Audit requirements** | All attendance changes |
| **Historical preservation** | Immutable attendance history |
| **Open decisions** | OQ-PROVOPS-005, OQ-PROVOPS-006 |
| **Related requirements** | FR-PROVOPS-017 through FR-PROVOPS-022 |
| **Related scenarios** | SCN-PROVOPS-009 through SCN-PROVOPS-014 |

---

## SM-PROVOPS-008 — Customer No-show Review Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track flagging and finalisation of Customer No-show |
| **States** | Not Flagged, Flagged by Reception, Under Review, Finalised Customer No-show, Dismissed |
| **Valid transitions** | Not Flagged → Flagged; Flagged → Under Review; Under Review → Finalised or Dismissed |
| **Blocked transitions** | Flagged → Finalised by Reception by default |
| **Authorised actor** | Reception flag; Owner/Manager finalise |
| **Customer visibility** | Per Domain 10/12 notification rules |
| **Provider visibility** | Review queue for Manager/Owner |
| **Operations visibility** | Dispute context |
| **Audit requirements** | Flag and finalisation with actor |
| **Historical preservation** | No-show record retained; V1 no auto-punishment |
| **Open decisions** | OQ-PROVOPS-006 |
| **Related requirements** | FR-PROVOPS-020, FR-PROVOPS-021 |
| **Related scenarios** | SCN-PROVOPS-012, SCN-PROVOPS-013 |

---

## SM-PROVOPS-009 — Provider No-show Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track Provider failure to deliver booked service |
| **States** | Not Recorded, Proposed, Finalised Provider No-show, Disputed |
| **Valid transitions** | Not Recorded → Proposed → Finalised; Finalised → Disputed per Domain 12 |
| **Blocked transitions** | Reception or Professional finalise by default |
| **Authorised actor** | Owner, Manager |
| **Customer visibility** | Per notification policy |
| **Provider visibility** | Audit context |
| **Operations visibility** | Complaint linkage |
| **Audit requirements** | Finalisation with evidence context — OQ-PROVOPS-007 |
| **Historical preservation** | Permanent operational record |
| **Open decisions** | OQ-PROVOPS-007 |
| **Related requirements** | FR-PROVOPS-022 |
| **Related scenarios** | SCN-PROVOPS-014 |

---

## SM-PROVOPS-010 — Team Invitation Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track team member invitation from send to acceptance or expiry |
| **States** | Draft, Sent, Accepted, Expired, Revoked, Failed |
| **Valid transitions** | Draft → Sent; Sent → Accepted, Expired, or Revoked |
| **Blocked transitions** | Reception → Sent for Manager invite by default |
| **Authorised actor** | Owner; delegated Manager |
| **Customer visibility** | None |
| **Provider visibility** | Invitation status to inviter and invitee |
| **Operations visibility** | Fraud or abuse review if flagged |
| **Audit requirements** | Full invitation record with scope |
| **Historical preservation** | Invitation history retained |
| **Open decisions** | OQ-PROVOPS-013 |
| **Related requirements** | FR-PROVOPS-032 |
| **Related scenarios** | SCN-PROVOPS-023 |

---

## SM-PROVOPS-011 — Role Delegation Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track grant and revocation of Provider-side roles and permission scopes |
| **States** | Not Assigned, Pending, Active, Revoked, Superseded |
| **Valid transitions** | Not Assigned → Pending on invite; Pending → Active on accept; Active → Revoked or Superseded |
| **Blocked transitions** | Manager → Active Finance Access without Owner authority |
| **Authorised actor** | Owner; delegated Manager within limits |
| **Customer visibility** | None |
| **Provider visibility** | Team roster to authorised roles |
| **Operations visibility** | Escalation on abuse |
| **Audit requirements** | All grants and revocations |
| **Historical preservation** | Role history at time of booking actions |
| **Open decisions** | OQ-PROVOPS-014 |
| **Related requirements** | FR-PROVOPS-033, FR-PROVOPS-034, FR-PROVOPS-035 |
| **Related scenarios** | SCN-PROVOPS-024, SCN-PROVOPS-025, SCN-PROVOPS-026 |

---

## SM-PROVOPS-012 — Team Member Offboarding Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track safe removal of team member access while preserving operations |
| **States** | Active, Offboarding Initiated, Access Revoked, Availability Stopped, Conflicts Pending, Offboarding Complete |
| **Valid transitions** | Active → Offboarding Initiated; sequential to Complete with conflict resolution |
| **Blocked transitions** | Offboarding Complete without access revocation; Historical record erasure |
| **Authorised actor** | Owner; delegated Manager |
| **Customer visibility** | Booking change notifications if conflicts affect customer |
| **Provider visibility** | Conflict queue |
| **Operations visibility** | Audit trail |
| **Audit requirements** | Full offboarding steps |
| **Historical preservation** | Service records and bookings preserved |
| **Open decisions** | OQ-PROVOPS-014 |
| **Related requirements** | FR-PROVOPS-036, FR-PROVOPS-044 |
| **Related scenarios** | SCN-PROVOPS-032 |

---

## SM-PROVOPS-013 — Schedule-Change Conflict Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track conflicts between schedule/leave changes and confirmed bookings |
| **States** | None, Detected, Visible to Authorised Users, Resolution In Progress, Resolved, Escalated |
| **Valid transitions** | None → Detected on overlap; Detected → Visible; Visible → Resolution In Progress → Resolved or Escalated |
| **Blocked transitions** | Detected → Resolved via silent booking cancellation |
| **Authorised actor** | Owner, Manager; Professional for own leave submission |
| **Customer visibility** | When resolution changes booking |
| **Provider visibility** | Conflict in Today Operations |
| **Operations visibility** | Escalated unresolved conflicts |
| **Audit requirements** | Detection, resolution action, customer notification |
| **Historical preservation** | Conflict and resolution history |
| **Open decisions** | OQ-PROVOPS-015, OQ-PROVOPS-016 |
| **Related requirements** | FR-PROVOPS-029, FR-PROVOPS-037, FR-PROVOPS-038, FR-PROVOPS-039 |
| **Related scenarios** | SCN-PROVOPS-027, SCN-PROVOPS-028 |

```mermaid
stateDiagram-v2
    [*] --> None
    None --> Detected: schedule overlaps booking
    Detected --> Visible
    Visible --> ResolutionInProgress
    ResolutionInProgress --> Resolved: explicit action
    ResolutionInProgress --> Escalated: unresolved
```

---

## SM-PROVOPS-014 — Operational Note Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track purpose-limited operational notes on bookings |
| **States** | Draft, Active, Superseded, Retained Archive, Purged |
| **Valid transitions** | Draft → Active on valid content; Active → Superseded on edit policy; Active → Retained Archive per retention |
| **Blocked transitions** | Active with invalid profiling content; Cross-booking unrestricted notes |
| **Authorised actor** | Authorised Provider roles per scope |
| **Customer visibility** | None by default |
| **Provider visibility** | Scoped to relevant roles |
| **Operations visibility** | Abuse review if flagged |
| **Audit requirements** | Author, timestamp, scope |
| **Historical preservation** | Per OQ-PROVOPS-012 |
| **Open decisions** | OQ-PROVOPS-012 |
| **Related requirements** | FR-PROVOPS-031 |
| **Related scenarios** | SCN-PROVOPS-020, SCN-PROVOPS-021 |

---

## SM-PROVOPS-015 — Provider Service or Portfolio Change Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track public-impact service, profile and portfolio changes |
| **States** | Draft, Pending Moderation, Pending Publication, Published, Rejected, Archived |
| **Valid transitions** | Per Domain 09 publication and moderation rules |
| **Blocked transitions** | Reception → Published price change; Bypass verification |
| **Authorised actor** | Owner; delegated Manager; Professional own portfolio |
| **Customer visibility** | Published public content only |
| **Provider visibility** | Change status in setup or catalogue |
| **Operations visibility** | Moderation queue — Domain 14 |
| **Audit requirements** | High-impact changes |
| **Historical preservation** | Price and content history |
| **Open decisions** | OQ-PROVOPS-017, OQ-PROVOPS-018 |
| **Related requirements** | FR-PROVOPS-040, FR-PROVOPS-041, FR-PROVOPS-042 |
| **Related scenarios** | SCN-PROVOPS-029, SCN-PROVOPS-030, SCN-PROVOPS-031 |
