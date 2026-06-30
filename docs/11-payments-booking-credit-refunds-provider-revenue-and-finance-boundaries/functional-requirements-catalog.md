# Functional Requirements Catalog — Payments, Booking Credit, Refunds, Provider Revenue and Finance Boundaries

**Status:** `DECIDED` (catalog format)  
**ID Prefix:** `FR-PAY-`  
**Domain:** `11-payments-booking-credit-refunds-provider-revenue-and-finance-boundaries`

---

## FR-PAY-001 — Service Value Payment Obligation Separation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Service Value, Customer Payment Obligation, Booking Value  
**Primary Actor:** System  
**Supporting Actors:** Customer, Provider Owner  
**Scope:** Financial concept separation at booking confirmation

### Requirement
The system must store Service Value and Customer Payment Obligation as separate financial concepts for every Booking, where Service Value is the agreed commercial value of selected services and valid add-ons from the booking snapshot and Customer Payment Obligation is the amount the Customer owes under the applicable payment method and policy at confirmation time.

### Business Purpose
Prevents conflation of commercial booking value with amount due, enabling correct due status, reporting and future promotion handling without corrupting collection records.

### Preconditions
Booking reaches confirmation with valid service and price snapshot from Domain 09; payment method assigned — Pay at Venue in V1.

### Trigger
Booking confirmation succeeds.

### Expected Outcome
Service Value snapshot and Customer Payment Obligation recorded independently; either may be referenced without inferring the other when future discounts alter obligation.

### Rules and Constraints
Service Value must not be treated as amount collected; Customer Payment Obligation must not be derived solely from attendance or reservation state — Domain 10; amendments to obligation require audited change — OQ-PAY-009; payment status remains separate from Booking, Attendance, Consultation and Waitlist state — Domain 10.

### Financial, Audit and Trust Implications
Incorrect conflation causes false due/paid status and unreliable provider summaries — RISK-PAY-021; both values preserved historically on booking record; customer sees amount due; provider sees obligation versus collected.

### Related Scenarios
SCN-PAY-001, SCN-PAY-009, SCN-PAY-011

### Source References
SM-PAY-002; financial-concept-separation-model.md; RISK-PAY-021; OQ-PAY-009

---

## FR-PAY-002 — Payment Collection Platform Fee Separation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Payment Collection, Platform Fee, Pay at Venue  
**Primary Actor:** System  
**Supporting Actors:** Provider Owner, Operations Finance  
**Scope:** Collection versus fee accrual

### Requirement
The system must record Payment Collection as a distinct concept from Platform Fee, where Payment Collection documents how money was actually collected and Platform Fee documents only the platform entitlement under an explicit versioned commercial rule when applicable.

### Business Purpose
Prevents automatic fee accrual from operational declarations or booking value alone, especially for Pay at Venue where the Provider collects directly.

### Preconditions
Customer Payment Obligation exists; collection event or Pay at Venue recording may occur.

### Trigger
Payment collected — future platform-collected flows — or Provider records Pay at Venue collection.

### Expected Outcome
Collection record exists without implying Platform Fee unless a versioned fee rule applies to a platform-collected flow; Pay at Venue collection does not create Platform Fee by default.

### Rules and Constraints
Platform must not automatically claim commission from Pay at Venue bookings — `DECIDED`; fee rules must be explicit, versioned and historically preserved — OQ-PAY-014, OQ-PAY-015; Booking Value must not be treated as Platform Revenue for Pay at Venue — RISK-PAY-007.

### Financial, Audit and Trust Implications
Fee without collection evidence misstates platform revenue — RISK-PAY-007, RISK-PAY-008; fee rule snapshot required where fee calculated; Operations may review fee exceptions in future.

### Related Scenarios
SCN-PAY-010, SCN-PAY-011, SCN-PAY-027

### Source References
SM-PAY-009; payment-collection-platform-fee-provider-settlement-model.md; RISK-PAY-007, RISK-PAY-008; OQ-PAY-014, OQ-PAY-015

---

## FR-PAY-003 — Platform Fee Provider Settlement Separation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Platform Fee, Provider Settlement, Provider Payable Amount  
**Primary Actor:** System  
**Supporting Actors:** Operations Finance, Provider Owner  
**Scope:** Fee versus settlement eligibility

### Requirement
The system must treat Platform Fee and Provider Settlement as separate concepts, where Provider Settlement becomes relevant only when the platform has actually collected money or has a defined payable obligation to the Provider under approved settlement rules, and Platform Fee calculation does not by itself create a settlement payout.

### Business Purpose
Ensures payout logic applies only to platform-collected funds and prevents settlement records for provider-collected Pay at Venue cash.

### Preconditions
Platform-collected payment flow — future — or settlement review case exists; fee rule version may apply.

### Trigger
Platform collection confirmed — future — or Operations initiates settlement review.

### Expected Outcome
Provider Settlement eligibility evaluated separately from Platform Fee accrual; Pay at Venue flows yield no Provider Settlement by default.

### Rules and Constraints
Provider Settlement must not be created merely because a Booking exists or is completed — `DECIDED`; settlement frequency, payout method and eligibility — OQ-PAY-016, OQ-PAY-017, OQ-PAY-018; provider gross booking value, payment collected, platform fee, provider payable amount and settlement remain conceptually separate.

### Financial, Audit and Trust Implications
Automatic settlement without platform collection creates financial liability errors — RISK-PAY-008, RISK-PAY-024; full settlement lifecycle auditable when activated; provider sees payout status only when applicable.

### Related Scenarios
SCN-PAY-010, SCN-PAY-027

### Source References
SM-PAY-009, SM-PAY-010; payment-collection-platform-fee-provider-settlement-model.md; RISK-PAY-008, RISK-PAY-024; OQ-PAY-016, OQ-PAY-017, OQ-PAY-018

---

## FR-PAY-004 — Pay at Venue Payment Recording

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Pay at Venue, Payment Collection, Customer Payment Obligation  
**Primary Actor:** Authorised Provider-side role  
**Supporting Actors:** Customer, System  
**Scope:** Provider-side collection declaration

