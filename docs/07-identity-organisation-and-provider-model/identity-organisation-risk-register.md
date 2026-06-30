# Identity and Organisation Risk Register

**Status:** `RISK` (living register)  
**ID Prefix:** `RISK-IDORG-NNN`  
**Related:** [Technical Risk Register](../06-technical-risks-and-readiness/technical-risk-register.md)

---

## RISK-IDORG-001 — Duplicate Accounts

| Field | Value |
|-------|-------|
| **Description** | Same person creates multiple Accounts via different mobile numbers or identity linking failures, fragmenting history and permissions. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | identity module, customers module |
| **Prevention direction** | Mobile uniqueness; Apple identity deduplication; merge workflow per OQ-IDORG-002 |
| **Detection direction** | Duplicate detection heuristics; support reports |
| **Owner** | Backend lead / Product |
| **Status** | `RISK` |
| **Related requirements** | FR-IDORG-001, FR-IDORG-004 |
| **Related scenarios** | SCN-IDORG-002 |
| **Related open decisions** | OQ-IDORG-002 |
| **Foundation risk** | — |

---

## RISK-IDORG-002 — Role Escalation

| Field | Value |
|-------|-------|
| **Description** | Team member gains permissions beyond assigned scope through misconfiguration, bug, or social engineering. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | roles-and-permissions module |
| **Prevention direction** | Scoped role assignments; server-side enforcement; audit on grants |
| **Detection direction** | Authorization integration tests; audit anomaly detection |
| **Owner** | Backend lead / Security |
| **Status** | `RISK` |
| **Related requirements** | FR-IDORG-016, FR-IDORG-028 |
| **Related scenarios** | SCN-IDORG-013, SCN-IDORG-023 |
| **Related open decisions** | OQ-IDORG-011 |
| **Foundation risk** | RISK-TECH-014 |

---

## RISK-IDORG-003 — Provider Access to Unrelated Customer Data

| Field | Value |
|-------|-------|
| **Description** | Provider team member views customer personal data or booking history outside their assigned scope. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | roles-and-permissions module, bookings module, customers module |
| **Prevention direction** | ASSIGNED_PROFESSIONAL and BRANCH scope enforcement; minimum necessary data |
| **Detection direction** | Access audit; penetration test |
| **Owner** | Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-IDORG-030, FR-IDORG-029 |
| **Related scenarios** | SCN-IDORG-016 |
| **Related open decisions** | — |
| **Foundation risk** | RISK-TECH-014 |

---

## RISK-IDORG-004 — Reception Accessing Finance Data

| Field | Value |
|-------|-------|
| **Description** | Reception operator accesses settlement reports, payout settings, or financial dashboards without Finance Access. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | roles-and-permissions module, finance module |
| **Prevention direction** | Default NO_ACCESS for finance; explicit Finance Access grant |
| **Detection direction** | Authorization tests; denied access logging |
| **Owner** | Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-IDORG-029, FR-IDORG-017 |
| **Related scenarios** | SCN-IDORG-015 |
| **Related open decisions** | — |
| **Foundation risk** | RISK-TECH-014 |

---

## RISK-IDORG-005 — Platform Support Overreach

| Field | Value |
|-------|-------|
| **Description** | Support Agent browses unrelated customer or provider data outside assigned support case scope. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | operations module, complaints-and-support module |
| **Prevention direction** | Case-scoped access only; audit case opens |
| **Detection direction** | Case access audit review |
| **Owner** | Operations / Security |
| **Status** | `RISK` |
| **Related requirements** | FR-IDORG-026 |
| **Related scenarios** | SCN-IDORG-021 |
| **Related open decisions** | — |
| **Foundation risk** | RISK-TECH-014 |

---

## RISK-IDORG-006 — Provider Verification Fraud

