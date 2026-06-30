# Trust and Safety Open Decisions

**Status:** `OPEN_DECISION` (register)  
**Domain:** `15-trust-safety-privacy-abuse-prevention-and-platform-governance-model`  
**Related:** [Decision Register](../00-governance/decision-register.md) | [Domain 12](../12-customer-experience-notifications-reviews-complaints-and-retention-model/) | [Domain 14](../14-platform-operations-module-inside-existing-nextjs-website/)

Unresolved trust, safety, privacy and governance decisions requiring owner approval. Do not resolve without approval. No legal conclusions in this register.

---

## OQ-TRUST-001 — Exact Dedicated Trust and Safety Role Design

| Field | Value |
|-------|-------|
| **ID** | OQ-TRUST-001 |
| **Question** | Exact dedicated Trust and Safety role design |
| **Why it matters** | Defines who handles high-sensitivity Safety Cases until dedicated function exists. |
| **Affected systems** | Internal operations, Domain 14 |
| **Blocking level** | High |
| **Decision owner** | Product Owner + Operations |
| **Information required** | Organisation design; interim Ops assignment rules |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-TRUST-009, FR-TRUST-030 |
| **Related scenarios** | SCN-TRUST-004, SCN-TRUST-009 |

---

## OQ-TRUST-002 — Exact Report Category Taxonomy and Wording

| Field | Value |
|-------|-------|
| **ID** | OQ-TRUST-002 |
| **Question** | Exact report category taxonomy and wording |
| **Why it matters** | Standardises Customer and Provider reporting. |
| **Affected systems** | Customer App, Provider App |
| **Blocking level** | High |
| **Decision owner** | Product Owner |
| **Information required** | UX copy; legal review gap |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-TRUST-002, FR-TRUST-003, FR-TRUST-005 |
| **Related scenarios** | SCN-TRUST-002, SCN-TRUST-003 |

---

## OQ-TRUST-003 — Exact Severity Assessment Criteria

| Field | Value |
|-------|-------|
| **ID** | OQ-TRUST-003 |
| **Question** | Exact severity assessment criteria |
| **Why it matters** | Consistent Low through Critical assignment. |
| **Affected systems** | Safety triage |
| **Blocking level** | High |
| **Decision owner** | Product Owner + Operations |
| **Information required** | Severity workshops |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-TRUST-007, FR-TRUST-008 |
| **Related scenarios** | SCN-TRUST-006, SCN-TRUST-007, SCN-TRUST-008 |

---

## OQ-TRUST-004 — Exact Response-time Targets by Severity

| Field | Value |
|-------|-------|
| **ID** | OQ-TRUST-004 |
| **Question** | Exact response-time targets by severity |
| **Why it matters** | Operational SLAs for Safety Cases. |
| **Affected systems** | Operations |
| **Blocking level** | Medium |
| **Decision owner** | Operations lead |
| **Information required** | Staffing model |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-TRUST-009 |
| **Related scenarios** | SCN-TRUST-009 |

---

## OQ-TRUST-005 — Exact Critical-case Escalation Process

| Field | Value |
|-------|-------|
| **ID** | OQ-TRUST-005 |
| **Question** | Exact Critical-case escalation process |
| **Why it matters** | Urgent handling for Critical severity including child-safety. |
| **Affected systems** | Safety operations |
| **Blocking level** | High |
| **Decision owner** | Product Owner + Operations |
| **Information required** | Incident playbooks |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-TRUST-019 |
| **Related scenarios** | SCN-TRUST-009 |

---

## OQ-TRUST-006 — Exact Customer and Provider Communication Standards for Safety Cases

| Field | Value |
|-------|-------|
| **ID** | OQ-TRUST-006 |
| **Question** | Exact customer and Provider communication standards for Safety Cases |
| **Why it matters** | What parties are told during investigation. |
| **Affected systems** | Notifications Domain 12 |
| **Blocking level** | Medium |
| **Decision owner** | Product Owner + CX |
| **Information required** | Communication policy |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-TRUST-010 |
| **Related scenarios** | SCN-TRUST-010 |

---

## OQ-TRUST-007 — Exact Customer-protection Policy After Provider Restriction

