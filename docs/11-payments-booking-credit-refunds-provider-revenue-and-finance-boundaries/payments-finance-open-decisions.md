# Payments and Finance Open Decisions

**Status:** `OPEN_DECISION` (register)  
**Domain:** `11-payments-booking-credit-refunds-provider-revenue-and-finance-boundaries`  
**Related:** [Open Questions — Technical](../00-governance/open-questions.md) | [Domain 10 — Booking](../10-availability-booking-scheduling-cancellation-and-waitlist-model/booking-open-decisions.md)

Unresolved product and operational finance decisions requiring owner approval before implementation. Do not resolve without approval.

---

## OQ-PAY-001 — Approved Payment Gateway Provider Selection

| Field | Value |
|-------|-------|
| **ID** | OQ-PAY-001 |
| **Question** | Which external payment gateway provider(s) will be approved for Booking Credit purchase, future direct online payment, deposit collection and gateway-mediated refunds, and what selection criteria (market coverage, settlement currency, callback verification model, refund API, PCI scope, contract terms, outage SLA) must be satisfied before integration begins? |
| **Why it matters** | Blocks payment adapter design, Booking Credit activation gate, web checkout implementation and all platform-collected money flows |
| **Affected systems** | payment module, Booking Credit ledger, web checkout boundary, Operations Console refund review, Domain 05 adapter policy |
| **Blocking level** | `BLOCKER` for Booking Credit activation and any platform-collected payment capability |
| **Decision owner** | Product Owner + Finance lead + Backend lead |
| **Information required** | Shortlisted provider comparison; legal review outcome (OQ-PAY-003); settlement and refund capability matrix; Iran-market operational constraints |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PAY-010, FR-PAY-027 |
| **Related scenarios** | SCN-PAY-012, SCN-PAY-013, SCN-PAY-028 |

---

## OQ-PAY-002 — Web Checkout Flow Ownership

| Field | Value |
|-------|-------|
| **ID** | OQ-PAY-002 |
| **Question** | Who owns the customer-facing web checkout experience for Booking Credit purchase and future direct online payment (platform-hosted page, provider-hosted redirect, hybrid), what authentication is required before purchase, how return and failure URLs are handled, how checkout session identity is bound to the Customer Account and pending ledger action, and what activation criteria must be met before direct payment at booking is enabled beyond Pay at Venue? |
| **Why it matters** | Defines security boundary, UX responsibility, Credit Purchase verification and Credit Reservation linkage during payment-pending booking |
| **Affected systems** | Customer web checkout, payment module, identity module, Booking Credit ledger, Customer App deep-link return handling |
| **Blocking level** | `BLOCKER` for Booking Credit purchase and Credit Reservation during payment-pending booking |
| **Decision owner** | Product Owner + Backend lead |
| **Information required** | Approved gateway capabilities (OQ-PAY-001); mobile app handoff pattern; fraud and session-binding requirements |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PAY-010, FR-PAY-016, FR-PAY-018 |
| **Related scenarios** | SCN-PAY-013, SCN-PAY-016, SCN-PAY-017 |

---

## OQ-PAY-003 — Booking Credit and Payment Flow Legal Review

| Field | Value |
|-------|-------|
| **ID** | OQ-PAY-003 |
| **Question** | What legal and policy review must be completed before Booking Credit, web payment collection, deposits, settlement, refunds and customer financial communications may go live, including stored-value classification, consumer terms enforceability, dispute obligations, data retention and regulatory constraints applicable to the launch market? |
| **Why it matters** | Booking Credit activation gate requires approved legal review; premature launch risks regulatory exposure and invalid customer terms |
| **Affected systems** | Booking Credit activation gate, web checkout, refund policy engine, customer terms publication, Operations dispute handling |
| **Blocking level** | `BLOCKER` for Booking Credit activation and platform-collected payment activation |
| **Decision owner** | Legal counsel + Product Owner + Finance lead |
| **Information required** | Draft product flows; proposed customer terms (OQ-PAY-004); tax and invoice position (OQ-PAY-022, OQ-PAY-023); external counsel opinion |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PAY-010 |
| **Related scenarios** | SCN-PAY-012, SCN-PAY-028 |

---

## OQ-PAY-004 — Booking Credit Customer Terms and Conditions