| Field | Value |
|-------|-------|
| **Description** | Fraudulent actor submits fake verification documents to gain public marketplace visibility. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | provider-verification module, operations module |
| **Prevention direction** | Manual review; document storage separation; reviewer training |
| **Detection direction** | Post-approval audits; complaint correlation |
| **Owner** | Operations / Product |
| **Status** | `RISK` |
| **Related requirements** | FR-IDORG-007, FR-IDORG-008, FR-IDORG-027 |
| **Related scenarios** | SCN-IDORG-007, SCN-IDORG-022 |
| **Related open decisions** | OQ-IDORG-006 |
| **Foundation risk** | RISK-TECH-006 |

---

## RISK-IDORG-007 — Public Exposure of Private Locations

| Field | Value |
|-------|-------|
| **Description** | Private home address or non-public studio location appears as public Map Pin. |
| **Severity** | critical |
| **Likelihood** | low |
| **Affected systems** | branches module, map-and-location module, discovery module |
| **Prevention direction** | Public visibility authorisation gate; address classification; verification review |
| **Detection direction** | Pre-publication review; automated address flagging — ASSUMPTION |
| **Owner** | Product / Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-IDORG-013 |
| **Related scenarios** | SCN-IDORG-010 |
| **Related open decisions** | OQ-IDORG-006 |
| **Foundation risk** | ADR-018 |

---

## RISK-IDORG-008 — Incomplete Suspension Handling

| Field | Value |
|-------|-------|
| **Description** | Platform suspension fails to address existing future bookings, leaving customers without communication or providers in ambiguous state. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | organisations module, operations module, bookings module |
| **Prevention direction** | Suspension playbook; future booking escalation; support cases |
| **Detection direction** | Post-suspension booking audit |
| **Owner** | Operations / Product |
| **Status** | `RISK` |
| **Related requirements** | FR-IDORG-011 |
| **Related scenarios** | SCN-IDORG-012 |
| **Related open decisions** | OQ-IDORG-007, OQ-IDORG-010 |

---

## RISK-IDORG-009 — Orphaned Bookings After Professional Departure

| Field | Value |
|-------|-------|
| **Description** | Professional removal corrupts booking records or leaves bookings without valid professional attribution. |
| **Severity** | high |
| **Likelihood** | low |
| **Affected systems** | professionals module, bookings module |
| **Prevention direction** | Snapshot professional on booking; soft deactivation not deletion |
| **Detection direction** | Referential integrity checks |
| **Owner** | Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-IDORG-020 |
| **Related scenarios** | SCN-IDORG-017 |
| **Related open decisions** | OQ-IDORG-018 |

---

## RISK-IDORG-010 — Loss of Historical Audit Records

| Field | Value |
|-------|-------|
| **Description** | Archival, offboarding, or account deletion incorrectly deletes audit events required for compliance and investigation. |
| **Severity** | critical |
| **Likelihood** | low |
| **Affected systems** | audit module, organisations module, identity module |
| **Prevention direction** | Append-only audit; archival preserves audit; deletion policy review |
| **Detection direction** | Audit integrity checks — background job |
| **Owner** | Backend lead / Security |
| **Status** | `RISK` |
| **Related requirements** | FR-IDORG-028, FR-IDORG-025 |
| **Related scenarios** | SCN-IDORG-023, SCN-IDORG-024 |
| **Related open decisions** | OQ-IDORG-001 |
| **Foundation risk** | RISK-TECH-011 |

---

## RISK-IDORG-011 — Child Privacy Exposure

| Field | Value |
|-------|-------|
| **Description** | Child appointment recipient data overexposed to providers or retained beyond necessity. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | customers module, bookings module |
| **Prevention direction** | Minimum data; scoped provider visibility; retention policy |
| **Detection direction** | Privacy review; access audit |
| **Owner** | Product / Legal |
| **Status** | `RISK` |
| **Related requirements** | FR-IDORG-021 |
| **Related scenarios** | SCN-IDORG-019 |
| **Related open decisions** | OQ-IDORG-005, OQ-IDORG-016, OQ-IDORG-017 |

---

## RISK-IDORG-012 — Owner Account Loss