| Field | Value |
|-------|-------|
| **ID** | OQ-TRUST-007 |
| **Question** | Exact customer-protection policy after Provider restriction |
| **Why it matters** | Customer recovery when bookings affected. |
| **Affected systems** | Booking Domain 10 |
| **Blocking level** | High |
| **Decision owner** | Product Owner |
| **Information required** | Domain 10/14 alignment |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-TRUST-013 |
| **Related scenarios** | SCN-TRUST-013 |

---

## OQ-TRUST-008 — Exact Protective-action Duration and Extension Rules

| Field | Value |
|-------|-------|
| **ID** | OQ-TRUST-008 |
| **Question** | Exact protective-action duration and extension rules |
| **Why it matters** | Time bounds for temporary restrictions. |
| **Affected systems** | Protective Action |
| **Blocking level** | Medium |
| **Decision owner** | Product Owner |
| **Information required** | Risk tolerance |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-TRUST-010, FR-TRUST-011 |
| **Related scenarios** | SCN-TRUST-031 |

---

## OQ-TRUST-009 — Exact Enforcement Ladder

| Field | Value |
|-------|-------|
| **ID** | OQ-TRUST-009 |
| **Question** | Exact enforcement ladder |
| **Why it matters** | Ordered outcomes from warning to suspension. |
| **Affected systems** | Enforcement |
| **Blocking level** | High |
| **Decision owner** | Product Owner + Legal review gap |
| **Information required** | Policy governance |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-TRUST-012 |
| **Related scenarios** | SCN-TRUST-011, SCN-TRUST-030 |

---

## OQ-TRUST-010 — Exact Repeat-violation Policy

| Field | Value |
|-------|-------|
| **ID** | OQ-TRUST-010 |
| **Question** | Exact repeat-violation policy |
| **Why it matters** | How repeat offences affect outcomes. |
| **Affected systems** | Enforcement |
| **Blocking level** | Medium |
| **Decision owner** | Product Owner |
| **Information required** | FUTURE_PHASE detail |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-TRUST-012 |
| **Related scenarios** |  |

---

## OQ-TRUST-011 — Exact Appeal and Reinstatement Process

| Field | Value |
|-------|-------|
| **ID** | OQ-TRUST-011 |
| **Question** | Exact appeal and reinstatement process |
| **Why it matters** | Fair process after enforcement. |
| **Affected systems** | Appeals |
| **Blocking level** | High |
| **Decision owner** | Product Owner + Legal review gap |
| **Information required** | Appeals policy |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-TRUST-031 |
| **Related scenarios** | SCN-TRUST-032 |

---

## OQ-TRUST-012 — Exact Child Guardian Verification and Child-data Retention Policy

| Field | Value |
|-------|-------|
| **ID** | OQ-TRUST-012 |
| **Question** | Exact child guardian verification and child-data retention policy |
| **Why it matters** | Child safety foundation. |
| **Affected systems** | Child safety |
| **Blocking level** | BLOCKER |
| **Decision owner** | Product Owner + Legal |
| **Information required** | Local obligations OQ-TRUST-028 |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-TRUST-018, FR-TRUST-019 |
| **Related scenarios** | SCN-TRUST-009, SCN-TRUST-026, SCN-TRUST-027 |

---

## OQ-TRUST-013 — Exact Child-related Escalation Protocol

| Field | Value |
|-------|-------|
| **ID** | OQ-TRUST-013 |
| **Question** | Exact child-related escalation protocol |
| **Why it matters** | Urgent child-safety handling steps. |
| **Affected systems** | Child safety |
| **Blocking level** | BLOCKER |
| **Decision owner** | Product Owner + Legal |
| **Information required** | Child protection advisors |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-TRUST-019 |
| **Related scenarios** | SCN-TRUST-009 |

---

## OQ-TRUST-014 — Exact Customer-protection Workflow After Suspension

| Field | Value |
|-------|-------|
| **ID** | OQ-TRUST-014 |
| **Question** | Exact customer-protection workflow after suspension |
| **Why it matters** | Operational customer recovery. |
| **Affected systems** | Booking, Domain 14 |
| **Blocking level** | High |
| **Decision owner** | Product Owner |
| **Information required** | Domain 14 suspension model |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-TRUST-013 |
| **Related scenarios** | SCN-TRUST-013 |

