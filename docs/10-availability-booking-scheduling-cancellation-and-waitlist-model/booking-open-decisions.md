# Booking Open Decisions

**Status:** `OPEN_DECISION` (register)  
**Domain:** `10-availability-booking-scheduling-cancellation-and-waitlist-model`  
**Related:** [Open Questions — Technical](../00-governance/open-questions.md) | [Domain 09](../09-service-catalogue-pricing-client-eligibility-and-consultation-model/service-catalogue-open-decisions.md)

Unresolved product decisions requiring owner approval before implementation. Do not resolve without approval.

---

## OQ-BOOK-001 — Exact Slot Duration Increment

| Field | Value |
|-------|-------|
| **ID** | OQ-BOOK-001 |
| **Question** | What is the platform default slot duration increment for availability generation (for example 5, 10, 15 or 30 minutes), and may Provider Organisations override it within defined limits? |
| **Why it matters** | Defines slot grid density, calendar UX, and whether partial-duration services align with bookable intervals |
| **Affected systems** | availability module, Customer App booking flow, Provider App schedule views |
| **Blocking level** | `BLOCKER` for availability engine implementation |
| **Decision owner** | Product Owner + Backend lead |
| **Information required** | Service duration distribution from Domain 09 templates; operations feedback on chair turnover; competitor slot grids |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-BOOK-001, FR-BOOK-002 |
| **Related scenarios** | SCN-BOOK-001, SCN-BOOK-009, SCN-BOOK-010 |

---

## OQ-BOOK-002 — Exact Buffer-Time Policy

| Field | Value |
|-------|-------|
| **ID** | OQ-BOOK-002 |
| **Question** | What buffer time is applied before and after each appointment block (fixed platform default, per-service template, per-offering, per-professional, or none), and how do buffers affect slot generation and confirmation? |
| **Why it matters** | Incorrect buffers cause false availability, shortened service time, or unnecessary gaps that reduce bookable capacity |
| **Affected systems** | availability module, booking module, Provider configuration |
| **Blocking level** | High — blocks accurate slot calculation |
| **Decision owner** | Product Owner + Operations lead |
| **Information required** | Category-specific turnaround norms; provider input on setup and cleanup time |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-BOOK-001, FR-BOOK-005 |
| **Related scenarios** | SCN-BOOK-004, SCN-BOOK-007, SCN-BOOK-009 |

---

## OQ-BOOK-003 — Exact Branch Capacity Policy

| Field | Value |
|-------|-------|
| **ID** | OQ-BOOK-003 |
| **Question** | What is the V1 branch-level simultaneous booking capacity model (single active appointment per professional only, or explicit multi-chair / parallel station count per branch), and what are platform-enforced maximums? |
| **Why it matters** | Determines whether multiple professionals at one branch can be booked in parallel and prevents hidden overbooking at branch level |
| **Affected systems** | availability module, booking module, Provider branch configuration |
| **Blocking level** | `BLOCKER` for capacity rules in availability engine |
| **Decision owner** | Product Owner |
| **Information required** | Launch provider branch layouts; salon versus clinic capacity patterns; V1 scope confirmation |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-BOOK-001, FR-BOOK-003 |
| **Related scenarios** | SCN-BOOK-007, SCN-BOOK-026, SCN-BOOK-027 |

---

## OQ-BOOK-004 — Exact Simultaneous-Service Capacity Policy

| Field | Value |
|-------|-------|
| **ID** | OQ-BOOK-004 |
| **Question** | May one assigned Professional deliver more than one service concurrently within a single continuous booking block, and if so, what simultaneous-service capacity rules apply per professional or per offering? |
| **Why it matters** | Affects whether composite bookings and add-ons consume full continuous time or parallel capacity segments |
| **Affected systems** | availability module, booking composition validation, Domain 09 service composition rules |
| **Blocking level** | High — affects composition and duration validation |
| **Decision owner** | Product Owner |
| **Information required** | Domain 09 add-on and package rules; operations examples of legitimate parallel treatments |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-BOOK-004, FR-BOOK-005 |
| **Related scenarios** | SCN-BOOK-004, SCN-BOOK-005, SCN-BOOK-006 |

---

## OQ-BOOK-005 — Exact Booking Horizon Maximum

