# Provider Operations Risk Register

**Status:** `RISK` (register)  
**Domain:** `13-provider-operating-system-team-workflows-and-daily-operations-model`

---

## RISK-PROVOPS-001 — Reception receives excessive access

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PROVOPS-001 |
| **Title** | Reception receives excessive access |
| **Description** | Reception role gains finance, ownership or policy settings beyond Reception Desk needs. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Reception Desk, RBAC |
| **Prevention direction** | Default deny high-risk capabilities; role matrix tests |
| **Detection direction** | Access audits; permission regression tests |
| **Owner** | Product Owner + Security |
| **Status** | `RISK` |
| **Related requirements** | FR-PROVOPS-007, FR-PROVOPS-042 |
| **Related scenarios** | SCN-PROVOPS-006, SCN-PROVOPS-029 |
| **Related open decisions** | OQ-PROVOPS-014 |

---

## RISK-PROVOPS-002 — Professional sees unrelated calendar or customer data

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PROVOPS-002 |
| **Title** | Professional sees unrelated calendar or customer data |
| **Description** | Professional My Day or calendar leaks colleague or unrelated customer history. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | My Day, calendar, customer context |
| **Prevention direction** | Default self-scope; explicit delegation only |
| **Detection direction** | Access logs; QA negative scenarios |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-PROVOPS-008, FR-PROVOPS-015, FR-PROVOPS-030 |
| **Related scenarios** | SCN-PROVOPS-007, SCN-PROVOPS-022 |
| **Related open decisions** | — |

---

## RISK-PROVOPS-003 — Finance Access becomes broad administrative access

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PROVOPS-003 |
| **Title** | Finance Access becomes broad administrative access |
| **Description** | Finance role used for team, service or calendar control. |
| **Severity** | high |
| **Likelihood** | low |
| **Affected systems** | Finance Access, RBAC |
| **Prevention direction** | Separate finance scope from operations |
| **Detection direction** | Permission tests SCN-PROVOPS-008 |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-PROVOPS-009, FR-PROVOPS-034 |
| **Related scenarios** | SCN-PROVOPS-008, SCN-PROVOPS-024 |
| **Related open decisions** | OQ-PROVOPS-019 |

---

## RISK-PROVOPS-004 — Provider Setup too vague causes incomplete public profiles

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PROVOPS-004 |
| **Title** | Provider Setup too vague causes incomplete public profiles |
| **Description** | Weak checklist lets providers publish with missing critical setup. |
| **Severity** | medium |
| **Likelihood** | medium |
| **Affected systems** | Setup Mode, publication |
| **Prevention direction** | Checklist blockers; OQ-PROVOPS-001 |
| **Detection direction** | Publication readiness review |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-PROVOPS-001, FR-PROVOPS-002 |
| **Related scenarios** | SCN-PROVOPS-001, SCN-PROVOPS-002 |
| **Related open decisions** | OQ-PROVOPS-001, OQ-PROVOPS-002 |

---

## RISK-PROVOPS-005 — Published Provider becomes operationally unavailable

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PROVOPS-005 |
| **Title** | Published Provider becomes operationally unavailable |
| **Description** | Provider Published but cannot run daily operations coherently. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Live Operations |
| **Prevention direction** | Live entry conditions; degraded mode |
| **Detection direction** | Operational health monitoring |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-PROVOPS-003 |
| **Related scenarios** | SCN-PROVOPS-003, SCN-PROVOPS-004 |
| **Related open decisions** | OQ-PROVOPS-002 |

---

## RISK-PROVOPS-006 — Walk-in bypasses valid capacity

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PROVOPS-006 |
| **Title** | Walk-in bypasses valid capacity |
| **Description** | Walk-in creation ignores Professional availability causing double booking. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | Walk-in, calendar |
| **Prevention direction** | Mandatory capacity validation FR-PROVOPS-024 |
| **Detection direction** | Conflict detection; SCN-PROVOPS-016 |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-PROVOPS-023, FR-PROVOPS-024 |
| **Related scenarios** | SCN-PROVOPS-015, SCN-PROVOPS-016 |
| **Related open decisions** | OQ-PROVOPS-008 |

---

## RISK-PROVOPS-007 — Check-in or completion falsely recorded

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PROVOPS-007 |
| **Title** | Check-in or completion falsely recorded |
| **Description** | Attendance marked without actual service events. |
| **Severity** | high |
| **Likelihood** | low |
| **Affected systems** | Attendance |
| **Prevention direction** | Authority matrix; audit |
| **Detection direction** | Audit review; dispute signals |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-PROVOPS-017, FR-PROVOPS-019 |
| **Related scenarios** | SCN-PROVOPS-009, SCN-PROVOPS-011 |
| **Related open decisions** | OQ-PROVOPS-005 |

