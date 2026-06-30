# Functional Requirements Catalog — Availability, Booking, Scheduling, Cancellation and Waitlist

**Status:** `DECIDED` (catalog format)  
**ID Prefix:** `FR-BOOK-`  
**Domain:** `10-availability-booking-scheduling-cancellation-and-waitlist-model`

---

## FR-BOOK-001 — Calculated Availability

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Calculated Availability, Bookable Slot, Availability Inputs  
**Primary Actor:** System  
**Supporting Actors:** Customer, Provider Owner  
**Scope:** Availability calculation

### Requirement
The system must calculate bookable availability as a product outcome from valid applicable inputs including Branch operational hours, Professional working schedule, Professional capability, Provider Organisation state, Branch state, Service Offering state and booking mode, selected services and add-ons, total service duration, booking horizon, minimum lead time, existing confirmed bookings, active payment-related slot holds, schedule exceptions, approved leave or blocked time, and client eligibility match.

### Business Purpose
Prevents false bookability and ensures slots reflect real operational capacity.

### Preconditions
Branch exists with operational context; Service Offering satisfies Domain 09 bookable preconditions.

### Trigger
Customer or system requests availability for a valid booking context.

### Expected Outcome
Bookable slots returned only when all inputs validate; no slots when any required input invalidates the interval.

### Rules and Constraints
Availability is not a manually typed field; branch open alone does not imply service bookable; professional assigned to branch alone does not imply bookable; indicative discovery availability may differ from final slots — Domain 08; slot increment and buffer policy — OQ-BOOK-001, OQ-BOOK-002; branch capacity — OQ-BOOK-003, OQ-BOOK-004; freshness threshold — OQ-BOOK-022.

### Failure or Blocked Conditions
No slots when service Consultation Required without conversion; no slots for paused provider, branch or offering; no slots inside lead time or beyond horizon.

### Trust, Audit and Operational Implications
False availability damages customer trust and causes concurrent conflicts — RISK-BOOK-002; stale search/map display must trigger recheck at booking — Domain 08 FR-MAP.

### Related Scenarios
SCN-BOOK-007, SCN-BOOK-008, SCN-BOOK-031, SCN-BOOK-032

### Source References
SM-BOOK-001; availability-calculation-and-bookable-slot-model.md; RISK-BOOK-002; OQ-BOOK-001, OQ-BOOK-002, OQ-BOOK-022

---

## FR-BOOK-002 — Final Availability Recheck

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Availability Recheck, Source of Truth, Indicative Availability  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Scope:** Booking confirmation

### Requirement
The system must perform mandatory final availability recheck at booking confirmation, waitlist offer acceptance, and walk-in capacity validation, treating the booking and availability source of truth as authoritative over any prior indicative display from Map, Search, Provider Profile or booking entry.

### Business Purpose
Ensures customers receive accurate outcomes at commitment and prevents silent contradiction with discovery surfaces.

### Preconditions
Customer has selected slot and completed booking composition; booking attempt reaches confirmation boundary.

### Trigger
Customer submits Pay at Venue confirmation, accepts waitlist offer, or provider initiates walk-in capacity check.

### Expected Outcome
Recheck completes with Valid or Invalid outcome; Invalid blocks confirmation with conflict messaging and alternatives where available.

### Rules and Constraints
Recheck evaluates same inputs as calculated availability at confirmation instant; browsing and slot selection do not substitute for recheck; consultation conversion requires recheck — SM-BOOK-011.

### Failure or Blocked Conditions
Confirmation proceeds without recheck forbidden; stale indicative availability must not bypass recheck — RISK-BOOK-002.

### Trust, Audit and Operational Implications
Customer trust at commitment point; audit log of recheck outcome on booking attempt.

### Related Scenarios
SCN-BOOK-009, SCN-BOOK-010, SCN-BOOK-035, SCN-BOOK-037

### Source References
SM-BOOK-001, SM-BOOK-011; availability-calculation-and-bookable-slot-model.md; RISK-BOOK-002

---

## FR-BOOK-003 — V1 Booking Composition

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Booking Composition, Appointment Recipient, Continuous Time Block  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Booking creation

### Requirement
The system must allow V1 Booking creation only when composition includes exactly one Provider Organisation, one Branch or bookable location, one assigned Professional, one Appointment Recipient — Domain 07, and one continuous appointment time block.

### Business Purpose
Defines V1 scope boundary and prevents unsupported multi-entity bookings.

### Preconditions
Customer Account Active; Domain 09 bookable service option valid; recipient defined where required.

### Trigger
Customer initiates booking confirmation with selected composition.

### Expected Outcome
Booking composition validated; invalid composition rejected before confirmation.

### Rules and Constraints
May include one primary service, additional compatible services, and valid simple add-ons within same org, branch, professional and continuous block — Domain 09; multi-professional, multi-branch, multi-recipient, group and cross-branch composition forbidden — OUT_OF_SCOPE V1 — RISK-BOOK-025.

### Failure or Blocked Conditions
Booking without recipient blocked; placeholder professional blocked — FR-BOOK-008; discontinuous time blocks forbidden.

### Trust, Audit and Operational Implications
Scope integrity; audit of composition at confirmation.

### Related Scenarios
SCN-BOOK-001, SCN-BOOK-004, SCN-BOOK-038

### Source References
SM-BOOK-003; booking-composition-confirmation-and-concurrency-model.md; Domain 07 FR-IDORG; RISK-BOOK-025

---

## FR-BOOK-004 — Multiple Compatible Services Composition

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Service Composition, Professional Capability, Continuous Block  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Booking composition

### Requirement
The system must allow inclusion of multiple compatible services in one V1 Booking when all services are valid for the same Provider Organisation, Branch, assigned Professional, and fit within one continuous calculated time block.

### Business Purpose
Supports realistic bundled appointments without multi-professional complexity.

### Preconditions
Primary service selected; additional services configured as compatible; professional capable of all services.

### Trigger
Customer adds compatible secondary service to booking composition.

### Expected Outcome
Total duration and price reflect all services; booking blocked if any service invalid for context.

