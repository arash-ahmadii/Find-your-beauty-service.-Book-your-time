# Platform Operations Risk Register

**Status:** `RISK` (register)  
**Domain:** `14-platform-operations-module-inside-existing-nextjs-website`

---

## RISK-OPS-001 — Existing Next.js website treated as dedicated admin dashboard

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-OPS-001 |
| **Title** | Existing Next.js website treated as dedicated admin dashboard |
| **Description** | Host Application scope creep turns entire site into Marketplace admin. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Host Application, product positioning |
| **Prevention direction** | Preserve unrelated features rule; bounded module docs |
| **Detection direction** | Architecture review gate |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-OPS-001, FR-OPS-002 |
| **Related scenarios** | SCN-OPS-001, SCN-OPS-032 |
| **Related open decisions** | OQ-OPS-001 |

---

## RISK-OPS-002 — Unrelated Host Application features changed by Marketplace module work

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-OPS-002 |
| **Title** | Unrelated Host Application features changed by Marketplace module work |
| **Description** | Module integration breaks or alters non-Marketplace features. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Host Application |
| **Prevention direction** | Preservation rule FR-OPS-001; regression testing |
| **Detection direction** | Host feature regression tests |
| **Owner** | Host lead |
| **Status** | `RISK` |
| **Related requirements** | FR-OPS-001 |
| **Related scenarios** | SCN-OPS-032 |
| **Related open decisions** | OQ-OPS-001 |

---

## RISK-OPS-003 — Platform Operations Module becomes separate shadow application

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-OPS-003 |
| **Title** | Platform Operations Module becomes separate shadow application |
| **Description** | Parallel ops tooling outside bounded module. |
| **Severity** | high |
| **Likelihood** | low |
| **Affected systems** | Architecture |
| **Prevention direction** | No separate repo rule FR-OPS-003 |
| **Detection direction** | Repository and deployment audit |
| **Owner** | Architecture |
| **Status** | `RISK` |
| **Related requirements** | FR-OPS-003 |
| **Related scenarios** | SCN-OPS-001 |
| **Related open decisions** |  |

---

## RISK-OPS-004 — Duplicate Marketplace business logic inside Next.js

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-OPS-004 |
| **Title** | Duplicate Marketplace business logic inside Next.js |
| **Description** | Host calculates permissions or booking state locally. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | Host Application, Core Backend |
| **Prevention direction** | FR-OPS-006; API-only decisions |
| **Detection direction** | Logic duplication scan |
| **Owner** | Engineering |
| **Status** | `RISK` |
| **Related requirements** | FR-OPS-006 |
| **Related scenarios** | SCN-OPS-004 |
| **Related open decisions** | OQ-OPS-003 |

---

## RISK-OPS-005 — Direct Marketplace database access introduced

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-OPS-005 |
| **Title** | Direct Marketplace database access introduced |
| **Description** | Module bypasses API security model. |
| **Severity** | critical |
| **Likelihood** | low |
| **Affected systems** | Security, data layer |
| **Prevention direction** | FR-OPS-005 prohibition |
| **Detection direction** | Connection monitoring; code review |
| **Owner** | Security |
| **Status** | `RISK` |
| **Related requirements** | FR-OPS-005 |
| **Related scenarios** | SCN-OPS-004 |
| **Related open decisions** |  |

---

## RISK-OPS-006 — Generic Host Application users gain Marketplace operations access

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-OPS-006 |
| **Title** | Generic Host Application users gain Marketplace operations access |
| **Description** | Host login alone grants internal ops. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | RBAC, Host auth |
| **Prevention direction** | FR-OPS-008; entitlement bridge OQ-OPS-004 |
| **Detection direction** | Access audits |
| **Owner** | Security |
| **Status** | `RISK` |
| **Related requirements** | FR-OPS-008 |
| **Related scenarios** | SCN-OPS-002 |
| **Related open decisions** | OQ-OPS-004 |