| Field | Value |
|-------|-------|
| **ID** | OQ-BOOK-005 |
| **Question** | What is the platform maximum booking horizon (furthest future date a customer may book), expressed as days, weeks, or months from the current Branch operational date? |
| **Why it matters** | Caps discovery and booking windows; prevents providers from accepting appointments beyond operational planning capacity |
| **Affected systems** | availability module, Provider policy configuration, Customer App date picker |
| **Blocking level** | `BLOCKER` for horizon validation |
| **Decision owner** | Product Owner |
| **Information required** | Launch market booking behaviour; operations planning horizon; competitor limits |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-BOOK-030 |
| **Related scenarios** | SCN-BOOK-031 |

---

## OQ-BOOK-006 — Exact Allowed Provider Horizon Options

| Field | Value |
|-------|-------|
| **ID** | OQ-BOOK-006 |
| **Question** | Which discrete booking-horizon values may a Provider Organisation select within the platform maximum (for example 14, 30, 60, 90 days), and what is the default for newly onboarded providers? |
| **Why it matters** | Defines provider self-service configuration UX and ensures all providers remain within platform limits |
| **Affected systems** | Provider App policy settings, availability module |
| **Blocking level** | High — blocks provider configuration UI |
| **Decision owner** | Product Owner + Operations lead |
| **Information required** | Provider segment needs; support burden of very long horizons |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-BOOK-030 |
| **Related scenarios** | SCN-BOOK-031 |

---

## OQ-BOOK-007 — Exact Minimum Lead Time

| Field | Value |
|-------|-------|
| **ID** | OQ-BOOK-007 |
| **Question** | What is the platform minimum lead time before appointment start (for example 2, 4, 24 hours), is it fixed or configurable within limits, and does it vary by service category or booking mode? |
| **Why it matters** | Excludes immediate and same-minute bookings in V1; protects provider preparation time |
| **Affected systems** | availability module, booking confirmation, Customer App slot list |
| **Blocking level** | `BLOCKER` for lead-time enforcement |
| **Decision owner** | Product Owner |
| **Information required** | Operations readiness time by category; consultation versus instant-book distinction from Domain 09 |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-BOOK-031 |
| **Related scenarios** | SCN-BOOK-032 |

---

## OQ-BOOK-008 — Exact Cancellation Cutoff Options

| Field | Value |
|-------|-------|
| **ID** | OQ-BOOK-008 |
| **Question** | What discrete customer self-cancellation cutoff options are available to Provider Organisations within platform limits (for example 2, 6, 12, 24 hours before start), and what is the platform minimum and maximum cutoff? |
| **Why it matters** | Governs customer self-cancellation eligibility and fairness disclosure before confirmation |
| **Affected systems** | booking module, policy snapshot, Customer App cancellation flow |
| **Blocking level** | `BLOCKER` for cancellation UX and enforcement |
| **Decision owner** | Product Owner + Legal |
| **Information required** | Consumer protection review; competitor cancellation windows; operations no-show impact |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-BOOK-019, FR-BOOK-022 |
| **Related scenarios** | SCN-BOOK-015, SCN-BOOK-016 |

---

## OQ-BOOK-009 — Exact Reschedule Cutoff Options

| Field | Value |
|-------|-------|
| **ID** | OQ-BOOK-009 |
| **Question** | What discrete customer self-reschedule cutoff options are available within platform limits, and do reschedule cutoffs match cancellation cutoffs or use a separate policy matrix? |
| **Why it matters** | Governs the one self-reschedule rule and prevents last-minute capacity churn |
| **Affected systems** | booking module, policy snapshot, Customer App reschedule flow |
| **Blocking level** | High — blocks reschedule enforcement |
| **Decision owner** | Product Owner |
| **Information required** | Operations tolerance for late moves; alignment with OQ-BOOK-008 |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-BOOK-020, FR-BOOK-022 |
| **Related scenarios** | SCN-BOOK-017, SCN-BOOK-018 |

---

## OQ-BOOK-010 — Exact Cancellation Reason Taxonomy

| Field | Value |
|-------|-------|
| **ID** | OQ-BOOK-010 |
| **Question** | What mandatory and optional cancellation reason codes apply for customer-initiated and provider-initiated cancellations, and which reasons are required for audit, analytics, and support? |
| **Why it matters** | Enables consistent audit trails, operations reporting, and provider accountability without free-text-only records |
| **Affected systems** | booking module, Provider App, operations reporting, notifications boundary |
| **Blocking level** | High — blocks cancellation forms and audit schema |
| **Decision owner** | Product Owner + Operations lead |
| **Information required** | Support ticket taxonomy; finance dispute categories from Domain 11 boundary |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-BOOK-019, FR-BOOK-021 |
| **Related scenarios** | SCN-BOOK-015, SCN-BOOK-019, SCN-BOOK-020 |

---

