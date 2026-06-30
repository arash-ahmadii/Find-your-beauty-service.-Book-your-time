# Scenario and Acceptance Catalog — Payments, Booking Credit, Refunds, Provider Revenue and Finance Boundaries

**Status:** `DECIDED` (catalog format)  
**ID Prefix:** `SCN-PAY-`  
**Domain:** `11-payments-booking-credit-refunds-provider-revenue-and-finance-boundaries`

---

## SCN-PAY-001 — Customer Creates Pay at Venue Booking

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-PAY-001, FR-PAY-030, FR-PAY-032

### Goal
Create a confirmed Booking with Pay at Venue payment method and established Customer Payment Obligation.

### Preconditions
Customer Account Active; service bookable per Domain 09 and Domain 10; Pay at Venue is active V1 payment method.

### Trigger
Customer completes booking confirmation with Pay at Venue selected.

### Steps
1. Customer selects service, branch, professional and slot per Domain 10
2. Customer reviews price snapshot and Pay at Venue payment method
3. System performs final availability recheck
4. Customer confirms booking
5. System records Service Value snapshot and Customer Payment Obligation separately
6. System sets Payment status to Pay at Venue Due

### Expected Outcome
Reservation Confirmed; Service Value and Customer Payment Obligation stored independently; Payment status Due; no Payment Collection record yet; no Provider Settlement created.

### Required Side Effects
Booking financial snapshot immutable; payment obligation auditable — SM-PAY-002; reservation state independent from payment collected.

### Negative Checks
No automatic payment recorded; no Platform Fee accrual; no Provider Settlement; payment status must not be inferred from reservation confirmation alone beyond Due.

### Open Decisions
OQ-PAY-009

### Source References
SM-PAY-002; financial-concept-separation-model.md; Domain 10 SCN-BOOK; FR-PAY-001

---

## SCN-PAY-002 — Reception Records Pay at Venue Payment Received

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Reception  
**Supporting Actors:** System, Customer  
**Related Requirements:** FR-PAY-004, FR-PAY-005, FR-PAY-006, FR-PAY-008, FR-PAY-023

### Goal
Record that Pay at Venue payment was received at the branch front desk.

### Preconditions
Booking Confirmed with Pay at Venue Due; Reception user assigned to booking branch; Reception holds default recording authority.

### Trigger
Reception submits payment received for the Booking after customer pays at venue.

### Steps
1. Reception opens booking operational payment view
2. Reception records payment received with required context
3. System validates Reception authority
4. System appends payment record and audit event
5. System sends Customer payment-status notification

### Expected Outcome
Payment Collection state Recorded by Provider; audit trail contains actor, timestamp and reason if correction path used; Customer notified — FR-PAY-006.

### Required Side Effects
SM-PAY-001 transition to Recorded by Provider; Customer Payment Obligation reflects collected status per policy; no Provider Settlement.

### Negative Checks
Professional without configuration cannot record; no silent overwrite of prior records; no platform fee or settlement created.

### Open Decisions
OQ-PAY-006, OQ-PAY-009

### Source References
SM-PAY-001; pay-at-venue-recording-confirmation-and-dispute-model.md; FR-PAY-004, FR-PAY-005

---

## SCN-PAY-003 — Manager Records Pay at Venue Payment Received

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Manager  
**Supporting Actors:** System, Customer  
**Related Requirements:** FR-PAY-004, FR-PAY-005, FR-PAY-006, FR-PAY-008

### Goal
Allow a Manager to record Pay at Venue payment received for an assigned branch booking.

### Preconditions
Booking Confirmed with Pay at Venue Due; Manager scoped to booking branch.

### Trigger
Manager submits payment received record.

### Steps
1. Manager accesses branch booking list
2. Manager records payment received
3. System validates Manager authority
4. System creates auditable payment record
5. System notifies Customer of payment status

### Expected Outcome
Same payment outcome as SCN-PAY-002 with Manager as recorded actor; record stands without mandatory Customer confirmation.

### Required Side Effects
Audit event identifies Manager actor; notification dispatched; payment state independent of attendance if not yet completed.

### Negative Checks
Manager cannot access settlement detail beyond role scope — FR-PAY-023 boundary; no automatic settlement.

### Open Decisions
OQ-PAY-006

### Source References
pay-at-venue-recording-confirmation-and-dispute-model.md; FR-PAY-004, FR-PAY-005; SM-PAY-001

---

## SCN-PAY-004 — Reception Attempts Restricted Settlement Data Access

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** negative path  
**Primary Actor:** Reception  
**Supporting Actors:** System  
**Related Requirements:** FR-PAY-023, FR-PAY-024, FR-PAY-009

### Goal
Verify Reception cannot access provider settlement, payout or organisation-wide finance detail.

### Preconditions
Reception user authenticated; future or preview settlement data exists for organisation; Reception assigned to one branch.

### Trigger
Reception navigates to or requests settlement detail, payout status or cross-branch finance export.

