# Platform Operations State Atlas

**Status:** `DECIDED`  
**Related:** All concept documents in this domain

---

## SM-OPS-001 — Internal Case Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track internal operational Case from intake to closure |
| **States** | New, Triaged, Assigned, In Progress, Pending External, Escalated, Resolved, Closed |
| **Valid transitions** | New → Triaged → Assigned → In Progress; In Progress ↔ Escalated; In Progress → Resolved → Closed |
| **Blocked transitions** | Closed → In Progress without new event; Resolved without outcome |
| **Authorised actor** | Assigned internal role; system on intake |
| **Host Application visibility** | Module UI per role |
| **Internal role visibility** | Per queue and assignment |
| **Customer/Provider visibility** | External communication only per policy |
| **Audit requirements** | Assignment, escalation, resolution |
| **Historical preservation** | Closed cases retained |
| **Open decisions** | OQ-OPS-008, OQ-OPS-009, OQ-OPS-010 |
| **Related requirements** | FR-OPS-009, FR-OPS-010, FR-OPS-011, FR-OPS-012, FR-OPS-013 |
| **Related scenarios** | SCN-OPS-014, SCN-OPS-035 |

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Triaged
    Triaged --> Assigned
    Assigned --> InProgress
    InProgress --> Escalated
    InProgress --> Resolved
    Resolved --> Closed