## OQ-BOOK-011 — Exact Provider Cancellation Recovery Policy

| Field | Value |
|-------|-------|
| **ID** | OQ-BOOK-011 |
| **Question** | When a Provider Organisation cancels a confirmed booking, what recovery must the product offer the customer (alternative slots only, priority rebooking flag, waitlist suggestion, support escalation, or combinations), and within what time window? |
| **Why it matters** | Defines customer trust recovery after provider-initiated disruption |
| **Affected systems** | booking module, notifications boundary, Customer App, support operations |
| **Blocking level** | High — blocks provider cancellation completion UX |
| **Decision owner** | Product Owner |
| **Information required** | Operations support capacity; fairness policy; Domain 11 refund boundary alignment |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-BOOK-021, FR-BOOK-029 |
| **Related scenarios** | SCN-BOOK-019, SCN-BOOK-027 |

---

## OQ-BOOK-012 — Exact Refund and Booking-Credit Consequence Policy

| Field | Value |
|-------|-------|
| **ID** | OQ-BOOK-012 |
| **Question** | For each cancellation actor, timing relative to cutoff, and payment method (Pay at Venue, future Booking Credit), what refund, credit, or no-financial-action outcomes are permitted, and which decisions belong exclusively to Domain 11? |
| **Why it matters** | Prevents booking cancellation logic from assuming automatic refunds and defines handoff to Payments and Finance |
| **Affected systems** | booking module, Domain 11 payments boundary, Customer communications |
| **Blocking level** | High — blocks end-to-end cancellation product rules |
| **Decision owner** | Product Owner + Finance lead |
| **Information required** | Domain 11 policy draft; legal review; provider contract terms |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-BOOK-019, FR-BOOK-021, FR-BOOK-016 |
| **Related scenarios** | SCN-BOOK-015, SCN-BOOK-016, SCN-BOOK-019 |

---

## OQ-BOOK-013 — Exact No-Show Confirmation and Dispute Process

| Field | Value |
|-------|-------|
| **ID** | OQ-BOOK-013 |
| **Question** | What evidence, timing, dual-confirmation, and customer dispute steps are required before a Customer No-show or Provider No-show attendance state becomes final, and what support escalation path applies? |
| **Why it matters** | Prevents false no-show records that damage customer trust or provider operations analytics |
| **Affected systems** | attendance module, Provider App, support operations, audit log |
| **Blocking level** | High — blocks no-show marking workflow |
| **Decision owner** | Product Owner + Operations lead |
| **Information required** | Support playbook; category-specific arrival evidence norms |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-BOOK-023, FR-BOOK-024, FR-BOOK-025 |
| **Related scenarios** | SCN-BOOK-024, SCN-BOOK-025 |

---

## OQ-BOOK-014 — Exact Walk-In Customer Identification Requirements

| Field | Value |
|-------|-------|
| **ID** | OQ-BOOK-014 |
| **Question** | What customer identification is mandatory when an authorised provider role creates a Walk-in Appointment (anonymous guest, mobile number, existing account lookup, appointment recipient link), and what history or marketing consent applies? |
| **Why it matters** | Balances operational speed at reception with audit, payment tracking, and privacy requirements |
| **Affected systems** | Provider App walk-in flow, customers module, booking module |
| **Blocking level** | High — blocks walk-in creation UX |
| **Decision owner** | Product Owner + Legal |
| **Information required** | Privacy review; reception workflow interviews; Domain 07 recipient model |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-BOOK-026 |
| **Related scenarios** | SCN-BOOK-026 |

---

## OQ-BOOK-015 — Exact Schedule Conflict Resolution Actions

| Field | Value |
|-------|-------|
| **ID** | OQ-BOOK-015 |
| **Question** | What explicit resolution actions are available when a proposed schedule change, leave period, blocked time, or duration change conflicts with existing confirmed bookings (cancel with notice, offer reschedule, reject change, manual outreach only)? |
| **Why it matters** | Prevents silent invalidation of confirmed bookings and defines provider operations workflow |
| **Affected systems** | schedule module, booking module, Provider App, notifications boundary |
| **Blocking level** | `BLOCKER` for schedule-change UX |
| **Decision owner** | Product Owner + Operations lead |
| **Information required** | Operations escalation playbook; customer notification SLA |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-BOOK-027, FR-BOOK-028, FR-BOOK-029 |
| **Related scenarios** | SCN-BOOK-027, SCN-BOOK-028, SCN-BOOK-029 |

---

## OQ-BOOK-016 — Exact Temporary Hold Duration

