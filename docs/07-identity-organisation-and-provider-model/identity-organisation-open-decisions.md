# Identity and Organisation Open Decisions

**Status:** `OPEN_DECISION` (register)  
**Related:** [Open Questions — Technical](../00-governance/open-questions.md) | [Documentation Protocol](../00-governance/documentation-protocol.md)

Domain-specific open decisions use prefix `OQ-IDORG-NNN`. Technical foundation questions remain in `OQ-TECH-NNN`.

---

## OQ-IDORG-001 — Account Deletion Policy

| Field | Value |
|-------|-------|
| **Question** | What data is deleted, anonymised, or retained when an Account holder requests deletion? |
| **Why it matters** | Affects identity module, customers module, finance retention, audit module, and child recipient records |
| **Affected roles and systems** | Account holder, Support Agent, Finance Operations; identity, customers, finance, audit modules |
| **Blocking level** | High |
| **Decision owner** | Legal / Product |
| **Information required** | Legal review; finance retention requirements; booking history policy |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-IDORG-003 |
| **Related scenarios** | SCN-IDORG-002 |
| **Foundation reference** | [OQ-TECH-020](../00-governance/open-questions.md#oq-tech-020--account-deletion-scope-and-timeline) |

---

## OQ-IDORG-002 — Duplicate Account Merge Policy

| Field | Value |
|-------|-------|
| **Question** | How does the platform prevent or merge duplicate Accounts for the same person (e.g., different mobile numbers, linked Apple identity collision)? |
| **Why it matters** | Duplicate accounts fragment booking history, reviews, and provider ownership |
| **Affected roles and systems** | Account holder; identity module |
| **Blocking level** | High |
| **Decision owner** | Product / Backend lead |
| **Information required** | Merge workflow UX; data conflict resolution rules; Apple identity collision handling |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-IDORG-001, FR-IDORG-004 |
| **Related scenarios** | SCN-IDORG-002, SCN-IDORG-003 |

---

## OQ-IDORG-003 — Account Ownership Recovery Policy

| Field | Value |
|-------|-------|
| **Question** | How does a person recover Account access when mobile number is lost or changed? |
| **Why it matters** | Owner account loss blocks provider operations — RISK-IDORG-012 |
| **Affected roles and systems** | Owner, Provider Organisation; identity module, operations |
| **Blocking level** | High |
| **Decision owner** | Product / Security |
| **Information required** | Recovery via linked Apple/email; manual operations verification; cooldown periods |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-IDORG-001 |
| **Related scenarios** | SCN-IDORG-003 |

---

## OQ-IDORG-004 — Booking for Another Adult

| Field | Value |
|-------|-------|
| **Question** | May a customer book an appointment for another adult who is not the account holder? If yes, what recipient data and consent are required? |
| **Why it matters** | Affects appointment recipient model, privacy, and booking flow design |
| **Affected roles and systems** | Customer; customers module, bookings module |
| **Blocking level** | Medium |
| **Decision owner** | Product / Legal |
| **Information required** | Consent model; recipient notification; liability policy |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-IDORG-022 |
| **Related scenarios** | SCN-IDORG-020 |

---

## OQ-IDORG-005 — Guardian Verification Requirements

| Field | Value |
|-------|-------|
| **Question** | What verification is required to confirm parent or legal guardian relationship for child appointment recipients? |
| **Why it matters** | Child privacy and service eligibility |
| **Affected roles and systems** | Customer Account Holder; customers module |
| **Blocking level** | Medium |
| **Decision owner** | Product / Legal |
| **Information required** | Self-declaration vs additional verification; age of child thresholds |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-IDORG-021 |
| **Related scenarios** | SCN-IDORG-019 |

---

## OQ-IDORG-006 — Provider Verification Documents

| Field | Value |
|-------|-------|
| **Question** | What documents and checks are required for provider verification before approval? |
| **Why it matters** | Blocks verification workflow implementation and reviewer checklist |
| **Affected roles and systems** | Owner, Verification Reviewer; provider-verification module |
| **Blocking level** | `BLOCKER` for verification launch |
| **Decision owner** | Legal / Operations / Product |
| **Information required** | Business licence; identity proof; address proof; professional certifications |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-IDORG-007, FR-IDORG-008 |
| **Related scenarios** | SCN-IDORG-007 |
| **Foundation reference** | [OQ-TECH-021](../00-governance/open-questions.md#oq-tech-021--provider-verification-document-requirements) |

---

## OQ-IDORG-007 — Appeal and Reinstatement Process

| Field | Value |
|-------|-------|
| **Question** | What is the appeal process for rejected verification or platform suspension, and what are reinstatement criteria? |
| **Why it matters** | Affects Suspended → Published transition and provider trust |
| **Affected roles and systems** | Owner, Operations Admin; operations module |
| **Blocking level** | High |
| **Decision owner** | Operations / Legal / Product |
| **Information required** | Appeal window; required evidence; reinstatement authority |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-IDORG-011 |
| **Related scenarios** | SCN-IDORG-012 |

---

## OQ-IDORG-008 — Ownership Transfer Process

| Field | Value |
|-------|-------|
| **Question** | How is Provider Organisation ownership transferred to another person? |
| **Why it matters** | Business continuity when owner changes |
| **Affected roles and systems** | Owner; organisations module, roles-and-permissions module |
| **Blocking level** | Low (V1 out of scope) |
| **Decision owner** | Product / Legal |
| **Information required** | Transfer workflow; verification of new owner; audit requirements |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-IDORG-014 |
| **Related scenarios** | — |
| **Note** | `OUT_OF_SCOPE` V1 implementation; decision needed before feature |

---

## OQ-IDORG-009 — Branch Transfer or Closure Process

| Field | Value |
|-------|-------|
| **Question** | What is the process when a branch closes, moves address, or transfers between organisations? |
| **Why it matters** | Map pin accuracy, booking continuity, customer communication |
| **Affected roles and systems** | Owner, Manager; branches module |
| **Blocking level** | Medium |
| **Decision owner** | Product / Operations |
| **Information required** | Address change re-verification; booking migration policy |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-IDORG-013, FR-IDORG-025 |
| **Related scenarios** | SCN-IDORG-024 |

---

## OQ-IDORG-010 — Branch Closure Customer Communication

| Field | Value |
|-------|-------|
| **Question** | What customer notification is required when a branch closes or organisation is archived with future bookings? |
| **Why it matters** | Customer impact and operations workload |
| **Affected roles and systems** | Owner, Support Agent; notifications module |
| **Blocking level** | Medium |
| **Decision owner** | Product / Operations |
| **Information required** | Notification templates; escalation SLA |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-IDORG-011, FR-IDORG-025 |
| **Related scenarios** | SCN-IDORG-012, SCN-IDORG-024 |

---

## OQ-IDORG-011 — Configurable Permission Model

| Field | Value |
|-------|-------|
| **Question** | To what extent may Owner customise Manager and Reception permissions beyond default role capabilities? |
| **Why it matters** | Affects roles-and-permissions module complexity |
| **Affected roles and systems** | Owner, Manager; roles-and-permissions module |
| **Blocking level** | Medium |
| **Decision owner** | Product |
| **Information required** | V1 default-only vs granular permission toggles |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-IDORG-016 |
| **Related scenarios** | SCN-IDORG-015 |

---

## OQ-IDORG-012 — Team Invitation Expiry Rules

| Field | Value |
|-------|-------|
| **Question** | How long are team invitations valid, and what happens on expiry? |
| **Why it matters** | Membership Invited → Expired transition |
| **Affected roles and systems** | Owner, Invitee; organisations module |
| **Blocking level** | Low |
| **Decision owner** | Product |
| **Information required** | Expiry duration; re-invite rules |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-IDORG-015 |
| **Related scenarios** | SCN-IDORG-013 |

---

## OQ-IDORG-013 — Cross-Organisation Professional Rules

| Field | Value |
|-------|-------|
| **Question** | What rules apply when one Professional works for multiple Provider Organisations simultaneously? |
| **Why it matters** | Scope isolation, portfolio ownership, conflict of interest |
| **Affected roles and systems** | Professional, Owner; professionals module |
| **Blocking level** | Medium |
| **Decision owner** | Product |
| **Information required** | Portfolio per org; availability conflict rules; customer visibility |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-IDORG-018 |
| **Related scenarios** | SCN-IDORG-018 |

---

## OQ-IDORG-014 — Customer Visibility of Employment History

| Field | Value |
|-------|-------|
| **Question** | Should customers see a professional's employment history across organisations on public profiles? |
| **Why it matters** | Privacy and professional portability |
| **Affected roles and systems** | Customer, Professional; discovery module |
| **Blocking level** | Low |
| **Decision owner** | Product |
| **Information required** | UX and privacy review |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-IDORG-018, FR-IDORG-019 |
| **Related scenarios** | SCN-IDORG-017 |

---

## OQ-IDORG-015 — Portfolio Portability Rules

| Field | Value |
|-------|-------|
| **Question** | When a professional leaves an organisation, what happens to portfolio media they uploaded? |
| **Why it matters** | Media ownership and consent |
| **Affected roles and systems** | Professional, Owner; media module |
| **Blocking level** | Medium |
| **Decision owner** | Product / Legal |
| **Information required** | Content ownership terms; org vs individual rights |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-IDORG-020 |
| **Related scenarios** | SCN-IDORG-017 |
| **Foundation reference** | [OQ-TECH-028](../00-governance/open-questions.md#oq-tech-028--portfolio-consent-workflow) |

---

## OQ-IDORG-016 — Child Data Retention Rules

| Field | Value |
|-------|-------|
| **Question** | How long are child appointment recipient records retained after last booking or account deletion? |
| **Why it matters** | Child privacy compliance and cleanup jobs |
| **Affected roles and systems** | Customer Account Holder; customers module |
| **Blocking level** | High |
| **Decision owner** | Legal / Product |
| **Information required** | Retention schedule; anonymisation on guardian account deletion |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-IDORG-021 |
| **Related scenarios** | SCN-IDORG-019 |

---

## OQ-IDORG-017 — Minimum Age for Account Holders

| Field | Value |
|-------|-------|
| **Question** | What is the minimum age to hold a Customer Account? |
| **Why it matters** | Reinforces no child Account in V1; legal compliance |
| **Affected roles and systems** | Account holder; identity module |
| **Blocking level** | Medium |
| **Decision owner** | Legal / Product |
| **Information required** | Iranian age of consent for contracts; parental booking model |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-IDORG-021 |
| **Related scenarios** | SCN-IDORG-019 |

---

## OQ-IDORG-018 — Team Member Offboarding Rules

| Field | Value |
|-------|-------|
| **Question** | What is the standard offboarding process when a team member leaves (access revocation timing, exit audit, customer communication)? |
| **Why it matters** | Security and continuity when professional or manager departs |
| **Affected roles and systems** | Owner, departing member; roles-and-permissions module |
| **Blocking level** | Medium |
| **Decision owner** | Product / Operations |
| **Information required** | Immediate vs end-of-day revocation; booking handover |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-IDORG-020 |
| **Related scenarios** | SCN-IDORG-017 |

---

## OQ-IDORG-019 — Future Multi-Owner Model

| Field | Value |
|-------|-------|
| **Question** | Will Provider Organisations support multiple simultaneous Owners or equity holders? |
| **Why it matters** | Data model and permission design for future growth |
| **Affected roles and systems** | Owner; organisations module |
| **Blocking level** | Low (V1 out of scope) |
| **Decision owner** | Product / Leadership |
| **Information required** | Business structure requirements; franchise plans |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-IDORG-014 |
| **Related scenarios** | — |
| **Note** | `OUT_OF_SCOPE` V1; `FUTURE_PHASE` |

---

## Summary

| Blocking level | Count |
|----------------|-------|
| `BLOCKER` | 1 |
| High | 6 |
| Medium | 9 |
| Low | 3 |
| **Total** | **19** |
