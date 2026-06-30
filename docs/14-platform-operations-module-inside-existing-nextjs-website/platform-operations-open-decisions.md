# Platform Operations Open Decisions

**Status:** `OPEN_DECISION` (register)  
**Domain:** `14-platform-operations-module-inside-existing-nextjs-website`  
**Related:** [Decision Register](../00-governance/decision-register.md) | [Domain 07](../07-identity-organisation-and-provider-model/) | [Domain 11](../11-payments-booking-credit-refunds-provider-revenue-and-finance-boundaries/) | [Domain 12](../12-customer-experience-notifications-reviews-complaints-and-retention-model/) | [Domain 13](../13-provider-operating-system-team-workflows-and-daily-operations-model/)

Unresolved Platform Operations Module and Host Application integration decisions. Do not resolve without approval.

---

## OQ-OPS-001 — Exact Existing Next.js Host Application Capability Inventory Prerequisite

| Field | Value |
|-------|-------|
| **ID** | OQ-OPS-001 |
| **Question** | Exact existing Next.js Host Application capability inventory prerequisite |
| **Why it matters** | Cannot safely integrate module without knowing what must be preserved. |
| **Affected systems** | Host Application, module integration |
| **Blocking level** | BLOCKER |
| **Decision owner** | Product Owner + Host Application lead |
| **Information required** | Inventory of current routes, features, auth and users |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-OPS-001, FR-OPS-046 |
| **Related scenarios** | SCN-OPS-001, SCN-OPS-032 |

---

## OQ-OPS-002 — Exact Host Application Navigation Placement

| Field | Value |
|-------|-------|
| **ID** | OQ-OPS-002 |
| **Question** | Exact Host Application navigation placement and route integration for Platform Operations Module |
| **Why it matters** | Determines how internal staff discover module and which route namespace is used without disrupting public routes. |
| **Affected systems** | Host Application UI integration |
| **Blocking level** | High |
| **Decision owner** | Product Owner + Host lead |
| **Information required** | Current nav and route structure inventory |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-OPS-002 |
| **Related scenarios** | SCN-OPS-003 |

---

## OQ-OPS-003 — Exact Host Application Authentication Bridge

| Field | Value |
|-------|-------|
| **ID** | OQ-OPS-003 |
| **Question** | Exact Host Application authentication bridge |
| **Why it matters** | Links Host session to Marketplace internal actor identity. |
| **Affected systems** | Host auth, Core Backend API |
| **Blocking level** | BLOCKER |
| **Decision owner** | Engineering + Security |
| **Information required** | Host auth mechanism documentation |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-OPS-007, FR-OPS-046 |
| **Related scenarios** | SCN-OPS-003 |

---

## OQ-OPS-004 — Exact Entitlement Bridge Between Host Application and Marketplace Internal Roles

| Field | Value |
|-------|-------|
| **ID** | OQ-OPS-004 |
| **Question** | Exact entitlement bridge between Host Application and Marketplace internal roles |
| **Why it matters** | Prevents generic Host users gaining ops access. |
| **Affected systems** | RBAC, Host Application |
| **Blocking level** | BLOCKER |
| **Decision owner** | Product Owner + Security |
| **Information required** | Role mapping model |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-OPS-008 |
| **Related scenarios** | SCN-OPS-002, SCN-OPS-003 |

---

## OQ-OPS-005 — Exact Feature-flag Integration Method

| Field | Value |
|-------|-------|
| **ID** | OQ-OPS-005 |
| **Question** | Exact feature-flag integration method for module visibility |
| **Why it matters** | Controls rollout and hiding of module. |
| **Affected systems** | Host Application, deployment |
| **Blocking level** | Medium |
| **Decision owner** | Engineering |
| **Information required** | Host feature-flag capabilities |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-OPS-002 |
| **Related scenarios** | SCN-OPS-001 |

---

## OQ-OPS-006 — Exact Module Rollout Strategy

| Field | Value |
|-------|-------|
| **ID** | OQ-OPS-006 |
| **Question** | Exact module rollout strategy |
| **Why it matters** | Phased enablement for internal staff. |
| **Affected systems** | Operations, deployment |
| **Blocking level** | Medium |
| **Decision owner** | Product Owner |
| **Information required** | Staff readiness, training plan |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-OPS-002 |
| **Related scenarios** | SCN-OPS-003 |

---

## OQ-OPS-007 — Exact Host Application Layout and Design-system Integration