---

## RISK-OPS-007 — Support Agent sees excessive data

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-OPS-007 |
| **Title** | Support Agent sees excessive data |
| **Description** | Support used for unrestricted customer surveillance. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Support operations |
| **Prevention direction** | FR-OPS-025 case limits |
| **Detection direction** | Access pattern monitoring |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-OPS-025 |
| **Related scenarios** | SCN-OPS-014, SCN-OPS-015 |
| **Related open decisions** | OQ-OPS-018 |

---

## RISK-OPS-008 — Finance Operations makes unaudited adjustments

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-OPS-008 |
| **Title** | Finance Operations makes unaudited adjustments |
| **Description** | Credit or payment changed without case workflow. |
| **Severity** | critical |
| **Likelihood** | low |
| **Affected systems** | Finance, Domain 11 |
| **Prevention direction** | FR-OPS-033 |
| **Detection direction** | Finance audit alerts |
| **Owner** | Finance lead |
| **Status** | `RISK` |
| **Related requirements** | FR-OPS-033 |
| **Related scenarios** | SCN-OPS-021 |
| **Related open decisions** | OQ-OPS-020 |

---

## RISK-OPS-009 — Provider suspension silently harms existing customer bookings

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-OPS-009 |
| **Title** | Provider suspension silently harms existing customer bookings |
| **Description** | Auto-cancel on suspension. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | Suspension, bookings |
| **Prevention direction** | FR-OPS-024; protection case FR-OPS-023 |
| **Detection direction** | Booking impact checks on suspension |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-OPS-020, FR-OPS-024 |
| **Related scenarios** | SCN-OPS-011, SCN-OPS-012 |
| **Related open decisions** | OQ-OPS-014 |

---

## RISK-OPS-010 — Verification approval incorrectly triggers publication

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-OPS-010 |
| **Title** | Verification approval incorrectly triggers publication |
| **Description** | Premature public discovery. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Verification, publication |
| **Prevention direction** | FR-OPS-015 |
| **Detection direction** | State transition tests |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-OPS-015 |
| **Related scenarios** | SCN-OPS-006 |
| **Related open decisions** |  |

---

## RISK-OPS-011 — Public private-location exposure

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-OPS-011 |
| **Title** | Public private-location exposure |
| **Description** | Inaccurate or private address published. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Location governance, Domain 08 |
| **Prevention direction** | FR-OPS-018 |
| **Detection direction** | Location review queue |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-OPS-018 |
| **Related scenarios** | SCN-OPS-009 |
| **Related open decisions** |  |

---

## RISK-OPS-012 — Moderator sees private consultation or complaint data

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-OPS-012 |
| **Title** | Moderator sees private consultation or complaint data |
| **Description** | Moderation scope creep. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Moderation, privacy |
| **Prevention direction** | FR-OPS-030 boundaries |
| **Detection direction** | Role access tests |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-OPS-030 |
| **Related scenarios** | SCN-OPS-017, SCN-OPS-019 |
| **Related open decisions** | OQ-OPS-015 |

---

## RISK-OPS-013 — Dangerous feature flags altered without safeguards

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-OPS-013 |
| **Title** | Dangerous feature flags altered without safeguards |
| **Description** | Catastrophic misconfiguration. |
| **Severity** | critical |
| **Likelihood** | low |
| **Affected systems** | Controlled admin |
| **Prevention direction** | FR-OPS-036 |
| **Detection direction** | Config change audit |
| **Owner** | Engineering |
| **Status** | `RISK` |
| **Related requirements** | FR-OPS-036 |
| **Related scenarios** | SCN-OPS-023 |
| **Related open decisions** | OQ-OPS-022 |

---