---

## RISK-PROVOPS-008 — No-show is misused

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PROVOPS-008 |
| **Title** | No-show is misused |
| **Description** | Customer No-show used punitively or without review. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | No-show |
| **Prevention direction** | Reception flag only; Manager/Owner finalise |
| **Detection direction** | No-show rate monitoring |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-PROVOPS-020, FR-PROVOPS-021 |
| **Related scenarios** | SCN-PROVOPS-012, SCN-PROVOPS-013 |
| **Related open decisions** | OQ-PROVOPS-006 |

---

## RISK-PROVOPS-009 — Confirmed Booking silently changed

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PROVOPS-009 |
| **Title** | Confirmed Booking silently changed |
| **Description** | Material booking change without customer visibility. |
| **Severity** | critical |
| **Likelihood** | low |
| **Affected systems** | Booking change |
| **Prevention direction** | Material change detection and workflow |
| **Detection direction** | Change audit alerts |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-PROVOPS-026, FR-PROVOPS-027, FR-PROVOPS-028 |
| **Related scenarios** | SCN-PROVOPS-017, SCN-PROVOPS-018 |
| **Related open decisions** | OQ-PROVOPS-009, OQ-PROVOPS-011 |

---

## RISK-PROVOPS-010 — Schedule change silently invalidates appointment

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PROVOPS-010 |
| **Title** | Schedule change silently invalidates appointment |
| **Description** | Leave or schedule edit auto-cancels confirmed bookings. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | Schedule conflict |
| **Prevention direction** | FR-PROVOPS-029 explicit conflict model |
| **Detection direction** | Conflict queue monitoring |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-PROVOPS-029, FR-PROVOPS-038 |
| **Related scenarios** | SCN-PROVOPS-027, SCN-PROVOPS-028 |
| **Related open decisions** | OQ-PROVOPS-016 |

---

## RISK-PROVOPS-011 — Operational conflict ignored

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PROVOPS-011 |
| **Title** | Operational conflict ignored |
| **Description** | Conflicts detected but not resolved leaving customers at risk. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Conflict management |
| **Prevention direction** | Visible conflict states; escalation |
| **Detection direction** | Unresolved conflict reports |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-PROVOPS-039 |
| **Related scenarios** | SCN-PROVOPS-028 |
| **Related open decisions** | OQ-PROVOPS-016 |

---

## RISK-PROVOPS-012 — Customer profiling notes become harmful or discriminatory

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PROVOPS-012 |
| **Title** | Customer profiling notes become harmful or discriminatory |
| **Description** | Operational notes used as unrestricted CRM profiling. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | Operational notes |
| **Prevention direction** | Content validation; prohibited patterns |
| **Detection direction** | Moderation sampling |
| **Owner** | Product Owner + Privacy |
| **Status** | `RISK` |
| **Related requirements** | FR-PROVOPS-031 |
| **Related scenarios** | SCN-PROVOPS-020, SCN-PROVOPS-021 |
| **Related open decisions** | OQ-PROVOPS-012 |

---

## RISK-PROVOPS-013 — Provider-side user sees internal platform notes

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PROVOPS-013 |
| **Title** | Provider-side user sees internal platform notes |
| **Description** | Platform moderation or Complaint internal notes exposed to providers. |
| **Severity** | critical |
| **Likelihood** | low |
| **Affected systems** | Customer context, complaints |
| **Prevention direction** | Hard boundary FR-PROVOPS-030 |
| **Detection direction** | Access denial audits |
| **Owner** | Product Owner + Security |
| **Status** | `RISK` |
| **Related requirements** | FR-PROVOPS-030 |
| **Related scenarios** | SCN-PROVOPS-034 |
| **Related open decisions** | — |

---

## RISK-PROVOPS-014 — Role delegation escalation

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PROVOPS-014 |
| **Title** | Role delegation escalation |
| **Description** | Manager or Reception escalates privileges beyond delegation. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | RBAC, delegation |
| **Prevention direction** | Owner-only high-risk grants |
| **Detection direction** | Delegation audit |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-PROVOPS-033, FR-PROVOPS-034 |
| **Related scenarios** | SCN-PROVOPS-024, SCN-PROVOPS-025 |
| **Related open decisions** | OQ-PROVOPS-014 |

---