### Rules and Constraints
All services must satisfy Domain 09 instant booking preconditions; duration sum feeds availability — FR-SVC-022.

### Failure or Blocked Conditions
Incompatible service for professional or branch blocked; services requiring different professionals blocked — OUT_OF_SCOPE V1.

### Trust, Audit and Operational Implications
Accurate duration for slot calculation — RISK-BOOK-004.

### Related Scenarios
SCN-BOOK-004

### Source References
booking-composition-confirmation-and-concurrency-model.md; Domain 09 add-ons-packages-and-service-composition-model.md

---

## FR-BOOK-005 — Add-on Duration and Price Effects

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Add-on, Duration Sum, Price Snapshot  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Booking composition

### Requirement
The system must apply valid simple add-on price and duration effects to booking composition totals and availability calculation when add-ons are selected under Domain 09 compatibility rules.

### Business Purpose
Ensures slot length and disclosed totals match actual service delivery time.

### Preconditions
Parent service selected; add-on Active with defined price and duration impact.

### Trigger
Customer selects valid add-on in booking flow.

### Expected Outcome
Updated price and duration totals available before confirmation; availability uses total duration including add-ons.

### Rules and Constraints
Add-on must not be selectable without parent; incompatible add-ons blocked — Domain 09 FR-SVC-023; duration mismatch causes false availability — RISK-BOOK-004.

### Failure or Blocked Conditions
Add-on extending beyond available window blocked at recheck.

### Trust, Audit and Operational Implications
Price and duration included in confirmation snapshot — FR-BOOK-038; Domain 09 FR-SVC-027.

### Related Scenarios
SCN-BOOK-005, SCN-BOOK-006

### Source References
Domain 09 FR-SVC-022, FR-SVC-023; RISK-BOOK-004

---

## FR-BOOK-006 — Specific Professional Booking

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Professional Selection, Capability Validation  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Professional selection

### Requirement
The system must allow a Customer to book with a specifically selected Professional and must validate that Professional's current service capability, Branch assignment, schedule, slot availability, and client eligibility before confirmation.

### Business Purpose
Honours customer professional preference with full operational validation.

### Preconditions
Customer selects specific Professional; professional member of organisation with branch assignment.

### Trigger
Customer chooses named Professional in booking flow.

### Expected Outcome
Booking proceeds only when selected Professional passes all eligibility checks for slot and services.

### Rules and Constraints
Professional must appear bookable only with explicit capability — Domain 09 FR-SVC-005; assignment ranking not applicable.

### Failure or Blocked Conditions
Unavailable professional at slot blocked with conflict outcome and alternatives.

### Trust, Audit and Operational Implications
Customer sees selected professional name before and after confirmation.

### Related Scenarios
SCN-BOOK-001, SCN-BOOK-007, SCN-BOOK-008

### Source References
SM-BOOK-003; professional-selection-assignment-and-capacity-model.md; Domain 09 FR-SVC-005

---

## FR-BOOK-007 — Any Suitable Professional Booking

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Professional Pool, Delegated Selection  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Professional selection

### Requirement
The system must allow a Customer to book using any suitable Professional mode, building an eligible professional pool and assigning one real eligible Professional before booking confirmation.

### Business Purpose
Provides flexibility when customer has no professional preference.

### Preconditions
At least one eligible professional exists for service, branch, slot and eligibility.

### Trigger
Customer selects any suitable Professional option.

### Expected Outcome
System assigns one eligible Professional from pool before confirmation; assigned name disclosed before confirm.

### Rules and Constraints
Pool excludes professionals failing capability, schedule, leave, overlap or eligibility checks; ranking logic — OQ-BOOK-018.

### Failure or Blocked Conditions
No eligible professional in pool blocks confirmation with recovery options.

### Trust, Audit and Operational Implications
System assignment auditable when customer did not choose — RISK-BOOK-003.

### Related Scenarios
SCN-BOOK-002, SCN-BOOK-003

### Source References
professional-selection-assignment-and-capacity-model.md; OQ-BOOK-018; RISK-BOOK-003

---

## FR-BOOK-008 — Real Professional Assignment

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Professional Assignment, Placeholder Prohibition  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Scope:** Booking confirmation

### Requirement
The system must never create a confirmed Booking with an unassigned, placeholder or synthetic Professional identifier; the assigned Professional must be a real eligible person visible in confirmed booking details.

### Business Purpose
Prevents operational chaos and customer disappointment at appointment time.

### Preconditions
Booking confirmation attempt in progress.

### Trigger
Atomic confirmation validation executes.

### Expected Outcome
Confirmed booking contains real assigned Professional ID and display name; assignment recorded as customer-selected or system-assigned.

### Rules and Constraints
Assignment must not bypass eligibility, branch context, availability or provider rules; mid-flow capability loss fails recheck.

### Failure or Blocked Conditions
Confirmation with missing or placeholder professional forbidden — RISK-BOOK-003.

### Trust, Audit and Operational Implications
Provider operations depend on accurate assignment; audit trail for system assignment.

### Related Scenarios
SCN-BOOK-003, SCN-BOOK-001

### Source References
SM-BOOK-003; professional-selection-assignment-and-capacity-model.md; RISK-BOOK-003

---

## FR-BOOK-009 — Atomic Pay at Venue Confirmation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Pay at Venue, Atomic Confirmation, Reservation Status  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Booking confirmation

### Requirement
The system must recheck availability at final Pay at Venue confirmation and create the Booking atomically such that successful confirmation immediately results in Reservation Status Confirmed with capacity consumed.

### Business Purpose
Pay at Venue is the V1 default booking path without payment-pending holds.

### Preconditions
Valid booking composition; customer at confirmation step; Pay at Venue payment path.

### Trigger
Customer submits final Pay at Venue confirmation.

### Expected Outcome
Single atomic outcome: Confirmed reservation with snapshot or clear conflict failure with no partial booking.

### Rules and Constraints
No broad slot hold during browse or selection; native in-app payment OUT_OF_SCOPE V1; service and policy snapshots captured — FR-BOOK-038.

### Failure or Blocked Conditions
Slot invalid at recheck blocks creation; concurrent loss handled by FR-BOOK-010.

