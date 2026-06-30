# Payments and Finance Risk Register

**Status:** `RISK` (living register)  
**Domain:** `11-payments-booking-credit-refunds-provider-revenue-and-finance-boundaries`  
**ID Prefix:** `RISK-PAY-NNN`  
**Related:** [Technical Risk Register](../06-technical-risks-and-readiness/technical-risk-register.md)

---

## RISK-PAY-001 — Booking Credit Treated as Unregulated General Wallet

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PAY-001 |
| **Title** | Booking Credit treated as unregulated general wallet |
| **Description** | Booking Credit is implemented or marketed with transfer, withdrawal, peer-to-peer send or off-platform spend behaviours, creating stored-value regulatory exposure and customer expectation mismatch. |
| **Severity** | critical |
| **Likelihood** | low |
| **Affected systems** | Booking Credit ledger, Customer App, web checkout, customer terms, Operations Console |
| **Prevention direction** | Enforce non-transferable, non-withdrawable ledger model — FR-PAY-011, FR-PAY-012, FR-PAY-013; activation gate — FR-PAY-010 |
| **Detection direction** | Ledger event type audit for forbidden transfer or withdrawal patterns; terms compliance review before activation |
| **Owner** | Product Owner + Finance lead |
| **Status** | `RISK` |
| **Related requirements** | FR-PAY-010, FR-PAY-011, FR-PAY-012, FR-PAY-013 |
| **Related scenarios** | SCN-PAY-012, SCN-PAY-019 |
| **Related open decisions** | OQ-PAY-003, OQ-PAY-004 |

---

## RISK-PAY-002 — Mutable Credit Balance Without Immutable Ledger

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PAY-002 |
| **Title** | Mutable credit balance without immutable ledger |
| **Description** | Customer Booking Credit balance is stored as a directly editable field without append-only ledger events, making balance changes untraceable and unreconcilable. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | Booking Credit ledger, payment module, Operations Console |
| **Prevention direction** | Derived balance from immutable events only — FR-PAY-011, FR-PAY-012; prohibit manual balance field edits |
| **Detection direction** | Reconciliation job comparing derived balance to stored field; absence of ledger event for balance change |
| **Owner** | Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-PAY-011, FR-PAY-012 |
| **Related scenarios** | SCN-PAY-014, SCN-PAY-020 |
| **Related open decisions** | OQ-PAY-023 |

---

## RISK-PAY-003 — Unaudited Operations Credit Adjustment

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PAY-003 |
| **Title** | Unaudited Operations credit adjustment |
| **Description** | An Operations user changes Customer Booking Credit through an Adjustment ledger event without mandatory reason, authorisation, before-and-after context or approval workflow. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | Booking Credit ledger, Operations Console, audit log |
| **Prevention direction** | Controlled adjustment process — FR-PAY-015; dual approval for high values — OQ-PAY-028 |
| **Detection direction** | Audit log review for Adjustment events missing reason or approver; SM-PAY-011 state violations |
| **Owner** | Finance Operations lead |
| **Status** | `RISK` |
| **Related requirements** | FR-PAY-015, FR-PAY-025 |
| **Related scenarios** | SCN-PAY-020 |
| **Related open decisions** | OQ-PAY-008, OQ-PAY-028 |

---

## RISK-PAY-004 — Provider Improperly Alters Customer Payment Status

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PAY-004 |
| **Title** | Provider improperly alters customer payment status |
| **Description** | A Provider-side role records, amends or voids Pay at Venue payment outside authorised roles, scope or timing rules, creating false collection status or customer harm. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Provider App, payment record module, Domain 07 role model |
| **Prevention direction** | Restricted recording authority — FR-PAY-004, FR-PAY-005; correction authority rules — OQ-PAY-009 |
| **Detection direction** | Audit review of payment record changes by role; anomaly detection on post-cancellation edits |
| **Owner** | Product Owner + Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-PAY-004, FR-PAY-005, FR-PAY-008 |
| **Related scenarios** | SCN-PAY-002, SCN-PAY-003 |
| **Related open decisions** | OQ-PAY-009, OQ-PAY-010 |

---