| Field | Value |
|-------|-------|
| **ID** | OQ-OPS-007 |
| **Question** | Exact Host Application layout and design-system integration |
| **Why it matters** | Module UI consistency without redesigning Host. |
| **Affected systems** | Host Application UI |
| **Blocking level** | Medium |
| **Decision owner** | Design + Host lead |
| **Information required** | Design system inventory |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-OPS-002 |
| **Related scenarios** | SCN-OPS-003 |

---

## OQ-OPS-008 — Exact Case Priority Levels

| Field | Value |
|-------|-------|
| **ID** | OQ-OPS-008 |
| **Question** | Exact Case priority levels |
| **Why it matters** | Standardises triage across queues. |
| **Affected systems** | Case management |
| **Blocking level** | Medium |
| **Decision owner** | Product Owner + Operations |
| **Information required** | Queue SLA workshops |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-OPS-011 |
| **Related scenarios** | SCN-OPS-011 |

---

## OQ-OPS-009 — Exact Queue Ownership and Reassignment Rules

| Field | Value |
|-------|-------|
| **ID** | OQ-OPS-009 |
| **Question** | Exact queue ownership and reassignment rules |
| **Why it matters** | Defines who may assign and reassign cases. |
| **Affected systems** | Case management |
| **Blocking level** | Medium |
| **Decision owner** | Operations lead |
| **Information required** | Team structure |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-OPS-010, FR-OPS-012 |
| **Related scenarios** | SCN-OPS-014 |

---

## OQ-OPS-010 — Exact Case SLA and Escalation Policy

| Field | Value |
|-------|-------|
| **ID** | OQ-OPS-010 |
| **Question** | Exact Case SLA and escalation policy |
| **Why it matters** | When cases must escalate. |
| **Affected systems** | Case management |
| **Blocking level** | Medium |
| **Decision owner** | Operations lead |
| **Information required** | Support and ops SLAs |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-OPS-011 |
| **Related scenarios** | SCN-OPS-012 |

---

## OQ-OPS-011 — Exact Provider Verification Documents and Legal Evidence Requirements

| Field | Value |
|-------|-------|
| **ID** | OQ-OPS-011 |
| **Question** | Exact Provider verification documents and legal evidence requirements |
| **Why it matters** | Verification checklist content. |
| **Affected systems** | Verification queue, Domain 07 |
| **Blocking level** | High |
| **Decision owner** | Product Owner + Legal |
| **Information required** | Legal and Domain 07 alignment |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-OPS-014 |
| **Related scenarios** | SCN-OPS-005 |

---

## OQ-OPS-012 — Exact Provider Publication Readiness Thresholds

| Field | Value |
|-------|-------|
| **ID** | OQ-OPS-012 |
| **Question** | Exact Provider publication readiness thresholds |
| **Why it matters** | When Ops Admin may publish. |
| **Affected systems** | Publication queue, Domain 13 |
| **Blocking level** | High |
| **Decision owner** | Product Owner |
| **Information required** | Domain 13 OQ alignment |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-OPS-016, FR-OPS-017 |
| **Related scenarios** | SCN-OPS-007, SCN-OPS-008, SCN-OPS-009 |

---

## OQ-OPS-013 — Exact Suspension and Pause Reason Taxonomy

| Field | Value |
|-------|-------|
| **ID** | OQ-OPS-013 |
| **Question** | Exact suspension and pause reason taxonomy |
| **Why it matters** | Consistent governance reasons. |
| **Affected systems** | Suspension workflow |
| **Blocking level** | Medium |
| **Decision owner** | Product Owner + Operations |
| **Information required** | Risk and policy taxonomy |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-OPS-019, FR-OPS-020 |
| **Related scenarios** | SCN-OPS-010, SCN-OPS-011 |

---

## OQ-OPS-014 — Exact Appeal, Reinstatement and Customer Protection Policy After Provider Suspension

| Field | Value |
|-------|-------|
| **ID** | OQ-OPS-014 |
| **Question** | Exact appeal, reinstatement and customer protection policy after Provider suspension |
| **Why it matters** | Customer recovery after suspension. |
| **Affected systems** | Suspension, Domain 12 |
| **Blocking level** | High |
| **Decision owner** | Product Owner + CX |
| **Information required** | Domain 10/12 booking rules |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-OPS-021, FR-OPS-023, FR-OPS-024 |
| **Related scenarios** | SCN-OPS-012, SCN-OPS-013 |

---

## OQ-OPS-015 — Exact Moderation Standards for Public Content

| Field | Value |
|-------|-------|
| **ID** | OQ-OPS-015 |
| **Question** | Exact moderation standards for public content |
| **Why it matters** | Content acceptability rules. |
| **Affected systems** | Moderation queue |
| **Blocking level** | High |
| **Decision owner** | Product Owner + Trust & Safety |
| **Information required** | Community standards draft |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-OPS-028 |
| **Related scenarios** | SCN-OPS-017, SCN-OPS-019 |