### Trust, Audit and Operational Implications
Customer receives definitive confirmed or conflict outcome; audit of confirmation event.

### Related Scenarios
SCN-BOOK-011, SCN-BOOK-014

### Source References
SM-BOOK-003; booking-composition-confirmation-and-concurrency-model.md; slot-hold-expiry-and-payment-pending-model.md

---

## FR-BOOK-010 — Concurrency Conflict Prevention

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Concurrent Booking, Double Booking Prevention  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Scope:** Booking confirmation

### Requirement
The system must prevent concurrent booking confirmation attempts from producing two valid confirmed bookings for the same constrained professional capacity interval.

### Business Purpose
Protects operational integrity under simultaneous customer demand.

### Preconditions
Two or more customers attempt confirmation for overlapping capacity.

### Trigger
Simultaneous or near-simultaneous confirmation requests for same slot.

### Expected Outcome
Exactly one confirmation succeeds; others receive conflict outcome with alternatives where available.

### Rules and Constraints
Atomic validation at confirmation; professional cannot be double-booked for overlapping intervals; branch open does not multiply professional capacity V1.

### Failure or Blocked Conditions
Second confirmation for same constrained slot blocked — RISK-BOOK-001.

### Trust, Audit and Operational Implications
Critical trust and operations risk — RISK-BOOK-001; clear customer messaging on conflict.

### Related Scenarios
SCN-BOOK-009, SCN-BOOK-010

### Source References
SM-BOOK-003; booking-composition-confirmation-and-concurrency-model.md; RISK-BOOK-001

---

## FR-BOOK-011 — Idempotent Booking Confirmation

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Idempotency, Retry Safety  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Scope:** Booking confirmation

### Requirement
The system must preserve idempotency and retry safety for high-risk booking confirmation operations such that duplicate submit or client retry returns the existing confirmed booking or clear status without creating a duplicate booking.

### Business Purpose
Prevents duplicate appointments from network retries or double-tap.

### Preconditions
Customer has submitted confirmation request with idempotency key or equivalent client token — ASSUMPTION implementation phase.

### Trigger
Duplicate confirmation submit or client retry after timeout.

### Expected Outcome
Same confirmed booking returned or unchanged clear failure status; no second booking record.

### Rules and Constraints
Idempotency applies to Pay at Venue confirmation and future payment-success confirmation paths; payment success with confirm failure requires escalation and retry — RISK-BOOK-024.

### Failure or Blocked Conditions
Duplicate confirmed bookings for same attempt forbidden.

### Trust, Audit and Operational Implications
Operational safety for mobile clients; audit links retries to original attempt.

### Related Scenarios
SCN-BOOK-009, SCN-BOOK-014

### Source References
booking-composition-confirmation-and-concurrency-model.md; RISK-BOOK-001, RISK-BOOK-024

---

## FR-BOOK-012 — Payment-Related Temporary Hold

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Slot Hold, Payment-Pending Flow  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Scope:** Future payment flows

### Requirement
The system must allow creation of payment-related temporary slot holds only for future payment-pending flows such as web checkout, booking credit, deposit or online payment, and must not create holds during ordinary browsing or slot selection including Pay at Venue V1.

### Business Purpose
Reserves capacity during payment without corrupting browse behaviour.

### Preconditions
Customer entered future payment-pending booking flow — FUTURE_PHASE enabled path.

### Trigger
Payment-pending flow starts after slot selection.

### Expected Outcome
Active hold created with explicit expiration; capacity reduced while hold active.

### Rules and Constraints
Hold not used for Pay at Venue V1, waitlist, or browse — OUT_OF_SCOPE for broad holds; hold duration — OQ-BOOK-016; visibility — OQ-BOOK-017.

### Failure or Blocked Conditions
Hold creation on browse or ordinary Pay at Venue selection blocked.

### Trust, Audit and Operational Implications
Inventory accuracy — RISK-BOOK-005, RISK-BOOK-006; separate from confirmed booking — SM-BOOK-002.

### Related Scenarios
SCN-BOOK-012

### Source References
SM-BOOK-002; slot-hold-expiry-and-payment-pending-model.md; OQ-BOOK-016, OQ-BOOK-017; RISK-BOOK-024

---

## FR-BOOK-013 — Hold Expiry and Release

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Hold Release, Hold Expiry  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Scope:** Slot hold lifecycle

### Requirement
The system must release payment-related slot holds on payment failure, explicit abandonment, hold timeout expiration, or successful conversion to confirmation, and must not leave expired holds blocking availability.

### Business Purpose
Prevents ghost inventory lock from abandoned payment flows.

### Preconditions
Active slot hold exists.

### Trigger
Payment fails, timeout elapses, customer abandons flow, or confirmation succeeds.

### Expected Outcome
Hold transitions to Released or Expired; capacity available for booking again.

### Rules and Constraints
Background worker responsible for expiry release — ASSUMPTION; orphan hold cleanup required.

### Failure or Blocked Conditions
Expired hold still blocking slot forbidden — RISK-BOOK-006; hold not released after expiry — RISK-BOOK-005.

### Trust, Audit and Operational Implications
Availability integrity; observability of hold lifecycle events.

### Related Scenarios
SCN-BOOK-013

### Source References
SM-BOOK-002; slot-hold-expiry-and-payment-pending-model.md; RISK-BOOK-005, RISK-BOOK-006

---

## FR-BOOK-014 — Separate Reservation Status

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Reservation Status, State Separation  
**Primary Actor:** System  
**Supporting Actors:** Customer, Provider Owner  
**Scope:** Reservation state

### Requirement
The system must maintain Reservation Status as a separate product model with V1 values Confirmed, Cancelled and Expired, distinct from Attendance, Payment, Consultation and Waitlist status.

### Business Purpose
Prevents incorrect customer communication and reporting from state conflation.

### Preconditions
Booking or reservation process exists.

### Trigger
Confirmation, cancellation, or reservation process timeout.

### Expected Outcome
Reservation status reflects booking commitment only; transitions auditable.