### Steps
1. Reception attempts to open settlement review screen or export
2. System evaluates role and scope
3. System denies access
4. System logs denied access attempt where security audit applies

### Expected Outcome
Access denied; Reception retains only operational Pay at Venue due/recorded visibility for assigned branch; no settlement figures returned.

### Required Side Effects
No data leak to Reception; auditable denial; Finance Access or Owner retains access per scope.

### Negative Checks
Reception must not see payout batches, platform fee review detail or other branches' settlement data; must not bypass via API parameter manipulation without scope check.

### Open Decisions
OQ-PAY-024

### Source References
provider-finance-visibility-and-role-scope-model.md; RISK-PAY-015; FR-PAY-023, FR-PAY-024

---

## SCN-PAY-005 — Customer Receives Payment-Status Notification

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Related Requirements:** FR-PAY-006, FR-PAY-004

### Goal
Notify Customer when Provider records Pay at Venue payment received.

### Preconditions
Provider payment record created — SCN-PAY-002 or SCN-PAY-003; Customer notification channel available.

### Trigger
Successful transition to Recorded by Provider — SM-PAY-001.

### Steps
1. System detects payment recorded event
2. System composes payment-status notification with booking reference
3. System delivers notification to Customer
4. System logs notification event linked to payment record

### Expected Outcome
Customer receives notification with path to confirm or dispute; provider record already complete without waiting for Customer action.

### Required Side Effects
Notification auditable; Customer may open confirmation or dispute flows — SCN-PAY-006, SCN-PAY-007.

### Negative Checks
Notification must not state platform verified collection; must not delete or alter provider record; must not auto-confirm payment.

### Open Decisions
OQ-PAY-007

### Source References
SM-PAY-001; pay-at-venue-recording-confirmation-and-dispute-model.md; FR-PAY-006; Domain 12 boundary

---

## SCN-PAY-006 — Customer Confirms Provider-Recorded Payment

**Status:** `DECIDED`  
**Criticality:** medium  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-PAY-006, FR-PAY-008

### Goal
Allow Customer to affirm Provider-recorded payment optionally after notification.

### Preconditions
Provider payment record in Recorded by Provider state; Customer received notification — SCN-PAY-005.

### Trigger
Customer selects confirm on payment status.

### Steps
1. Customer opens booking payment status
2. Customer confirms provider record is accurate
3. System logs Customer confirmation event
4. System preserves original provider record unchanged

### Expected Outcome
Customer Confirmed affirmation logged — SM-PAY-001; provider record remains authoritative; confirmation was optional for record completion.

### Required Side Effects
Audit append for customer affirmation; no new settlement or fee events.

### Negative Checks
Confirmation must not be required for record validity; must not overwrite provider actor or timestamp; must not block future dispute if policy allows — OQ-PAY-007.

### Open Decisions
OQ-PAY-007

### Source References
SM-PAY-001; pay-at-venue-recording-confirmation-and-dispute-model.md; FR-PAY-006, FR-PAY-008

---

## SCN-PAY-007 — Customer Disputes Provider-Recorded Payment

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** exception path  
**Primary Actor:** Customer  
**Supporting Actors:** System, Provider Owner  
**Related Requirements:** FR-PAY-007, FR-PAY-008

### Goal
Dispute a Provider payment record while preserving the original declaration.

### Preconditions
Provider payment record exists; Customer is booking owner; dispute window per policy — OQ-PAY-007.

### Trigger
Customer submits payment dispute from notification or booking detail.

### Steps
1. Customer initiates dispute with case context
2. System flags dispute on payment record — SM-PAY-012
3. System preserves provider record without silent overwrite
4. Provider sees dispute flag on record
5. Case available for Operations review — SCN-PAY-008

### Expected Outcome
Payment record state Disputed; original provider declaration retained in audit history; Customer sees dispute status.

### Required Side Effects
Dispute case auditable; provider notified per policy; no automatic refund from dispute alone.

### Negative Checks
Dispute must not delete provider record; must not transition Disputed → Not Recorded — SM-PAY-001 blocked transition; must not auto-resolve without Operations.

### Open Decisions
OQ-PAY-007, OQ-PAY-008

### Source References
SM-PAY-001, SM-PAY-012; pay-at-venue-recording-confirmation-and-dispute-model.md; RISK-PAY-005; FR-PAY-007

---

## SCN-PAY-008 — Operations Reviews Pay at Venue Dispute

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** exception path  
**Primary Actor:** Operations Finance  
**Supporting Actors:** Support, Customer, Provider Owner  
**Related Requirements:** FR-PAY-025, FR-PAY-007, FR-PAY-008

### Goal
Resolve a Customer Pay at Venue payment dispute with auditable outcome.

### Preconditions
Dispute case Open or Under Review — SM-PAY-012; Operations Finance or authorised Support role.

### Trigger
Operations picks up dispute case from queue.

