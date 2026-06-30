# Service Catalogue Open Decisions

**Status:** `OPEN_DECISION` (register)  
**Domain:** `09-service-catalogue-pricing-client-eligibility-and-consultation-model`

Unresolved product decisions requiring owner approval before implementation. Do not resolve without approval.

---

## OQ-SVC-001 — Exact Initial Service Taxonomy

| Field | Value |
|-------|-------|
| **Question** | What is the exact initial Service Category list and depth of hierarchy for V1 launch? |
| **Why it matters** | Blocks content seeding, search filters, and provider onboarding templates |
| **Affected systems** | Search, Map, Provider onboarding, Reporting |
| **Blocking level** | `BLOCKER` for launch content |
| **Decision owner** | Product Owner |
| **Information required** | Market research, competitor taxonomy review, operations capacity |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-SVC-001 |
| **Related scenarios** | SCN-SVC-001 |

---

## OQ-SVC-002 — Service Template Governance Process

| Field | Value |
|-------|-------|
| **Question** | What is the formal approval workflow for creating, changing and retiring Service Templates? |
| **Why it matters** | Affects taxonomy quality, provider impact, and operations workload |
| **Affected systems** | Platform Operations, Provider catalogue |
| **Blocking level** | Non-blocking for architecture; blocking for operations staffing |
| **Decision owner** | Product Owner + Platform Operations Lead |
| **Information required** | SLA targets, review checklist, stakeholder sign-off |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-SVC-001, FR-SVC-002 |
| **Related scenarios** | SCN-SVC-001, SCN-SVC-002 |

---

## OQ-SVC-003 — Template-Level Consultation Requirements

| Field | Value |
|-------|-------|
| **Question** | Which Service Templates mandate Consultation Required booking mode by default, and can providers override? |
| **Why it matters** | Defines safety and pricing accuracy for complex services |
| **Affected systems** | Booking mode, Consultation workflow |
| **Blocking level** | High — affects provider configuration UX |
| **Decision owner** | Product Owner |
| **Information required** | Domain expert input per category |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-SVC-015, FR-SVC-011 |
| **Related scenarios** | SCN-SVC-010, SCN-SVC-016 |

---

## OQ-SVC-004 — Provider Custom-Service Moderation Rules

| Field | Value |
|-------|-------|
| **Question** | What moderation rules apply to provider display names and custom offering descriptions? |
| **Why it matters** | Prevents misleading names and taxonomy bypass |
| **Affected systems** | Provider onboarding, Trust operations |
| **Blocking level** | Non-blocking for MVP architecture |
| **Decision owner** | Product Owner + Trust Lead |
| **Information required** | Prohibited terms list, auto-review vs manual review |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-SVC-003 |
| **Related scenarios** | SCN-SVC-003, SCN-SVC-004 |

---

## OQ-SVC-005 — Age-Band Policy

| Field | Value |
|-------|-------|
| **Question** | What age bands define "children" for eligibility and booking purposes? |
| **Why it matters** | Affects eligibility enforcement and guardian flows |
| **Affected systems** | Client eligibility, Domain 07 recipient model |
| **Blocking level** | `BLOCKER` for child-service launch |
| **Decision owner** | Product Owner + Legal |
| **Information required** | Legal review, market norms |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-SVC-018, FR-SVC-007 |
| **Related scenarios** | SCN-SVC-026 |

---

## OQ-SVC-006 — Child-Service Eligibility Rules

| Field | Value |
|-------|-------|
| **Question** | Which service templates or categories may be marked children-eligible, and are there per-branch restrictions? |
| **Why it matters** | Safety and operational fit for minor services |
| **Affected systems** | Service configuration, Booking |
| **Blocking level** | High for child booking feature |
| **Decision owner** | Product Owner |
| **Information required** | Provider input, safety guidelines |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-SVC-018 |
| **Related scenarios** | SCN-SVC-026 |

---

## OQ-SVC-007 — Minimum Customer Account Age

| Field | Value |
|-------|-------|
| **Question** | What is the minimum age for independent Customer Account creation (vs guardian-only booking)? |
| **Why it matters** | Links to Domain 07 identity policy and eligibility enforcement |
| **Affected systems** | Identity, Booking |
| **Blocking level** | Non-blocking for catalogue domain; blocking for account policy |
| **Decision owner** | Product Owner + Legal |
| **Information required** | Legal review — links OQ-IDORG domain |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-SVC-018 |
| **Related scenarios** | SCN-SVC-026 |

---

## OQ-SVC-008 — Buffer and Turnaround Policy