---

## OQ-OPS-016 — Exact Review Moderation Process and Appeal Rules

| Field | Value |
|-------|-------|
| **ID** | OQ-OPS-016 |
| **Question** | Exact Review moderation process and appeal rules |
| **Why it matters** | Review integrity workflow. |
| **Affected systems** | Review moderation |
| **Blocking level** | Medium |
| **Decision owner** | Product Owner |
| **Information required** | Domain 12 review rules |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-OPS-029 |
| **Related scenarios** | SCN-OPS-018 |

---

## OQ-OPS-017 — Exact Portfolio Moderation Process

| Field | Value |
|-------|-------|
| **ID** | OQ-OPS-017 |
| **Question** | Exact Portfolio moderation process |
| **Why it matters** | Portfolio-specific standards. |
| **Affected systems** | Portfolio moderation |
| **Blocking level** | Medium |
| **Decision owner** | Product Owner |
| **Information required** | Domain 09 portfolio rules |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-OPS-030 |
| **Related scenarios** | SCN-OPS-017 |

---

## OQ-OPS-018 — Exact Support Response Expectations and Communication Templates

| Field | Value |
|-------|-------|
| **ID** | OQ-OPS-018 |
| **Question** | Exact Support response expectations and communication templates |
| **Why it matters** | Support SLA and comms boundaries. |
| **Affected systems** | Support queue, Domain 12 |
| **Blocking level** | Medium |
| **Decision owner** | Product Owner + CX |
| **Information required** | CX policy |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-OPS-025, FR-OPS-026 |
| **Related scenarios** | SCN-OPS-014 |

---

## OQ-OPS-019 — Exact Finance Operations Dual-control Threshold

| Field | Value |
|-------|-------|
| **ID** | OQ-OPS-019 |
| **Question** | Exact Finance Operations dual-control threshold |
| **Why it matters** | When two-person approval required. |
| **Affected systems** | Finance queue, Domain 11 |
| **Blocking level** | High |
| **Decision owner** | Product Owner + Finance |
| **Information required** | Domain 11 finance policy |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-OPS-031, FR-OPS-032 |
| **Related scenarios** | SCN-OPS-020 |

---

## OQ-OPS-020 — Exact Controlled Adjustment and Refund Approval Policy

| Field | Value |
|-------|-------|
| **ID** | OQ-OPS-020 |
| **Question** | Exact controlled adjustment and refund approval policy |
| **Why it matters** | Finance action governance. |
| **Affected systems** | Finance operations |
| **Blocking level** | High |
| **Decision owner** | Product Owner + Finance |
| **Information required** | Domain 11 |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-OPS-032, FR-OPS-033 |
| **Related scenarios** | SCN-OPS-020, SCN-OPS-021 |

---

## OQ-OPS-021 — Exact Taxonomy Change Approval Authority

| Field | Value |
|-------|-------|
| **ID** | OQ-OPS-021 |
| **Question** | Exact taxonomy change approval authority |
| **Why it matters** | Who approves taxonomy versions. |
| **Affected systems** | Controlled administration |
| **Blocking level** | Medium |
| **Decision owner** | Product Owner |
| **Information required** | Domain 09 taxonomy |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-OPS-034 |
| **Related scenarios** | SCN-OPS-022 |

---

## OQ-OPS-022 — Exact Feature-flag and Policy-version Approval Workflow

| Field | Value |
|-------|-------|
| **ID** | OQ-OPS-022 |
| **Question** | Exact feature-flag and policy-version approval workflow |
| **Why it matters** | Dangerous config safeguards. |
| **Affected systems** | Controlled administration |
| **Blocking level** | High |
| **Decision owner** | Product Owner + Engineering |
| **Information required** | Risk classification |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-OPS-035, FR-OPS-036 |
| **Related scenarios** | SCN-OPS-022, SCN-OPS-023 |

---

## OQ-OPS-023 — Exact Account Recovery Evidence Requirements

| Field | Value |
|-------|-------|
| **ID** | OQ-OPS-023 |
| **Question** | Exact account recovery evidence requirements |
| **Why it matters** | Identity recovery proof. |
| **Affected systems** | Identity queue |
| **Blocking level** | High |
| **Decision owner** | Product Owner + Privacy |
| **Information required** | Domain 03 identity policy |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-OPS-037 |
| **Related scenarios** | SCN-OPS-024 |

---

## OQ-OPS-024 — Exact Account Merge Policy

