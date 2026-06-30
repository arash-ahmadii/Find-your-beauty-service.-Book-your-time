# Trust and Safety State Atlas

**Status:** `DECIDED`  
**Related:** All concept documents in this domain

---

## SM-TRUST-001 — Safety Report Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track structured Safety Report from submission to closure |
| **States** | Draft, Submitted, Classified, Safety Case Open, Under Review, Outcome Recorded, Closed |
| **Valid transitions** | Submitted → Classified → Safety Case Open → Under Review → Outcome Recorded → Closed |
| **Blocked transitions** | Submitted → Closed without review; Submitted → Public Allegation |
| **Authorised actor** | Customer, Provider user; internal roles on review |
| **Customer visibility** | Status per policy — not public allegation — `DECIDED` |
| **Provider visibility** | Status per policy — not public allegation — `DECIDED` |
| **Internal-role visibility** | Case-scoped |
| **Audit requirements** | Submission, classification, outcomes |
| **Historical preservation** | Full report and case history |
| **Open decisions** | OQ-TRUST-002 |
| **Related requirements** | FR-TRUST-002, FR-TRUST-003, FR-TRUST-005 |
| **Related scenarios** | SCN-TRUST-002, SCN-TRUST-003 |

---

## SM-TRUST-002 — Complaint-to-Safety Escalation Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Preserve Complaint origin when reclassified to Safety Report |
| **States** | Complaint Active, Escalation Proposed, Safety Case Created, Complaint Linked, Closed |
| **Valid transitions** | Complaint Active → Escalation Proposed → Safety Case Created with link preserved |
| **Blocked transitions** | Escalation without historical Complaint trace |
| **Authorised actor** | Support Agent, Operations Admin |
| **Customer visibility** | Complaint status per Domain 12 |
| **Provider visibility** | Limited per policy |
| **Internal-role visibility** | Linked cases visible |
| **Audit requirements** | Escalation reason and actor |
| **Historical preservation** | Original Complaint ID retained — `DECIDED` |
| **Open decisions** | OQ-TRUST-002 |
| **Related requirements** | FR-TRUST-006 |
| **Related scenarios** | SCN-TRUST-005 |

---

## SM-TRUST-003 — Incident Severity Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track severity assignment and reassessment |
| **States** | Unassigned, Low, Medium, High, Critical, Reassessed |
| **Valid transitions** | Unassigned → assigned level; any level → Reassessed on new evidence |
| **Blocked transitions** | Severity from report volume alone |
| **Authorised actor** | Triage internal role |
| **Customer visibility** | None direct |
| **Provider visibility** | None direct |
| **Internal-role visibility** | Queue routing |
| **Audit requirements** | Assignment and reassessment |
| **Historical preservation** | Severity history |
| **Open decisions** | OQ-TRUST-003 |
| **Related requirements** | FR-TRUST-007, FR-TRUST-008 |
| **Related scenarios** | SCN-TRUST-006, SCN-TRUST-007, SCN-TRUST-008, SCN-TRUST-009 |

---

## SM-TRUST-004 — Protective Action Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track temporary risk-reduction measures during investigation |
| **States** | None, Proposed, Active, Expired, Revoked, Superseded |
| **Valid transitions** | Proposed → Active with case link; Active → Expired or Revoked; review required |
| **Blocked transitions** | Active without case; silent Confirmed Booking cancel |
| **Authorised actor** | Operations Admin or authorised Safety handler — OQ-TRUST-001 |
| **Customer visibility** | Booking impact notifications if applicable |
| **Provider visibility** | Notification per policy — OQ-TRUST-006 |
| **Internal-role visibility** | Case timeline |
| **Audit requirements** | Reason, duration, actor |
| **Historical preservation** | Protective action history |
| **Open decisions** | OQ-TRUST-008 |
| **Related requirements** | FR-TRUST-010, FR-TRUST-011, FR-TRUST-013 |
| **Related scenarios** | SCN-TRUST-012, SCN-TRUST-031 |

```mermaid
stateDiagram-v2
    [*] --> None
    None --> Proposed
    Proposed --> Active
    Active --> Expired
    Active --> Revoked
```

---

## SM-TRUST-005 — Enforcement Decision Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track final outcomes after Safety Case review |
| **States** | Pending, No Action, Warning, Correction Required, Content Removal, Temporary Restriction, Publication Pause, Suspension, Reinstatement Conditions, Archived |
| **Valid transitions** | Pending → outcome states after review |
| **Blocked transitions** | Suspension from single unreviewed report — `DECIDED` |
| **Authorised actor** | Authorised internal role per enforcement ladder — OQ-TRUST-009 |
| **Customer visibility** | Per outcome policy |
| **Provider visibility** | Per outcome policy — no public allegation pre-resolution |
| **Internal-role visibility** | Full case record |
| **Audit requirements** | Decision reason and evidence summary |
| **Historical preservation** | Permanent enforcement record |
| **Open decisions** | OQ-TRUST-009, OQ-TRUST-010 |
| **Related requirements** | FR-TRUST-014, FR-TRUST-030 |
| **Related scenarios** | SCN-TRUST-011, SCN-TRUST-030, SCN-TRUST-032 |