## RISK-PAY-005 — Customer Payment Dispute Ignored or Silently Overwritten

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PAY-005 |
| **Title** | Customer payment dispute ignored or silently overwritten |
| **Description** | A Customer Pay at Venue dispute is dismissed without review, or the Provider payment record is silently replaced without preserving historical declaration and dispute evidence. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | payment dispute module, Operations Console, audit log, Customer App |
| **Prevention direction** | Dispute must not silently overwrite provider record — FR-PAY-007, FR-PAY-008; resolution process — OQ-PAY-008 |
| **Detection direction** | Audit trail check for dispute cases closed without resolution event; record version history integrity |
| **Owner** | Operations lead + Finance Operations lead |
| **Status** | `RISK` |
| **Related requirements** | FR-PAY-007, FR-PAY-008 |
| **Related scenarios** | SCN-PAY-007, SCN-PAY-008 |
| **Related open decisions** | OQ-PAY-008, OQ-PAY-025 |

---

## RISK-PAY-006 — Payment State Conflated with Booking Completion

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PAY-006 |
| **Title** | Payment state conflated with booking completion |
| **Description** | Attendance completion, booking confirmation or consultation closure automatically marks Pay at Venue payment as collected without a separate authorised collection or recording event. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | payment module, attendance module (Domain 10), Provider App, Provider finance summaries |
| **Prevention direction** | Payment status separate from Booking and Attendance — FR-PAY-001; no auto-collection on completion |
| **Detection direction** | Data quality check for payment-collected records without provider recording event; SCN-PAY-009 negative checks |
| **Owner** | Backend lead + Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-PAY-001, FR-PAY-004 |
| **Related scenarios** | SCN-PAY-009, SCN-PAY-010 |
| **Related open decisions** | OQ-PAY-010 |

---

## RISK-PAY-007 — Platform Revenue Claimed from Provider-Collected Cash

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PAY-007 |
| **Title** | Platform revenue claimed from provider-collected cash |
| **Description** | Pay at Venue Booking Value or provider-recorded collection is reported, aggregated or exported as verified platform revenue or platform fee collected without platform collection evidence. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | finance reporting, Provider App summaries, Operations Console, platform analytics |
| **Prevention direction** | Booking Value ≠ Platform Revenue — FR-PAY-002; no automatic Pay at Venue commission — FR-PAY-009 |
| **Detection direction** | Revenue report reconciliation separating provider-collected versus platform-collected sources |
| **Owner** | Finance lead + Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-PAY-002, FR-PAY-009 |
| **Related scenarios** | SCN-PAY-010, SCN-PAY-011 |
| **Related open decisions** | OQ-PAY-014, OQ-PAY-015 |

---

## RISK-PAY-008 — Automatic Settlement Without Platform Collection

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PAY-008 |
| **Title** | Automatic settlement without verified platform collection |
| **Description** | Provider Settlement is created for a booking where the platform did not collect funds, including Pay at Venue bookings or bookings with only provider-recorded collection. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | settlement module, payment module, Operations Console |
| **Prevention direction** | No automatic settlement for provider-collected funds — FR-PAY-009; eligibility rules — OQ-PAY-018 |
| **Detection direction** | Settlement batch validation against platform collection evidence; SM-PAY-009 blocked transition alerts |
| **Owner** | Finance lead + Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-PAY-003, FR-PAY-009 |
| **Related scenarios** | SCN-PAY-010, SCN-PAY-027 |
| **Related open decisions** | OQ-PAY-016, OQ-PAY-017, OQ-PAY-018 |

---

## RISK-PAY-009 — Refund Triggered Incorrectly by Cancellation Alone

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PAY-009 |
| **Title** | Refund triggered incorrectly by cancellation alone |
| **Description** | A booking cancellation automatically executes a gateway refund or Credit Refund without separate eligibility evaluation using payment source, collection state and refund policy. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | refund module, cancellation module (Domain 10), Booking Credit ledger |
| **Prevention direction** | Cancellation ≠ Refund — FR-PAY-020; eligibility evaluation — FR-PAY-021 |
| **Detection direction** | Refund events without linked eligibility review record; Pay at Venue refund anomaly monitor |
| **Owner** | Product Owner + Finance Operations lead |
| **Status** | `RISK` |
| **Related requirements** | FR-PAY-020, FR-PAY-021 |
| **Related scenarios** | SCN-PAY-021, SCN-PAY-022, SCN-PAY-023 |
| **Related open decisions** | OQ-PAY-006, OQ-PAY-019, OQ-PAY-020 |

---