### Requirement
The system must allow authorised Provider-side roles to record that Pay at Venue payment was received for a Booking, storing the record as an operational declaration of collection separate from Customer Payment Obligation establishment at booking confirmation.

### Business Purpose
Enables operational tracking when the Provider collects money at the service location without the platform handling funds.

### Preconditions
Booking confirmed with Pay at Venue payment method; Customer Payment Obligation in Due or equivalent state; actor holds recording authority per FR-PAY-005.

### Trigger
Authorised Provider-side user submits payment received record for the Booking.

### Expected Outcome
Payment Collection state transitions to Recorded by Provider; Customer Payment Obligation reflects collected status per policy; record timestamp and actor stored.

### Rules and Constraints
Recording is operational declaration, not irrefutable payment proof — `DECIDED`; completed attendance does not auto-record payment — Domain 10; recording timing — OQ-PAY-006; corrections require audited process — FR-PAY-008, OQ-PAY-009.

### Financial, Audit and Trust Implications
Provider declaration affects customer due perception; must remain disputable — FR-PAY-007; audit trail on every record — FR-PAY-008; no Provider Settlement created — FR-PAY-009.

### Related Scenarios
SCN-PAY-002, SCN-PAY-003, SCN-PAY-005, SCN-PAY-006, SCN-PAY-007

### Source References
SM-PAY-001; pay-at-venue-recording-confirmation-and-dispute-model.md; RISK-PAY-004; OQ-PAY-006, OQ-PAY-009

---

## FR-PAY-005 — Restricted Provider-Side Payment Authority

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Payment Recording Authority, Provider Roles  
**Primary Actor:** System  
**Supporting Actors:** Owner, Manager, Reception, Professional  
**Scope:** Role-based payment recording and correction

### Requirement
The system must restrict Pay at Venue payment recording and payment record correction to explicitly authorised Provider-side roles, with Owner, Manager and Reception eligible by default and Professional not eligible unless explicitly configured per organisation policy.

### Business Purpose
Prevents unauthorised staff from altering payment status and reduces improper payment declaration risk.

### Preconditions
Provider Organisation and branch context exist; user authenticated with Provider role — Domain 07.

### Trigger
User attempts payment record, correction or restricted payment action.

### Expected Outcome
Recording permitted only for authorised roles; unauthorised attempts blocked with auditable denial; Professional default attempts rejected.

### Rules and Constraints
Finance Access views per policy — Domain 07; exact correction authority matrix — OQ-PAY-009; no Provider role may edit Customer Booking Credit — FR-PAY-014.

### Financial, Audit and Trust Implications
Improper authority enables customer dispute and trust loss — RISK-PAY-004; denied attempts logged; role used on every successful payment action.

### Related Scenarios
SCN-PAY-002, SCN-PAY-003, SCN-PAY-019, SCN-PAY-026

### Source References
pay-at-venue-recording-confirmation-and-dispute-model.md; Domain 07; RISK-PAY-004; OQ-PAY-009

---

## FR-PAY-006 — Customer Payment-Status Notification

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Pay at Venue, Customer Notification  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Scope:** Customer notification on payment status change

### Requirement
The system must send the Customer a payment-status notification when an authorised Provider-side role records Pay at Venue payment received, including sufficient context for the Customer to confirm or dispute the record per FR-PAY-007.

### Business Purpose
Gives the Customer visibility into provider-declared collection and an explicit path to affirm or challenge the record.

### Preconditions
Provider payment record created — SM-PAY-001 transition to Recorded by Provider; Customer notification channel available — Domain 12 boundary.

### Trigger
Successful Pay at Venue payment recording event.

### Expected Outcome
Customer receives notification; notification event auditable; Customer confirmation not required for record completion — `DECIDED`.

### Rules and Constraints
Notification must not imply platform verified collection; confirmation window policy — OQ-PAY-007; notification content must not expose unnecessary Provider finance detail.

### Financial, Audit and Trust Implications
Customer trust depends on timely accurate status — RISK-PAY-005 if ignored; notification logged with linked payment record; supports dispute initiation without silent overwrite.

### Related Scenarios
SCN-PAY-005, SCN-PAY-006, SCN-PAY-007

### Source References
SM-PAY-001; pay-at-venue-recording-confirmation-and-dispute-model.md; OQ-PAY-007; RISK-PAY-005

---

## FR-PAY-007 — Customer Payment Dispute

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Payment Dispute, Pay at Venue  
**Primary Actor:** Customer  
**Supporting Actors:** Operations Finance, Support  
**Scope:** Customer dispute of provider payment record

### Requirement
The system must allow the Customer to dispute a Provider-recorded Pay at Venue payment, preserving the Provider declaration while flagging the dispute for review without silently overwriting or deleting the original record.

### Business Purpose
Balances Provider operational recording with Customer recourse and prevents disputed records from being treated as unquestionable proof.

### Preconditions
Provider payment record exists in Recorded by Provider or equivalent state; Customer authenticated as booking owner.

### Trigger
Customer submits payment dispute with required case context.

### Expected Outcome
Dispute flag and case created — SM-PAY-012; original provider record preserved; dispute state visible to Customer, Provider and Operations per policy.

### Rules and Constraints
Dispute must not silently overwrite provider declaration — `DECIDED`; resolution process — OQ-PAY-008; dispute window — OQ-PAY-007; resolved outcomes auditable — FR-PAY-008.

### Financial, Audit and Trust Implications
Silent overwrite destroys audit trust — RISK-PAY-005; dispute chain permanently retained — FR-PAY-028; Operations escalation required for resolution — FR-PAY-025.

### Related Scenarios
SCN-PAY-007, SCN-PAY-008, SCN-PAY-030

### Source References
SM-PAY-001, SM-PAY-012; pay-at-venue-recording-confirmation-and-dispute-model.md; RISK-PAY-005; OQ-PAY-007, OQ-PAY-008

---

## FR-PAY-008 — Audit Trail for Payment Record Changes

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Payment Collection, Financial Adjustment, Audit Event  
**Primary Actor:** System  
**Supporting Actors:** Authorised Provider-side role, Operations Finance  
**Scope:** Payment record and correction audit