## RISK-PROVOPS-015 — Team offboarding leaves access active

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PROVOPS-015 |
| **Title** | Team offboarding leaves access active |
| **Description** | Removed member retains app access or availability. |
| **Severity** | critical |
| **Likelihood** | low |
| **Affected systems** | Offboarding |
| **Prevention direction** | Immediate revocation workflow |
| **Detection direction** | Access reviews post-offboard |
| **Owner** | Product Owner + Security |
| **Status** | `RISK` |
| **Related requirements** | FR-PROVOPS-035, FR-PROVOPS-036 |
| **Related scenarios** | SCN-PROVOPS-026, SCN-PROVOPS-032 |
| **Related open decisions** | OQ-PROVOPS-014 |

---

## RISK-PROVOPS-016 — Professional departure breaks historical appointment context

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PROVOPS-016 |
| **Title** | Professional departure breaks historical appointment context |
| **Description** | Offboarding erases or orphanises history. |
| **Severity** | high |
| **Likelihood** | low |
| **Affected systems** | Offboarding, history |
| **Prevention direction** | FR-PROVOPS-044 preservation |
| **Detection direction** | History integrity checks |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-PROVOPS-036, FR-PROVOPS-044 |
| **Related scenarios** | SCN-PROVOPS-032 |
| **Related open decisions** | — |

---

## RISK-PROVOPS-017 — Service or price change by unauthorised role

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PROVOPS-017 |
| **Title** | Service or price change by unauthorised role |
| **Description** | Reception or Professional alters commercial terms. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Service catalogue |
| **Prevention direction** | FR-PROVOPS-040, FR-PROVOPS-042 |
| **Detection direction** | Catalogue change audit |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-PROVOPS-040, FR-PROVOPS-042 |
| **Related scenarios** | SCN-PROVOPS-029 |
| **Related open decisions** | OQ-PROVOPS-018 |

---

## RISK-PROVOPS-018 — Portfolio content exposes private media

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PROVOPS-018 |
| **Title** | Portfolio content exposes private media |
| **Description** | Portfolio publish leaks private consultation or customer media. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Portfolio, moderation |
| **Prevention direction** | Moderation workflow Domain 09/14 |
| **Detection direction** | Content review |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-PROVOPS-041 |
| **Related scenarios** | SCN-PROVOPS-030 |
| **Related open decisions** | OQ-PROVOPS-017 |

---

## RISK-PROVOPS-019 — Finance summary leaks restricted data

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PROVOPS-019 |
| **Title** | Finance summary leaks restricted data |
| **Description** | Finance summary shows settlement or cross-scope data inappropriately. |
| **Severity** | high |
| **Likelihood** | low |
| **Affected systems** | Finance summary |
| **Prevention direction** | Scope filtering Domain 11 |
| **Detection direction** | Finance access audit |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-PROVOPS-014, FR-PROVOPS-043 |
| **Related scenarios** | SCN-PROVOPS-008, SCN-PROVOPS-025 |
| **Related open decisions** | OQ-PROVOPS-019, OQ-PROVOPS-020 |

---

## RISK-PROVOPS-020 — Provider App grows into unmanageable accounting or HR product

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PROVOPS-020 |
| **Title** | Provider App grows into unmanageable accounting or HR product |
| **Description** | Scope creep adds payroll, HR or full accounting to Provider App. |
| **Severity** | medium |
| **Likelihood** | medium |
| **Affected systems** | Product scope |
| **Prevention direction** | OUT_OF_SCOPE enforcement in requirements |
| **Detection direction** | Architecture review gate |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-PROVOPS-014 |
| **Related scenarios** | — |
| **Related open decisions** | OQ-PROVOPS-021, OQ-PROVOPS-023 |

---

## RISK-PROVOPS-021 — Multi-branch scope leakage

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PROVOPS-021 |
| **Title** | Multi-branch scope leakage |
| **Description** | User sees Branch data outside selected or authorised scope. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Branch scope |
| **Prevention direction** | FR-PROVOPS-010 filtering |
| **Detection direction** | Cross-branch access tests |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-PROVOPS-010 |
| **Related scenarios** | SCN-PROVOPS-005 |
| **Related open decisions** | — |

---

## RISK-PROVOPS-022 — Incomplete audit trail for high-risk provider actions

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PROVOPS-022 |
| **Title** | Incomplete audit trail for high-risk provider actions |
| **Description** | Booking change, finance, role and attendance actions lack audit. |
| **Severity** | high |
| **Likelihood** | low |
| **Affected systems** | Audit platform-wide |
| **Prevention direction** | Audit requirements on FRs |
| **Detection direction** | Audit completeness monitoring |
| **Owner** | Product Owner + Engineering |
| **Status** | `RISK` |
| **Related requirements** | FR-PROVOPS-043, FR-PROVOPS-044 |
| **Related scenarios** | SCN-PROVOPS-025, SCN-PROVOPS-017 |
| **Related open decisions** | — |

---