```

---

## SM-OPS-002 — Queue Assignment Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track Case assignment within operational queues |
| **States** | Unassigned, Assigned, Reassigned, Unassigned from closure |
| **Valid transitions** | Unassigned → Assigned; Assigned → Reassigned with audit |
| **Blocked transitions** | Self-assign without audit policy |
| **Authorised actor** | Queue-eligible internal roles |
| **Host Application visibility** | Queue views |
| **Internal role visibility** | Per queue-to-role matrix |
| **Customer/Provider visibility** | None |
| **Audit requirements** | Assignment history |
| **Historical preservation** | Full assignment history |
| **Open decisions** | OQ-OPS-009 |
| **Related requirements** | FR-OPS-010 |
| **Related scenarios** | SCN-OPS-005, SCN-OPS-014 |

---

## SM-OPS-003 — Provider Verification Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track Provider verification review separate from publication |
| **States** | Draft, Pending Verification, Changes Requested, Verification Approved, Verification Rejected |
| **Valid transitions** | Per Domain 07; Reviewer approves or requests changes |
| **Blocked transitions** | Verification Approved → Published without publication workflow |
| **Authorised actor** | Provider Verification Reviewer; Operations Admin oversight |
| **Host Application visibility** | Verification queue |
| **Internal role visibility** | Evidence limited to authorised roles |
| **Customer/Provider visibility** | Provider sees own submission status |
| **Audit requirements** | All verification decisions |
| **Historical preservation** | Verification history retained |
| **Open decisions** | OQ-OPS-011 |
| **Related requirements** | FR-OPS-014, FR-OPS-015 |
| **Related scenarios** | SCN-OPS-005, SCN-OPS-006 |

---

## SM-OPS-004 — Publication Readiness Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track operational readiness before publication |
| **States** | Not Ready, Partially Ready, Ready for Publication Review, Blocked |
| **Valid transitions** | Progress as checklist items complete — OQ-OPS-012 |
| **Blocked transitions** | Ready without Verification Approved |
| **Authorised actor** | System; Operations Admin |
| **Host Application visibility** | Publication readiness queue |
| **Internal role visibility** | Ops Admin, Reviewer read-only context |
| **Customer/Provider visibility** | Provider setup status Domain 13 |
| **Audit requirements** | Readiness state changes |
| **Historical preservation** | Checklist history |
| **Open decisions** | OQ-OPS-012 |
| **Related requirements** | FR-OPS-016 |
| **Related scenarios** | SCN-OPS-007, SCN-OPS-009 |

---

## SM-OPS-005 — Provider Publication Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track public publication of Provider Organisation and Branch |
| **States** | Unpublished, Publication Pending, Published, Publication Revoked |
| **Valid transitions** | Unpublished → Published via Ops Admin when eligible; Published → Revoked via pause/suspension |
| **Blocked transitions** | Verif. Reviewer → Published; Published without readiness |
| **Authorised actor** | Operations Admin |
| **Host Application visibility** | Publication actions |
| **Internal role visibility** | Ops Admin primary |
| **Customer/Provider visibility** | Public discovery Domain 08 |
| **Audit requirements** | All publication decisions |
| **Historical preservation** | Publication history |
| **Open decisions** | OQ-OPS-012 |
| **Related requirements** | FR-OPS-017 |
| **Related scenarios** | SCN-OPS-008, SCN-OPS-009 |

---

## SM-OPS-006 — Provider Pause Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track temporary Provider or Branch pause |
| **States** | Active, Paused, Unpause Pending |
| **Valid transitions** | Active ↔ Paused with reason and audit |
| **Blocked transitions** | Pause without authorised role |
| **Authorised actor** | Operations Admin |
| **Host Application visibility** | Governance queue |
| **Internal role visibility** | Ops Admin |
| **Customer/Provider visibility** | Discovery/booking impact per policy |
| **Audit requirements** | Pause and unpause |
| **Historical preservation** | Pause history |
| **Open decisions** | OQ-OPS-013 |
| **Related requirements** | FR-OPS-019 |
| **Related scenarios** | SCN-OPS-010 |

---

## SM-OPS-007 — Provider Suspension Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track platform suspension with customer protection |
| **States** | Active, Suspension Proposed, Suspended, Suspension Under Review |
| **Valid transitions** | Active → Suspended with case; requires customer-protection workflow if bookings exist |
| **Blocked transitions** | Suspended via single complaint auto-trigger; silent booking cancel |
| **Authorised actor** | Operations Admin |
| **Host Application visibility** | Suspension queue |
| **Internal role visibility** | Ops Admin |
| **Customer/Provider visibility** | Notifications Domain 12 |
| **Audit requirements** | Reason, actor, booking impact assessment |
| **Historical preservation** | Suspension records |
| **Open decisions** | OQ-OPS-013, OQ-OPS-014 |
| **Related requirements** | FR-OPS-020, FR-OPS-024 |
| **Related scenarios** | SCN-OPS-011, SCN-OPS-012 |

---

## SM-OPS-008 — Provider Reinstatement Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track reinstatement after suspension |
| **States** | Suspended, Reinstatement Review, Reinstatement Approved, Reinstatement Denied, Active |
| **Valid transitions** | Suspended → Review → Active only after readiness revalidation |
| **Blocked transitions** | Automatic public restore without validation — `DECIDED` |
| **Authorised actor** | Operations Admin |
| **Host Application visibility** | Reinstatement queue |
| **Internal role visibility** | Ops Admin |
| **Customer/Provider visibility** | Per reinstatement policy |
| **Audit requirements** | Reinstatement criteria checklist |
| **Historical preservation** | Appeal and reinstatement history |
| **Open decisions** | OQ-OPS-014 |
| **Related requirements** | FR-OPS-021 |
| **Related scenarios** | SCN-OPS-013 |

---

## SM-OPS-009 — Provider Archival Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track Provider archival while preserving records |
| **States** | Active or Suspended, Archival Proposed, Archived |
| **Valid transitions** | → Archived with audit; operations stop |
| **Blocked transitions** | Archival erasing booking/finance/audit records |
| **Authorised actor** | Operations Admin |
| **Host Application visibility** | Archival queue |
| **Internal role visibility** | Ops Admin |
| **Customer/Provider visibility** | No new operations |
| **Audit requirements** | Archival reason and scope |
| **Historical preservation** | Full historical retention — `DECIDED` |
| **Open decisions** | — |
| **Related requirements** | FR-OPS-022 |
| **Related scenarios** | SCN-OPS-035 |

---

## SM-OPS-010 — Complaint and Support Escalation Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track support and complaint Case escalation |
| **States** | Open, Assigned, Investigating, Escalated to Finance, Escalated to Operations, Escalated to Moderation Referral, Resolved, Closed |
| **Valid transitions** | Per Domain 12 boundaries; escalation paths defined |
| **Blocked transitions** | Moderation referral granting full complaint evidence |
| **Authorised actor** | Support Agent; escalation targets |
| **Host Application visibility** | Support queue |
| **Internal role visibility** | Case-scoped |
| **Customer/Provider visibility** | Policy-limited communication |
| **Audit requirements** | Escalation and resolution |
| **Historical preservation** | Full case trace |
| **Open decisions** | OQ-OPS-018 |
| **Related requirements** | FR-OPS-025, FR-OPS-026 |
| **Related scenarios** | SCN-OPS-014, SCN-OPS-015, SCN-OPS-016, SCN-OPS-019 |

---

## SM-OPS-011 — Moderation Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track public content moderation decisions |
| **States** | Pending Review, Under Review, Approved, Action Taken, Appealed, Closed |
| **Valid transitions** | Review → Approved or Action Taken; appeal per OQ-OPS-016 |
| **Blocked transitions** | Silent Review alteration; access private consultation media |
| **Authorised actor** | Content and Review Moderator |
| **Host Application visibility** | Moderation queue |
| **Internal role visibility** | Moderator |
| **Customer/Provider visibility** | Public content effect only |
| **Audit requirements** | Reason, original content preservation |
| **Historical preservation** | Moderation history |
| **Open decisions** | OQ-OPS-015, OQ-OPS-016, OQ-OPS-017 |
| **Related requirements** | FR-OPS-028, FR-OPS-029, FR-OPS-030 |
| **Related scenarios** | SCN-OPS-017, SCN-OPS-018, SCN-OPS-019 |

---

## SM-OPS-012 — Financial Adjustment Review Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track future Booking Credit and payment adjustment reviews |
| **States** | Not Enabled, Escalated, Under Review, Approved, Rejected, Applied, Closed |
| **Valid transitions** | V1: Not Enabled default; future per Domain 11 |
| **Blocked transitions** | Apply without case, reason, audit |
| **Authorised actor** | Finance Operations |
| **Host Application visibility** | Finance queue when enabled |
| **Internal role visibility** | Finance Operations |
| **Customer/Provider visibility** | Per Domain 11 |
| **Audit requirements** | Before/after state |
| **Historical preservation** | Finance case history |
| **Open decisions** | OQ-OPS-019, OQ-OPS-020 |
| **Related requirements** | FR-OPS-031, FR-OPS-032, FR-OPS-033 |
| **Related scenarios** | SCN-OPS-020, SCN-OPS-021 |

---

## SM-OPS-013 — Refund Review Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track future refund review cases |
| **States** | Not Enabled, Escalated, Under Review, Approved, Rejected, Processed, Closed |
| **Valid transitions** | Future phase when Domain 11 enables |
| **Blocked transitions** | Uncontrolled refund without workflow |
| **Authorised actor** | Finance Operations |
| **Host Application visibility** | Refund queue future |
| **Internal role visibility** | Finance Operations |
| **Customer/Provider visibility** | Domain 11 |
| **Audit requirements** | Full financial audit |
| **Historical preservation** | Refund case records |
| **Open decisions** | OQ-OPS-019, OQ-OPS-020 |
| **Related requirements** | FR-OPS-031 |
| **Related scenarios** | SCN-OPS-020 |

---

## SM-OPS-014 — Account Recovery Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track controlled account recovery requests |
| **States** | Submitted, Under Review, Additional Evidence Required, Approved, Denied, Applied, Closed |
| **Valid transitions** | Submitted → review → Approved/Denied → Applied via API |
| **Blocked transitions** | Simple edit recovery without case |
| **Authorised actor** | Operations Admin |
| **Host Application visibility** | Identity queue |
| **Internal role visibility** | Authorised identity roles |
| **Customer/Provider visibility** | Customer notification |
| **Audit requirements** | Evidence and outcome |
| **Historical preservation** | Identity action history |
| **Open decisions** | OQ-OPS-023 |
| **Related requirements** | FR-OPS-037 |
| **Related scenarios** | SCN-OPS-024 |

---

## SM-OPS-015 — Account Merge Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track controlled account merge with conflict detection |
| **States** | Submitted, Conflict Detected, Escalated, Approved, Denied, Merged, Closed |
| **Valid transitions** | Conflict → Escalation — SCN-OPS-025 |
| **Blocked transitions** | Silent merge of unrelated histories |
| **Authorised actor** | Operations Admin |
| **Host Application visibility** | Identity queue |
| **Internal role visibility** | Authorised roles |
| **Customer/Provider visibility** | Per merge policy |
| **Audit requirements** | Conflict assessment, merge outcome |
| **Historical preservation** | Pre-merge records retained |
| **Open decisions** | OQ-OPS-024 |
| **Related requirements** | FR-OPS-038 |
| **Related scenarios** | SCN-OPS-025 |

---

## SM-OPS-016 — Deletion Request Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track deletion requests with retention rules |
| **States** | Submitted, Privacy Review, Finance Retention Check, Approved Partial, Approved Full, Denied, Applied, Closed |
| **Valid transitions** | Review → outcome respecting retention |
| **Blocked transitions** | Destroy finance/audit/booking retained records |
| **Authorised actor** | Operations Admin |
| **Host Application visibility** | Identity queue |
| **Internal role visibility** | Authorised roles |
| **Customer/Provider visibility** | Deletion outcome per policy |
| **Audit requirements** | Retention decision trail |
| **Historical preservation** | Retained records per law |
| **Open decisions** | OQ-OPS-025 |
| **Related requirements** | FR-OPS-039 |
| **Related scenarios** | SCN-OPS-026 |

---

## SM-OPS-017 — Break-glass Access Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track Super Admin emergency access sessions |
| **States** | Inactive, Requested, Active, Expired, Revoked, Post Review Complete |
| **Valid transitions** | Inactive → Active with reason → Expired → Post Review |
| **Blocked transitions** | Non-Super Admin activation; indefinite Active |
| **Authorised actor** | Super Admin only |
| **Host Application visibility** | Emergency access UI |
| **Internal role visibility** | Super Admin; security review |
| **Customer/Provider visibility** | None direct |
| **Audit requirements** | Every action during session |
| **Historical preservation** | Permanent break-glass log |
| **Open decisions** | OQ-OPS-028, OQ-OPS-029, OQ-OPS-030 |
| **Related requirements** | FR-OPS-041, FR-OPS-042, FR-OPS-043 |
| **Related scenarios** | SCN-OPS-029, SCN-OPS-030, SCN-OPS-031 |

```mermaid
stateDiagram-v2
    [*] --> Inactive
    Inactive --> Active: Super Admin reason
    Active --> Expired: time limit
    Active --> Revoked
    Expired --> PostReview
    PostReview --> [*]
```

---

## SM-OPS-018 — Controlled Configuration and Policy-version Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track versioned taxonomy, policy and feature configuration |
| **States** | Draft, Pending Approval, Active, Superseded, Rolled Back, Rejected |
| **Valid transitions** | Draft → Pending → Active; Active → Superseded; rollback where safe |
| **Blocked transitions** | Dangerous feature flag broad edit V1; untracked publish |
| **Authorised actor** | Operations Admin |
| **Host Application visibility** | Controlled admin UI |
| **Internal role visibility** | Ops Admin |
| **Customer/Provider visibility** | Effect of published policy only |
| **Audit requirements** | Version, actor, diff context |
| **Historical preservation** | All versions retained |
| **Open decisions** | OQ-OPS-021, OQ-OPS-022 |
| **Related requirements** | FR-OPS-034, FR-OPS-035, FR-OPS-036 |
| **Related scenarios** | SCN-OPS-022, SCN-OPS-023 |