### Steps
1. Operations reviews provider record, customer claim and audit history
2. Operations records reason and evidence summary
3. Operations selects resolution outcome per policy — OQ-PAY-008
4. System appends resolution event without erasing provider declaration
5. Customer and Provider notified of outcome

### Expected Outcome
Dispute Resolved with outcome Customer Favoured, Provider Record Stands, or Escalated per policy; full chain preserved — FR-PAY-028.

### Required Side Effects
Before-and-after context in audit; actor traceable; historical records retained — SCN-PAY-030.

### Negative Checks
No silent overwrite; no uncontrolled balance edit; no automatic platform refund for Pay at Venue without separate eligibility — FR-PAY-021.

### Open Decisions
OQ-PAY-008

### Source References
SM-PAY-012; operations-finance-controls-and-audit-boundary-model.md; FR-PAY-025, FR-PAY-008; RISK-PAY-005

---

## SCN-PAY-009 — Booking Completes While Pay at Venue Remains Due

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** edge case  
**Primary Actor:** System  
**Supporting Actors:** Provider Owner, Customer  
**Related Requirements:** FR-PAY-030, FR-PAY-001, FR-PAY-004

### Goal
Demonstrate attendance completion does not imply payment collected for Pay at Venue.

### Preconditions
Booking Confirmed with Pay at Venue Due; attendance progresses to Completed per Domain 10.

### Trigger
Provider or system marks attendance Completed without payment recording.

### Steps
1. Customer attends appointment
2. Provider marks attendance Completed
3. System updates Attendance state only
4. Payment status remains Pay at Venue Due
5. Provider finance summary may show completed booking value with due payment

### Expected Outcome
Valid state combination: Reservation Confirmed, Attendance Completed, Payment Due; Customer Payment Obligation unchanged until recording or policy waiver — future.

### Required Side Effects
No payment collection auto-created; provider may subsequently record payment — SCN-PAY-002.

### Negative Checks
Attendance Completed must not set Payment Collected; must not create settlement; must not treat booking as paid in customer receipt without record.

### Open Decisions
OQ-PAY-009

### Source References
pay-at-venue-recording-confirmation-and-dispute-model.md; Domain 10; FR-PAY-030; RISK-PAY-006

---

## SCN-PAY-010 — Provider-Collected Payment No Automatic Settlement

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** negative path  
**Primary Actor:** System  
**Supporting Actors:** Provider Owner  
**Related Requirements:** FR-PAY-009, FR-PAY-003, FR-PAY-032

### Goal
Verify provider-collected Pay at Venue funds never create Provider Settlement automatically.

### Preconditions
Pay at Venue booking exists; provider may record collection or complete attendance.

### Trigger
Sequence of booking confirmation, attendance completion, and/or payment recording.

### Steps
1. Customer confirms Pay at Venue booking
2. Provider completes service and records payment received
3. System evaluates settlement eligibility — SM-PAY-009
4. System leaves Provider Settlement Not Applicable

### Expected Outcome
No Provider Settlement record; no platform fee accrual from venue collection; collection model classified provider-collected.

### Required Side Effects
Booking Value available for operational reporting only; settlement eligibility remains blocked — SM-PAY-009 blocked transition.

### Negative Checks
No settlement on confirmation; no settlement on completion; no commission auto-deduction from declared venue payment.

### Open Decisions
OQ-PAY-016, OQ-PAY-017, OQ-PAY-018

### Source References
SM-PAY-009; payment-collection-platform-fee-provider-settlement-model.md; FR-PAY-009; RISK-PAY-008

---

## SCN-PAY-011 — Booking Value Recorded Without Platform Revenue Claim

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** System  
**Supporting Actors:** Provider Owner, Operations Finance  
**Related Requirements:** FR-PAY-029, FR-PAY-001, FR-PAY-002

### Goal
Record Booking Value for provider operations without treating it as Platform Revenue for Pay at Venue.

### Preconditions
Pay at Venue booking confirmed with Service Value snapshot.

### Trigger
Provider finance summary or platform reporting aggregation runs.

### Steps
1. System stores Booking Value from Service Value snapshot
2. Provider summary displays completed or upcoming booking value
3. Platform revenue reporting excludes Pay at Venue booking value from verified platform revenue
4. Operations reporting labels provider-collected value distinctly

### Expected Outcome
Provider sees operational booking value; Platform Revenue metrics exclude uncollected Pay at Venue value; no fee snapshot required for Pay at Venue-only booking.

### Required Side Effects
Historical booking value preserved — FR-PAY-028; separation auditable in reporting configuration.

### Negative Checks
Booking Value must not increment Platform Revenue for Pay at Venue; must not trigger settlement eligibility.

### Open Decisions
OQ-PAY-014, OQ-PAY-015

### Source References
financial-concept-separation-model.md; FR-PAY-029; RISK-PAY-007; payment-collection-platform-fee-provider-settlement-model.md

---

## SCN-PAY-012 — Booking Credit Unavailable Before Activation

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** negative path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-PAY-010, FR-PAY-013

### Goal
Verify Booking Credit purchase and use remain blocked until activation gate passes.