## RISK-OPS-014 — Account merge damages Provider, finance or audit history

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-OPS-014 |
| **Title** | Account merge damages Provider, finance or audit history |
| **Description** | Harmful identity merge. |
| **Severity** | critical |
| **Likelihood** | low |
| **Affected systems** | Identity |
| **Prevention direction** | FR-OPS-038 conflict detection |
| **Detection direction** | Merge conflict alerts |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-OPS-038 |
| **Related scenarios** | SCN-OPS-025 |
| **Related open decisions** | OQ-OPS-024 |

---

## RISK-OPS-015 — Deletion request destroys retained financial or audit records

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-OPS-015 |
| **Title** | Deletion request destroys retained financial or audit records |
| **Description** | Legal non-compliance. |
| **Severity** | critical |
| **Likelihood** | low |
| **Affected systems** | Identity, retention |
| **Prevention direction** | FR-OPS-039 retention checks |
| **Detection direction** | Deletion audit review |
| **Owner** | Legal + Product |
| **Status** | `RISK` |
| **Related requirements** | FR-OPS-039 |
| **Related scenarios** | SCN-OPS-026 |
| **Related open decisions** | OQ-OPS-025 |

---

## RISK-OPS-016 — Read-only Analyst receives PII or private media

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-OPS-016 |
| **Title** | Read-only Analyst receives PII or private media |
| **Description** | Analytics surveillance. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Analytics |
| **Prevention direction** | FR-OPS-040 minimisation |
| **Detection direction** | Export and access monitoring |
| **Owner** | Privacy |
| **Status** | `RISK` |
| **Related requirements** | FR-OPS-040 |
| **Related scenarios** | SCN-OPS-027, SCN-OPS-028 |
| **Related open decisions** | OQ-OPS-026, OQ-OPS-027 |

---

## RISK-OPS-017 — Break-glass access abused

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-OPS-017 |
| **Title** | Break-glass access abused |
| **Description** | Emergency access becomes routine. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | Security |
| **Prevention direction** | FR-OPS-042, FR-OPS-043 |
| **Detection direction** | Post-review and misuse detection |
| **Owner** | Security |
| **Status** | `RISK` |
| **Related requirements** | FR-OPS-042 |
| **Related scenarios** | SCN-OPS-029, SCN-OPS-031 |
| **Related open decisions** | OQ-OPS-028, OQ-OPS-030 |

---

## RISK-OPS-018 — Incomplete audit history

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-OPS-018 |
| **Title** | Incomplete audit history |
| **Description** | High-risk actions without records. |
| **Severity** | high |
| **Likelihood** | low |
| **Affected systems** | Audit platform |
| **Prevention direction** | FR-OPS-041 |
| **Detection direction** | Audit completeness monitoring |
| **Owner** | Engineering |
| **Status** | `RISK` |
| **Related requirements** | FR-OPS-041 |
| **Related scenarios** | SCN-OPS-035 |
| **Related open decisions** |  |

---

## RISK-OPS-019 — Uncontrolled taxonomy or policy changes

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-OPS-019 |
| **Title** | Uncontrolled taxonomy or policy changes |
| **Description** | Catalogue or policy drift. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Controlled admin |
| **Prevention direction** | FR-OPS-034, FR-OPS-035 |
| **Detection direction** | Version workflow enforcement |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-OPS-034 |
| **Related scenarios** | SCN-OPS-022 |
| **Related open decisions** | OQ-OPS-021 |

---

## RISK-OPS-020 — Queue ownership ambiguity

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-OPS-020 |
| **Title** | Queue ownership ambiguity |
| **Description** | Cases unowned or disputed. |
| **Severity** | medium |
| **Likelihood** | medium |
| **Affected systems** | Case management |
| **Prevention direction** | FR-OPS-010, FR-OPS-012 |
| **Detection direction** | Queue metrics |
| **Owner** | Operations |
| **Status** | `RISK` |
| **Related requirements** | FR-OPS-010 |
| **Related scenarios** | SCN-OPS-014 |
| **Related open decisions** | OQ-OPS-009 |

---

