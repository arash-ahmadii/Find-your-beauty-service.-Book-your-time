# Trust and Safety Risk Register

**Status:** `RISK` (register)  
**Domain:** `15-trust-safety-privacy-abuse-prevention-and-platform-governance-model`

---

## RISK-TRUST-001 — Serious report treated as ordinary support ticket

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-TRUST-001 |
| **Title** | Serious report treated as ordinary support ticket |
| **Description** | Critical Safety Cases mishandled as generic support. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | Safety operations |
| **Prevention direction** | Severity routing; child not support — DECIDED |
| **Detection direction** | Queue monitoring |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-TRUST-009, FR-TRUST-019 |
| **Related scenarios** | SCN-TRUST-009 |
| **Related open decisions** | OQ-TRUST-001 |

---

## RISK-TRUST-002 — Ordinary Complaint over-escalated into punishment

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-TRUST-002 |
| **Title** | Ordinary Complaint over-escalated into punishment |
| **Description** | Complaint workflow triggers enforcement without Safety review. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Complaint path |
| **Prevention direction** | FR-TRUST-001, FR-TRUST-006 |
| **Detection direction** | Classification audits |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-TRUST-001 |
| **Related scenarios** | SCN-TRUST-001 |
| **Related open decisions** | OQ-TRUST-002 |

---

## RISK-TRUST-003 — One report causes unfair automatic restriction

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-TRUST-003 |
| **Title** | One report causes unfair automatic restriction |
| **Description** | Single report auto-suspends or penalises. |
| **Severity** | critical |
| **Likelihood** | low |
| **Affected systems** | Enforcement |
| **Prevention direction** | FR-TRUST-012 |
| **Detection direction** | Enforcement gate tests |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-TRUST-012 |
| **Related scenarios** | SCN-TRUST-011 |
| **Related open decisions** | OQ-TRUST-009 |

---

## RISK-TRUST-004 — Private evidence exposed to unauthorised staff

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-TRUST-004 |
| **Title** | Private evidence exposed to unauthorised staff |
| **Description** | Sensitive evidence browsed without case. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | Evidence access |
| **Prevention direction** | FR-TRUST-015, FR-TRUST-030 |
| **Detection direction** | Access logs SCN-TRUST-035 |
| **Owner** | Security |
| **Status** | `RISK` |
| **Related requirements** | FR-TRUST-015 |
| **Related scenarios** | SCN-TRUST-016, SCN-TRUST-034 |
| **Related open decisions** | OQ-TRUST-016 |

---

## RISK-TRUST-005 — Consultation Media enters public Portfolio

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-TRUST-005 |
| **Title** | Consultation Media enters public Portfolio |
| **Description** | Private media published without consent. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | Portfolio, consultation |
| **Prevention direction** | FR-TRUST-016, FR-TRUST-017 |
| **Detection direction** | Publish validation |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-TRUST-016 |
| **Related scenarios** | SCN-TRUST-017, SCN-TRUST-027 |
| **Related open decisions** | OQ-TRUST-018 |

---

## RISK-TRUST-006 — Child data or media exposed unnecessarily

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-TRUST-006 |
| **Title** | Child data or media exposed unnecessarily |
| **Description** | Child privacy breach. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | Child safety |
| **Prevention direction** | FR-TRUST-018, FR-TRUST-019 |
| **Detection direction** | Child access audits |
| **Owner** | Product Owner + Legal |
| **Status** | `RISK` |
| **Related requirements** | FR-TRUST-018 |
| **Related scenarios** | SCN-TRUST-026, SCN-TRUST-027 |
| **Related open decisions** | OQ-TRUST-012, OQ-TRUST-028 |

---

## RISK-TRUST-007 — Provider retaliates against Customer through future-booking restriction

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-TRUST-007 |
| **Title** | Provider retaliates against Customer through future-booking restriction |
| **Description** | Retaliatory block after Complaint. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Provider restriction |
| **Prevention direction** | FR-TRUST-024 |
| **Detection direction** | Retaliation review |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-TRUST-024 |
| **Related scenarios** | SCN-TRUST-020, SCN-TRUST-021 |
| **Related open decisions** | OQ-TRUST-023 |

---

## RISK-TRUST-008 — Customer abuses report system to harm Provider

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-TRUST-008 |
| **Title** | Customer abuses report system to harm Provider |
| **Description** | Bad-faith Customer reports. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Reporting |
| **Prevention direction** | FR-TRUST-021 |
| **Detection direction** | Pattern review |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-TRUST-021 |
| **Related scenarios** | SCN-TRUST-022 |
| **Related open decisions** | OQ-TRUST-021 |

---