| Field | Value |
|-------|-------|
| **ID** | OQ-BOOK-016 |
| **Question** | What is the maximum duration of a payment-related temporary slot hold for future web checkout, Booking Credit, deposit, or online payment flows, and may duration vary by payment method or service value? |
| **Why it matters** | Hold duration directly affects inventory lock time and customer completion pressure |
| **Affected systems** | slot-hold module, background worker, availability module |
| **Blocking level** | High — blocks future payment-pending flows; non-blocking for Pay at Venue V1 |
| **Decision owner** | Product Owner + Backend lead |
| **Information required** | Domain 11 payment flow timing; conversion funnel data from comparable products |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-BOOK-012, FR-BOOK-013 |
| **Related scenarios** | SCN-BOOK-012, SCN-BOOK-013, SCN-BOOK-014 |

---

## OQ-BOOK-017 — Exact Hold Visibility

| Field | Value |
|-------|-------|
| **ID** | OQ-BOOK-017 |
| **Question** | What hold state is visible to the customer (countdown timer, opaque “completing booking” state, none) and to authorised provider roles (blocked slot indicator, anonymised hold, none)? |
| **Why it matters** | Affects trust, support inquiries, and whether providers can distinguish holds from confirmed bookings |
| **Affected systems** | Customer App, Provider App, booking module |
| **Blocking level** | Medium — UX and support policy |
| **Decision owner** | Product Owner + Design lead |
| **Information required** | Support deflection goals; provider operational visibility requirements |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-BOOK-012, FR-BOOK-013 |
| **Related scenarios** | SCN-BOOK-012, SCN-BOOK-013 |

---

## OQ-BOOK-018 — Exact Any-Suitable Professional Assignment Ranking

| Field | Value |
|-------|-------|
| **ID** | OQ-BOOK-018 |
| **Question** | When the customer selects any suitable Professional, what ranking criteria determine assignment at confirmation (earliest availability, load balancing, random among eligible, provider-configured priority, historical customer relationship)? |
| **Why it matters** | Assignment must be auditable, fair, and deterministic enough for support investigation |
| **Affected systems** | booking module, availability module, audit log |
| **Blocking level** | `BLOCKER` for any-suitable booking confirmation |
| **Decision owner** | Product Owner |
| **Information required** | Provider fairness expectations; operations policy on staff allocation |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-BOOK-007, FR-BOOK-008 |
| **Related scenarios** | SCN-BOOK-002, SCN-BOOK-003 |

---

## OQ-BOOK-019 — Exact Waitlist Matching Priority

| Field | Value |
|-------|-------|
| **ID** | OQ-BOOK-019 |
| **Question** | What priority order selects the next eligible Waitlist Entry when a slot opens (FIFO by join time, preferred window match score, professional match, customer tier, branch load)? |
| **Why it matters** | Defines fairness and predictability of waitlist offers before product activation |
| **Affected systems** | waitlist module, notifications boundary |
| **Blocking level** | High — blocks waitlist activation |
| **Decision owner** | Product Owner |
| **Information required** | Operations fairness policy; customer expectation research |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-BOOK-034, FR-BOOK-035 |
| **Related scenarios** | SCN-BOOK-033, SCN-BOOK-034 |

---

## OQ-BOOK-020 — Exact Waitlist Offer Duration

| Field | Value |
|-------|-------|
| **ID** | OQ-BOOK-020 |
| **Question** | How long does a Waitlist Offer remain valid before expiring and releasing the slot to normal booking or the next eligible entry, and does duration vary by time-to-appointment? |
| **Why it matters** | Too short causes missed conversions; too long blocks inventory for other customers |
| **Affected systems** | waitlist module, background worker, availability module |
| **Blocking level** | High — blocks waitlist activation |
| **Decision owner** | Product Owner |
| **Information required** | Notification delivery timing; customer response behaviour benchmarks |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-BOOK-035, FR-BOOK-036 |
| **Related scenarios** | SCN-BOOK-034, SCN-BOOK-036 |

---

## OQ-BOOK-021 — Exact Waitlist Notification Channel and Consent

| Field | Value |
|-------|-------|
| **ID** | OQ-BOOK-021 |
| **Question** | Which notification channels deliver Waitlist Offers (push, SMS, email), what consent is required at waitlist join, and what retry or fallback applies on delivery failure? |
| **Why it matters** | Offer delivery failure causes lost conversions and customer complaints |
| **Affected systems** | waitlist module, notifications boundary, Customer App |
| **Blocking level** | High — blocks waitlist activation |
| **Decision owner** | Product Owner + Legal |
| **Information required** | Iran market channel availability; consent and privacy review |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-BOOK-034, FR-BOOK-035 |
| **Related scenarios** | SCN-BOOK-034, SCN-BOOK-035 |