| Field | Value |
|-------|-------|
| **Question** | How do buffer time and turnaround time relate to disclosed service duration? |
| **Why it matters** | Affects availability accuracy — owned by Domain 10 |
| **Affected systems** | Availability, Booking |
| **Blocking level** | Non-blocking for this domain |
| **Decision owner** | Product Owner |
| **Information required** | Domain 10 documentation |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-SVC-008 |
| **Related scenarios** | SCN-SVC-007 |

---

## OQ-SVC-009 — Service Duration Ranges

| Field | Value |
|-------|-------|
| **Question** | Are platform minimum/maximum duration bounds required per Service Template? |
| **Why it matters** | Prevents absurd durations and booking conflicts |
| **Affected systems** | Service configuration, Availability |
| **Blocking level** | Non-blocking |
| **Decision owner** | Product Owner |
| **Information required** | Operations data per category |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-SVC-006, FR-SVC-008 |
| **Related scenarios** | SCN-SVC-007 |

---

## OQ-SVC-010 — Price-Change Notification Policy

| Field | Value |
|-------|-------|
| **Question** | When provider changes price, what notification is required for customers with in-progress bookings or held slots? |
| **Why it matters** | Trust and legal fairness for committed appointments |
| **Affected systems** | Booking, Notifications, Finance boundary |
| **Blocking level** | High before booking launch |
| **Decision owner** | Product Owner |
| **Information required** | Legal review, Domain 10 hold policy |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-SVC-029 |
| **Related scenarios** | SCN-SVC-024 |

---

## OQ-SVC-011 — Package Discount Limits

| Field | Value |
|-------|-------|
| **Question** | Are there platform limits on package discount depth or minimum component pricing? |
| **Why it matters** | Prevents misleading package pricing and revenue integrity |
| **Affected systems** | Package configuration, Finance boundary |
| **Blocking level** | Non-blocking |
| **Decision owner** | Product Owner + Finance |
| **Information required** | Commercial policy |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-SVC-024 |
| **Related scenarios** | SCN-SVC-011 |

---

## OQ-SVC-012 — Consultation Response-Time Requirements

| Field | Value |
|-------|-------|
| **Question** | What SLA must providers meet for consultation response, and what are escalation rules? |
| **Why it matters** | Customer experience and conversion for consultation-required services |
| **Affected systems** | Consultation workflow, Notifications, Operations |
| **Blocking level** | High for consultation launch |
| **Decision owner** | Product Owner + Operations |
| **Information required** | Provider capacity study |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-SVC-020 |
| **Related scenarios** | SCN-SVC-017, SCN-SVC-019 |

---

## OQ-SVC-013 — Consultation Expiration Policy

| Field | Value |
|-------|-------|
| **Question** | How long do consultation proposals remain valid before expiration? |
| **Why it matters** | Prevents stale pricing and incorrect booking conversion |
| **Affected systems** | Consultation, Booking |
| **Blocking level** | High for consultation launch |
| **Decision owner** | Product Owner |
| **Information required** | Provider input on typical decision windows |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-SVC-021 |
| **Related scenarios** | SCN-SVC-020, SCN-SVC-021, SCN-SVC-022 |

---

## OQ-SVC-014 — Consultation In-Flight Mode Change Policy

| Field | Value |
|-------|-------|
| **Question** | What happens to active consultations when provider changes booking mode or pauses service? |
| **Why it matters** | Prevents orphaned consultations and incorrect conversions |
| **Affected systems** | Consultation, Service configuration |
| **Blocking level** | Non-blocking for architecture |
| **Decision owner** | Product Owner |
| **Information required** | Edge case analysis |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-SVC-016, FR-SVC-021 |
| **Related scenarios** | SCN-SVC-022 |

---

## OQ-SVC-015 — Consultation Cancellation Policy

| Field | Value |
|-------|-------|
| **Question** | Can customer or provider cancel consultation after submission, and what are the rules? |
| **Why it matters** | Operational clarity and dispute reduction |
| **Affected systems** | Consultation workflow |
| **Blocking level** | Non-blocking for architecture |
| **Decision owner** | Product Owner |
| **Information required** | Operations policy |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-SVC-017, FR-SVC-021 |
| **Related scenarios** | SCN-SVC-022 |

---

## OQ-SVC-016 — Consultation Dispute and Support Process

| Field | Value |
|-------|-------|
| **Question** | How are consultation disputes escalated to platform support? |
| **Why it matters** | Trust and resolution for failed consultations |
| **Affected systems** | Support, Operations |
| **Blocking level** | Non-blocking for architecture |
| **Decision owner** | Product Owner + Support Lead |
| **Information required** | Support playbook |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-SVC-020, FR-SVC-021 |
| **Related scenarios** | SCN-SVC-022 |

---

## OQ-SVC-017 — Consultation Media Retention Period