| Field | Value |
|-------|-------|
| **ID** | OQ-PAY-004 |
| **Question** | What published customer terms govern Booking Credit purchase and use, including non-transferability, non-withdrawability, eligible booking flows, purchase limits (OQ-PAY-005), refund rules (OQ-PAY-006), expiry rules (OQ-PAY-007), dispute handling and limitation of platform liability for provider-collected Pay at Venue funds? |
| **Why it matters** | Required activation-gate criterion; terms must be explicit before customers can purchase or apply credit |
| **Affected systems** | Customer App, web checkout, Booking Credit ledger, customer notification templates, Operations Console |
| **Blocking level** | `BLOCKER` for Booking Credit activation |
| **Decision owner** | Product Owner + Legal counsel |
| **Information required** | Legal review outcome (OQ-PAY-003); final refund, expiry and purchase-limit decisions |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PAY-010, FR-PAY-011 |
| **Related scenarios** | SCN-PAY-012, SCN-PAY-013 |

---

## OQ-PAY-005 — Booking Credit Purchase Limits

| Field | Value |
|-------|-------|
| **ID** | OQ-PAY-005 |
| **Question** | What minimum and maximum amounts may a Customer purchase as Booking Credit per transaction, per day and per Account, and are different limits applied by Account verification status, payment method or fraud-risk tier? |
| **Why it matters** | Controls fraud exposure, stored-value concentration and operational review load; affects ledger event validation |
| **Affected systems** | Booking Credit ledger, web checkout, payment module, Operations fraud monitoring |
| **Blocking level** | High — blocks Credit Purchase validation rules |
| **Decision owner** | Product Owner + Finance lead |
| **Information required** | Expected ticket-size distribution; gateway limits; legal review on stored-value caps (OQ-PAY-003) |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PAY-011, FR-PAY-012 |
| **Related scenarios** | SCN-PAY-013, SCN-PAY-014 |

---

## OQ-PAY-006 — Booking Credit Refund Policy

| Field | Value |
|-------|-------|
| **ID** | OQ-PAY-006 |
| **Question** | Under what conditions may purchased Booking Credit be refunded to the original payment source versus denied, partially refunded or handled only through Credit Release on failed bookings, including cooling-off period, unused-credit refund, account-closure refund and interaction with booking cancellation policy snapshots from Domain 10? |
| **Why it matters** | Governs Credit Refund ledger events, Operations review workload and customer trust; required activation-gate criterion |
| **Affected systems** | Booking Credit ledger, refund review in Operations Console, web checkout refund API, customer notifications |
| **Blocking level** | `BLOCKER` for Booking Credit activation |
| **Decision owner** | Product Owner + Finance lead + Legal counsel |
| **Information required** | Legal review (OQ-PAY-003); cancellation policy interaction; gateway refund capabilities (OQ-PAY-001) |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PAY-019, FR-PAY-021 |
| **Related scenarios** | SCN-PAY-021, SCN-PAY-022, SCN-PAY-024 |

---

## OQ-PAY-007 — Booking Credit Expiry Policy

| Field | Value |
|-------|-------|
| **ID** | OQ-PAY-007 |
| **Question** | Will purchased Booking Credit expire after a defined period of inactivity or fixed calendar term, what customer notice is required before expiry, and if expiry is enabled what ledger event rules apply to remaining balance (Credit Expiry event) versus permanent non-expiring credit? |
| **Why it matters** | Determines whether Credit Expiry ledger events are implemented, customer balance expectations and breakage accounting treatment |
| **Affected systems** | Booking Credit ledger, customer notifications, Operations Console, finance reporting |
| **Blocking level** | High — blocks expiry worker and terms publication if expiry is enabled |
| **Decision owner** | Product Owner + Finance lead + Legal counsel |
| **Information required** | Legal review on expiry enforceability (OQ-PAY-003); accounting treatment (OQ-PAY-022); customer terms draft (OQ-PAY-004) |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PAY-011, FR-PAY-012 |
| **Related scenarios** | SCN-PAY-014, SCN-PAY-030 |

---

## OQ-PAY-008 — Credit Adjustment Approval and Payment Dispute Resolution Process