| Field | Value |
|-------|-------|
| **ID** | OQ-OPS-024 |
| **Question** | Exact account merge policy |
| **Why it matters** | Merge eligibility and conflict rules. |
| **Affected systems** | Identity queue |
| **Blocking level** | High |
| **Decision owner** | Product Owner + Privacy + Finance |
| **Information required** | Domain 07 identity |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-OPS-038 |
| **Related scenarios** | SCN-OPS-025 |

---

## OQ-OPS-025 — Exact Deletion Request Policy and Retention Rules

| Field | Value |
|-------|-------|
| **ID** | OQ-OPS-025 |
| **Question** | Exact deletion request policy and retention rules |
| **Why it matters** | Lawful deletion outcomes. |
| **Affected systems** | Identity queue, Domain 03 |
| **Blocking level** | High |
| **Decision owner** | Product Owner + Legal |
| **Information required** | Retention schedule |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-OPS-039 |
| **Related scenarios** | SCN-OPS-026 |

---

## OQ-OPS-026 — Exact Analytics Aggregation Threshold

| Field | Value |
|-------|-------|
| **ID** | OQ-OPS-026 |
| **Question** | Exact analytics aggregation threshold for re-identification suppression |
| **Why it matters** | Analyst privacy protection. |
| **Affected systems** | Analytics |
| **Blocking level** | Medium |
| **Decision owner** | Product Owner + Privacy |
| **Information required** | Statistical disclosure rules |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-OPS-040 |
| **Related scenarios** | SCN-OPS-027 |

---

## OQ-OPS-027 — Exact Report Export Policy for Read-only Analyst

| Field | Value |
|-------|-------|
| **ID** | OQ-OPS-027 |
| **Question** | Exact report export policy for Read-only Analyst |
| **Why it matters** | Controls data exfiltration. |
| **Affected systems** | Analytics |
| **Blocking level** | Medium |
| **Decision owner** | Product Owner + Privacy |
| **Information required** | Export governance |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-OPS-040 |
| **Related scenarios** | SCN-OPS-027, SCN-OPS-028 |

---

## OQ-OPS-028 — Exact Break-glass Emergency Criteria

| Field | Value |
|-------|-------|
| **ID** | OQ-OPS-028 |
| **Question** | Exact Break-glass emergency criteria |
| **Why it matters** | When break-glass is legitimate. |
| **Affected systems** | Security |
| **Blocking level** | High |
| **Decision owner** | Product Owner + Security |
| **Information required** | Incident response playbook |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-OPS-042 |
| **Related scenarios** | SCN-OPS-029, SCN-OPS-031 |

---

## OQ-OPS-029 — Exact Break-glass Session Duration

| Field | Value |
|-------|-------|
| **ID** | OQ-OPS-029 |
| **Question** | Exact Break-glass session duration |
| **Why it matters** | Time limit for emergency access. |
| **Affected systems** | Security |
| **Blocking level** | Medium |
| **Decision owner** | Security lead |
| **Information required** | Risk tolerance |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-OPS-042 |
| **Related scenarios** | SCN-OPS-029, SCN-OPS-030 |

---

## OQ-OPS-030 — Exact Post-incident Review Process After Break-glass

| Field | Value |
|-------|-------|
| **ID** | OQ-OPS-030 |
| **Question** | Exact post-incident review process after Break-glass |
| **Why it matters** | Accountability loop. |
| **Affected systems** | Security |
| **Blocking level** | Medium |
| **Decision owner** | Security lead |
| **Information required** | SOC procedures |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-OPS-043 |
| **Related scenarios** | SCN-OPS-030 |

---

## OQ-OPS-031 — Exact Internal Role Grant and Revocation Workflow

| Field | Value |
|-------|-------|
| **ID** | OQ-OPS-031 |
| **Question** | Exact internal role grant and revocation workflow |
| **Why it matters** | How Marketplace internal roles are assigned to Host users. |
| **Affected systems** | Internal RBAC |
| **Blocking level** | High |
| **Decision owner** | Product Owner + Security |
| **Information required** | Identity model Domain 07 |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-OPS-007 |
| **Related scenarios** | SCN-OPS-003 |

---

## OQ-OPS-032 — Exact Backend Outage Fallback Behaviour for Internal Actions

| Field | Value |
|-------|-------|
| **ID** | OQ-OPS-032 |
| **Question** | Exact backend outage fallback behaviour for internal actions |
| **Why it matters** | Degraded module behaviour. |
| **Affected systems** | Host Application, API client |
| **Blocking level** | Medium |
| **Decision owner** | Engineering |
| **Information required** | SLA and retry policy |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-OPS-045 |
| **Related scenarios** | SCN-OPS-034 |

---