### Requirement
The system must maintain a complete audit trail for every Pay at Venue payment record creation, correction, customer confirmation, dispute initiation and dispute resolution, capturing actor, timestamp, reason and before-and-after context without silent deletion of prior declarations.

### Business Purpose
Enables Operations review, dispute resolution and historical reconstruction of payment status.

### Preconditions
Payment-related financial event occurs.

### Trigger
Any payment record change permitted by policy.

### Expected Outcome
Append-only audit events linked to booking and payment record; prior states recoverable from history; corrections never implemented as untracked overwrites.

### Rules and Constraints
Correction authority — OQ-PAY-009; dispute resolution must not delete provider record — FR-PAY-007; financial data retention — OQ-PAY-023.

### Financial, Audit and Trust Implications
Missing audit history blocks finance review — RISK-PAY-020; supports settlement dispute evidence — RISK-PAY-024; customer and provider see outcome states, not raw audit internals.

### Related Scenarios
SCN-PAY-007, SCN-PAY-008, SCN-PAY-020, SCN-PAY-030

### Source References
SM-PAY-001, SM-PAY-012; operations-finance-controls-and-audit-boundary-model.md; RISK-PAY-020; OQ-PAY-009, OQ-PAY-023

---

## FR-PAY-009 — No Automatic Settlement for Provider-Collected Money

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Pay at Venue, Provider Settlement, Provider-Collected Funds  
**Primary Actor:** System  
**Supporting Actors:** —  
**Scope:** Settlement eligibility guard

### Requirement
The system must not create Provider Settlement or assume platform fee collection when the Provider collects Pay at Venue funds directly, including on booking confirmation, attendance completion or provider payment recording.

### Business Purpose
Prevents fictitious platform payables and revenue claims for cash the platform never collected.

### Preconditions
Booking uses Pay at Venue; Provider may record collection.

### Trigger
Any booking lifecycle or payment recording event for provider-collected flow.

### Expected Outcome
Provider Settlement eligibility remains Not Applicable for Pay at Venue; no automatic commission accrual; Booking Value available for operational reporting only.

### Rules and Constraints
Provider-collected and platform-collected money remain separate — `DECIDED`; settlement only when platform collected — FR-PAY-003; prohibited automatic behaviours in payment-collection-platform-fee-provider-settlement-model.md.

### Financial, Audit and Trust Implications
Automatic settlement without collection creates payout liability errors — RISK-PAY-008; platform revenue must not include provider-collected cash — RISK-PAY-007.

### Related Scenarios
SCN-PAY-010, SCN-PAY-011

### Source References
SM-PAY-009; payment-collection-platform-fee-provider-settlement-model.md; RISK-PAY-007, RISK-PAY-008

---

## FR-PAY-010 — Booking Credit Activation Gate

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Booking Credit Availability, Activation Gate  
**Primary Actor:** Platform Operations  
**Supporting Actors:** System  
**Scope:** Booking Credit feature availability

### Requirement
The system must keep Booking Credit disabled at product level until all activation criteria are satisfied: approved payment provider, completed legal and policy review, defined refund policy, defined accounting treatment, defined customer terms, and defined operational dispute process.

### Business Purpose
Prevents premature credit purchase and ledger use before legal, operational and provider readiness.

### Preconditions
Default V1 product state; activation criteria tracked.

### Trigger
Platform attempts to enable Booking Credit or Customer attempts credit purchase.

### Expected Outcome
Booking Credit remains Disabled until gate passed — SM-PAY-004; purchase and reservation flows blocked when Disabled; activation and deactivation auditable.

### Rules and Constraints
Payment provider selection — OQ-PAY-001; legal review — OQ-PAY-003 `BLOCKER`; customer terms — OQ-PAY-004; refund policy — OQ-PAY-006; accounting treatment — OQ-PAY-022; dispute process — OQ-PAY-008.

### Financial, Audit and Trust Implications
Early activation risks unregulated wallet perception — RISK-PAY-001; activation audit permanent; customers see purchase UI only when Active.

### Related Scenarios
SCN-PAY-012, SCN-PAY-013

### Source References
SM-PAY-004; booking-credit-ledger-and-activation-gate-model.md; RISK-PAY-001; OQ-PAY-001, OQ-PAY-003, OQ-PAY-004, OQ-PAY-006, OQ-PAY-008, OQ-PAY-022

---

## FR-PAY-011 — Immutable Booking Credit Ledger

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Booking Credit Ledger, Ledger Event  
**Primary Actor:** System  
**Supporting Actors:** Operations Finance  
**Scope:** Credit ledger integrity

### Requirement
The system must record all Booking Credit financial movements as append-only immutable ledger events of types Credit Purchase, Credit Reservation, Credit Debit, Credit Release, Credit Refund, Credit Adjustment, and Credit Expiry only if future policy explicitly enables expiry.

### Business Purpose
Ensures credit balance integrity, auditability and prevention of casual balance manipulation.

### Preconditions
Booking Credit Active — FR-PAY-010 — or Operations adjustment case for existing ledger.

### Trigger
Verified purchase callback, booking payment-pending flow, confirmation, failure, refund, or approved adjustment.

### Expected Outcome
New ledger event appended; no event deletion or in-place mutation; each event links to actor, timestamp and business context.

### Rules and Constraints
No mutable balance field as source of truth — FR-PAY-012; Provider cannot create ledger events — FR-PAY-014; retention policy — OQ-PAY-023.

### Financial, Audit and Trust Implications
Mutable ledger enables fraud and reconciliation failure — RISK-PAY-002; Operations has full ledger visibility; customer sees derived history.

### Related Scenarios
SCN-PAY-014, SCN-PAY-016, SCN-PAY-017, SCN-PAY-018, SCN-PAY-020

### Source References
SM-PAY-003; booking-credit-ledger-and-activation-gate-model.md; RISK-PAY-002; OQ-PAY-023

---