---

## OQ-TRUST-015 — Exact Evidence Types Upload and Size Limits

| Field | Value |
|-------|-------|
| **ID** | OQ-TRUST-015 |
| **Question** | Exact evidence types upload limits and size limits |
| **Why it matters** | What reporters may attach. |
| **Affected systems** | Evidence upload |
| **Blocking level** | Medium |
| **Decision owner** | Product Owner + Engineering |
| **Information required** | Storage and privacy constraints |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-TRUST-014 |
| **Related scenarios** | SCN-TRUST-015 |

---

## OQ-TRUST-016 — Exact Evidence Retention Period

| Field | Value |
|-------|-------|
| **ID** | OQ-TRUST-016 |
| **Question** | Exact evidence retention period |
| **Why it matters** | How long sensitive evidence kept. |
| **Affected systems** | Evidence storage |
| **Blocking level** | High |
| **Decision owner** | Product Owner + Legal |
| **Information required** | Retention schedule |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-TRUST-015, FR-TRUST-033 |
| **Related scenarios** | SCN-TRUST-033 |

---

## OQ-TRUST-017 — Exact Evidence Deletion and Redaction Policy

| Field | Value |
|-------|-------|
| **ID** | OQ-TRUST-017 |
| **Question** | Exact evidence deletion and redaction policy |
| **Why it matters** | Privacy vs investigation needs. |
| **Affected systems** | Evidence handling |
| **Blocking level** | High |
| **Decision owner** | Product Owner + Legal |
| **Information required** | Redaction standards |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-TRUST-015 |
| **Related scenarios** | SCN-TRUST-034 |

---

## OQ-TRUST-018 — Exact Public Portfolio Consent Wording and Lifespan

| Field | Value |
|-------|-------|
| **ID** | OQ-TRUST-018 |
| **Question** | Exact public Portfolio consent wording and lifespan |
| **Why it matters** | Portfolio consent basis. |
| **Affected systems** | Portfolio Domain 09 |
| **Blocking level** | High |
| **Decision owner** | Product Owner + Legal |
| **Information required** | Consent UX |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-TRUST-017 |
| **Related scenarios** | SCN-TRUST-018 |

---

## OQ-TRUST-019 — Exact Consent Withdrawal Process for Public Portfolio

| Field | Value |
|-------|-------|
| **ID** | OQ-TRUST-019 |
| **Question** | Exact consent withdrawal process for public Portfolio |
| **Why it matters** | Effect of withdrawn consent on published content. |
| **Affected systems** | Portfolio |
| **Blocking level** | Medium |
| **Decision owner** | Product Owner |
| **Information required** | Consent records |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-TRUST-017 |
| **Related scenarios** | SCN-TRUST-018 |

---

## OQ-TRUST-020 — Exact Report Rate Limits

| Field | Value |
|-------|-------|
| **ID** | OQ-TRUST-020 |
| **Question** | Exact report rate limits |
| **Why it matters** | Anti-spam without suppressing legitimate reports. |
| **Affected systems** | Reporting |
| **Blocking level** | Medium |
| **Decision owner** | Product Owner |
| **Information required** | Abuse testing |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-TRUST-020 |
| **Related scenarios** | SCN-TRUST-022 |

---

## OQ-TRUST-021 — Exact Report-abuse Review Threshold

| Field | Value |
|-------|-------|
| **ID** | OQ-TRUST-021 |
| **Question** | Exact report-abuse review threshold |
| **Why it matters** | When pattern review triggers. |
| **Affected systems** | Report abuse |
| **Blocking level** | Medium |
| **Decision owner** | Product Owner |
| **Information required** | Pattern analysis |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-TRUST-021 |
| **Related scenarios** | SCN-TRUST-022 |

---

## OQ-TRUST-022 — Exact Provider Future-booking Restriction Policy