## RISK-PAY-010 — Credit Release Confused with Credit Refund

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PAY-010 |
| **Title** | Credit Release confused with Credit Refund |
| **Description** | A failed or expired booking path posts a Credit Refund ledger event when only Credit Release is appropriate, returning purchase money incorrectly, or posts Credit Release when purchased credit must be refunded. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Booking Credit ledger, refund module, Operations Console |
| **Prevention direction** | Distinct Release and Refund events — FR-PAY-018, FR-PAY-019; policy engine — OQ-PAY-006 |
| **Detection direction** | Ledger event pairing review on cancellation paths; SCN-PAY-022 outcome validation |
| **Owner** | Backend lead + Finance Operations lead |
| **Status** | `RISK` |
| **Related requirements** | FR-PAY-018, FR-PAY-019 |
| **Related scenarios** | SCN-PAY-017, SCN-PAY-022 |
| **Related open decisions** | OQ-PAY-006 |

---

## RISK-PAY-011 — Credit Reservation or Payment Hold Not Released

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PAY-011 |
| **Title** | Credit reservation or payment hold not released |
| **Description** | A Credit Reservation or payment-pending slot hold remains active after booking confirmation failure, hold expiry or cancellation, reducing available credit or bookable capacity incorrectly. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Booking Credit ledger, slot-hold module (Domain 10), availability module |
| **Prevention direction** | Mandatory release on failure — FR-PAY-018; idempotent release worker; SM-PAY-005 transitions |
| **Detection direction** | Orphan reservation monitor; hold age alerts past configured timeout |
| **Owner** | Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-PAY-016, FR-PAY-018 |
| **Related scenarios** | SCN-PAY-016, SCN-PAY-017 |
| **Related open decisions** | OQ-PAY-002 |

---

## RISK-PAY-012 — Duplicate Credit Debit for Same Booking

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PAY-012 |
| **Title** | Duplicate Credit Debit for same booking |
| **Description** | Booking confirmation or retry logic posts more than one Credit Debit ledger event for the same confirmed booking, double-charging the Customer credit balance. |
| **Severity** | critical |
| **Likelihood** | low |
| **Affected systems** | Booking Credit ledger, booking module, payment module |
| **Prevention direction** | Idempotent debit keyed to booking identifier — FR-PAY-017; balance integrity rules in booking-credit model |
| **Detection direction** | Ledger uniqueness constraint on booking-linked debit; reconciliation report for duplicate debits |
| **Owner** | Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-PAY-017 |
| **Related scenarios** | SCN-PAY-018 |
| **Related open decisions** | OQ-PAY-005 |

---

## RISK-PAY-013 — Payment Callback Fraud or Verification Failure

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PAY-013 |
| **Title** | Payment callback fraud or verification failure |
| **Description** | An unverified or forged payment gateway callback credits Booking Credit or confirms platform collection without signature validation, amount match and session binding to the Customer Account. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | payment adapter, Booking Credit ledger, web checkout |
| **Prevention direction** | Verified callback requirement — FR-PAY-010; adapter verification boundary in booking-credit model |
| **Detection direction** | Callback audit for missing verification metadata; amount mismatch alerts; replay detection |
| **Owner** | Backend lead + Finance lead |
| **Status** | `RISK` |
| **Related requirements** | FR-PAY-010, FR-PAY-011 |
| **Related scenarios** | SCN-PAY-013, SCN-PAY-014 |
| **Related open decisions** | OQ-PAY-001, OQ-PAY-002 |

---

## RISK-PAY-014 — Provider Finance Data Leak Outside Authorised Scope

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PAY-014 |
| **Title** | Provider finance data leak outside authorised scope |
| **Description** | A Provider user views organisation-wide settlement, payout, fee detail or cross-branch finance data without Finance Access role or correct branch scope from Domain 07. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Provider App, provider finance visibility module, Domain 07 role model |
| **Prevention direction** | Finance visibility scoped by role — FR-PAY-022, FR-PAY-023, FR-PAY-024 |
| **Detection direction** | Access audit for finance endpoints by role; SCN-PAY-026 negative checks |
| **Owner** | Backend lead + Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-PAY-022, FR-PAY-023, FR-PAY-024 |
| **Related scenarios** | SCN-PAY-025, SCN-PAY-026 |
| **Related open decisions** | OQ-PAY-024 |

---

## RISK-PAY-015 — Reception Accessing Restricted Settlement Data

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PAY-015 |
| **Title** | Reception accessing restricted settlement data |
| **Description** | A Reception role user accesses provider settlement batches, payout account detail, platform fee breakdown or exportable finance ledgers reserved for Finance Access or Owner roles. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | Provider App, provider finance visibility module |
| **Prevention direction** | Reception finance restriction — FR-PAY-023; visibility matrix in provider-finance-visibility model |
| **Detection direction** | Role-based access logs on settlement and payout views; SCN-PAY-004 negative checks |
| **Owner** | Product Owner + Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-PAY-023, FR-PAY-024 |
| **Related scenarios** | SCN-PAY-004, SCN-PAY-025 |
| **Related open decisions** | OQ-PAY-024 |