## FR-PAY-012 — Derived Credit Balance

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Customer Credit Balance, Ledger Event  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Scope:** Balance calculation

### Requirement
The system must compute Customer Booking Credit balance exclusively as a derived value from the sum of immutable ledger events, never from a manually editable balance field.

### Business Purpose
Guarantees balance consistency with audit trail and prevents hidden balance edits.

### Preconditions
One or more ledger events exist for Customer account.

### Trigger
Customer views balance; system evaluates reservation, debit or refund eligibility.

### Expected Outcome
Displayed available balance matches ledger derivation; reserved amounts reflected separately from available balance where applicable.

### Rules and Constraints
Balance integrity rules in booking-credit-ledger-and-activation-gate-model.md; duplicate debit for same booking forbidden — RISK-PAY-012.

### Financial, Audit and Trust Implications
Balance without ledger breaks reconciliation — RISK-PAY-002; customer trust requires match between history and balance; Operations can reconstruct balance from events.

### Related Scenarios
SCN-PAY-014, SCN-PAY-015, SCN-PAY-016, SCN-PAY-018

### Source References
SM-PAY-003; booking-credit-ledger-and-activation-gate-model.md; RISK-PAY-002, RISK-PAY-012

---

## FR-PAY-013 — No Transfer or Withdrawal

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Booking Credit, Wallet Prohibition  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Scope:** Credit usage boundaries

### Requirement
The system must prohibit Booking Credit transfer to another customer, withdrawal to bank or cash, cash-out, peer-to-peer transfer, and any use outside defined eligible platform Booking flows.

### Business Purpose
Keeps Booking Credit as prepaid platform-limited credit rather than a general-purpose wallet or e-money product.

### Preconditions
Customer holds Booking Credit balance.

### Trigger
Customer or system attempts transfer, withdrawal or off-platform redemption.

### Expected Outcome
Attempt blocked; no ledger event created for prohibited action; eligible booking debit paths remain available per policy.

### Rules and Constraints
`OUT_OF_SCOPE` V1 for wallet behaviours — README; installment and debt collection not platform-built — FR-PAY-027.

### Financial, Audit and Trust Implications
Transfer or withdrawal features trigger wallet regulatory risk — RISK-PAY-001; blocked attempts should be auditable where security logging applies.

### Related Scenarios
SCN-PAY-015, SCN-PAY-019

### Source References
booking-credit-ledger-and-activation-gate-model.md; RISK-PAY-001; future-payment-deposit-direct-collection-and-installment-boundaries.md

---

## FR-PAY-014 — No Manual Provider Balance Editing

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Booking Credit, Provider Restrictions  
**Primary Actor:** System  
**Supporting Actors:** All Provider-side roles  
**Scope:** Provider credit authority prohibition

### Requirement
The system must block any Provider-side user from directly increasing, decreasing, transferring or manually editing Customer Booking Credit balance or ledger events.

### Business Purpose
Prevents providers from altering customer prepaid funds and eliminates unaudited credit manipulation.

### Preconditions
Provider user authenticated; Customer credit account may exist.

### Trigger
Provider-side user attempts credit edit, grant, revoke or manual balance change.

### Expected Outcome
Action rejected; no ledger event from Provider actor; security audit of denial where applicable.

### Rules and Constraints
Only system-generated events and Operations-controlled Credit Adjustment — FR-PAY-015 — may change credit; Provider sees funded booking labels only when credit active, not ledger edit tools.

### Financial, Audit and Trust Implications
Provider credit edit destroys customer trust and audit integrity — RISK-PAY-003; supports regulatory boundary for non-wallet credit.

### Related Scenarios
SCN-PAY-019

### Source References
booking-credit-ledger-and-activation-gate-model.md; RISK-PAY-003; SM-PAY-003

---

## FR-PAY-015 — Controlled Operations Credit Adjustment

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Credit Adjustment, Financial Adjustment  
**Primary Actor:** Operations Finance  
**Supporting Actors:** System  
**Scope:** Operations credit correction

### Requirement
The system must allow Booking Credit balance changes only through a controlled Operations Credit Adjustment process that requires authorised Operations Finance role, documented reason, approval per policy, before-and-after context, and append of an immutable Credit Adjustment ledger event upon execution.

### Business Purpose
Provides a governed exception path without unaudited manual balance overwrites.

### Preconditions
Operations Finance role authorised — OQ-PAY-024; adjustment case created with reason.

### Trigger
Operations submits approved adjustment for execution.

### Expected Outcome
Adjustment lifecycle completes — SM-PAY-011; Credit Adjustment ledger event appended; customer notified per policy — `ASSUMPTION`; dual approval for high value — OQ-PAY-028.

### Rules and Constraints
No Operations user may bypass adjustment workflow — `DECIDED`; approval policy — OQ-PAY-008; prohibited uncontrolled balance edit — operations-finance-controls-and-audit-boundary-model.md.

### Financial, Audit and Trust Implications
Unaudited adjustment is high-risk finance action — RISK-PAY-003; full actor traceability required; customer balance changes explainable from ledger.

### Related Scenarios
SCN-PAY-020

### Source References
SM-PAY-011; operations-finance-controls-and-audit-boundary-model.md; booking-credit-ledger-and-activation-gate-model.md; RISK-PAY-003; OQ-PAY-008, OQ-PAY-024, OQ-PAY-028

---

## FR-PAY-016 — Credit Reservation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Credit Reservation, Payment-Pending Booking  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Scope:** Credit hold during booking confirmation

### Requirement
The system must create a Credit Reservation ledger event when a Customer uses Booking Credit in a payment-pending booking flow, reducing available credit by the reserved amount while linking the reservation to the pending booking until consumption, release or expiry.

### Business Purpose
Prevents double-spend of credit during concurrent booking attempts and aligns with Domain 10 payment-related slot holds.

### Preconditions
Booking Credit Active; Customer available balance sufficient; booking in payment-pending state.

### Trigger
Customer initiates booking confirmation using Booking Credit before final confirmation completes.

### Expected Outcome
Credit Reservation event appended — SM-PAY-005; available balance reduced; reservation state Active.