| Field | Value |
|-------|-------|
| **ID** | OQ-TRUST-022 |
| **Question** | Exact Provider future-booking restriction policy |
| **Why it matters** | When Providers may restrict Customers. |
| **Affected systems** | Provider restriction |
| **Blocking level** | High |
| **Decision owner** | Product Owner |
| **Information required** | Anti-discrimination policy |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-TRUST-023 |
| **Related scenarios** | SCN-TRUST-021 |

---

## OQ-TRUST-023 — Exact Anti-discrimination and Anti-retaliation Review Process

| Field | Value |
|-------|-------|
| **ID** | OQ-TRUST-023 |
| **Question** | Exact anti-discrimination and anti-retaliation review process |
| **Why it matters** | Blocks retaliatory restrictions. |
| **Affected systems** | Provider restriction |
| **Blocking level** | High |
| **Decision owner** | Product Owner |
| **Information required** | HR and policy input |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-TRUST-024 |
| **Related scenarios** | SCN-TRUST-020, SCN-TRUST-021 |

---

## OQ-TRUST-024 — Exact Impersonation Verification Process

| Field | Value |
|-------|-------|
| **ID** | OQ-TRUST-024 |
| **Question** | Exact impersonation verification process |
| **Why it matters** | Identity fraud handling. |
| **Affected systems** | Identity security |
| **Blocking level** | High |
| **Decision owner** | Product Owner + Domain 07 |
| **Information required** | Verification alignment |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-TRUST-025 |
| **Related scenarios** | SCN-TRUST-023 |

---

## OQ-TRUST-025 — Exact Account-compromise Recovery Policy

| Field | Value |
|-------|-------|
| **ID** | OQ-TRUST-025 |
| **Question** | Exact account-compromise recovery policy |
| **Why it matters** | Security response and customer communication. |
| **Affected systems** | Account security Domain 14 |
| **Blocking level** | High |
| **Decision owner** | Product Owner + Security |
| **Information required** | Security playbook |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-TRUST-026 |
| **Related scenarios** | SCN-TRUST-025 |

---

## OQ-TRUST-026 — Exact Internal Safety Case Audit-review Cadence

| Field | Value |
|-------|-------|
| **ID** | OQ-TRUST-026 |
| **Question** | Exact internal Safety Case audit-review cadence |
| **Why it matters** | Ongoing accountability for sensitive access. |
| **Affected systems** | Internal audit |
| **Blocking level** | Medium |
| **Decision owner** | Security lead |
| **Information required** | SOC procedures |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-TRUST-029 |
| **Related scenarios** | SCN-TRUST-035 |

---

## OQ-TRUST-027 — Exact Privacy Access Correction and Deletion Request Policy

| Field | Value |
|-------|-------|
| **ID** | OQ-TRUST-027 |
| **Question** | Exact privacy access correction and deletion request policy |
| **Why it matters** | Data subject request handling. |
| **Affected systems** | Privacy Domain 03/14 |
| **Blocking level** | High |
| **Decision owner** | Product Owner + Legal |
| **Information required** | Privacy policy |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-TRUST-028 |
| **Related scenarios** | SCN-TRUST-028 |

---

## OQ-TRUST-028 — Exact Local Legal and Regulatory Review Requirements

| Field | Value |
|-------|-------|
| **ID** | OQ-TRUST-028 |
| **Question** | Exact local legal and regulatory review requirements |
| **Why it matters** | Blocker for child and privacy activation. |
| **Affected systems** | Platform governance |
| **Blocking level** | BLOCKER |
| **Decision owner** | Legal |
| **Information required** | Jurisdiction-specific review |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-TRUST-018, FR-TRUST-028 |
| **Related scenarios** | SCN-TRUST-009, SCN-TRUST-027, SCN-TRUST-028 |

---

## OQ-TRUST-029 — Exact Emergency and Break-glass Criteria for Safety Cases

| Field | Value |
|-------|-------|
| **ID** | OQ-TRUST-029 |
| **Question** | Exact emergency and Break-glass criteria for Safety Cases |
| **Why it matters** | When Super Admin break-glass permitted for safety. |
| **Affected systems** | Domain 14 break-glass |
| **Blocking level** | High |
| **Decision owner** | Security + Product Owner |
| **Information required** | Domain 14 OQ alignment |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-TRUST-030 |
| **Related scenarios** | SCN-TRUST-029 |

---