### Rules and Constraints
Pay at Venue becomes Confirmed only after atomic success; Expired for failed confirmation boundary; Cancelled retains history — SM-BOOK-003; payment state must not be reservation status — RISK-BOOK-007.

### Failure or Blocked Conditions
Using Payment Failed or Paid as reservation status forbidden.

### Trust, Audit and Operational Implications
Customer and provider see correct booking commitment state.

### Related Scenarios
SCN-BOOK-011, SCN-BOOK-015, SCN-BOOK-038

### Source References
SM-BOOK-003; reservation-attendance-payment-and-consultation-state-separation.md; RISK-BOOK-007

---

## FR-BOOK-015 — Separate Attendance Status

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Attendance Status, Service Delivery  
**Primary Actor:** Authorised Provider Staff  
**Supporting Actors:** Customer  
**Scope:** Attendance state

### Requirement
The system must maintain Attendance and Service Delivery Status as a separate product model with V1 values Expected, Checked In, In Service, Completed, Customer No-show and Provider No-show, distinct from Reservation and Payment status.

### Business Purpose
Tracks service delivery without conflating visit outcome with booking or payment.

### Preconditions
Reservation Status Confirmed.

### Trigger
Appointment time approaches; provider records attendance transitions.

### Expected Outcome
Attendance status reflects delivery lifecycle; terminal states immutable.

### Rules and Constraints
Attendance must not be used as reservation status; completion does not imply payment received — SM-BOOK-004; V1 no automatic penalties from no-show — OUT_OF_SCOPE V1.

### Failure or Blocked Conditions
Marking Completed as Reservation Status forbidden — RISK-BOOK-008.

### Trust, Audit and Operational Implications
Operations workflow; review eligibility boundary — OQ-BOOK-025.

### Related Scenarios
SCN-BOOK-021, SCN-BOOK-022, SCN-BOOK-023, SCN-BOOK-024, SCN-BOOK-025

### Source References
SM-BOOK-004; no-show-check-in-completion-and-walk-in-model.md; RISK-BOOK-008

---

## FR-BOOK-016 — Separate Payment Status

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Payment Status, Pay at Venue, Finance Boundary  
**Primary Actor:** System  
**Supporting Actors:** Finance flows — Domain 11  
**Scope:** Payment state

### Requirement
The system must maintain Payment Status as a separate product model with examples including Pay at Venue Due, Credit Reserved, Credit Debited, Paid, Payment Failed, Partially Refunded and Refunded, without using payment state as Booking or Reservation status.

### Business Purpose
Separates money settlement from appointment commitment for Domain 11 integration.

### Preconditions
Confirmed reservation exists.

### Trigger
Payment events occur at venue or through future finance flows.

### Expected Outcome
Payment status tracked independently; Completed attendance may coexist with Pay at Venue Due.

### Rules and Constraints
Detailed finance implementation belongs to Domain 11; refund policy — OQ-BOOK-012; native in-app payment OUT_OF_SCOPE V1.

### Failure or Blocked Conditions
Payment state transition must not directly set Reservation Status — RISK-BOOK-007.

### Trust, Audit and Operational Implications
Finance reporting accuracy; customer payment labels per policy.

### Related Scenarios
SCN-BOOK-014, SCN-BOOK-023

### Source References
SM-BOOK-005; reservation-attendance-payment-and-consultation-state-separation.md; RISK-BOOK-007, RISK-BOOK-008

---

## FR-BOOK-017 — Separate Consultation Status

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Consultation Status, Conversion Boundary  
**Primary Actor:** Customer  
**Supporting Actors:** Authorised Provider Staff  
**Scope:** Consultation boundary

### Requirement
The system must treat Consultation Status as governed by Domain 09 separately from Reservation Status, and must only allow conversion to booking entry after explicit customer acceptance of a valid consultation proposal, with Confirmed reservation created only after atomic booking confirmation completes.

### Business Purpose
Prevents bookings from consultation without accepted terms.

### Preconditions
Consultation Required service or accepted consultation proposal — Domain 09.

### Trigger
Customer accepts consultation proposal and enters booking flow.

### Expected Outcome
Consultation Accepted linked to booking attempt; Confirmed reservation only after SM-BOOK-011 success.

### Rules and Constraints
Unaccepted or expired proposal must not create booking — Domain 09 RISK-SVC-012; consultation terms preserved in snapshot.

### Failure or Blocked Conditions
Auto-conversion without acceptance blocked; consultation accepted treated as confirmed booking blocked.

### Trust, Audit and Operational Implications
Audit trail linking consultation terms to booking — SCN-BOOK-037.

### Related Scenarios
SCN-BOOK-037

### Source References
SM-BOOK-011; Domain 09 FR-SVC-021; reservation-attendance-payment-and-consultation-state-separation.md

---

## FR-BOOK-018 — Separate Waitlist Status

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Waitlist Status, Waitlist Entry  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Waitlist state

### Requirement
The system must maintain Waitlist Status as a separate product model distinct from Reservation Status, with waitlist entries never treated as confirmed bookings or slot pre-holds.

### Business Purpose
Prevents waitlist interest from consuming booking inventory incorrectly.

### Preconditions
Waitlist capability documented; activation deferred until core booking stable — ASSUMPTION.

### Trigger
Customer joins waitlist or receives waitlist offer.

### Expected Outcome
Waitlist states reflect interest and offer lifecycle only; no Confirmed reservation without acceptance and confirmation.

### Rules and Constraints
No pre-hold on join — SM-BOOK-010; no auto-booking — FR-BOOK-037.

### Failure or Blocked Conditions
Waitlist Active treated as Confirmed booking forbidden — RISK-BOOK-014.

### Trust, Audit and Operational Implications
Customer sees own waitlist status; provider sees aggregate queue per policy.

### Related Scenarios
SCN-BOOK-033, SCN-BOOK-034, SCN-BOOK-035, SCN-BOOK-036

### Source References
SM-BOOK-010; waitlist-match-offer-and-acceptance-model.md; RISK-BOOK-014, RISK-BOOK-015

---

## FR-BOOK-019 — Customer Cancellation Before Cutoff

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Customer Cancellation, Policy Cutoff  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Cancellation