| Field | Value |
|-------|-------|
| **ID** | OQ-PAY-008 |
| **Question** | What approval workflow, monetary thresholds, mandatory reason codes and reviewer roles govern Operations-initiated Booking Credit Adjustment ledger events; and for Pay at Venue payment disputes, what evidence each party may submit, which Operations or Support roles resolve cases, what outcomes are permitted (record stands, record amended with audit, obligation waived, escalated), and what resolution SLAs apply without silently overwriting provider declarations? |
| **Why it matters** | Prevents unaudited balance changes; defines SM-PAY-011 Financial Adjustment and SM-PAY-012 Payment Dispute lifecycles; required activation-gate operational dispute criterion |
| **Affected systems** | Booking Credit ledger, payment dispute module, Operations Console, Customer App, Provider App, audit log |
| **Blocking level** | `BLOCKER` for Booking Credit activation and Pay at Venue dispute operations |
| **Decision owner** | Product Owner + Finance Operations lead + Operations lead |
| **Information required** | Operations staffing model; dispute window (OQ-PAY-025); escalation policy (OQ-PAY-027); dual-approval thresholds (OQ-PAY-028) |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PAY-007, FR-PAY-008, FR-PAY-015, FR-PAY-025 |
| **Related scenarios** | SCN-PAY-007, SCN-PAY-008, SCN-PAY-020, SCN-PAY-024 |

---

## OQ-PAY-009 — Pay at Venue Payment Correction Authority

| Field | Value |
|-------|-------|
| **ID** | OQ-PAY-009 |
| **Question** | Which Provider-side roles may record, amend or void Pay at Venue payment records after initial entry, which Operations roles may correct provider records, what mandatory reason and audit fields apply, and is Professional payment-recording permission enabled per organisation? |
| **Why it matters** | Defines authorised actors for payment record changes without silent overwrite; affects Customer Payment Obligation accuracy and dispute evidence |
| **Affected systems** | Provider App, payment record module, Operations Console, audit log, Domain 07 role model |
| **Blocking level** | High — blocks Provider App payment correction UX and permission matrix |
| **Decision owner** | Product Owner + Operations lead |
| **Information required** | Domain 07 role defaults; dispute resolution process (OQ-PAY-025); fraud and collusion mitigation |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PAY-004, FR-PAY-005, FR-PAY-008 |
| **Related scenarios** | SCN-PAY-002, SCN-PAY-003, SCN-PAY-007, SCN-PAY-008 |

---

## OQ-PAY-010 — Pay at Venue Recording Timing

| Field | Value |
|-------|-------|
| **ID** | OQ-PAY-010 |
| **Question** | When may an authorised Provider-side role record Pay at Venue payment as received relative to appointment start, attendance check-in, attendance completion and booking cancellation, and are partial payments or amended amounts allowed within one booking? |
| **Why it matters** | Prevents premature or post-cancellation payment records that distort operational reporting and customer dispute evidence |
| **Affected systems** | Provider App, payment record module, attendance module (Domain 10), Provider finance summaries |
| **Blocking level** | High — blocks Pay at Venue recording validation rules |
| **Decision owner** | Product Owner + Operations lead |
| **Information required** | Provider operational workflows; partial-payment business need; attendance state rules from Domain 10 |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PAY-004, FR-PAY-006 |
| **Related scenarios** | SCN-PAY-002, SCN-PAY-003, SCN-PAY-009 |

---

## OQ-PAY-011 — Provider Cancellation Customer Recovery Rules

| Field | Value |
|-------|-------|
| **ID** | OQ-PAY-011 |
| **Question** | When a Provider Organisation or branch cancels a confirmed booking, what customer recovery paths apply for Pay at Venue obligations, future platform-collected funds and Booking Credit debits, including goodwill credit, rebooking assistance, fee waiver and eligibility for Credit Refund or gateway refund? |
| **Why it matters** | Provider-initiated cancellation does not automatically imply refund; recovery rules affect customer trust, Operations workload and provider accountability |
| **Affected systems** | cancellation module (Domain 10), refund review, Booking Credit ledger, customer notifications, Provider App |
| **Blocking level** | High — blocks provider-cancel refund and recovery automation |
| **Decision owner** | Product Owner + Operations lead + Finance lead |
| **Information required** | Cancellation policy snapshots (Domain 10); credit refund policy (OQ-PAY-006); refund timing and destination (OQ-PAY-019, OQ-PAY-020) |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PAY-020, FR-PAY-021 |
| **Related scenarios** | SCN-PAY-023, SCN-PAY-024 |