## RISK-TRUST-009 — Provider abuses report system to avoid Complaint accountability

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-TRUST-009 |
| **Title** | Provider abuses report system to avoid Complaint accountability |
| **Description** | Report to dodge Complaint resolution. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Reporting |
| **Prevention direction** | FR-TRUST-021, FR-TRUST-024 |
| **Detection direction** | Cross-case review |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-TRUST-003 |
| **Related scenarios** | SCN-TRUST-003 |
| **Related open decisions** | OQ-TRUST-021 |

---

## RISK-TRUST-010 — Public allegation occurs before review

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-TRUST-010 |
| **Title** | Public allegation occurs before review |
| **Description** | Unresolved report shames reported party. |
| **Severity** | critical |
| **Likelihood** | low |
| **Affected systems** | Public visibility |
| **Prevention direction** | FR-TRUST-032 |
| **Detection direction** | Public surface audits |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-TRUST-032 |
| **Related scenarios** | SCN-TRUST-010 |
| **Related open decisions** |  |

---

## RISK-TRUST-011 — Protective Action silently cancels customer appointments

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-TRUST-011 |
| **Title** | Protective Action silently cancels customer appointments |
| **Description** | Booking harm from protective restriction. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | Booking |
| **Prevention direction** | FR-TRUST-013 |
| **Detection direction** | Booking impact checks |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-TRUST-013 |
| **Related scenarios** | SCN-TRUST-012 |
| **Related open decisions** | OQ-TRUST-014 |

---

## RISK-TRUST-012 — Suspension or restriction lacks customer-protection workflow

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-TRUST-012 |
| **Title** | Suspension or restriction lacks customer-protection workflow |
| **Description** | Customers harmed without resolution path. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Customer protection |
| **Prevention direction** | FR-TRUST-013 |
| **Detection direction** | Protection case creation |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-TRUST-013 |
| **Related scenarios** | SCN-TRUST-013 |
| **Related open decisions** | OQ-TRUST-014 |

---

## RISK-TRUST-013 — Severity assigned inconsistently

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-TRUST-013 |
| **Title** | Severity assigned inconsistently |
| **Description** | Wrong queue priority and response. |
| **Severity** | medium |
| **Likelihood** | medium |
| **Affected systems** | Triage |
| **Prevention direction** | FR-TRUST-007, FR-TRUST-008 |
| **Detection direction** | Severity audit sampling |
| **Owner** | Operations |
| **Status** | `RISK` |
| **Related requirements** | FR-TRUST-007 |
| **Related scenarios** | SCN-TRUST-007 |
| **Related open decisions** | OQ-TRUST-003 |

---

## RISK-TRUST-014 — False public location remains discoverable

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-TRUST-014 |
| **Title** | False public location remains discoverable |
| **Description** | Map shows deceptive location. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Discovery Domain 08 |
| **Prevention direction** | FR-TRUST-025 |
| **Detection direction** | Location governance |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-TRUST-025 |
| **Related scenarios** | SCN-TRUST-024 |
| **Related open decisions** |  |

---

## RISK-TRUST-015 — Impersonator is publicly visible

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-TRUST-015 |
| **Title** | Impersonator is publicly visible |
| **Description** | Fraudulent Provider on marketplace. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | Identity |
| **Prevention direction** | FR-TRUST-025 |
| **Detection direction** | Identity Case SLA |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-TRUST-025 |
| **Related scenarios** | SCN-TRUST-023 |
| **Related open decisions** | OQ-TRUST-024 |

---

## RISK-TRUST-016 — Account compromise handled as ordinary support issue

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-TRUST-016 |
| **Title** | Account compromise handled as ordinary support issue |
| **Description** | Delayed security response. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | Account security |
| **Prevention direction** | FR-TRUST-026 |
| **Detection direction** | Security classification |
| **Owner** | Security |
| **Status** | `RISK` |
| **Related requirements** | FR-TRUST-026 |
| **Related scenarios** | SCN-TRUST-025 |
| **Related open decisions** | OQ-TRUST-025 |

---

## RISK-TRUST-017 — Break-glass access abused for sensitive cases

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-TRUST-017 |
| **Title** | Break-glass access abused for sensitive cases |
| **Description** | Emergency access for routine browsing. |
| **Severity** | critical |
| **Likelihood** | low |
| **Affected systems** | Domain 14 break-glass |
| **Prevention direction** | FR-TRUST-030; Domain 14 |
| **Detection direction** | Post-review Domain 14 |
| **Owner** | Security |
| **Status** | `RISK` |
| **Related requirements** | FR-TRUST-030 |
| **Related scenarios** | SCN-TRUST-029 |
| **Related open decisions** | OQ-TRUST-029 |

---