---

## RISK-PAY-016 — Operations Finance Role Overreach

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PAY-016 |
| **Title** | Operations finance role overreach |
| **Description** | A Support or under-authorised Operations user approves refunds, settlement overrides or credit adjustments beyond assigned permissions, or executes high-value actions without dual approval. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | Operations Console, internal role model, audit log |
| **Prevention direction** | Finance versus Support separation — FR-PAY-025; permission matrix — OQ-PAY-024; dual approval — OQ-PAY-028 |
| **Detection direction** | Audit review for actions by unauthorised role; dual-approval missing on high-value events |
| **Owner** | Finance Operations lead |
| **Status** | `RISK` |
| **Related requirements** | FR-PAY-025 |
| **Related scenarios** | SCN-PAY-008, SCN-PAY-020, SCN-PAY-024 |
| **Related open decisions** | OQ-PAY-024, OQ-PAY-028 |

---

## RISK-PAY-017 — Unsupported Tax or Invoice Regulatory Claim

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PAY-017 |
| **Title** | Unsupported tax or invoice regulatory claim |
| **Description** | Product copy, customer receipts, provider reports or Operations exports state official tax compliance, deductible invoices or regulatory approval without completed legal and finance review. |
| **Severity** | critical |
| **Likelihood** | low |
| **Affected systems** | Customer App, Provider App, invoice boundary, finance reporting |
| **Prevention direction** | No official invoice or tax claims until approved — README scope; CAP-PAY-009 blocked by OQ-PAY-022, OQ-PAY-023 |
| **Detection direction** | Content review for tax and invoice language; feature flags for document generation |
| **Owner** | Legal counsel + Finance lead |
| **Status** | `RISK` |
| **Related requirements** | FR-PAY-026 |
| **Related scenarios** | SCN-PAY-028 |
| **Related open decisions** | OQ-PAY-022, OQ-PAY-023 |

---

## RISK-PAY-018 — Installment Feature Becomes Internal Debt Product

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PAY-018 |
| **Title** | Installment feature becomes internal debt product |
| **Description** | Installment capability is built with platform-owned repayment schedules, credit scoring, collections or balance carry-forward instead of an external financial provider adapter with approved result only. |
| **Severity** | critical |
| **Likelihood** | low |
| **Affected systems** | payment module, installment adapter, customer terms |
| **Prevention direction** | External provider only — FR-PAY-027, FR-PAY-032; CAP-PAY-008 boundaries |
| **Detection direction** | Architecture review for internal loan tables or collection workers; contract review for lender status |
| **Owner** | Product Owner + Legal counsel |
| **Status** | `RISK` |
| **Related requirements** | FR-PAY-027, FR-PAY-032 |
| **Related scenarios** | SCN-PAY-029 |
| **Related open decisions** | OQ-PAY-026, OQ-PAY-003 |

---

## RISK-PAY-019 — Payment Gateway Provider Outage

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PAY-019 |
| **Title** | Payment gateway provider outage |
| **Description** | Approved payment gateway unavailability blocks Credit Purchase, direct payment confirmation, callback delivery or refund execution, leaving customers with failed bookings, stranded reservations or delayed refunds. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | payment adapter, web checkout, Booking Credit ledger, refund module, slot-hold module |
| **Prevention direction** | Hold release on failure — FR-PAY-018; incident escalation — OQ-PAY-027; graceful degradation messaging |
| **Detection direction** | Gateway health monitoring; elevated callback failure and checkout abandonment rates |
| **Owner** | Backend lead + Finance Operations lead |
| **Status** | `RISK` |
| **Related requirements** | FR-PAY-010, FR-PAY-018 |
| **Related scenarios** | SCN-PAY-013, SCN-PAY-016, SCN-PAY-017 |
| **Related open decisions** | OQ-PAY-001, OQ-PAY-027 |

---