---

## OQ-PAY-012 — Pay at Venue Customer Confirmation Window

| Field | Value |
|-------|-------|
| **ID** | OQ-PAY-012 |
| **Question** | After a Provider records Pay at Venue payment received, how long may the Customer optionally confirm the record before the system treats non-response as neutral, and what customer communications are sent when the window opens and closes? |
| **Why it matters** | Customer confirmation is not required for record completion but optional affirmation timing affects dispute evidence and support triage |
| **Affected systems** | Customer App notifications, payment record module, SM-PAY-001 Pay at Venue lifecycle |
| **Blocking level** | Medium — blocks confirmation UX and notification scheduling |
| **Decision owner** | Product Owner |
| **Information required** | Customer notification cadence from Domain 12; dispute window definition (OQ-PAY-025) |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PAY-006, FR-PAY-007 |
| **Related scenarios** | SCN-PAY-005, SCN-PAY-006 |

---

## OQ-PAY-013 — Provider Commercial Agreement Model

| Field | Value |
|-------|-------|
| **ID** | OQ-PAY-013 |
| **Question** | How are commercial plans defined per Provider Organisation (standard, promotional, enterprise), what fee and settlement rules attach to each plan, how are plan versions snapshotted onto bookings with platform-collected funds, and what happens on plan change mid-contract? |
| **Why it matters** | Platform Fee and Provider Settlement depend on explicit commercial rules; blocks future settlement automation and multi-plan fee engine |
| **Affected systems** | provider commercial module, platform fee engine, settlement module, Operations Console, Provider finance summaries |
| **Blocking level** | High — blocks platform-collected settlement and fee automation |
| **Decision owner** | Product Owner + Finance lead + Commercial lead |
| **Information required** | Launch pricing strategy; fee model decisions (OQ-PAY-014, OQ-PAY-015); legal contract templates |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PAY-002, FR-PAY-003 |
| **Related scenarios** | SCN-PAY-027, SCN-PAY-028 |

---

## OQ-PAY-014 — Platform Fee Model Structure

| Field | Value |
|-------|-------|
| **ID** | OQ-PAY-014 |
| **Question** | What structural fee models are supported for platform-collected flows (percentage of Service Value, fixed per booking, tiered by category, hybrid commission plus subscription), how are add-ons and discounts reflected in the fee base, and how are fee rules versioned and historically preserved per booking? |
| **Why it matters** | Fee calculation must be explicit and auditable; blocks settlement payable computation and provider finance summaries |
| **Affected systems** | platform fee engine, booking financial snapshot, settlement module, Provider App fee summary |
| **Blocking level** | High — blocks fee snapshot on platform-collected bookings |
| **Decision owner** | Product Owner + Finance lead |
| **Information required** | Commercial agreement model (OQ-PAY-013); competitor benchmarks; accounting treatment (OQ-PAY-022) |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PAY-002, FR-PAY-003 |
| **Related scenarios** | SCN-PAY-010, SCN-PAY-027 |

---

## OQ-PAY-015 — Platform Fee Percentage or Subscription Model

| Field | Value |
|-------|-------|
| **ID** | OQ-PAY-015 |
| **Question** | What are the concrete fee rates, fixed amounts or subscription fees per commercial plan, including introductory promotions, category-specific overrides, minimum fee floors, maximum fee caps and whether Pay at Venue bookings ever incur a platform fee outside platform-collected flows? |
| **Why it matters** | Converts fee structure into billable numbers; misconfiguration directly affects provider trust and revenue recognition |
| **Affected systems** | platform fee engine, commercial plan configuration, Provider finance summaries, Operations fee review |
| **Blocking level** | High — blocks commercial launch for platform-collected payment |
| **Decision owner** | Product Owner + Finance lead + Commercial lead |
| **Information required** | Fee model structure (OQ-PAY-014); provider contract terms; finance approval |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PAY-002, FR-PAY-003 |
| **Related scenarios** | SCN-PAY-010, SCN-PAY-027 |

---

## OQ-PAY-016 — Provider Settlement Frequency