## RISK-TRUST-018 — Incomplete audit trail for high-risk action

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-TRUST-018 |
| **Title** | Incomplete audit trail for high-risk action |
| **Description** | Missing accountability records. |
| **Severity** | high |
| **Likelihood** | low |
| **Affected systems** | Audit |
| **Prevention direction** | FR-TRUST-029 |
| **Detection direction** | Audit completeness |
| **Owner** | Engineering |
| **Status** | `RISK` |
| **Related requirements** | FR-TRUST-029 |
| **Related scenarios** | SCN-TRUST-033 |
| **Related open decisions** |  |

---

## RISK-TRUST-019 — Deletion request destroys required historical records

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-TRUST-019 |
| **Title** | Deletion request destroys required historical records |
| **Description** | Legal non-compliance. |
| **Severity** | critical |
| **Likelihood** | low |
| **Affected systems** | Privacy |
| **Prevention direction** | FR-TRUST-028 |
| **Detection direction** | Retention review |
| **Owner** | Legal + Product |
| **Status** | `RISK` |
| **Related requirements** | FR-TRUST-028 |
| **Related scenarios** | SCN-TRUST-028 |
| **Related open decisions** | OQ-TRUST-027, OQ-TRUST-028 |

---

## RISK-TRUST-020 — Legal or privacy claims made without review

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-TRUST-020 |
| **Title** | Legal or privacy claims made without review |
| **Description** | Unsupported compliance statements. |
| **Severity** | high |
| **Likelihood** | low |
| **Affected systems** | Documentation governance |
| **Prevention direction** | No claims rule — DECIDED |
| **Detection direction** | Legal review gate |
| **Owner** | Legal |
| **Status** | `RISK` |
| **Related requirements** | — |
| **Related scenarios** | — |
| **Related open decisions** | OQ-TRUST-028 |

---

## RISK-TRUST-021 — Internal notes become gossip or profiling

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-TRUST-021 |
| **Title** | Internal notes become gossip or profiling |
| **Description** | Unstructured harmful internal content. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Case notes |
| **Prevention direction** | Structured notes Domain 14 |
| **Detection direction** | Note sampling |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-TRUST-015 |
| **Related scenarios** | — |
| **Related open decisions** |  |

---

## RISK-TRUST-022 — Safety process suppresses legitimate reporting

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-TRUST-022 |
| **Title** | Safety process suppresses legitimate reporting |
| **Description** | Over-aggressive anti-abuse controls. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Reporting |
| **Prevention direction** | FR-TRUST-020, FR-TRUST-021 |
| **Detection direction** | Reporter outcome monitoring |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-TRUST-021 |
| **Related scenarios** | SCN-TRUST-022 |
| **Related open decisions** | OQ-TRUST-020 |

---

## RISK-TRUST-023 — Analyst or moderator accesses sensitive case data

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-TRUST-023 |
| **Title** | Analyst or moderator accesses sensitive case data |
| **Description** | Role scope creep. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Internal access |
| **Prevention direction** | FR-TRUST-030 |
| **Detection direction** | Role matrix tests |
| **Owner** | Security |
| **Status** | `RISK` |
| **Related requirements** | FR-TRUST-030 |
| **Related scenarios** | SCN-TRUST-016 |
| **Related open decisions** | OQ-TRUST-001 |

---

## RISK-TRUST-024 — Report-abuse controls prevent vulnerable users from reporting

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-TRUST-024 |
| **Title** | Report-abuse controls prevent vulnerable users from reporting |
| **Description** | Access barrier for genuine safety needs. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Reporting |
| **Prevention direction** | FR-TRUST-020 |
| **Detection direction** | Rate limit tuning |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-TRUST-020 |
| **Related scenarios** | SCN-TRUST-022 |
| **Related open decisions** | OQ-TRUST-020 |

---

## RISK-TRUST-025 — Inconsistent enforcement or reinstatement treatment

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-TRUST-025 |
| **Title** | Inconsistent enforcement or reinstatement treatment |
| **Description** | Unfair outcomes across similar cases. |
| **Severity** | medium |
| **Likelihood** | medium |
| **Affected systems** | Enforcement |
| **Prevention direction** | FR-TRUST-031 |
| **Detection direction** | Enforcement ladder OQ-TRUST-009 |
| **Owner** | Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-TRUST-031 |
| **Related scenarios** | SCN-TRUST-032 |
| **Related open decisions** | OQ-TRUST-011 |

---

## RISK-TRUST-026 — Missing audit trail for high-risk protective action

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-TRUST-026 |
| **Title** | Missing audit trail for high-risk protective action |
| **Description** | Undocumented restrictions. |
| **Severity** | high |
| **Likelihood** | low |
| **Affected systems** | Protective Action |
| **Prevention direction** | FR-TRUST-010, FR-TRUST-029 |
| **Detection direction** | Action audit monitoring |
| **Owner** | Engineering |
| **Status** | `RISK` |
| **Related requirements** | FR-TRUST-029 |
| **Related scenarios** | SCN-TRUST-031 |
| **Related open decisions** |  |

---