### Requirement
The system must allow a Customer to self-cancel a Confirmed booking only before the applicable cancellation policy cutoff preserved in the booking policy snapshot.

### Business Purpose
Balances customer flexibility with provider operational certainty.

### Preconditions
Reservation Confirmed; current time before policy cutoff; policy disclosed at confirmation.

### Trigger
Customer initiates cancellation.

### Expected Outcome
Reservation Status becomes Cancelled; actor, timestamp and policy context recorded; capacity released.

### Rules and Constraints
Cancellation reason taxonomy — OQ-BOOK-010; cancellation does not assume automatic refund — Domain 11 OQ-BOOK-012.

### Failure or Blocked Conditions
Self-cancellation after cutoff blocked — SCN-BOOK-016.

### Trust, Audit and Operational Implications
Customer notification of cancellation; audit trail — RISK-BOOK-020.

### Related Scenarios
SCN-BOOK-015, SCN-BOOK-016

### Source References
SM-BOOK-006; cancellation-rescheduling-and-policy-snapshot-model.md; OQ-BOOK-008, OQ-BOOK-010

---

## FR-BOOK-020 — One Self-Reschedule Limit

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Customer Reschedule, Reschedule Limit  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Rescheduling

### Requirement
The system must allow a Customer to self-reschedule a Confirmed booking exactly once before the applicable reschedule policy cutoff.

### Business Purpose
Limits reschedule abuse while preserving reasonable customer flexibility.

### Preconditions
Reservation Confirmed; no prior customer self-reschedule on booking; before reschedule cutoff.

### Trigger
Customer initiates reschedule and selects new valid slot.

### Expected Outcome
Booking time updated; reschedule count incremented; prior slot released; new slot consumed after recheck.

### Rules and Constraints
Second customer-initiated reschedule requires new booking journey, authorised provider action or future exception — OQ-BOOK-009; reschedule cutoff — OQ-BOOK-009.

### Failure or Blocked Conditions
Second self-reschedule blocked — SCN-BOOK-018; RISK-BOOK-011.

### Trust, Audit and Operational Implications
Capacity moved with audit of old and new slot — SM-BOOK-007.

### Related Scenarios
SCN-BOOK-017, SCN-BOOK-018

### Source References
SM-BOOK-007; cancellation-rescheduling-and-policy-snapshot-model.md; OQ-BOOK-009; RISK-BOOK-011

---

## FR-BOOK-021 — Provider Cancellation With Reason and Audit

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Provider Cancellation, Audit, Notification  
**Primary Actor:** Authorised Provider Staff  
**Supporting Actors:** Customer  
**Scope:** Provider cancellation

### Requirement
The system must require authorised provider-side cancellation to include recorded reason, audit event, customer notification, and must not silently remove a Confirmed booking.

### Business Purpose
Protects customers from opaque provider-side appointment removal.

### Preconditions
Confirmed booking exists; actor has cancellation authority.

### Trigger
Provider initiates cancellation.

### Expected Outcome
Reservation Status Cancelled with provider actor, reason, timestamp; customer notified; recovery route per policy — OQ-BOOK-011.

### Rules and Constraints
Silent deletion forbidden; refund outcome separate — OQ-BOOK-012; RISK-BOOK-009.

### Failure or Blocked Conditions
Cancellation without reason or audit blocked; silent cancel blocked — SCN-BOOK-020.

### Trust, Audit and Operational Implications
Customer trust; support and dispute resolution; notification timing — RISK-BOOK-021.

### Related Scenarios
SCN-BOOK-019, SCN-BOOK-020

### Source References
SM-BOOK-006; cancellation-rescheduling-and-policy-snapshot-model.md; OQ-BOOK-010, OQ-BOOK-011; RISK-BOOK-009, RISK-BOOK-021

---

## FR-BOOK-022 — Policy Snapshot Preservation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Policy Snapshot, Cancellation Policy, Reschedule Policy  
**Primary Actor:** System  
**Supporting Actors:** Customer, Provider Owner  
**Scope:** Policy preservation

### Requirement
The system must disclose applicable cancellation and rescheduling policy before customer confirmation and preserve the policy applying to a booking as an immutable historical snapshot that subsequent catalogue or provider policy changes cannot alter.

### Business Purpose
Ensures fair enforcement of terms agreed at booking time.

### Preconditions
Customer reaches pre-confirmation disclosure step.

### Trigger
Booking confirmation succeeds.

### Expected Outcome
Policy snapshot stored with booking; existing bookings retain original snapshot when provider updates policy.

### Rules and Constraints
Platform defines policy boundaries; provider configures within limits; cutoff values — OQ-BOOK-008, OQ-BOOK-009; policy change after booking — RISK-BOOK-018.

### Failure or Blocked Conditions
Booking without policy snapshot forbidden — ASSUMPTION implementation phase.

### Trust, Audit and Operational Implications
Dispute resolution; customer trust in stated terms.

### Related Scenarios
SCN-BOOK-015, SCN-BOOK-038

### Source References
cancellation-rescheduling-and-policy-snapshot-model.md; RISK-BOOK-018, RISK-BOOK-019

---

## FR-BOOK-023 — No-show Recording

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Customer No-show, Provider No-show  
**Primary Actor:** Authorised Provider Staff  
**Supporting Actors:** Customer  
**Scope:** Attendance

### Requirement
The system must allow authorised provider-side roles to record Customer No-show and Provider No-show as separate attendance terminal states with actor, timestamp and audit trail.

### Business Purpose
Supports operations, support and future policy without V1 automatic penalties.

### Preconditions
Reservation Confirmed; appointment window per policy.

### Trigger
Provider records no-show outcome.

### Expected Outcome
Attendance transitions to Customer No-show or Provider No-show; reservation history preserved.

### Rules and Constraints
Customer and Provider no-show remain separate; V1 no automatic penalties, scoring or blacklist — OUT_OF_SCOPE V1; dispute process — OQ-BOOK-013; RISK-BOOK-012.

### Failure or Blocked Conditions
Conflating customer and provider no-show forbidden.