| Field | Value |
|-------|-------|
| **ID** | OQ-PAY-016 |
| **Question** | How often are Provider Settlement batches created and released for platform-collected funds (daily, weekly, bi-weekly, monthly, on-demand), what cut-off timezone and business-day rules apply, and how are held or disputed amounts excluded from a batch? |
| **Why it matters** | Defines provider cash-flow expectations and Operations settlement calendar; blocks payout automation |
| **Affected systems** | settlement module, Operations Console, Provider payout visibility, notification templates |
| **Blocking level** | High — blocks automated settlement for platform-collected funds |
| **Decision owner** | Finance lead + Product Owner |
| **Information required** | Payout provider capabilities (OQ-PAY-017); eligibility rules (OQ-PAY-018); commercial agreements (OQ-PAY-013) |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PAY-003, FR-PAY-009 |
| **Related scenarios** | SCN-PAY-027 |

---

## OQ-PAY-017 — Provider Payout Method

| Field | Value |
|-------|-------|
| **ID** | OQ-PAY-017 |
| **Question** | Which payout rails are supported for Provider Settlement (bank transfer, approved third-party payout provider, manual finance transfer), what provider onboarding data is required, and how are failed or reversed payouts retried and auditable? |
| **Why it matters** | Settlement execution depends on payout infrastructure; blocks CAP-PAY-005 Provider Settlement Automation |
| **Affected systems** | settlement module, payout adapter, Provider finance onboarding, Operations Console |
| **Blocking level** | `BLOCKER` for automated provider payout |
| **Decision owner** | Finance lead + Backend lead |
| **Information required** | Approved payout provider shortlist; banking and KYC requirements; legal review (OQ-PAY-003) |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PAY-003 |
| **Related scenarios** | SCN-PAY-027 |

---

## OQ-PAY-018 — Provider Payout Eligibility Rules

| Field | Value |
|-------|-------|
| **ID** | OQ-PAY-018 |
| **Question** | What conditions must be satisfied before a booking or aggregated balance becomes settlement-eligible (attendance completed, refund window elapsed, no open payment dispute, minimum payable threshold, provider account in good standing), and how are chargebacks or clawbacks handled? |
| **Why it matters** | Prevents settlement of contested or incomplete bookings; defines SM-PAY-009 Provider Settlement Eligibility lifecycle |
| **Affected systems** | settlement module, attendance module (Domain 10), dispute module, Operations Console |
| **Blocking level** | High — blocks eligibility engine for platform-collected funds |
| **Decision owner** | Finance lead + Product Owner |
| **Information required** | Refund timing (OQ-PAY-019); dispute resolution rules (OQ-PAY-025); attendance completion rules (Domain 10) |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PAY-003, FR-PAY-009 |
| **Related scenarios** | SCN-PAY-009, SCN-PAY-027 |

---

## OQ-PAY-019 — Refund Processing Timing

| Field | Value |
|-------|-------|
| **ID** | OQ-PAY-019 |
| **Question** | What service-level targets govern refund execution after approval for gateway refunds and Credit Refund ledger events (immediate, within 24 hours, within N business days), and do timing rules differ by payment source, cancellation reason or Operations manual review? |
| **Why it matters** | Sets customer expectations and Operations workload; affects settlement eligibility and hold periods |
| **Affected systems** | refund module, Booking Credit ledger, gateway refund API, customer notifications, Operations Console |
| **Blocking level** | High — blocks refund automation and customer communications |
| **Decision owner** | Product Owner + Finance Operations lead |
| **Information required** | Gateway refund SLA (OQ-PAY-001); credit refund policy (OQ-PAY-006); settlement eligibility (OQ-PAY-018) |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PAY-019, FR-PAY-021 |
| **Related scenarios** | SCN-PAY-022, SCN-PAY-023, SCN-PAY-024 |

---

## OQ-PAY-020 — Refund Destination Rules

| Field | Value |
|-------|-------|
| **ID** | OQ-PAY-020 |
| **Question** | For each payment source, what refund destination is permitted (original payment instrument, Booking Credit balance, manual Operations-approved exception), when is partial refund to source combined with credit remainder allowed, and what evidence is required for exception destinations? |
| **Why it matters** | Wrong destination creates customer harm, reconciliation errors and regulatory exposure |
| **Affected systems** | refund module, Booking Credit ledger, gateway refund API, Operations Console, audit log |
| **Blocking level** | High — blocks refund execution logic |
| **Decision owner** | Finance lead + Product Owner + Legal counsel |
| **Information required** | Gateway capabilities (OQ-PAY-001); credit refund policy (OQ-PAY-006); legal review (OQ-PAY-003) |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PAY-019, FR-PAY-021 |
| **Related scenarios** | SCN-PAY-022, SCN-PAY-024 |