---

## SM-TRUST-006 — Appeal Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track Provider or Customer appeal of enforcement |
| **States** | Not Filed, Filed, Under Review, Upheld, Modified, Denied, Closed |
| **Valid transitions** | Filed → Under Review → outcome |
| **Blocked transitions** | Appeal bypasses audit record |
| **Authorised actor** | Appellant; review authority — OQ-TRUST-011 |
| **Customer visibility** | Appeal status per policy |
| **Provider visibility** | Appeal status per policy |
| **Internal-role visibility** | Appeal case |
| **Audit requirements** | Full appeal consideration record |
| **Historical preservation** | Appeal history |
| **Open decisions** | OQ-TRUST-011 |
| **Related requirements** | FR-TRUST-030 |
| **Related scenarios** | SCN-TRUST-032 |

---

## SM-TRUST-007 — Reinstatement Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track return from restriction or suspension |
| **States** | Not Applicable, Conditions Pending, Under Review, Reinstatement Approved, Reinstatement Denied, Active |
| **Valid transitions** | Per Domain 14 alignment after enforcement |
| **Blocked transitions** | Automatic reinstatement without readiness validation |
| **Authorised actor** | Operations Admin |
| **Customer visibility** | Discovery/booking restoration per policy |
| **Provider visibility** | Reinstatement status |
| **Internal-role visibility** | Case record |
| **Audit requirements** | Reinstatement criteria checklist |
| **Historical preservation** | Prior enforcement retained |
| **Open decisions** | OQ-TRUST-011 |
| **Related requirements** | FR-TRUST-030 |
| **Related scenarios** | SCN-TRUST-032 |

---

## SM-TRUST-008 — Sensitive-Evidence Access Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track access grants to sensitive evidence |
| **States** | No Access, Requested, Granted Case-Scoped, Denied, Expired, Revoked |
| **Valid transitions** | Requested → Granted or Denied; Granted → Expired or Revoked |
| **Blocked transitions** | Granted without active case |
| **Authorised actor** | System; authorised internal role |
| **Customer visibility** | None |
| **Provider visibility** | None |
| **Internal-role visibility** | Access log |
| **Audit requirements** | Every access event — SCN-TRUST-035 |
| **Historical preservation** | Access log retained — OQ-TRUST-016 |
| **Open decisions** | OQ-TRUST-015, OQ-TRUST-016, OQ-TRUST-017 |
| **Related requirements** | FR-TRUST-015, FR-TRUST-016 |
| **Related scenarios** | SCN-TRUST-015, SCN-TRUST-016, SCN-TRUST-034, SCN-TRUST-035 |

---

## SM-TRUST-009 — Public Portfolio Misuse Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track reported public Portfolio misuse and removal |
| **States** | Published, Reported, Protective Removal, Under Moderation, Removed, Restored, Consent Withdrawn |
| **Valid transitions** | Published → Reported → Protective Removal when severity warrants; final moderation outcome |
| **Blocked transitions** | Consultation Media auto-published |
| **Authorised actor** | Moderator; Operations on protective removal |
| **Customer visibility** | Public content state only |
| **Provider visibility** | Portfolio status |
| **Internal-role visibility** | Moderation case |
| **Audit requirements** | Reason, original content preservation |
| **Historical preservation** | Moderation history — `DECIDED` |
| **Open decisions** | OQ-TRUST-018, OQ-TRUST-019 |
| **Related requirements** | FR-TRUST-016 |
| **Related scenarios** | SCN-TRUST-008, SCN-TRUST-017, SCN-TRUST-018, SCN-TRUST-027 |

---

## SM-TRUST-010 — Conduct Report Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track Customer or Provider conduct Safety Reports |
| **States** | Submitted, Rate-Check Passed, Rate-Check Blocked, Classified, Under Review, Closed |
| **Valid transitions** | Submitted → rate check → classification |
| **Blocked transitions** | Auto-punishment on submit |
| **Authorised actor** | Reporter; internal review |
| **Customer visibility** | Own report status |
| **Provider visibility** | Own report status |
| **Internal-role visibility** | Safety Case |
| **Audit requirements** | Report and outcome |
| **Historical preservation** | Full history |
| **Open decisions** | OQ-TRUST-020 |
| **Related requirements** | FR-TRUST-002, FR-TRUST-003, FR-TRUST-020 |
| **Related scenarios** | SCN-TRUST-002, SCN-TRUST-003, SCN-TRUST-022 |

---

## SM-TRUST-011 — Report-Abuse Review Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track review of suspicious or bad-faith reporting patterns |
| **States** | Not Flagged, Pattern Detected, Under Review, Reporter Action, No Action, Closed |
| **Valid transitions** | Pattern Detected → Under Review; outcome without auto-blocking legitimate reporting |
| **Blocked transitions** | Auto-punish reporter without review — `DECIDED` |
| **Authorised actor** | Internal review role |
| **Customer visibility** | None unless outcome requires |
| **Provider visibility** | None unless outcome requires |
| **Internal-role visibility** | Review case |
| **Audit requirements** | Pattern and decision |
| **Historical preservation** | Review record |
| **Open decisions** | OQ-TRUST-021 |
| **Related requirements** | FR-TRUST-021 |
| **Related scenarios** | SCN-TRUST-022 |