### Rules and Constraints
Reservation timeout and expiry — OQ-PAY-002; must not duplicate reservation for same booking attempt; hold must release on failure — FR-PAY-018, RISK-PAY-011.

### Financial, Audit and Trust Implications
Missing reservation enables double debit — RISK-PAY-012; customer sees reserved amount during flow; provider has no credit visibility.

### Related Scenarios
SCN-PAY-016, SCN-PAY-017

### Source References
SM-PAY-005; booking-credit-ledger-and-activation-gate-model.md; Domain 10 slot-hold-expiry-and-payment-pending-model.md; RISK-PAY-011, RISK-PAY-012; OQ-PAY-002

---

## FR-PAY-017 — Credit Debit

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Credit Debit, Credit Reservation  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Scope:** Credit application on confirmed booking

### Requirement
The system must append a Credit Debit ledger event when a booking funded by Booking Credit confirms successfully, consuming the linked Credit Reservation and recording the applied credit against the confirmed Booking without duplicate debit for the same booking.

### Business Purpose
Finalises prepaid credit application at booking commitment with ledger traceability.

### Preconditions
Active Credit Reservation for booking; booking confirmation succeeds including Domain 10 recheck.

### Trigger
Successful booking confirmation with Booking Credit payment method.

### Expected Outcome
Reservation transitions to Consumed; Credit Debit event appended; Customer Payment Obligation satisfied per credit-applied rules; platform-collected flow may trigger fee and settlement evaluation — future — FR-PAY-003.

### Rules and Constraints
No duplicate debit for same booking — RISK-PAY-012; debit only after successful confirmation; failed confirmation must not debit — FR-PAY-018.

### Financial, Audit and Trust Implications
Duplicate debit causes customer financial harm — RISK-PAY-012; debit linked to booking for refund evaluation — FR-PAY-021; provider may see credit-funded label when active.

### Related Scenarios
SCN-PAY-015, SCN-PAY-018

### Source References
SM-PAY-005; booking-credit-ledger-and-activation-gate-model.md; RISK-PAY-012; payment-collection-platform-fee-provider-settlement-model.md

---

## FR-PAY-018 — Credit Release

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Credit Release, Credit Reservation  
**Primary Actor:** System  
**Supporting Actors:** —  
**Scope:** Reservation release without purchase refund

### Requirement
The system must append a Credit Release ledger event when a payment-pending booking fails, expires, or is abandoned, restoring reserved credit to available balance without refunding purchased credit to an external payment source.

### Business Purpose
Distinguishes temporary hold release from monetary refund and prevents stranded reservations — RISK-PAY-011.

### Preconditions
Active Credit Reservation exists for booking; booking did not confirm successfully.

### Trigger
Booking confirmation failure, slot hold expiry, or payment-pending timeout per Domain 10.

### Expected Outcome
Credit Release event appended — SM-PAY-006; reservation state Released or Expired; available balance restored; no Credit Refund event unless separate refund policy applies.

### Rules and Constraints
Credit Release ≠ Credit Refund — `DECIDED`; must run on every failed confirmation path with reservation; release pairs auditable with reservation — SM-PAY-005.

### Financial, Audit and Trust Implications
Unreleased hold locks customer funds — RISK-PAY-011; customer sees restored balance; confusion with refund prevented — RISK-PAY-009.

### Related Scenarios
SCN-PAY-017, SCN-PAY-022

### Source References
SM-PAY-005, SM-PAY-006; refund-credit-release-and-cancellation-boundary-model.md; RISK-PAY-009, RISK-PAY-011

---

## FR-PAY-019 — Credit Refund

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Credit Refund, Refund Policy  
**Primary Actor:** Operations Finance  
**Supporting Actors:** Customer, System  
**Scope:** Purchased credit return

### Requirement
The system must process return of purchased Booking Credit only through immutable Credit Refund ledger events executed after refund eligibility approval per policy, never through manual balance overwrite.

### Business Purpose
Provides governed money-outcome for purchased credit distinct from reservation release.

### Preconditions
Credit Refund case approved — SM-PAY-007; Customer holds debited or available purchased credit per policy.

### Trigger
Approved credit refund from cancellation outcome — FR-PAY-020 — or standalone refund request.

### Expected Outcome
Credit Refund ledger event appended; refund lifecycle state Executed; customer balance increased per policy; external money movement handled per approved payment provider rules — future.

### Rules and Constraints
Credit refund policy — OQ-PAY-006; refund timing and destination — OQ-PAY-019, OQ-PAY-020; distinct from Credit Release — FR-PAY-018.

### Financial, Audit and Trust Implications
Untracked refund corrupts ledger — RISK-PAY-003; approval chain auditable; provider notified when booking-related per policy.

### Related Scenarios
SCN-PAY-021, SCN-PAY-022, SCN-PAY-024

### Source References
SM-PAY-007; refund-credit-release-and-cancellation-boundary-model.md; RISK-PAY-003, RISK-PAY-009; OQ-PAY-006, OQ-PAY-019, OQ-PAY-020

---

## FR-PAY-020 — Cancellation Refund Separation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Cancellation, Refund  
**Primary Actor:** System  
**Supporting Actors:** Customer, Provider Owner  
**Scope:** Independent booking and money outcomes

### Requirement
The system must treat Booking cancellation and Refund as independent outcomes, where cancellation terminates the reservation per Domain 10 without automatically creating a refund obligation or ledger refund event.

### Business Purpose
Prevents incorrect automatic payouts and aligns customer expectations with payment source and policy.

### Preconditions
Booking in cancellable state; cancellation policy snapshot stored — Domain 10.

### Trigger
Customer or Provider initiates cancellation.

### Expected Outcome
Booking cancellation recorded; refund evaluation invoked separately — FR-PAY-021; Pay at Venue cancellation usually yields no platform refund — `DECIDED`.

### Rules and Constraints
Cancelled booking does not imply refund due — `DECIDED`; completed booking does not imply payment collected — Domain 10; provider cancel recovery — OQ-PAY-011.