---

## OQ-PAY-021 — Deposit Policy for Future Partial Upfront Payment

| Field | Value |
|-------|-------|
| **ID** | OQ-PAY-021 |
| **Question** | Will deposits be offered for eligible services, what percentage or fixed amount rules apply, are deposits mandatory or optional per offering, how do deposits interact with slot holds and cancellation policy snapshots, and what refund rules apply on customer cancel versus provider cancel? |
| **Why it matters** | Deposit capability is future phase; policy must be defined before CAP-PAY-002 activation |
| **Affected systems** | payment module, booking module (Domain 10), refund policy engine, slot-hold module |
| **Blocking level** | `BLOCKER` for deposit feature activation |
| **Decision owner** | Product Owner + Finance lead + Legal counsel |
| **Information required** | Service category deposit norms; legal review (OQ-PAY-003); refund timing and destination (OQ-PAY-019, OQ-PAY-020) |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PAY-027 |
| **Related scenarios** | SCN-PAY-028 |

---

## OQ-PAY-022 — Tax Treatment and Official Invoice Policy

| Field | Value |
|-------|-------|
| **ID** | OQ-PAY-022 |
| **Question** | What tax treatment applies to platform-collected payments, platform fees and provider settlements in the launch market; who is responsible for tax calculation and remittance; whether the platform will issue official tax invoices or receipts to customers or providers; what numbering, seller-of-record and archival rules apply; and what system boundaries must avoid unsupported tax or invoice claims in product copy or provider reports? |
| **Why it matters** | Required activation-gate accounting criterion; defines future CAP-PAY-009 Tax and Invoice Integration scope; incorrect handling creates legal and finance liability |
| **Affected systems** | finance reporting, invoice integration boundary, Provider App summaries, Operations Console, booking financial snapshots |
| **Blocking level** | `BLOCKER` for Booking Credit activation, platform-collected settlement and any official invoice feature |
| **Decision owner** | Finance lead + Legal counsel |
| **Information required** | External tax advisor opinion; legal review (OQ-PAY-003); commercial agreement model (OQ-PAY-013); retention rules (OQ-PAY-023) |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PAY-010, FR-PAY-026 |
| **Related scenarios** | SCN-PAY-025, SCN-PAY-028 |

---

## OQ-PAY-023 — Financial Record Retention Period

| Field | Value |
|-------|-------|
| **ID** | OQ-PAY-023 |
| **Question** | How long must immutable financial ledger events, payment records, dispute cases, fee rule snapshots, settlement batches and Operations audit logs be retained online and in archive, and what legal hold or erasure exceptions apply for customer data-subject requests? |
| **Why it matters** | Required Booking Credit activation-gate criterion; under-retention destroys audit evidence; over-retention may conflict with privacy policy |
| **Affected systems** | Booking Credit ledger, audit log, dispute records, settlement archive, data lifecycle jobs |
| **Blocking level** | `BLOCKER` for Booking Credit activation and finance audit readiness |
| **Decision owner** | Finance lead + Legal counsel + Backend lead |
| **Information required** | Legal retention requirements (OQ-PAY-003); privacy policy from Domain 03; operations incident needs (OQ-PAY-027) |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PAY-011, FR-PAY-031 |
| **Related scenarios** | SCN-PAY-030 |

---

## OQ-PAY-024 — Internal Finance Role Permissions

| Field | Value |
|-------|-------|
| **ID** | OQ-PAY-024 |
| **Question** | What exact permissions distinguish Support, Finance Operations and Platform Admin roles for payment dispute review, Credit Adjustment approval, refund approval, settlement review, raw payment data access and finance export, and which actions remain forbidden for each role? |
| **Why it matters** | Finance-sensitive actions must remain separated from ordinary Support; blocks Operations Console permission matrix |
| **Affected systems** | Operations Console, internal role model, audit log, Domain 07 platform roles |
| **Blocking level** | High — blocks Operations finance console authorisation |
| **Decision owner** | Finance Operations lead + Product Owner |
| **Information required** | Support versus Finance separation policy; adjustment approval rules (OQ-PAY-008); dual-approval thresholds (OQ-PAY-028) |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PAY-025 |
| **Related scenarios** | SCN-PAY-008, SCN-PAY-020, SCN-PAY-024 |