### Preconditions
Booking Credit Disabled — SM-PAY-004; one or more activation criteria unsatisfied — OQ-PAY-001, OQ-PAY-003.

### Trigger
Customer attempts to purchase or apply Booking Credit.

### Steps
1. Customer navigates to credit purchase or credit payment option
2. System evaluates activation gate
3. System blocks flow with clear unavailable state
4. No ledger events created

### Expected Outcome
Booking Credit remains Disabled; no Credit Purchase, Reservation or Debit events; Pay at Venue remains available V1 method.

### Required Side Effects
Activation checklist remains incomplete in Operations view; audit of gate evaluation optional per implementation.

### Negative Checks
Must not expose withdrawable wallet UI; must not create mutable balance; must not partially enable credit without full gate — FR-PAY-010.

### Open Decisions
OQ-PAY-001, OQ-PAY-003, OQ-PAY-004

### Source References
SM-PAY-004; booking-credit-ledger-and-activation-gate-model.md; FR-PAY-010; RISK-PAY-001

---

## SCN-PAY-013 — Customer Purchases Booking Credit via Future Web Checkout

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** future path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-PAY-010, FR-PAY-032, FR-PAY-011

### Goal
Document future Booking Credit purchase through web checkout after activation without native in-app payment V1.

### Preconditions
Booking Credit Active — activation gate passed; approved payment provider selected — OQ-PAY-001; web checkout ownership defined — OQ-PAY-002.

### Trigger
Customer initiates Booking Credit purchase from eligible entry point.

### Steps
1. Customer selects credit amount within policy limits — OQ-PAY-005
2. System redirects to web checkout flow
3. Customer completes payment with external provider
4. System awaits verified callback before crediting — FR-PAY-011 boundary
5. On verification, system appends Credit Purchase ledger event — SCN-PAY-014

### Expected Outcome
Purchase completes only after verified callback; collection classified platform-collected; credit non-withdrawable — FR-PAY-013.

### Required Side Effects
Purchase pending state auditable; fraud controls per RISK-PAY-013; customer terms acknowledged — OQ-PAY-004.

### Negative Checks
No native in-app payment in V1; no credit before verification; no provider-side credit grant.

### Open Decisions
OQ-PAY-001, OQ-PAY-002, OQ-PAY-005

### Source References
CAP-PAY-001; future-payment-deposit-direct-collection-and-installment-boundaries.md; booking-credit-ledger-and-activation-gate-model.md; RISK-PAY-013

---

## SCN-PAY-014 — Verified Purchase Creates Immutable Credit Purchase Event

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** future path  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Related Requirements:** FR-PAY-011, FR-PAY-012, FR-PAY-028

### Goal
Append immutable Credit Purchase ledger event after verified payment callback.

### Preconditions
Web checkout payment verified by approved provider; Booking Credit Active.

### Trigger
Verified payment callback received and validated.

### Steps
1. System validates callback authenticity — RISK-PAY-013
2. System appends Credit Purchase ledger event with amount, timestamp and external reference
3. System derives increased available balance — FR-PAY-012
4. Customer sees updated balance and event history

### Expected Outcome
Ledger event immutable; balance equals sum of events; no mutable balance field update without event.

### Required Side Effects
Event retained permanently — FR-PAY-028; Operations can view full ledger — SM-PAY-003.

### Negative Checks
Unverified callback must not credit; event must not be deletable or editable; duplicate callback must not double-credit.

### Open Decisions
OQ-PAY-001, OQ-PAY-023

### Source References
SM-PAY-003; booking-credit-ledger-and-activation-gate-model.md; FR-PAY-011, FR-PAY-012; RISK-PAY-013

---

## SCN-PAY-015 — Customer Uses Eligible Booking Credit for Booking

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** future path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-PAY-016, FR-PAY-017, FR-PAY-013, FR-PAY-012

### Goal
Apply Booking Credit as payment method for an eligible booking flow.

### Preconditions
Booking Credit Active; Customer available balance sufficient; service and booking mode eligible per policy.

### Trigger
Customer selects Booking Credit at booking payment step.

### Steps
1. Customer selects Booking Credit payment method
2. System verifies available derived balance
3. System initiates payment-pending booking with Credit Reservation — SCN-PAY-016
4. On confirmation success, system debits credit — SCN-PAY-018
5. Customer Payment Obligation satisfied per credit-applied rules

### Expected Outcome
Booking confirmed with credit-funded indicator for provider when active; ledger shows Reservation and Debit chain; credit not transferable or withdrawable.

### Required Side Effects
Platform-collected classification for credit-funded flow — FR-PAY-032; fee and settlement evaluation may apply — future — FR-PAY-003.

### Negative Checks
Insufficient balance must block; no off-platform redemption; no duplicate debit.

### Open Decisions
OQ-PAY-002, OQ-PAY-005

### Source References
booking-credit-ledger-and-activation-gate-model.md; FR-PAY-016, FR-PAY-017; Domain 10 slot-hold-expiry-and-payment-pending-model.md

