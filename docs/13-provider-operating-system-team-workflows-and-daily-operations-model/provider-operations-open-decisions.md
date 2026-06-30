# Provider Operations Open Decisions

**Status:** `OPEN_DECISION` (register)  
**Domain:** `13-provider-operating-system-team-workflows-and-daily-operations-model`  
**Related:** [Decision Register](../00-governance/decision-register.md) | [Domain 07](../07-identity-organisation-and-provider-model/) | [Domain 10](../10-availability-booking-scheduling-cancellation-and-waitlist-model/) | [Domain 11](../11-payments-booking-credit-refunds-provider-revenue-and-finance-boundaries/) | [Domain 12](../12-customer-experience-notifications-reviews-complaints-and-retention-model/)

Unresolved provider-operations decisions requiring owner approval. Do not resolve without approval.

---

## OQ-PROVOPS-001 — Exact Provider Setup Checklist Completion Thresholds

| Field | Value |
|-------|-------|
| **ID** | OQ-PROVOPS-001 |
| **Question** | Exact Provider Setup checklist completion thresholds |
| **Why it matters** | Defines when checklist items are complete and what minimum set is required before publication review. |
| **Affected systems** | Provider Setup Mode, publication workflow, Domain 07 verification |
| **Blocking level** | High |
| **Decision owner** | Product Owner |
| **Information required** | Per-item completion criteria from operations and legal |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PROVOPS-001, FR-PROVOPS-002 |
| **Related scenarios** | SCN-PROVOPS-001, SCN-PROVOPS-002 |

---

## OQ-PROVOPS-002 — Exact Draft-to-Published Operational-readiness Rule

| Field | Value |
|-------|-------|
| **ID** | OQ-PROVOPS-002 |
| **Question** | Exact Draft-to-Published operational-readiness rule |
| **Why it matters** | Defines minimum operational completeness required at publish vs post-publish degradation. |
| **Affected systems** | Live Operations, Domain 07, Domain 08 discovery |
| **Blocking level** | High |
| **Decision owner** | Product Owner |
| **Information required** | Salon vs independent professional minimums |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PROVOPS-003 |
| **Related scenarios** | SCN-PROVOPS-002, SCN-PROVOPS-003 |

---

## OQ-PROVOPS-003 — Exact Daily Operational Alert Priority Rules

| Field | Value |
|-------|-------|
| **ID** | OQ-PROVOPS-003 |
| **Question** | Exact daily operational alert priority rules |
| **Why it matters** | Orders actionable vs informational items in Today Operations and Reception Desk. |
| **Affected systems** | Today Operations, Reception Desk, notifications |
| **Blocking level** | Medium |
| **Decision owner** | Product Owner + Provider App lead |
| **Information required** | Operations triage workshops |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PROVOPS-011, FR-PROVOPS-012 |
| **Related scenarios** | SCN-PROVOPS-004, SCN-PROVOPS-006 |

---

## OQ-PROVOPS-004 — Exact Reception Late-arrival Handling

| Field | Value |
|-------|-------|
| **ID** | OQ-PROVOPS-004 |
| **Question** | Exact Reception late-arrival handling |
| **Why it matters** | Defines late-arrival windows, flags and escalation to Manager. |
| **Affected systems** | Reception Desk, attendance |
| **Blocking level** | Medium |
| **Decision owner** | Product Owner |
| **Information required** | Branch policy variants |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PROVOPS-012 |
| **Related scenarios** | SCN-PROVOPS-006 |

---

## OQ-PROVOPS-005 — Exact Check-in Time Window

| Field | Value |
|-------|-------|
| **ID** | OQ-PROVOPS-005 |
| **Question** | Exact check-in time window |
| **Why it matters** | Defines earliest/latest check-in relative to appointment time. |
| **Affected systems** | Check-in, attendance Domain 10 |
| **Blocking level** | Medium |
| **Decision owner** | Product Owner + Domain 10 owner |
| **Information required** | Booking policy alignment |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PROVOPS-017 |
| **Related scenarios** | SCN-PROVOPS-009 |

---

## OQ-PROVOPS-006 — Exact No-show Confirmation Process

| Field | Value |
|-------|-------|
| **ID** | OQ-PROVOPS-006 |
| **Question** | Exact No-show confirmation process |
| **Why it matters** | Defines evidence, waiting period and customer notification for Customer No-show. |
| **Affected systems** | No-show, Domain 10, Domain 12 |
| **Blocking level** | High |
| **Decision owner** | Product Owner |
| **Information required** | Legal and CX review |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PROVOPS-020, FR-PROVOPS-021 |
| **Related scenarios** | SCN-PROVOPS-012, SCN-PROVOPS-013 |

---

## OQ-PROVOPS-007 — Exact Provider No-show Evidence Requirements