### Financial, Audit and Trust Implications
Cancellation-triggered refund causes wrongful payout — RISK-PAY-009; customer receives cancellation confirmation separate from refund status.

### Related Scenarios
SCN-PAY-021, SCN-PAY-023, SCN-PAY-030

### Source References
refund-credit-release-and-cancellation-boundary-model.md; Domain 10; RISK-PAY-009; OQ-PAY-011

---

## FR-PAY-021 — Refund Eligibility Evaluation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Refund Eligibility, Payment Source  
**Primary Actor:** System  
**Supporting Actors:** Operations Finance, Customer  
**Scope:** Refund decision engine boundary

### Requirement
The system must evaluate refund eligibility separately from cancellation using applicable cancellation policy snapshot, payment source, payment collection state, refund policy, and provider or platform cancellation responsibility before creating any Refund or Credit Refund ledger event.

### Business Purpose
Ensures refunds follow policy and payment facts rather than booking state alone.

### Preconditions
Cancellation occurred or Customer submitted refund request; payment and policy context available.

### Trigger
Cancellation completes or Customer requests refund review — SM-PAY-008.

### Expected Outcome
Eligibility outcome Approved, Rejected or Requires Review recorded; eligible cases proceed to FR-PAY-019 or general refund execution; ineligible cases notify Customer with reason per policy.

### Rules and Constraints
Pay at Venue usually no platform refund unless platform collected funds — `DECIDED`; no manual balance overwrite — `DECIDED`; exception process — OQ-PAY-008.

### Financial, Audit and Trust Implications
Wrong eligibility causes financial loss or customer harm — RISK-PAY-009; Operations reviews ambiguous cases — FR-PAY-025; full case history retained — FR-PAY-028.

### Related Scenarios
SCN-PAY-022, SCN-PAY-023, SCN-PAY-024

### Source References
SM-PAY-007, SM-PAY-008; refund-credit-release-and-cancellation-boundary-model.md; RISK-PAY-009; OQ-PAY-008, OQ-PAY-011, OQ-PAY-019, OQ-PAY-020

---

## FR-PAY-022 — Provider Finance Summary Visibility

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Provider Finance Summary, Booking Value  
**Primary Actor:** Provider Owner  
**Supporting Actors:** Finance Access, Manager  
**Scope:** V1 permitted finance summaries

### Requirement
The system must expose operational finance summaries in Provider App for authorised roles including sales today, upcoming booking value, completed booking value, Pay at Venue due or recorded status, Booking Credit-funded booking status when credit is active, platform fee summary where valid, payout status when future settlement applies, and basic export request initiation for Finance Access.

### Business Purpose
Gives providers operational visibility without a full accounting system.

### Preconditions
User holds role with finance visibility per Domain 07; data scoped to organisation and branch assignment.

### Trigger
Authorised user opens finance summary or export request.

### Expected Outcome
Summary metrics displayed within role scope; restricted detail not exposed to unauthorised roles — FR-PAY-023, FR-PAY-024.

### Rules and Constraints
Summary only — not full ledger — FR-PAY-026; Booking Value is operational not verified platform revenue for Pay at Venue — FR-PAY-029; export audit — provider-finance-visibility-and-role-scope-model.md.

### Financial, Audit and Trust Implications
Over-exposure leaks settlement and customer data — RISK-PAY-014, RISK-PAY-015; finance access auditable — `ASSUMPTION`; customer PII minimised — Domain 03.

### Related Scenarios
SCN-PAY-025, SCN-PAY-011

### Source References
provider-finance-visibility-and-role-scope-model.md; Domain 07; RISK-PAY-014, RISK-PAY-015

---

## FR-PAY-023 — Reception Finance Restriction

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Reception Role, Finance Restriction  
**Primary Actor:** System  
**Supporting Actors:** Reception  
**Scope:** Reception finance data boundary

### Requirement
The system must restrict Reception role finance visibility to operational Pay at Venue due and recorded status and branch-scoped booking value summaries required for front-desk operations, and must block Reception from settlement detail, payout status, platform fee review data, organisation-wide finance exports, and cross-branch finance aggregates beyond assigned branch.

### Business Purpose
Limits sensitive finance data to roles that require it while allowing reception payment recording.

### Preconditions
User authenticated as Reception; branch assignment exists.

### Trigger
Reception accesses finance view or restricted finance endpoint.

### Expected Outcome
Permitted operational data only; restricted data access denied and auditable.

### Rules and Constraints
Reception may record Pay at Venue payment — FR-PAY-004; settlement access forbidden — `DECIDED`; exact delegation for Manager summaries — `ASSUMPTION` in visibility matrix.

### Financial, Audit and Trust Implications
Reception settlement access creates data leak risk — RISK-PAY-015; denial events support compliance review.

### Related Scenarios
SCN-PAY-004, SCN-PAY-002

### Source References
provider-finance-visibility-and-role-scope-model.md; RISK-PAY-015; Domain 07

---

## FR-PAY-024 — Finance Access Scoped Visibility

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Finance Access, Role Scope  
**Primary Actor:** Finance Access holder  
**Supporting Actors:** Provider Owner, System  
**Scope:** Dedicated finance role visibility

### Requirement
The system must provide Finance Access as a role distinct from general Manager or Reception access, scoped to assigned organisation and branch boundaries, with permission to view permitted finance summaries, settlement and payout status when active, and initiate basic export requests, while still excluding full accounting engine capabilities defined as out of scope in FR-PAY-026.

### Business Purpose
Separates finance-sensitive access from operational staff and enables auditable delegated finance visibility.

### Preconditions
Finance Access role assigned per Domain 07; scope configuration exists.

### Trigger
Finance Access user accesses finance modules.

### Expected Outcome
Data limited to assigned scope; sensitive access logged; cross-org and cross-branch data blocked outside assignment.

### Rules and Constraints
Finance Access separate from Manager/Reception — `DECIDED`; not Platform Operations; Provider App summary boundary only.

### Financial, Audit and Trust Implications
Scope violation exposes provider competitive data — RISK-PAY-014; access audit supports incident investigation — RISK-PAY-016.