---

## SCN-PAY-016 — Credit Reservation Created for Payment-Pending Booking

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** future path  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Related Requirements:** FR-PAY-016, FR-PAY-012

### Goal
Hold credit during payment-pending booking confirmation aligned with Domain 10 slot hold.

### Preconditions
Customer selected Booking Credit; available balance covers obligation; booking in payment-pending state.

### Trigger
Customer submits booking confirmation using credit before atomic confirmation completes.

### Steps
1. System validates available balance
2. System appends Credit Reservation ledger event — SM-PAY-005
3. System reduces available balance display
4. System links reservation to pending booking and slot hold

### Expected Outcome
Reservation Active; available balance reduced by reserved amount; provider has no credit ledger visibility.

### Required Side Effects
Reservation auditable with booking reference; timeout path leads to SCN-PAY-017.

### Negative Checks
Must not debit without confirmation — SCN-PAY-018; must not reserve beyond available balance; must not leave duplicate active reservations for same booking.

### Open Decisions
OQ-PAY-002

### Source References
SM-PAY-005; FR-PAY-016; RISK-PAY-011, RISK-PAY-012; Domain 10

---

## SCN-PAY-017 — Credit Reservation Released After Failure or Expiration

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** exception path  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Related Requirements:** FR-PAY-018, FR-PAY-016

### Goal
Release reserved credit when payment-pending booking fails or slot hold expires without creating a refund of purchased credit.

### Preconditions
Active Credit Reservation linked to pending booking; confirmation failed or hold expired per Domain 10.

### Trigger
Booking confirmation failure, recheck invalid, or payment-pending timeout.

### Steps
1. System detects failed or expired pending booking
2. System appends Credit Release ledger event — SM-PAY-006
3. System marks reservation Released or Expired
4. System restores available derived balance

### Expected Outcome
Available balance restored; no Credit Refund event unless separate refund policy applies; customer can retry booking.

### Required Side Effects
Reserve/release pair auditable; slot hold released per Domain 10.

### Negative Checks
Must not leave stranded reservation — RISK-PAY-011; release must not be classified as monetary refund — RISK-PAY-009; must not debit on failure.

### Open Decisions
OQ-PAY-002, OQ-PAY-006

### Source References
SM-PAY-005, SM-PAY-006; FR-PAY-018; refund-credit-release-and-cancellation-boundary-model.md; RISK-PAY-011

---

## SCN-PAY-018 — Credit Debited After Successful Booking Confirmation

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** future path  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Related Requirements:** FR-PAY-017, FR-PAY-016, FR-PAY-012

### Goal
Consume reserved credit upon successful atomic booking confirmation.

### Preconditions
Active Credit Reservation for booking; Domain 10 confirmation and recheck succeed.

### Trigger
Booking confirmation completes successfully.

### Steps
1. System finalises reservation as Consumed
2. System appends Credit Debit ledger event
3. System links debit to confirmed booking
4. System updates payment status to satisfied per credit rules

### Expected Outcome
Single debit per booking; derived balance reflects consumption; Customer Payment Obligation satisfied.

### Required Side Effects
Provider may see credit-funded booking label; platform-collected flow may calculate fee per future rules — FR-PAY-003.

### Negative Checks
No duplicate debit for same booking — RISK-PAY-012; debit forbidden if confirmation fails.

### Open Decisions
OQ-PAY-014, OQ-PAY-016

### Source References
SM-PAY-005; FR-PAY-017; RISK-PAY-012; payment-collection-platform-fee-provider-settlement-model.md

---

## SCN-PAY-019 — Provider Attempts Manual Customer Credit Alteration

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** negative path  
**Primary Actor:** Provider Owner  
**Supporting Actors:** System  
**Related Requirements:** FR-PAY-014, FR-PAY-013, FR-PAY-011

### Goal
Block any Provider-side attempt to manually alter Customer Booking Credit.

### Preconditions
Customer holds Booking Credit balance; Provider user including Owner authenticated.

### Trigger
Provider attempts to grant, revoke, edit balance or create ledger event for customer credit.

### Steps
1. Provider initiates credit change action through any available interface
2. System evaluates actor role
3. System rejects action
4. System logs security-relevant denial where applicable

### Expected Outcome
No ledger event from Provider actor; balance unchanged; only Operations Adjustment path available — SCN-PAY-020.

### Required Side Effects
Customer credit integrity preserved; audit of denied attempt where security policy requires.

### Negative Checks
Owner cannot bypass; Reception and Manager cannot edit; no hidden mutable balance field update.

### Open Decisions
OQ-PAY-008

### Source References
FR-PAY-014; booking-credit-ledger-and-activation-gate-model.md; RISK-PAY-003; SM-PAY-003

---

## SCN-PAY-020 — Operations Controlled Credit Adjustment With Audit

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** exception path  
**Primary Actor:** Operations Finance  
**Supporting Actors:** System  
**Related Requirements:** FR-PAY-015, FR-PAY-011, FR-PAY-008