| Field | Value |
|-------|-------|
| **Question** | How long are consultation images retained after consultation closes? |
| **Why it matters** | Privacy compliance and storage cost |
| **Affected systems** | Media storage, Privacy |
| **Blocking level** | High for privacy compliance |
| **Decision owner** | Product Owner + Legal + Security |
| **Information required** | Legal retention requirements |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-SVC-019 |
| **Related scenarios** | SCN-SVC-018 |

---

## OQ-SVC-018 — Consultation Image Consent Wording

| Field | Value |
|-------|-------|
| **Question** | What consent text is required when customers upload consultation images? |
| **Why it matters** | Legal basis for processing sensitive images |
| **Affected systems** | Consultation upload, Privacy |
| **Blocking level** | `BLOCKER` for image upload feature |
| **Decision owner** | Legal + Product Owner |
| **Information required** | Legal draft consent |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-SVC-019 |
| **Related scenarios** | SCN-SVC-018, SCN-SVC-023 |

---

## OQ-SVC-019 — Structured Consultation Response Options

| Field | Value |
|-------|-------|
| **Question** | What is the exact set of provider response decision types and required fields per type? |
| **Why it matters** | Standardises consultation UX and auditability |
| **Affected systems** | Consultation workflow |
| **Blocking level** | Non-blocking for domain model |
| **Decision owner** | Product Owner |
| **Information required** | UX research with providers |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-SVC-020 |
| **Related scenarios** | SCN-SVC-020 |

---

## OQ-SVC-020 — Service Availability Pause Reason Policy

| Field | Value |
|-------|-------|
| **Question** | Must providers select a pause reason when setting Temporarily Unavailable, and are reasons customer-visible? |
| **Why it matters** | Transparency vs provider burden |
| **Affected systems** | Service configuration, Customer disclosure |
| **Blocking level** | Non-blocking |
| **Decision owner** | Product Owner |
| **Information required** | Operations feedback |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-SVC-016 |
| **Related scenarios** | SCN-SVC-015, SCN-SVC-028 |

---

## OQ-SVC-021 — Provider Service Change Approval Rules

| Field | Value |
|-------|-------|
| **Question** | Which service configuration changes require platform approval vs self-service? |
| **Why it matters** | Balances provider agility with marketplace integrity |
| **Affected systems** | Provider admin, Platform Operations |
| **Blocking level** | Non-blocking for architecture |
| **Decision owner** | Product Owner |
| **Information required** | Risk assessment of change types |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-SVC-028 |
| **Related scenarios** | SCN-SVC-029 |

---

## OQ-SVC-022 — Public Portfolio Moderation Rules

| Field | Value |
|-------|-------|
| **Question** | What moderation applies to public portfolio before and after publish? |
| **Why it matters** | Trust and safety in discovery |
| **Affected systems** | Portfolio, Trust operations — FUTURE_PHASE detail |
| **Blocking level** | Non-blocking for catalogue model |
| **Decision owner** | Trust Lead + Product Owner |
| **Information required** | Trust domain documentation |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-SVC-026 |
| **Related scenarios** | SCN-SVC-023, SCN-SVC-030 |

---

## OQ-SVC-023 — Category Retirement Migration Process

| Field | Value |
|-------|-------|
| **Question** | What is the provider migration process when categories or templates are merged or retired? |
| **Why it matters** | Minimises disruption and data integrity during taxonomy changes |
| **Affected systems** | Taxonomy, Provider catalogue, Operations |
| **Blocking level** | Non-blocking until first retirement |
| **Decision owner** | Platform Operations + Product Owner |
| **Information required** | Migration playbook, comms templates |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-SVC-002 |
| **Related scenarios** | SCN-SVC-002 |

---

## OQ-SVC-024 — Display-Name Limits and Policy

| Field | Value |
|-------|-------|
| **Question** | What character limits, language rules and prohibited patterns apply to provider display names? |
| **Why it matters** | Search quality and misleading name prevention |
| **Affected systems** | Provider offering, Search |
| **Blocking level** | Non-blocking |
| **Decision owner** | Product Owner |
| **Information required** | Content policy draft |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-SVC-003 |
| **Related scenarios** | SCN-SVC-003 |

---

## OQ-SVC-025 — Add-on Limits

| Field | Value |
|-------|-------|
| **Question** | What is the maximum number of add-ons per parent service and per booking in V1? |
| **Why it matters** | UX simplicity and duration calculation bounds |
| **Affected systems** | Add-on configuration, Booking |
| **Blocking level** | Non-blocking |
| **Decision owner** | Product Owner |
| **Information required** | Provider workflow research |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-SVC-022 |
| **Related scenarios** | SCN-SVC-013 |