## RISK-PAY-020 — Loss of Financial Audit History

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PAY-020 |
| **Title** | Loss of financial audit history |
| **Description** | Financial ledger events, payment record versions, dispute cases, fee snapshots or Operations audit logs are deleted, truncated or overwritten, destroying dispute evidence and reconciliation ability. |
| **Severity** | critical |
| **Likelihood** | low |
| **Affected systems** | Booking Credit ledger, audit log, payment record store, dispute records |
| **Prevention direction** | Immutable ledger and historical preservation — FR-PAY-011, FR-PAY-031; retention policy — OQ-PAY-023 |
| **Detection direction** | Retention compliance audit; missing event sequence gaps; backup integrity checks |
| **Owner** | Backend lead + Finance lead |
| **Status** | `RISK` |
| **Related requirements** | FR-PAY-011, FR-PAY-031 |
| **Related scenarios** | SCN-PAY-030 |
| **Related open decisions** | OQ-PAY-023 |

---

## RISK-PAY-021 — Booking Value Inconsistent with Payment Obligation

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PAY-021 |
| **Title** | Booking Value inconsistent with Payment Obligation |
| **Description** | Customer Payment Obligation recorded at booking confirmation does not match the captured Service Value snapshot from Domain 09, causing incorrect due amounts, credit debits or refund calculations. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | payment module, booking module, service snapshot from Domain 09 |
| **Prevention direction** | Obligation from service snapshot at confirmation — FR-PAY-001; audited amendments only |
| **Detection direction** | Reconciliation between booking snapshot and obligation on confirmation; post-amendment audit review |
| **Owner** | Backend lead + Product Owner |
| **Status** | `RISK` |
| **Related requirements** | FR-PAY-001 |
| **Related scenarios** | SCN-PAY-001, SCN-PAY-011 |
| **Related open decisions** | OQ-PAY-014 |

---

## RISK-PAY-022 — Production Financial Data Copied to Staging Without Controls

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PAY-022 |
| **Title** | Production financial data copied to staging without controls |
| **Description** | Production payment, credit, settlement or PII-bearing finance records are replicated into non-production environments without masking, access restriction or approval, exposing customer data and enabling fraudulent test transactions. |
| **Severity** | critical |
| **Likelihood** | medium |
| **Affected systems** | database operations, staging environments, Operations Console, audit log |
| **Prevention direction** | Prohibited Operations action in operations-finance-controls; data-handling policy from Domain 03 |
| **Detection direction** | Environment data classification audit; access logs on staging finance tables |
| **Owner** | Platform Operations lead + Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-PAY-025, FR-PAY-031 |
| **Related scenarios** | SCN-PAY-030 |
| **Related open decisions** | OQ-PAY-027 |

---

## RISK-PAY-023 — Missing Historical Fee Rule Snapshot

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PAY-023 |
| **Title** | Missing historical fee rule snapshot |
| **Description** | A platform-collected booking or settlement calculation uses current fee rules without a versioned fee rule snapshot captured at the financially relevant event, making fee disputes unreconcilable. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | platform fee engine, settlement module, booking financial snapshot |
| **Prevention direction** | Versioned fee rules with snapshot — FR-PAY-002, FR-PAY-003; commercial plan linkage |
| **Detection direction** | Settlement reconciliation without linked fee snapshot identifier; SM-PAY-009 eligibility audit |
| **Owner** | Finance lead + Backend lead |
| **Status** | `RISK` |
| **Related requirements** | FR-PAY-002, FR-PAY-003 |
| **Related scenarios** | SCN-PAY-010, SCN-PAY-027 |
| **Related open decisions** | OQ-PAY-013, OQ-PAY-014, OQ-PAY-015 |

---

## RISK-PAY-024 — Settlement Dispute Resolved Without Evidence

| Field | Value |
|-------|-------|
| **Risk ID** | RISK-PAY-024 |
| **Title** | Settlement dispute resolved without evidence |
| **Description** | A provider settlement dispute or payout correction is approved without verified platform collection record, fee snapshot, refund history and attendance eligibility evidence attached to the case. |
| **Severity** | high |
| **Likelihood** | medium |
| **Affected systems** | settlement module, Operations Console, audit log |
| **Prevention direction** | Settlement review controls — FR-PAY-025; eligibility rules — OQ-PAY-018; evidence requirements in Operations workflow |
| **Detection direction** | Settlement case audit for missing linked collection and fee evidence; payout reversal tracking |
| **Owner** | Finance Operations lead |
| **Status** | `RISK` |
| **Related requirements** | FR-PAY-003, FR-PAY-025 |
| **Related scenarios** | SCN-PAY-027 |
| **Related open decisions** | OQ-PAY-016, OQ-PAY-017, OQ-PAY-018 |

---