| Field | Value |
|-------|-------|
| **ID** | OQ-PROVOPS-007 |
| **Question** | Exact Provider No-show evidence requirements |
| **Why it matters** | Defines required context before Provider No-show finalisation. |
| **Affected systems** | Provider No-show, complaints |
| **Blocking level** | Medium |
| **Decision owner** | Product Owner + Operations |
| **Information required** | Dispute handling alignment Domain 12 |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PROVOPS-022 |
| **Related scenarios** | SCN-PROVOPS-014 |

---

## OQ-PROVOPS-008 — Exact Walk-in Customer Identification Requirements

| Field | Value |
|-------|-------|
| **ID** | OQ-PROVOPS-008 |
| **Question** | Exact Walk-in customer identification requirements |
| **Why it matters** | Defines whether walk-in requires customer account, phone capture or anonymous guest rules. |
| **Affected systems** | Walk-in, booking, Domain 10 |
| **Blocking level** | High |
| **Decision owner** | Product Owner |
| **Information required** | Privacy and payment implications Domain 11 |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PROVOPS-023, FR-PROVOPS-025 |
| **Related scenarios** | SCN-PROVOPS-015 |

---

## OQ-PROVOPS-009 — Exact Material-change Customer Acceptance Policy

| Field | Value |
|-------|-------|
| **ID** | OQ-PROVOPS-009 |
| **Question** | Exact material-change customer acceptance policy |
| **Why it matters** | Defines when customer must accept vs acknowledge provider-initiated material changes. |
| **Affected systems** | Booking change, Domain 10, Domain 12 |
| **Blocking level** | High |
| **Decision owner** | Product Owner |
| **Information required** | Cancellation policy alignment |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PROVOPS-026, FR-PROVOPS-027, FR-PROVOPS-028 |
| **Related scenarios** | SCN-PROVOPS-017, SCN-PROVOPS-018, SCN-PROVOPS-019 |

---

## OQ-PROVOPS-010 — Exact Emergency Booking-change Policy

| Field | Value |
|-------|-------|
| **ID** | OQ-PROVOPS-010 |
| **Question** | Exact emergency booking-change policy |
| **Why it matters** | Defines emergency exceptions to standard material-change workflow. |
| **Affected systems** | Booking change, operations escalation |
| **Blocking level** | Medium |
| **Decision owner** | Product Owner + Operations |
| **Information required** | Incident playbooks |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PROVOPS-026 |
| **Related scenarios** | SCN-PROVOPS-019 |

---

## OQ-PROVOPS-011 — Exact Customer-notification Timing for Provider-side Change

| Field | Value |
|-------|-------|
| **ID** | OQ-PROVOPS-011 |
| **Question** | Exact customer-notification timing for Provider-side change |
| **Why it matters** | Defines immediate vs batched notifications for material changes. |
| **Affected systems** | Notifications Domain 12 |
| **Blocking level** | Medium |
| **Decision owner** | Product Owner |
| **Information required** | Notification SLA |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PROVOPS-027 |
| **Related scenarios** | SCN-PROVOPS-017, SCN-PROVOPS-018 |

---

## OQ-PROVOPS-012 — Exact Operational-note Retention and Edit Policy

| Field | Value |
|-------|-------|
| **ID** | OQ-PROVOPS-012 |
| **Question** | Exact operational-note retention and edit policy |
| **Why it matters** | Defines edit, supersede and retention for operational notes. |
| **Affected systems** | Operational notes, privacy Domain 03 |
| **Blocking level** | Medium |
| **Decision owner** | Product Owner + Privacy |
| **Information required** | Data retention policy |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PROVOPS-031 |
| **Related scenarios** | SCN-PROVOPS-020, SCN-PROVOPS-021 |

---

## OQ-PROVOPS-013 — Exact Invitation Expiry Rules

| Field | Value |
|-------|-------|
| **ID** | OQ-PROVOPS-013 |
| **Question** | Exact invitation expiry rules |
| **Why it matters** | Defines invitation TTL, resend and invalidation. |
| **Affected systems** | Team invitation Domain 07 |
| **Blocking level** | Medium |
| **Decision owner** | Product Owner |
| **Information required** | Security review |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PROVOPS-032 |
| **Related scenarios** | SCN-PROVOPS-023 |

---

## OQ-PROVOPS-014 — Exact Manager Delegation Limits

| Field | Value |
|-------|-------|
| **ID** | OQ-PROVOPS-014 |
| **Question** | Exact Manager delegation limits |
| **Why it matters** | Defines which high-risk actions Manager may perform when delegated. |
| **Affected systems** | Role delegation |
| **Blocking level** | High |
| **Decision owner** | Product Owner |
| **Information required** | Owner-Manager governance model |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PROVOPS-033, FR-PROVOPS-036 |
| **Related scenarios** | SCN-PROVOPS-024, SCN-PROVOPS-032 |

---

## OQ-PROVOPS-015 — Exact Leave Approval Policy