### Trust, Audit and Operational Implications
Support escalation for disputes; analytics boundary.

### Related Scenarios
SCN-BOOK-024, SCN-BOOK-025

### Source References
SM-BOOK-004; no-show-check-in-completion-and-walk-in-model.md; OQ-BOOK-013; RISK-BOOK-012

---

## FR-BOOK-024 — Check-in

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Checked In, Provider Authority  
**Primary Actor:** Authorised Provider Staff  
**Supporting Actors:** Customer  
**Scope:** Attendance

### Requirement
The system must allow authorised provider-side roles to record customer check-in, transitioning Attendance Status from Expected to Checked In with actor and timestamp audit.

### Business Purpose
Marks customer arrival for operational workflow.

### Preconditions
Reservation Confirmed; Attendance Expected; within operational check-in policy.

### Trigger
Provider performs check-in action.

### Expected Outcome
Attendance Status Checked In; audit record created.

### Rules and Constraints
Check-in authority per provider role matrix — ASSUMPTION; check-in does not change reservation status.

### Failure or Blocked Conditions
Check-in on Cancelled reservation blocked.

### Trust, Audit and Operational Implications
Operations visibility; optional customer notification — ASSUMPTION.

### Related Scenarios
SCN-BOOK-021

### Source References
SM-BOOK-004; no-show-check-in-completion-and-walk-in-model.md

---

## FR-BOOK-025 — Completion

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Completed, Service Delivery  
**Primary Actor:** Authorised Provider Staff  
**Supporting Actors:** Customer  
**Scope:** Attendance

### Requirement
The system must allow authorised provider-side roles to record service completion, transitioning Attendance Status to Completed with actor and timestamp audit.

### Business Purpose
Closes service delivery lifecycle for reporting and review eligibility.

### Preconditions
Attendance Checked In or In Service per workflow policy.

### Trigger
Provider marks service completed.

### Expected Outcome
Attendance Status Completed; terminal state immutable; payment status independent.

### Rules and Constraints
Completion does not imply payment received — Domain 11; review eligibility — OQ-BOOK-025.

### Failure or Blocked Conditions
Completion on non-active attendance path blocked per workflow.

### Trust, Audit and Operational Implications
Review eligibility boundary; reporting.

### Related Scenarios
SCN-BOOK-023

### Source References
SM-BOOK-004; no-show-check-in-completion-and-walk-in-model.md; OQ-BOOK-025

---

## FR-BOOK-026 — Walk-in Creation

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Walk-in Appointment, Capacity Protection  
**Primary Actor:** Authorised Provider Staff  
**Supporting Actors:** System  
**Scope:** Walk-in

### Requirement
The system must allow authorised provider-side roles to create Walk-in Appointments that satisfy the same availability, capability and scheduling validity rules as customer-created bookings, reserve real operational capacity, and retain a distinct walk-in source indicator.

### Business Purpose
Supports salon floor operations without hidden overbooking.

### Preconditions
Provider role authorised; branch and professional operational.

### Trigger
Provider creates walk-in appointment.

### Expected Outcome
Walk-in confirmed with capacity consumed, source flag set, audit trail complete.

### Rules and Constraints
Customer identification — OQ-BOOK-014; must not bypass audit — RISK-BOOK-013.

### Failure or Blocked Conditions
Walk-in without capacity check or overlapping booking blocked.

### Trust, Audit and Operational Implications
Operations reporting; payment and review eligibility same as self-booking where applicable.

### Related Scenarios
SCN-BOOK-026

### Source References
SM-BOOK-009; no-show-check-in-completion-and-walk-in-model.md; OQ-BOOK-014; RISK-BOOK-013

---

## FR-BOOK-027 — Future Schedule Change

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Schedule Change, Leave, Blocked Time  
**Primary Actor:** Provider Owner  
**Supporting Actors:** Manager  
**Scope:** Schedule management

### Requirement
The system must apply schedule changes, leave periods, blocked time and operational-hour updates to future availability only without silently invalidating existing Confirmed bookings.

### Business Purpose
Protects confirmed customer appointments when provider operations change.

### Preconditions
Provider proposes schedule, leave or blocked time change.

### Trigger
Authorised actor saves schedule change.

### Expected Outcome
Future slots recalculated; existing Confirmed bookings remain unless explicit conflict resolution applies.

### Rules and Constraints
Automated reassignment OUT_OF_SCOPE V1; auditable when affecting availability or bookings — RISK-BOOK-010.

### Failure or Blocked Conditions
Silent removal of confirmed booking by schedule change forbidden.

### Trust, Audit and Operational Implications
Provider conflict queue; customer notification if booking affected — FR-BOOK-029.

### Related Scenarios
SCN-BOOK-027, SCN-BOOK-028, SCN-BOOK-029

### Source References
SM-BOOK-008; schedule-change-leave-and-operational-conflict-model.md; RISK-BOOK-010

---

## FR-BOOK-028 — Conflict Detection Confirmed Bookings

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Operational Conflict, Schedule Conflict  
**Primary Actor:** System  
**Supporting Actors:** Provider Owner, Manager  
**Scope:** Conflict detection

### Requirement
The system must detect when a proposed operational change conflicts with existing Confirmed bookings, create an explicit operational conflict visible to authorised provider users, and require explicit resolution before silently applying the change.

### Business Purpose
Prevents hidden appointment invalidation from operational edits.

### Preconditions
Confirmed bookings exist; proposed change overlaps booking intervals.

### Trigger
Provider proposes leave, hours change, blocked time or conflicting schedule edit.

### Expected Outcome
Conflict state Detected or Pending Resolution; schedule change blocked until resolved or rejected.

### Rules and Constraints
Resolution actions — OQ-BOOK-015; no silent cancellation — SCN-BOOK-020 pattern.

### Failure or Blocked Conditions
Applying conflicting schedule change without conflict record forbidden — RISK-BOOK-010.

### Trust, Audit and Operational Implications
Operations queue; audit of conflict lifecycle — SM-BOOK-008.

### Related Scenarios
SCN-BOOK-027, SCN-BOOK-028