---

## OQ-BOOK-022 — Exact Slot Availability Freshness Threshold

| Field | Value |
|-------|-------|
| **ID** | OQ-BOOK-022 |
| **Question** | What maximum age may indicative availability shown in Map, Search, and Provider Profile carry before the system must refresh, mark as stale, or force recheck at booking entry? |
| **Why it matters** | Aligns Domain 08 discovery surfaces with Domain 10 confirmation authority and reduces stale-slot customer disappointment |
| **Affected systems** | discovery module, availability module, Customer App |
| **Blocking level** | High — blocks discovery-to-booking consistency policy |
| **Decision owner** | Product Owner + Backend lead |
| **Information required** | Performance budget for refresh; booking conflict rate targets |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-BOOK-001, FR-BOOK-002 |
| **Related scenarios** | SCN-BOOK-009, SCN-BOOK-010 |

---

## OQ-BOOK-023 — Exact Service Capacity Rules

| Field | Value |
|-------|-------|
| **ID** | OQ-BOOK-023 |
| **Question** | Beyond one professional per V1 booking, what per-service or per-offering capacity constraints apply (room occupancy, equipment exclusivity, sterilisation cycle gaps), and which rules are enforced at availability calculation versus confirmation only? |
| **Why it matters** | Some services require shared resources not modelled by professional schedule alone |
| **Affected systems** | availability module, Domain 09 service configuration, booking validation |
| **Blocking level** | Medium for V1 default; High for categories with equipment constraints |
| **Decision owner** | Product Owner + Operations lead |
| **Information required** | Category operations interviews; launch service template list from Domain 09 |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-BOOK-001, FR-BOOK-004, FR-BOOK-005 |
| **Related scenarios** | SCN-BOOK-004, SCN-BOOK-008 |

---

## OQ-BOOK-024 — Exact Blocked-Time Categories

| Field | Value |
|-------|-------|
| **ID** | OQ-BOOK-024 |
| **Question** | What blocked-time categories may authorised provider roles create (personal break, training, equipment maintenance, branch event, other), which categories reduce bookable availability, and which require manager approval? |
| **Why it matters** | Standardises schedule exceptions and audit interpretation across branches |
| **Affected systems** | schedule module, availability module, Provider App |
| **Blocking level** | High — blocks blocked-time creation UX |
| **Decision owner** | Product Owner + Operations lead |
| **Information required** | Provider operations taxonomy; reporting needs |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-BOOK-027, FR-BOOK-028 |
| **Related scenarios** | SCN-BOOK-027, SCN-BOOK-028 |

---

## OQ-BOOK-025 — Exact Review Eligibility Timing After Completion

| Field | Value |
|-------|-------|
| **ID** | OQ-BOOK-025 |
| **Question** | When does a completed appointment become eligible for customer review (immediately at Completed, after payment confirmed for Pay at Venue, after cooling-off period, never for walk-in without linked account)? |
| **Why it matters** | Defines handoff boundary to future Reviews domain without coupling attendance to review state |
| **Affected systems** | attendance module, future reviews module, Customer App |
| **Blocking level** | Non-blocking for V1 booking core; blocking for reviews feature |
| **Decision owner** | Product Owner |
| **Information required** | Reviews domain policy; fraud and retaliation mitigation |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-BOOK-025 |
| **Related scenarios** | SCN-BOOK-023, SCN-BOOK-026, SCN-BOOK-038 |

---

## OQ-BOOK-026 — Exact Time-Zone Support Expansion Policy

| Field | Value |
|-------|-------|
| **ID** | OQ-BOOK-026 |
| **Question** | Beyond Asia/Tehran for Iran launch, when and how may branches use additional IANA time zones, and what migration rules apply to existing bookings if a branch time zone changes? |
| **Why it matters** | Governs international expansion and border-region branches without corrupting UTC storage or policy cutoff calculations |
| **Affected systems** | branches module, availability module, booking module, reminder boundary |
| **Blocking level** | Non-blocking for Iran launch; `BLOCKER` for multi-time-zone expansion |
| **Decision owner** | Product Owner + Backend lead |
| **Information required** | Expansion market list; daylight-saving behaviour per zone |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-BOOK-032, FR-BOOK-033 |
| **Related scenarios** | SCN-BOOK-030, SCN-BOOK-031, SCN-BOOK-032 |