### Related Scenarios
SCN-PAY-025, SCN-PAY-004

### Source References
provider-finance-visibility-and-role-scope-model.md; Domain 07; RISK-PAY-014, RISK-PAY-016

---

## FR-PAY-025 — Operations Finance Review Controls

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Operations Finance, Dispute Review, Refund Review  
**Primary Actor:** Operations Finance  
**Supporting Actors:** Support  
**Scope:** Internal finance review actions

### Requirement
The system must support Operations Finance review of payment disputes, Booking Credit adjustments, refund requests, provider settlement cases — future — and financial exceptions, requiring authorised role, documented reason, audit event, before-and-after context, and traceable actor for every approval, rejection or execution.

### Business Purpose
Centralises high-risk finance decisions with controls separated from ordinary Support access.

### Preconditions
Case exists in reviewable state; actor holds Operations Finance permission — OQ-PAY-024.

### Trigger
Case submitted for review or escalated from Support.

### Expected Outcome
Case transitions per SM-PAY-008, SM-PAY-011, SM-PAY-012; execution produces ledger or resolution record; Support access limited to non-sensitive dispute handling where configured.

### Rules and Constraints
Uncontrolled balance editing forbidden — `DECIDED`; dual approval for high-value adjustments — OQ-PAY-028; incident escalation — OQ-PAY-027; prohibited actions in operations-finance-controls-and-audit-boundary-model.md.

### Financial, Audit and Trust Implications
Operations overreach risks unauthorised financial changes — RISK-PAY-016; complete audit chain required for regulatory and internal finance review.

### Related Scenarios
SCN-PAY-008, SCN-PAY-020, SCN-PAY-024, SCN-PAY-027

### Source References
operations-finance-controls-and-audit-boundary-model.md; SM-PAY-008, SM-PAY-011, SM-PAY-012; RISK-PAY-016; OQ-PAY-024, OQ-PAY-027, OQ-PAY-028

---

## FR-PAY-026 — No Full Accounting Provider App

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Provider App Finance, Accounting Boundary  
**Primary Actor:** System  
**Supporting Actors:** Provider Owner  
**Scope:** Provider App finance capability ceiling

### Requirement
The system must not implement full accounting capabilities in Provider App V1, including full accounting ledger, tax-reporting engine, complex invoicing workflow, manual bank reconciliation, uncontrolled accounting adjustments, month close, advanced profit and loss reporting, or multi-level commission engine.

### Business Purpose
Keeps Provider App operational and defers complex finance to Operations Console or future Provider Web Dashboard.

### Preconditions
Provider App finance module requested or designed.

### Trigger
Feature design or user navigation to finance functions.

### Expected Outcome
Only permitted summaries and actions per FR-PAY-022 available; excluded capabilities absent or blocked.

### Rules and Constraints
`OUT_OF_SCOPE` V1 per README; complex finance belongs to Operations Console — `DECIDED`; tax and invoice claims require separate legal review — OQ-PAY-022, OQ-PAY-023.

### Financial, Audit and Trust Implications
Accounting features in Provider App create unsupported tax and compliance claims — RISK-PAY-017; reduces scope creep into regulated reporting.

### Related Scenarios
SCN-PAY-025, SCN-PAY-026

### Source References
provider-finance-visibility-and-role-scope-model.md; README.md; RISK-PAY-017; OQ-PAY-022, OQ-PAY-023

---

## FR-PAY-027 — Future External Installment Adapter

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Installment, External Financial Provider  
**Primary Actor:** System  
**Supporting Actors:** Platform Operations  
**Scope:** Future installment boundary

### Requirement
The system must represent future installment payment capability only through an External Financial Provider Adapter where the external provider owns credit eligibility, repayment terms and collection, and the platform receives only approved payment or settlement results without building internal customer debt, lending, credit scoring or repayment-collection systems.

### Business Purpose
Enables installment product option in a future phase without the platform becoming lender or debt collector by accident.

### Preconditions
Installment capability not active in V1; adapter boundary documented.

### Trigger
Future product activation request for installment payment method.

### Expected Outcome
Integration design references adapter only; no internal debt ledger; immutable ledger and audit principles apply to platform-recorded outcomes — CAP-PAY-010.

### Rules and Constraints
`FUTURE_PHASE` and `OUT_OF_SCOPE` for internal debt — README; provider selection — OQ-PAY-026; must not bypass FR-PAY-011 audit principles.

### Financial, Audit and Trust Implications
Internal installment product triggers regulatory and credit risk — RISK-PAY-018; platform records payment result only, not loan balance.

### Related Scenarios
SCN-PAY-029

### Source References
future-payment-deposit-direct-collection-and-installment-boundaries.md; CAP-PAY-010; RISK-PAY-018; OQ-PAY-026

---

## FR-PAY-028 — Historical Financial Record Preservation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Historical Preservation, Audit Trail  
**Primary Actor:** System  
**Supporting Actors:** Operations Finance  
**Scope:** Financial record retention

### Requirement
The system must preserve historical booking financial context, payment records, dispute events, ledger events, fee rule snapshots, and refund cases permanently across cancellation, dispute resolution and organisational archival, without deletion of prior financial declarations or ledger entries.

### Business Purpose
Supports audit, dispute resolution, finance review and regulatory retention requirements without rewriting history.

### Preconditions
Financial event or snapshot created.

### Trigger
Cancellation, dispute, adjustment, provider offboarding, or archival process.

### Expected Outcome
All prior records remain queryable; corrections append new events rather than erase history; retention policy parameters — OQ-PAY-023 — govern storage implementation without deleting business history.

### Rules and Constraints
Disputed → Not Recorded transition blocked — SM-PAY-001; ledger event delete forbidden — SM-PAY-003; staging copy controls — RISK-PAY-022.

### Financial, Audit and Trust Implications
Lost financial history blocks disputes and settlements — RISK-PAY-020; customer and provider see current status derived from preserved history.

### Related Scenarios
SCN-PAY-030, SCN-PAY-008, SCN-PAY-014