### Goal
Execute a governed Booking Credit correction with full audit evidence.

### Preconditions
Booking Credit Active or ledger exists; adjustment case with documented reason; Operations Finance authorised — OQ-PAY-024.

### Trigger
Operations submits approved Credit Adjustment for execution.

### Steps
1. Operations creates adjustment case with before-and-after context
2. Approver authorises per policy — OQ-PAY-008, OQ-PAY-028 for high value
3. System appends Credit Adjustment ledger event — SM-PAY-011
4. System derives new balance from ledger
5. Customer notified per policy — `ASSUMPTION`

### Expected Outcome
Adjustment Executed and Audited; immutable ledger event; no silent balance overwrite.

### Required Side Effects
Actor, reason, timestamp and linked case stored; Operations retains full history — FR-PAY-028.

### Negative Checks
Support role cannot execute without authority; no delete of prior events; no provider-initiated adjustment.

### Open Decisions
OQ-PAY-008, OQ-PAY-028

### Source References
SM-PAY-011; operations-finance-controls-and-audit-boundary-model.md; FR-PAY-015; RISK-PAY-003

---

## SCN-PAY-021 — Customer Cancels Booking Funded by Future Booking Credit

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** exception path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-PAY-020, FR-PAY-021, FR-PAY-019

### Goal
Cancel a credit-funded booking without automatically assuming refund outcome.

### Preconditions
Booking confirmed with Credit Debit applied; cancellation policy snapshot stored — Domain 10.

### Trigger
Customer initiates permitted cancellation.

### Steps
1. Customer cancels booking per Domain 10 rules
2. System records cancellation outcome
3. System invokes refund eligibility evaluation separately — FR-PAY-021
4. System routes eligible case to Credit Refund or Credit Release per policy — SCN-PAY-022

### Expected Outcome
Booking cancelled; refund outcome determined by policy not by cancellation alone; ineligible cancellation yields no Credit Refund.

### Required Side Effects
Cancellation and refund cases auditable; provider notified of cancellation; ledger history preserved.

### Negative Checks
Cancellation must not auto-execute Credit Refund; must not manual balance overwrite.

### Open Decisions
OQ-PAY-006, OQ-PAY-019, OQ-PAY-020

### Source References
refund-credit-release-and-cancellation-boundary-model.md; FR-PAY-020, FR-PAY-021; Domain 10; SM-PAY-007

---

## SCN-PAY-022 — System Evaluates Credit Release Versus Credit Refund

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** decision path  
**Primary Actor:** System  
**Supporting Actors:** Operations Finance  
**Related Requirements:** FR-PAY-018, FR-PAY-019, FR-PAY-021

### Goal
Choose correct ledger outcome between Credit Release and Credit Refund after cancellation or failure.

### Preconditions
Credit Reservation or Debit exists; cancellation or refund trigger occurred.

### Trigger
Refund eligibility evaluation completes — FR-PAY-021.

### Steps
1. System assesses payment source, collection state and policy snapshot
2. If pending reservation only, system appends Credit Release — FR-PAY-018
3. If purchased credit return eligible, system routes to Credit Refund approval — FR-PAY-019
4. If ineligible, system records no refund event and notifies Customer

### Expected Outcome
Correct distinct ledger event type; Release restores reserved amount without purchase refund; Refund executes only when eligible.

### Required Side Effects
Outcomes auditable; Operations reviews ambiguous cases — SCN-PAY-024; confusion between event types prevented — RISK-PAY-009.

### Negative Checks
Must not use Release when purchase refund required; must not use Refund to undo reservation without policy; must not overwrite ledger.

### Open Decisions
OQ-PAY-006, OQ-PAY-019

### Source References
refund-credit-release-and-cancellation-boundary-model.md; SM-PAY-006, SM-PAY-007; FR-PAY-018, FR-PAY-019; RISK-PAY-009

---

## SCN-PAY-023 — Provider Cancels Booking With Future Refund Eligibility

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** exception path  
**Primary Actor:** Provider Owner  
**Supporting Actors:** System, Customer  
**Related Requirements:** FR-PAY-020, FR-PAY-021

### Goal
Handle provider-initiated cancellation where customer recovery or refund may be evaluated under policy.

### Preconditions
Confirmed booking with known payment source; provider cancellation permitted per Domain 10.

### Trigger
Provider cancels booking with audited reason.

### Steps
1. Provider submits cancellation with reason
2. System records provider cancellation event
3. System evaluates refund eligibility with provider responsibility factor — OQ-PAY-011
4. System creates recovery or refund case if eligible; otherwise notifies cancellation only

### Expected Outcome
Cancellation recorded; refund outcome separate; Pay at Venue typically no platform refund unless platform collected funds.

### Required Side Effects
Customer notification; provider audit trail; historical context preserved — SCN-PAY-030.

### Negative Checks
Provider cancel must not auto-refund; must not delete financial history.