### Source References
SM-BOOK-008; schedule-change-leave-and-operational-conflict-model.md; OQ-BOOK-015; RISK-BOOK-010

---

## FR-BOOK-029 — Customer Notification Booking Changes

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Customer Notification, Booking Change  
**Primary Actor:** System  
**Supporting Actors:** Provider Owner  
**Scope:** Notifications

### Requirement
The system must notify the Customer when their Confirmed booking changes due to provider cancellation, provider-initiated reschedule, or operational conflict resolution that alters the appointment.

### Business Purpose
Keeps customers informed when provider-side actions affect their appointment.

### Preconditions
Confirmed booking exists; provider or system action changes or cancels booking affecting customer.

### Trigger
Provider cancellation, conflict resolution, or provider-initiated reschedule completes.

### Expected Outcome
Customer receives notification with updated or cancelled appointment context.

### Rules and Constraints
Notification channel and timing details — future Notifications domain — ASSUMPTION; recovery route on provider cancel — OQ-BOOK-011; delay risk — RISK-BOOK-021.

### Failure or Blocked Conditions
Booking change without customer notification when required forbidden.

### Trust, Audit and Operational Implications
Customer trust and support load — RISK-BOOK-021.

### Related Scenarios
SCN-BOOK-019, SCN-BOOK-027, SCN-BOOK-028

### Source References
schedule-change-leave-and-operational-conflict-model.md; OQ-BOOK-011; RISK-BOOK-021

---

## FR-BOOK-030 — Booking Horizon Configuration

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Booking Horizon, Provider Configuration  
**Primary Actor:** Provider Owner  
**Supporting Actors:** System  
**Scope:** Horizon policy

### Requirement
The system must allow Provider Organisations to configure how far into the future customers may book within platform-defined maximum booking-horizon limits.

### Business Purpose
Balances provider planning horizon with platform consistency.

### Preconditions
Provider Organisation Approved or Published.

### Trigger
Owner configures booking horizon within platform UI — ASSUMPTION.

### Expected Outcome
Horizon applied to slot generation; slots beyond effective horizon excluded.

### Rules and Constraints
Platform maximum — OQ-BOOK-005; allowed provider options — OQ-BOOK-006; misconfiguration — RISK-BOOK-022.

### Failure or Blocked Conditions
Provider horizon exceeding platform cap blocked.

### Trust, Audit and Operational Implications
Discovery and booking consistency — Domain 08.

### Related Scenarios
SCN-BOOK-031

### Source References
booking-horizon-lead-time-timezone-and-jalali-calendar-model.md; OQ-BOOK-005, OQ-BOOK-006; RISK-BOOK-022

---

## FR-BOOK-031 — Minimum Lead-Time Rule

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Minimum Lead Time, Slot Exclusion  
**Primary Actor:** System  
**Supporting Actors:** Provider Owner  
**Scope:** Lead time policy

### Requirement
The system must enforce platform-defined minimum booking lead time before appointment start, excluding slots inside the lead-time window and prohibiting immediate book-for-this-minute appointments in V1.

### Business Purpose
Gives providers preparation time and operational predictability.

### Preconditions
Minimum lead time configured at platform level.

### Trigger
Availability calculated or customer selects slot.

### Expected Outcome
Slots starting before now plus lead time are not bookable.

### Rules and Constraints
Exact lead time value — OQ-BOOK-007; misconfiguration — RISK-BOOK-023; immediate booking OUT_OF_SCOPE V1.

### Failure or Blocked Conditions
Booking inside prohibited lead-time window blocked — SCN-BOOK-032.

### Trust, Audit and Operational Implications
Customer expectation setting at discovery and booking entry.

### Related Scenarios
SCN-BOOK-032

### Source References
booking-horizon-lead-time-timezone-and-jalali-calendar-model.md; OQ-BOOK-007; RISK-BOOK-023

---

## FR-BOOK-032 — UTC Canonical Timestamp

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** UTC Storage, Branch Timezone, Timestamp Authority  
**Primary Actor:** System  
**Supporting Actors:** —  
**Scope:** Time storage

### Requirement
The system must store canonical appointment and policy-related timestamps in UTC while evaluating operational rules using each Branch's IANA operational timezone, with Iran launch context Asia/Tehran.

### Business Purpose
Prevents ambiguity in persistence, policy cutoffs and cross-system integration.

### Preconditions
Branch has assigned IANA timezone — Domain 07.

### Trigger
Booking, cancellation, or policy event persisted.

### Expected Outcome
UTC instant stored immutably; branch timezone used for local rule evaluation.

### Rules and Constraints
Display conversion must not alter canonical instant — FR-BOOK-033; expansion policy — OQ-BOOK-026; DST edge cases — ASSUMPTION.

### Failure or Blocked Conditions
Ambiguous or missing timezone on branch blocks booking — ASSUMPTION.

### Trust, Audit and Operational Implications
Historical accuracy — RISK-BOOK-016; audit timestamps reliable.

### Related Scenarios
SCN-BOOK-030, SCN-BOOK-038

### Source References
booking-horizon-lead-time-timezone-and-jalali-calendar-model.md; OQ-BOOK-026; RISK-BOOK-016

---

## FR-BOOK-033 — Jalali Display Support

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Jalali Calendar, Persian Locale, Display Layer  
**Primary Actor:** System  
**Supporting Actors:** Customer, Provider Owner  
**Scope:** Customer and provider display

### Requirement
The system must support Persian locale and Jalali calendar presentation for customer and provider booking experiences without using Jalali display values as canonical time storage.

### Business Purpose
Matches Iran market expectations while preserving unambiguous backend time.

### Preconditions
Booking timestamps stored in UTC with branch timezone context.

### Trigger
Customer or provider views appointment times.

### Expected Outcome
Dates and times shown in Jalali with Persian locale; canonical UTC unchanged.

### Rules and Constraints
Jalali is display layer only; policy cutoff calculated in branch timezone then stored UTC; confusion risk — RISK-BOOK-017.

### Failure or Blocked Conditions
Deriving booking authority from Jalali string without UTC conversion forbidden.

### Trust, Audit and Operational Implications
Customer comprehension; prevents date boundary errors.