### Source References
financial-concept-separation-model.md; financial-state-atlas.md; RISK-PAY-020, RISK-PAY-022; OQ-PAY-023

---

## FR-PAY-029 — Booking Value Platform Revenue Separation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Booking Value, Platform Revenue, Pay at Venue  
**Primary Actor:** System  
**Supporting Actors:** Provider Owner, Operations Finance  
**Scope:** Reporting and revenue recognition boundary

### Requirement
The system must record Booking Value for operational provider reporting while prohibiting treatment of Pay at Venue Booking Value as verified Platform Revenue in platform reporting, dashboards or settlement calculations.

### Business Purpose
Prevents revenue misstatement from provider-collected cash the platform never received.

### Preconditions
Booking confirmed with Service Value snapshot; Pay at Venue payment method.

### Trigger
Reporting aggregation, finance summary generation, or settlement eligibility evaluation.

### Expected Outcome
Booking Value available in provider operational summaries — FR-PAY-022; Platform Revenue excludes uncollected Pay at Venue booking value; fee rule snapshot preserved where platform-collected — FR-PAY-002.

### Rules and Constraints
Platform revenue must not be conflated with Booking Value — `DECIDED`; missing fee snapshot risk — RISK-PAY-023.

### Financial, Audit and Trust Implications
Revenue inflation from venue bookings misguides commercial decisions — RISK-PAY-007; Operations reporting must label Pay at Venue value as non-verified platform revenue.

### Related Scenarios
SCN-PAY-011, SCN-PAY-010

### Source References
financial-concept-separation-model.md; payment-collection-platform-fee-provider-settlement-model.md; RISK-PAY-007, RISK-PAY-023

---

## FR-PAY-030 — Payment Status Booking State Separation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Payment Status, Reservation State, Attendance State  
**Primary Actor:** System  
**Supporting Actors:** Customer, Provider Owner  
**Scope:** Cross-domain state independence

### Requirement
The system must maintain Payment status as an independent state model from Booking reservation state, Attendance state, Consultation state and Waitlist state, where no transition in non-payment domains automatically sets payment collected, due waived or refund executed.

### Business Purpose
Prevents false payment conclusions from operational booking events and supports Pay at Venue due-after-completion cases.

### Preconditions
Booking exists with separate state models per Domain 10.

### Trigger
Booking confirmation, attendance completion, cancellation, or consultation state change.

### Expected Outcome
Payment state changes only from payment-domain events; valid combinations per pay-at-venue-recording-confirmation-and-dispute-model.md preserved.

### Rules and Constraints
Domain 10 reservation-attendance-payment-and-consultation-state-separation.md; completed attendance with Pay at Venue Due is valid — SCN-PAY-009.

### Financial, Audit and Trust Implications
Conflation causes customer billing errors and dispute volume — RISK-PAY-006; audit distinguishes attendance events from payment events.

### Related Scenarios
SCN-PAY-009, SCN-PAY-001

### Source References
Domain 10 reservation-attendance-payment-and-consultation-state-separation.md; pay-at-venue-recording-confirmation-and-dispute-model.md; RISK-PAY-006; SM-PAY-002

---

## FR-PAY-031 — Platform Fee Rule Version Snapshot

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Platform Fee, Fee Rule Version  
**Primary Actor:** System  
**Supporting Actors:** Operations Finance  
**Scope:** Fee rule historical preservation

### Requirement
The system must store an explicit versioned snapshot of applicable Platform Fee rules on each Booking where platform fee calculation may apply, preserving the rule version used for historical fee review even when commercial plans or fee models change later.

### Business Purpose
Enables accurate historical fee dispute resolution and provider settlement review.

### Preconditions
Platform fee calculation applicable to booking — future platform-collected flows; fee rule catalog exists.

### Trigger
Booking confirmation or platform collection event where fee applies.

### Expected Outcome
Fee rule version identifier and parameters snapshotted on booking financial context; historical bookings retain original rule reference.

### Rules and Constraints
Exact fee model — OQ-PAY-014, OQ-PAY-015; commercial plan variance — OQ-PAY-013; apply fee only with versioned rule — FR-PAY-002.

### Financial, Audit and Trust Implications
Missing snapshot prevents settlement dispute resolution — RISK-PAY-023; Operations can reconstruct fee basis for review.

### Related Scenarios
SCN-PAY-027, SCN-PAY-011

### Source References
payment-collection-platform-fee-provider-settlement-model.md; RISK-PAY-023; OQ-PAY-013, OQ-PAY-014, OQ-PAY-015

---

## FR-PAY-032 — Provider-Collected Platform-Collected Money Separation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Provider-Collected Funds, Platform-Collected Funds  
**Primary Actor:** System  
**Supporting Actors:** Operations Finance  
**Scope:** Collection model classification

### Requirement
The system must classify and process every payment flow as either provider-collected or platform-collected, applying provider-collected rules — no automatic settlement, no assumed platform fee — for Pay at Venue and platform-collected rules — fee, payable and settlement evaluation — only for future approved flows where the platform receives funds.

### Business Purpose
Maintains correct money-flow semantics across V1 and future payment methods.

### Preconditions
Payment method assigned at booking or purchase.

### Trigger
Any collection, recording, fee or settlement processing.

### Expected Outcome
Collection model stored on financial context; downstream fee and settlement logic branches correctly per payment-collection-platform-fee-provider-settlement-model.md.

### Rules and Constraints
Pay at Venue is provider-collected — `DECIDED`; Booking Credit purchase and debit are platform-collected when active — `FUTURE_PHASE`; deposits and direct payment — CAP-PAY-002, CAP-PAY-003.

### Financial, Audit and Trust Implications
Misclassification causes wrongful settlement and revenue recognition — RISK-PAY-007, RISK-PAY-008; audit trail includes collection model on each financial event.

### Related Scenarios
SCN-PAY-010, SCN-PAY-013, SCN-PAY-028

### Source References
payment-collection-platform-fee-provider-settlement-model.md; future-payment-deposit-direct-collection-and-installment-boundaries.md; RISK-PAY-007, RISK-PAY-008; SM-PAY-009