### Open Decisions
OQ-PAY-011, OQ-PAY-019

### Source References
refund-credit-release-and-cancellation-boundary-model.md; FR-PAY-020, FR-PAY-021; Domain 10; OQ-PAY-011

---

## SCN-PAY-024 — Customer Requests Refund Review

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** exception path  
**Primary Actor:** Customer  
**Supporting Actors:** Operations Finance  
**Related Requirements:** FR-PAY-021, FR-PAY-025, FR-PAY-019

### Goal
Submit a refund request for Operations Finance review with tracked case status.

### Preconditions
Booking or credit purchase exists; Customer authenticated; refund policy published when credit active.

### Trigger
Customer submits refund review request with case context.

### Steps
1. Customer opens refund request flow
2. System creates case Submitted — SM-PAY-008
3. Operations Finance reviews eligibility — FR-PAY-021
4. Operations approves or rejects with reason
5. On approval, system executes Refund or Credit Refund ledger event per source

### Expected Outcome
Case reaches Approved/Rejected/Executed with audit chain; Customer receives status updates; no manual balance overwrite.

### Required Side Effects
Approval actor and reason stored; provider notified when booking-related per policy.

### Negative Checks
Support cannot approve without authority — OQ-PAY-024; rejection must not delete purchase history.

### Open Decisions
OQ-PAY-019, OQ-PAY-020, OQ-PAY-024

### Source References
SM-PAY-008, SM-PAY-007; FR-PAY-021, FR-PAY-025; operations-finance-controls-and-audit-boundary-model.md

---

## SCN-PAY-025 — Provider Finance Access Sees Permitted Summary Data

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Finance Access holder  
**Supporting Actors:** System  
**Related Requirements:** FR-PAY-022, FR-PAY-024, FR-PAY-026

### Goal
Verify Finance Access role sees permitted operational summaries within assigned scope.

### Preconditions
Finance Access role assigned to organisation and branch scope — Domain 07; bookings and Pay at Venue records exist in scope.

### Trigger
Finance Access user opens finance summary dashboard.

### Steps
1. Finance Access user authenticates
2. System applies organisation and branch scope filter
3. System displays permitted summaries: sales today, upcoming and completed booking value, Pay at Venue status, fee summary where valid, payout status when future settlement active
4. System logs sensitive finance access where policy requires

### Expected Outcome
Summary data visible within scope; full accounting ledger and tax engine absent — FR-PAY-026; export request initiation available per policy.

### Required Side Effects
Access audit event; data outside scope hidden.

### Negative Checks
Must not expose full settlement ledger in Provider App; must not show other organisations' data; must not enable uncontrolled adjustments.

### Open Decisions
OQ-PAY-024

### Source References
provider-finance-visibility-and-role-scope-model.md; FR-PAY-022, FR-PAY-024, FR-PAY-026; Domain 07

---

## SCN-PAY-026 — Professional Attempts Restricted Organisation Finance Access

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** negative path  
**Primary Actor:** Professional  
**Supporting Actors:** System  
**Related Requirements:** FR-PAY-026, FR-PAY-005, FR-PAY-023

### Goal
Block Professional from organisation finance summaries and settlement data by default.

### Preconditions
Professional user authenticated; organisation has finance data; Professional not granted Finance Access or payment recording configuration.

### Trigger
Professional attempts finance dashboard, settlement view or organisation revenue export.

### Steps
1. Professional navigates to finance or payment administration area
2. System evaluates role defaults
3. System denies access to organisation finance aggregates
4. System optionally limits view to own appointment context only per policy — `ASSUMPTION`

### Expected Outcome
No organisation finance summary; no settlement or payout data; payment recording denied unless explicitly configured — FR-PAY-005.

### Required Side Effects
Denial auditable; Professional cannot record Pay at Venue by default.

### Negative Checks
Must not leak cross-professional revenue; must not grant export; must not bypass via deep link without authorisation check.

### Open Decisions
OQ-PAY-009, OQ-PAY-024

### Source References
provider-finance-visibility-and-role-scope-model.md; FR-PAY-005, FR-PAY-026; RISK-PAY-014; Domain 07

---

## SCN-PAY-027 — Operations Finance Reviews Future Provider Settlement Case

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** future path  
**Primary Actor:** Operations Finance  
**Supporting Actors:** Provider Owner, System  
**Related Requirements:** FR-PAY-003, FR-PAY-025, FR-PAY-031

### Goal
Review a provider settlement case for platform-collected funds without activating Pay at Venue auto-settlement.

### Preconditions
Future platform-collected booking or credit debit exists; settlement eligibility Eligible per SM-PAY-009; fee rule snapshot on booking — FR-PAY-031.

### Trigger
Settlement case enters Operations review queue.

### Steps
1. Operations opens settlement case with booking and collection evidence
2. Operations verifies platform collected funds and fee snapshot
3. Operations approves or holds settlement per policy — OQ-PAY-016, OQ-PAY-018
4. System records review outcome in settlement boundary — SM-PAY-010
5. Provider Finance Access sees payout status update when applicable