---

## SM-TRUST-012 — Customer Hide Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track Customer personal discovery hide preferences |
| **States** | Not Hidden, Hidden, Restored |
| **Valid transitions** | Not Hidden ↔ Hidden per Customer action |
| **Blocked transitions** | Hide affects other Customers' discovery — `DECIDED` |
| **Authorised actor** | Customer |
| **Customer visibility** | Own hide list |
| **Provider visibility** | No public penalty — `DECIDED` |
| **Internal-role visibility** | Aggregate metrics only — ASSUMPTION |
| **Audit requirements** | Hide/unhide events optional — ASSUMPTION |
| **Historical preservation** | Preference history |
| **Open decisions** | — |
| **Related requirements** | FR-TRUST-022 |
| **Related scenarios** | SCN-TRUST-019 |

---

## SM-TRUST-013 — Provider Booking-Restriction Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track controlled Provider-side future-booking restriction on Customer |
| **States** | None, Requested, Under Review, Approved Restriction, Denied, Active, Expired, Revoked |
| **Valid transitions** | Requested → review → Approved or Denied |
| **Blocked transitions** | Free platform-wide block — `DECIDED` |
| **Authorised actor** | Provider request; internal approval — OQ-TRUST-022 |
| **Customer visibility** | Booking impact per policy |
| **Provider visibility** | Restriction status |
| **Internal-role visibility** | Safety or ops case |
| **Audit requirements** | Reason, anti-retaliation check |
| **Historical preservation** | Restriction history |
| **Open decisions** | OQ-TRUST-022, OQ-TRUST-023 |
| **Related requirements** | FR-TRUST-023, FR-TRUST-024 |
| **Related scenarios** | SCN-TRUST-020, SCN-TRUST-021 |

---

## SM-TRUST-014 — Impersonation and Account-Compromise Escalation Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track identity and security escalations |
| **States** | Signal Received, Classified, Identity Case Open, Protective Action Optional, Investigation, Recovery Workflow, Closed |
| **Valid transitions** | Signal → Identity Case; optional protective action; Domain 14 recovery if compromise |
| **Blocked transitions** | Signal → guilt; ordinary support closure without security review |
| **Authorised actor** | Internal security path; Domain 14 recovery |
| **Customer visibility** | Security notifications per policy |
| **Provider visibility** | Identity review notifications |
| **Internal-role visibility** | Identity case |
| **Audit requirements** | Full security timeline |
| **Historical preservation** | Security evidence per retention policy |
| **Open decisions** | OQ-TRUST-024, OQ-TRUST-025 |
| **Related requirements** | FR-TRUST-025, FR-TRUST-026 |
| **Related scenarios** | SCN-TRUST-023, SCN-TRUST-024, SCN-TRUST-025 |

---

## SM-TRUST-015 — Child-Safety Incident Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track child-related Safety Cases with heightened controls |
| **States** | Reported, Critical Escalation, Restricted Access Case, Under Review, Protective Action, Outcome, Closed |
| **Valid transitions** | Reported → Critical Escalation when criteria met; strict access throughout |
| **Blocked transitions** | Child case as ordinary support; unnecessary Provider data exposure |
| **Authorised actor** | Restricted internal handlers — OQ-TRUST-001, OQ-TRUST-012 |
| **Customer visibility** | Guardian-facing per policy |
| **Provider visibility** | Minimised — `DECIDED` |
| **Internal-role visibility** | Strict least privilege |
| **Audit requirements** | Enhanced audit — OQ-TRUST-026 |
| **Historical preservation** | Per child retention policy — OQ-TRUST-012 |
| **Open decisions** | OQ-TRUST-011, OQ-TRUST-012, OQ-TRUST-028 |
| **Related requirements** | FR-TRUST-018, FR-TRUST-019 |
| **Related scenarios** | SCN-TRUST-009, SCN-TRUST-026, SCN-TRUST-027 |

---

## SM-TRUST-016 — Privacy Request and Retention-Conflict Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track deletion/access requests conflicting with Safety retention |
| **States** | Submitted, Privacy Review, Retention Conflict Detected, Partial Outcome, Full Outcome Denied, Applied, Closed |
| **Valid transitions** | Review → conflict resolution per Domain 14 |
| **Blocked transitions** | Destroy required finance/audit/safety records |
| **Authorised actor** | Operations Admin; privacy review — OQ-TRUST-027 |
| **Customer visibility** | Request outcome |
| **Provider visibility** | N/A |
| **Internal-role visibility** | Privacy case |
| **Audit requirements** | Retention decision trail |
| **Historical preservation** | Retained records per policy |
| **Open decisions** | OQ-TRUST-027, OQ-TRUST-028 |
| **Related requirements** | FR-TRUST-027 |
| **Related scenarios** | SCN-TRUST-028 |