| Field | Value |
|-------|-------|
| **Description** | Provider Organisation Owner loses Account access (mobile loss) blocking all organisational management. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | identity module, organisations module |
| **Prevention direction** | Linked identity recovery; operations recovery procedure — OQ-IDORG-003 |
| **Detection direction** | Support tickets; failed login patterns |
| **Owner** | Product / Operations |
| **Status** | `RISK` |
| **Related requirements** | FR-IDORG-001, FR-IDORG-014 |
| **Related scenarios** | SCN-IDORG-003 |
| **Related open decisions** | OQ-IDORG-003 |

---

## RISK-IDORG-013 — Improper Finance Access Delegation

| Field | Value |
|-------|-------|
| **Description** | Owner grants Finance Access to inappropriate team member, or fails to revoke on departure. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | roles-and-permissions module, finance module |
| **Prevention direction** | Owner-only grant; offboarding checklist — OQ-IDORG-018; audit |
| **Detection direction** | Periodic access review — ASSUMPTION |
| **Owner** | Product / Owner education |
| **Status** | `RISK` |
| **Related requirements** | FR-IDORG-017, FR-IDORG-028 |
| **Related scenarios** | SCN-IDORG-014, SCN-IDORG-023 |
| **Related open decisions** | OQ-IDORG-018 |

---

## RISK-IDORG-014 — Cross-Organisation Data Leakage

| Field | Value |
|-------|-------|
| **Description** | Person with roles in multiple organisations accesses data from Organisation A while acting in Organisation B context. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | roles-and-permissions module, all provider modules |
| **Prevention direction** | Organisation-scoped queries; active context enforcement |
| **Detection direction** | Cross-org authorization tests |
| **Owner** | Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-IDORG-001, FR-IDORG-016 |
| **Related scenarios** | SCN-IDORG-003, SCN-IDORG-018 |
| **Related open decisions** | OQ-IDORG-013 |

---

## RISK-IDORG-015 — Cross-Organisation Scope Confusion

| Field | Value |
|-------|-------|
| **Description** | Professional working at multiple organisations has ambiguous service, portfolio, or availability scope. |
| **Severity** | medium |
| **Likelihood** | medium |
| **Affected systems** | professionals module, service-catalogue module, availability module |
| **Prevention direction** | Explicit per-org assignment records; independent scopes |
| **Detection direction** | Scope validation on booking |
| **Owner** | Product / Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-IDORG-018, FR-IDORG-019 |
| **Related scenarios** | SCN-IDORG-018 |
| **Related open decisions** | OQ-IDORG-013, OQ-IDORG-015 |

---

## RISK-IDORG-016 — Confusing Role and Profession

| Field | Value |
|-------|-------|
| **Description** | Implementation or UX treats Profession labels as permission roles, granting incorrect access or service visibility. |
| **Severity** | medium |
| **Likelihood** | medium |
| **Affected systems** | professionals module, roles-and-permissions module |
| **Prevention direction** | Separate data models; documentation; code review checklist |
| **Detection direction** | Domain model tests; UX review |
| **Owner** | Backend lead / Product |
| **Status** | `RISK` |
| **Related requirements** | FR-IDORG-018 |
| **Related scenarios** | SCN-IDORG-013 |
| **Related open decisions** | — |

---

## RISK-IDORG-017 — Account Deletion Conflicts With Finance and Audit Retention

| Field | Value |
|-------|-------|
| **Description** | Account deletion removes or anonymises data that must be retained for financial reconciliation or audit. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | identity module, finance module, audit module |
| **Prevention direction** | Deletion policy defining retained vs removed; anonymisation not deletion for finance |
| **Detection direction** | Pre-deletion retention check |
| **Owner** | Legal / Finance / Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-IDORG-003 |
| **Related scenarios** | SCN-IDORG-002 |
| **Related open decisions** | OQ-IDORG-001 |
| **Foundation risk** | RISK-TECH-018, OQ-TECH-020 |

---

## Summary

| Severity | Count |
|----------|-------|
| critical | 6 |
| high | 10 |
| medium | 1 |
| **Total** | **17** |