### Expected Outcome
Settlement review auditable; Pay at Venue bookings excluded; fee version traceable for dispute — RISK-PAY-024.

### Required Side Effects
Before-and-after context; actor traceability; historical fee rule preserved.

### Negative Checks
Pay at Venue case must not appear as settlement eligible; settlement without collection evidence forbidden — FR-PAY-009.

### Open Decisions
OQ-PAY-016, OQ-PAY-017, OQ-PAY-018

### Source References
SM-PAY-009, SM-PAY-010; payment-collection-platform-fee-provider-settlement-model.md; FR-PAY-003, FR-PAY-025, FR-PAY-031; RISK-PAY-024

---

## SCN-PAY-028 — Future Direct Payment Considered Without Activation

**Status:** `DECIDED`  
**Criticality:** medium  
**Scenario Type:** future path  
**Primary Actor:** Platform Operations  
**Supporting Actors:** System  
**Related Requirements:** FR-PAY-032, FR-PAY-010, FR-PAY-027

### Goal
Document that direct online payment remains a bounded future capability not active in V1.

### Preconditions
Product roadmap includes CAP-PAY-003; V1 uses Pay at Venue only.

### Trigger
Stakeholder requests direct payment activation assessment.

### Steps
1. Platform Operations reviews CAP-PAY-003 dependency checklist
2. System remains configured with direct payment Disabled
3. Design review confirms gateway adapter, slot hold, verified callback and ledger principles required
4. No native in-app payment enabled in V1

### Expected Outcome
Direct payment stays `FUTURE_PHASE`; immutable ledger and audit principles mandated before activation; collection model will be platform-collected when enabled.

### Required Side Effects
Boundary documentation updated in readiness tracking; no premature gateway selection — OQ-PAY-001.

### Negative Checks
Must not activate without legal review — OQ-PAY-003; must not bypass activation gate patterns; must not build internal debt collection.

### Open Decisions
OQ-PAY-001, OQ-PAY-003, OQ-PAY-023

### Source References
CAP-PAY-003; future-payment-deposit-direct-collection-and-installment-boundaries.md; FR-PAY-032; README.md

---

## SCN-PAY-029 — Future Installment Routed Through External Financial Provider

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** future path  
**Primary Actor:** System  
**Supporting Actors:** Platform Operations  
**Related Requirements:** FR-PAY-027, FR-PAY-032

### Goal
Ensure installment payment design uses External Financial Provider Adapter only.

### Preconditions
Installment capability assessed as `FUTURE_PHASE`; no internal lending system exists.

### Trigger
Product requests installment payment method for eligible services.

### Steps
1. Platform defines External Financial Provider Adapter boundary — CAP-PAY-010
2. External provider handles eligibility, terms and collection
3. Platform receives approved payment or settlement result only
4. Platform records outcome with immutable audit; no internal loan balance tracked

### Expected Outcome
Installment path documented; platform not lender or debt collector — `DECIDED`; ledger principles apply to recorded outcomes only.

### Required Side Effects
Risk register updated for installment scope creep — RISK-PAY-018; open decision for provider selection — OQ-PAY-026.

### Negative Checks
No internal credit scoring; no platform repayment collection; no installment activation in V1; must not bypass FR-PAY-011 audit for platform-recorded results.

### Open Decisions
OQ-PAY-026

### Source References
CAP-PAY-010; future-payment-deposit-direct-collection-and-installment-boundaries.md; FR-PAY-027; RISK-PAY-018

---

## SCN-PAY-030 — Historical Financial Records Preserved After Cancellation Dispute or Archival

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** edge case  
**Primary Actor:** System  
**Supporting Actors:** Operations Finance  
**Related Requirements:** FR-PAY-028, FR-PAY-008, FR-PAY-020

### Goal
Verify financial history survives cancellation, dispute resolution and provider archival.

### Preconditions
Booking had payment records, dispute events and/or credit ledger events; cancellation or archival process initiated.

### Trigger
Booking cancelled, dispute resolved, or provider organisation archived per Domain 07.

### Steps
1. Cancellation or archival updates operational availability flags
2. System retains all payment records, audit events, ledger events and fee snapshots
3. Operations queries historical case with full before-and-after chain
4. Corrections remain append-only without deleting provider declarations

### Expected Outcome
All financial artifacts queryable; Disputed → Not Recorded transition blocked; ledger events never deleted — FR-PAY-028.

### Required Side Effects
Retention policy parameters applied per OQ-PAY-023 without business history deletion; staging copy controls respect RISK-PAY-022.

### Negative Checks
Archival must not purge payment audit; dispute resolution must not erase provider record; cancellation must not delete ledger.

### Open Decisions
OQ-PAY-023

### Source References
FR-PAY-028; financial-state-atlas.md; RISK-PAY-020, RISK-PAY-022; operations-finance-controls-and-audit-boundary-model.md