---

## OQ-PAY-025 — Pay at Venue Customer Dispute Window

| Field | Value |
|-------|-------|
| **ID** | OQ-PAY-025 |
| **Question** | How long after a Provider records Pay at Venue payment received may a Customer open a dispute, does the window differ when the Customer optionally confirmed the record, and what system state applies when the window expires without dispute? |
| **Why it matters** | Defines when provider payment records become operationally final for triage; pairs with confirmation window (OQ-PAY-012) and resolution process (OQ-PAY-008) |
| **Affected systems** | payment record module, Customer App, SM-PAY-001 Pay at Venue lifecycle, customer notifications |
| **Blocking level** | High — blocks dispute eligibility validation |
| **Decision owner** | Product Owner + Operations lead |
| **Information required** | Customer confirmation window (OQ-PAY-012); dispute resolution process (OQ-PAY-008); notification cadence from Domain 12 |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PAY-007, FR-PAY-008 |
| **Related scenarios** | SCN-PAY-007, SCN-PAY-008 |

---

## OQ-PAY-026 — External Installment Provider Selection

| Field | Value |
|-------|-------|
| **ID** | OQ-PAY-026 |
| **Question** | Which external financial provider(s) may supply installment payment for eligible bookings, what contract model confirms the platform is not the lender or collector, what approved result payloads the adapter may accept, and what customer disclosures are required at checkout? |
| **Why it matters** | Installments must remain external per CAP-PAY-008; wrong provider or integration scope could create an internal debt product |
| **Affected systems** | installment adapter (Domain 05), payment module, web checkout, legal disclosures |
| **Blocking level** | `BLOCKER` for installment feature activation |
| **Decision owner** | Product Owner + Finance lead + Legal counsel |
| **Information required** | Legal review on lending boundaries (OQ-PAY-003); gateway relationship (OQ-PAY-001); provider due diligence |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PAY-027, FR-PAY-032 |
| **Related scenarios** | SCN-PAY-029 |

---

## OQ-PAY-027 — Financial Incident Escalation Policy

| Field | Value |
|-------|-------|
| **ID** | OQ-PAY-027 |
| **Question** | What events constitute a financial incident requiring escalation (gateway outage, mass callback failure, suspected fraud, settlement batch error, audit log gap, production financial data exposure in non-production environments), what severity levels apply, who is notified at each level, and what response SLAs apply? |
| **Why it matters** | Defines on-call response for finance incidents referenced by operations-finance-controls |
| **Affected systems** | Operations Console, incident response, payment module, settlement module, audit log |
| **Blocking level** | High — blocks finance incident runbooks |
| **Decision owner** | Finance Operations lead + Product Owner + Platform Operations lead |
| **Information required** | Role permissions (OQ-PAY-024); gateway SLA (OQ-PAY-001); historical incident examples |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PAY-025 |
| **Related scenarios** | SCN-PAY-024, SCN-PAY-030 |

---

## OQ-PAY-028 — Dual Approval Requirements for High-Value Adjustments

| Field | Value |
|-------|-------|
| **ID** | OQ-PAY-028 |
| **Question** | Above what monetary threshold and for which action types (Credit Adjustment, refund approval, settlement override, fee exception) must two distinct authorised Operations Finance actors approve before execution, and how are approver conflicts, delegations and after-hours emergencies handled? |
| **Why it matters** | Dual-control reduces fraud and operational error on high-value finance actions referenced by operations-finance-controls and SM-PAY-011 |
| **Affected systems** | Operations Console, Booking Credit adjustment workflow, refund approval, settlement override, audit log |
| **Blocking level** | High — blocks high-value finance control configuration |
| **Decision owner** | Finance Operations lead + Product Owner |
| **Information required** | Adjustment approval policy (OQ-PAY-008); role permissions (OQ-PAY-024); incident escalation policy (OQ-PAY-027) |
| **Status** | `OPEN_DECISION` |
| **Related requirements** | FR-PAY-015, FR-PAY-025 |
| **Related scenarios** | SCN-PAY-020, SCN-PAY-024 |

---