| Field | Value |
|-------|-------|
| **ID** | OQ-PROVOPS-015 |
| **Question** | Exact leave approval policy |
| **Why it matters** | Defines whether Professional leave requires Manager approval. |
| **Affected systems** | Leave, schedule |
| **Blocking level** | Medium |
| **Decision owner** | Product Owner |
| **Information required** | Salon vs independent norms |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PROVOPS-038 |
| **Related scenarios** | SCN-PROVOPS-027 |

---

## OQ-PROVOPS-016 — Exact Conflict-resolution Actions

| Field | Value |
|-------|-------|
| **ID** | OQ-PROVOPS-016 |
| **Question** | Exact conflict-resolution actions |
| **Why it matters** | Defines permitted resolution options for schedule-booking conflicts. |
| **Affected systems** | Operational conflict Domain 10 |
| **Blocking level** | High |
| **Decision owner** | Product Owner + Domain 10 owner |
| **Information required** | Cancellation and rebooking policies |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PROVOPS-039 |
| **Related scenarios** | SCN-PROVOPS-027, SCN-PROVOPS-028 |

---

## OQ-PROVOPS-017 — Exact Public-profile and Portfolio Moderation Workflow

| Field | Value |
|-------|-------|
| **ID** | OQ-PROVOPS-017 |
| **Question** | Exact public-profile and Portfolio moderation workflow |
| **Why it matters** | Defines approval steps before public visibility. |
| **Affected systems** | Portfolio, Domain 09, Domain 14 |
| **Blocking level** | High |
| **Decision owner** | Product Owner + Operations |
| **Information required** | Moderation capacity |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PROVOPS-041 |
| **Related scenarios** | SCN-PROVOPS-030, SCN-PROVOPS-031 |

---

## OQ-PROVOPS-018 — Exact Professional Service-setting Delegation

| Field | Value |
|-------|-------|
| **ID** | OQ-PROVOPS-018 |
| **Question** | Exact Professional service-setting delegation |
| **Why it matters** | Defines what service settings Professional may edit when authorised. |
| **Affected systems** | Service catalogue Domain 09 |
| **Blocking level** | Medium |
| **Decision owner** | Product Owner |
| **Information required** | Independent professional model |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PROVOPS-040 |
| **Related scenarios** | SCN-PROVOPS-030 |

---

## OQ-PROVOPS-019 — Exact Finance-summary Metrics

| Field | Value |
|-------|-------|
| **ID** | OQ-PROVOPS-019 |
| **Question** | Exact finance-summary metrics |
| **Why it matters** | Defines which metrics appear in Provider App finance summary. |
| **Affected systems** | Finance Domain 11 |
| **Blocking level** | Medium |
| **Decision owner** | Product Owner + Finance |
| **Information required** | Domain 11 settlement model |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PROVOPS-014, FR-PROVOPS-043 |
| **Related scenarios** | SCN-PROVOPS-008, SCN-PROVOPS-025 |

---

## OQ-PROVOPS-020 — Exact Provider Export Permission Policy

| Field | Value |
|-------|-------|
| **ID** | OQ-PROVOPS-020 |
| **Question** | Exact Provider export permission policy |
| **Why it matters** | Defines who may request exports and what data is included. |
| **Affected systems** | Finance, audit |
| **Blocking level** | Medium |
| **Decision owner** | Product Owner + Privacy |
| **Information required** | Domain 03 export rules |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PROVOPS-043 |
| **Related scenarios** | SCN-PROVOPS-025 |

---

## OQ-PROVOPS-021 — Future Provider Web Dashboard Scope

| Field | Value |
|-------|-------|
| **ID** | OQ-PROVOPS-021 |
| **Question** | Future Provider Web Dashboard scope |
| **Why it matters** | Defines whether advanced finance and reporting move to web dashboard. |
| **Affected systems** | Provider finance, future phase |
| **Blocking level** | Low |
| **Decision owner** | Product Owner |
| **Information required** | Roadmap prioritisation |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PROVOPS-014 |
| **Related scenarios** | SCN-PROVOPS-008 |

---

## OQ-PROVOPS-022 — Future Internal Team Communication Policy

| Field | Value |
|-------|-------|
| **ID** | OQ-PROVOPS-022 |
| **Question** | Future internal team communication policy |
| **Why it matters** | Defines whether V2+ includes in-app team messaging. |
| **Affected systems** | Provider collaboration |
| **Blocking level** | Low |
| **Decision owner** | Product Owner |
| **Information required** | OUT_OF_SCOPE V1 confirmed |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | — |
| **Related scenarios** | — |

---

## OQ-PROVOPS-023 — Future HR and Commission-system Boundaries

| Field | Value |
|-------|-------|
| **ID** | OQ-PROVOPS-023 |
| **Question** | Future HR and commission-system boundaries |
| **Why it matters** | Defines future commission or HR integrations vs OUT_OF_SCOPE V1. |
| **Affected systems** | HR, payroll |
| **Blocking level** | Low |
| **Decision owner** | Product Owner |
| **Information required** | Business model for salons |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | — |
| **Related scenarios** | — |

---