## RISK-OPS-021 — Case resolution without customer protection

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-OPS-021 |
| **Title** | Case resolution without customer protection |
| **Description** | Cases closed harming customers. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Support, suspension |
| **Prevention direction** | FR-OPS-013, FR-OPS-023 |
| **Detection direction** | Resolution checklist |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-OPS-013 |
| **Related scenarios** | SCN-OPS-012 |
| **Related open decisions** | OQ-OPS-014 |

---

## RISK-OPS-022 — Host Application authentication mismatch

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-OPS-022 |
| **Title** | Host Application authentication mismatch |
| **Description** | Wrong actor attributed to API actions. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Host auth bridge |
| **Prevention direction** | OQ-OPS-003 resolution |
| **Detection direction** | Auth integration tests |
| **Owner** | Security |
| **Status** | `RISK` |
| **Related requirements** | FR-OPS-007 |
| **Related scenarios** | SCN-OPS-003 |
| **Related open decisions** | OQ-OPS-003 |

---

## RISK-OPS-023 — Core Backend outage creates unsafe fallback behaviour

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-OPS-023 |
| **Title** | Core Backend outage creates unsafe fallback behaviour |
| **Description** | Optimistic UI applies forbidden changes. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | API client resilience |
| **Prevention direction** | FR-OPS-045 |
| **Detection direction** | Outage drills |
| **Owner** | Engineering |
| **Status** | `RISK` |
| **Related requirements** | FR-OPS-045 |
| **Related scenarios** | SCN-OPS-034 |
| **Related open decisions** | OQ-OPS-032 |

---

## RISK-OPS-024 — Marketplace data copied into unrelated Host Application storage

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-OPS-024 |
| **Title** | Marketplace data copied into unrelated Host Application storage |
| **Description** | Sensitive data in wrong store. |
| **Severity** | high |
| **Likelihood** | low |
| **Affected systems** | Data residency |
| **Prevention direction** | FR-OPS-005; no local canonical copies |
| **Detection direction** | Storage audit |
| **Owner** | Security |
| **Status** | `RISK` |
| **Related requirements** | FR-OPS-005 |
| **Related scenarios** | SCN-OPS-004 |
| **Related open decisions** |  |

---

## RISK-OPS-025 — Uncontrolled internal notes expose sensitive data

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-OPS-025 |
| **Title** | Uncontrolled internal notes expose sensitive data |
| **Description** | Case notes leak PII or evidence. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Case notes |
| **Prevention direction** | FR-OPS-027 |
| **Detection direction** | Note content sampling |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-OPS-027 |
| **Related scenarios** | SCN-OPS-014 |
| **Related open decisions** |  |

---

## RISK-OPS-026 — Role and scope inconsistencies cause privilege escalation

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-OPS-026 |
| **Title** | Role and scope inconsistencies cause privilege escalation |
| **Description** | API and Host entitlements diverge. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | RBAC |
| **Prevention direction** | FR-OPS-044 API denial |
| **Detection direction** | Permission regression suite |
| **Owner** | Security |
| **Status** | `RISK` |
| **Related requirements** | FR-OPS-007, FR-OPS-044 |
| **Related scenarios** | SCN-OPS-033 |
| **Related open decisions** | OQ-OPS-004 |

---

## RISK-OPS-027 — Existing website navigation disrupted

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-OPS-027 |
| **Title** | Existing website navigation disrupted |
| **Description** | Module integration breaks public nav. |
| **Severity** | medium |
| **Likelihood** | medium |
| **Affected systems** | Host UI |
| **Prevention direction** | Preservation rule; OQ-OPS-002 |
| **Detection direction** | Nav regression tests |
| **Owner** | Host lead |
| **Status** | `RISK` |
| **Related requirements** | FR-OPS-001 |
| **Related scenarios** | SCN-OPS-032 |
| **Related open decisions** | OQ-OPS-002 |

---