### Related Scenarios
SCN-BOOK-030

### Source References
booking-horizon-lead-time-timezone-and-jalali-calendar-model.md; RISK-BOOK-017

---

## FR-BOOK-034 — Waitlist Entry

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Waitlist Entry, No Pre-Hold  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Waitlist

### Requirement
The system must allow a Customer to create a Waitlist Entry specifying service, Branch, selected Professional or any suitable Professional, preferred date range and preferred time window without pre-holding slots.

### Business Purpose
Captures demand when immediate booking unavailable.

### Preconditions
Desired slots unavailable; waitlist enabled per product policy — ASSUMPTION activation.

### Trigger
Customer joins waitlist from booking entry.

### Expected Outcome
Waitlist Entry Active; no capacity consumed; eligibility rules enforced — Domain 09.

### Rules and Constraints
Must respect service, branch, professional, client eligibility and booking policy; no slot pre-hold — SM-BOOK-010.

### Failure or Blocked Conditions
Waitlist join when service or branch inactive blocked.

### Trust, Audit and Operational Implications
Interest signal for matching; separate from booking.

### Related Scenarios
SCN-BOOK-033

### Source References
SM-BOOK-010; waitlist-match-offer-and-acceptance-model.md; Domain 09 FR-SVC-007

---

## FR-BOOK-035 — Waitlist Offer

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Waitlist Offer, Limited-Time Offer  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Scope:** Waitlist matching

### Requirement
The system must match eligible Waitlist Entries when a valid slot becomes available and send a limited-time Offer to one eligible Customer according to matching rules without creating a booking.

### Business Purpose
Connects freed capacity to waiting customers fairly.

### Preconditions
Slot available; eligible waitlist entries exist.

### Trigger
Slot becomes bookable through cancellation, release or new availability.

### Expected Outcome
Offer Sent to selected customer; offer timer starts per policy — OQ-BOOK-020.

### Rules and Constraints
Matching priority — OQ-BOOK-019; notification channel — OQ-BOOK-021; wrong customer risk — RISK-BOOK-015; one customer per offer — ASSUMPTION.

### Failure or Blocked Conditions
Booking created on match alone forbidden — FR-BOOK-037.

### Trust, Audit and Operational Implications
Customer must explicitly accept; audit of offer event.

### Related Scenarios
SCN-BOOK-034

### Source References
SM-BOOK-010; waitlist-match-offer-and-acceptance-model.md; OQ-BOOK-019, OQ-BOOK-020, OQ-BOOK-021; RISK-BOOK-015

---

## FR-BOOK-036 — Waitlist Acceptance With Recheck

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Waitlist Acceptance, Final Recheck  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Waitlist conversion

### Requirement
The system must require explicit Customer acceptance of a Waitlist Offer followed by mandatory final availability recheck before entering booking confirmation, creating Confirmed reservation only after confirmation succeeds.

### Business Purpose
Ensures waitlist conversion honours same integrity rules as direct booking.

### Preconditions
Waitlist Offer Sent and not expired.

### Trigger
Customer accepts waitlist offer.

### Expected Outcome
Recheck executes; on success customer enters booking confirmation flow; on failure offer fails with next eligible entry considered.

### Rules and Constraints
Same atomic confirmation rules as direct booking — FR-BOOK-009; consultation terms not applicable unless linked.

### Failure or Blocked Conditions
Confirmed booking without acceptance and recheck forbidden.

### Trust, Audit and Operational Implications
Fair slot allocation; no stale offer booking.

### Related Scenarios
SCN-BOOK-035

### Source References
SM-BOOK-010, SM-BOOK-011; waitlist-match-offer-and-acceptance-model.md; FR-BOOK-002

---

## FR-BOOK-037 — No Waitlist Auto-booking

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Waitlist Safeguard, Customer Consent  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Scope:** Waitlist safeguards

### Requirement
The system must not create a Booking automatically from waitlist matching or offer send without explicit Customer acceptance and successful confirmation.

### Business Purpose
Protects customer consent and prevents unwanted appointments.

### Preconditions
Waitlist matching or offer in progress.

### Trigger
Slot matched to waitlist entry.

### Expected Outcome
No Confirmed reservation until customer accepts and confirmation succeeds.

### Rules and Constraints
Expired or declined offer releases slot for normal booking or next entry — SM-BOOK-010.

### Failure or Blocked Conditions
Auto-booking on match, offer send or expiry forbidden — RISK-BOOK-014.

### Trust, Audit and Operational Implications
Legal and trust boundary for unsolicited appointments.

### Related Scenarios
SCN-BOOK-036

### Source References
SM-BOOK-010; waitlist-match-offer-and-acceptance-model.md; RISK-BOOK-014

---

## FR-BOOK-038 — Historical Booking Preservation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Historical Snapshot, Booking Record Preservation  
**Primary Actor:** System  
**Supporting Actors:** Customer, Provider Owner  
**Scope:** Historical records

### Requirement
The system must preserve immutable historical booking records including service, add-on, price, duration, policy, organisation, branch, professional, recipient, attendance, cancellation and consultation context after cancellation, completion, provider change or catalogue update.

### Business Purpose
Supports disputes, reporting, customer history and regulatory audit.

### Preconditions
Booking reached Confirmed or terminal reservation state.

### Trigger
Cancellation, completion, provider departure, catalogue change or view of past booking.

### Expected Outcome
Historical record intact with snapshots; cancelled bookings not deleted.

### Rules and Constraints
Domain 09 service snapshot at confirmation — FR-SVC-027; policy snapshot — FR-BOOK-022; professional departure preserves snapshot name — Domain 07 SCN-IDORG-025 pattern.

### Failure or Blocked Conditions
Deletion of historical booking record forbidden — RISK-BOOK-019.

### Trust, Audit and Operational Implications
Customer past appointments; provider reporting; audit completeness — RISK-BOOK-020.

### Related Scenarios
SCN-BOOK-038

### Source References
SM-BOOK-003; booking-composition-confirmation-and-concurrency-model.md; Domain 09 FR-SVC-027; RISK-BOOK-019, RISK-BOOK-020

---
