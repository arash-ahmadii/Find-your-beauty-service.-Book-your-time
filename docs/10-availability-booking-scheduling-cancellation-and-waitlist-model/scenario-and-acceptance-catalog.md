# Scenario and Acceptance Catalog — Availability, Booking, Scheduling, Cancellation and Waitlist

**Status:** `DECIDED` (catalog format)  
**ID Prefix:** `SCN-BOOK-`  
**Domain:** `10-availability-booking-scheduling-cancellation-and-waitlist-model`

---

## SCN-BOOK-001 — Specific Professional Booking

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Related Requirements:** FR-BOOK-003, FR-BOOK-006, FR-BOOK-008, FR-BOOK-009

### Goal
Book a fixed-price Instant Booking service with a specifically chosen Professional.

### Preconditions
Customer Account Active; service Instant Booking with Fixed Price — Domain 09; professional capable at branch; valid future slot.

### Trigger
Customer selects service, branch, named Professional and time slot, then confirms Pay at Venue.

### Steps
1. Customer opens provider page from Map or Search — Domain 08
2. Customer selects fixed-price haircut with Professional A
3. Customer selects available slot
4. Customer reviews assigned Professional A, price and policy
5. Customer confirms Pay at Venue

### Expected Outcome
Reservation Confirmed with Professional A assigned; service and price snapshot stored; attendance Expected.

### Required Side Effects
Capacity consumed for Professional A interval; policy snapshot stored; audit confirmation event; indicative availability rechecked.

### Negative Checks
No placeholder professional; no hold created during browse; no booking without recheck pass.

### Open Decisions
OQ-BOOK-008

### Source References
SM-BOOK-003; professional-selection-assignment-and-capacity-model.md; Domain 09 SCN-SVC-008

---

## SCN-BOOK-002 — Any Suitable Professional

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-BOOK-003, FR-BOOK-007

### Goal
Book a service delegating professional choice to the system.

### Preconditions
Service bookable at branch; multiple eligible professionals exist for slot.

### Trigger
Customer selects any suitable Professional option.

### Steps
1. Customer selects service and branch
2. Customer chooses any suitable Professional
3. Customer selects slot
4. System prepares eligible pool before confirmation

### Expected Outcome
Customer sees that assignment will occur; confirmation proceeds with system assignment per SCN-BOOK-003.

### Required Side Effects
Eligible pool computed; no customer-named professional until assignment step.

### Negative Checks
Customer must not be forced to pick professional when any-suitable selected; must not show incapable professionals as assigned before validation.

### Open Decisions
OQ-BOOK-018

### Source References
professional-selection-assignment-and-capacity-model.md; FR-BOOK-007

---

## SCN-BOOK-003 — System Assigns Eligible Professional

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Related Requirements:** FR-BOOK-007, FR-BOOK-008

### Goal
Assign one real eligible Professional before confirming any-suitable booking.

### Preconditions
Any-suitable booking in progress; eligible pool non-empty for slot and services.

### Trigger
Customer submits Pay at Venue confirmation.

### Steps
1. System builds eligible professional pool
2. System ranks pool per policy — OQ-BOOK-018
3. System selects one real professional
4. System performs atomic recheck with assignee
5. Confirmation succeeds

### Expected Outcome
Confirmed booking contains real assigned Professional name and ID; system assignment auditable.

### Required Side Effects
Assignment audit record; capacity consumed for assignee only.

### Negative Checks
No placeholder ID; no confirmation without assignee; no assignment bypassing capability — RISK-BOOK-003.

### Open Decisions
OQ-BOOK-018

### Source References
SM-BOOK-003; RISK-BOOK-003; professional-selection-assignment-and-capacity-model.md

---

## SCN-BOOK-004 — Multiple Compatible Services

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-BOOK-003, FR-BOOK-004

### Goal
Add compatible secondary services for same Professional in one booking.

### Preconditions
Professional capable of haircut and blow-dry at branch; continuous window fits total duration.

### Trigger
Customer adds second compatible service to composition.

### Steps
1. Customer selects primary haircut
2. Customer adds compatible blow-dry
3. System sums duration and price
4. Customer selects slot fitting total duration
5. Customer confirms

### Expected Outcome
Single Confirmed booking with both services in snapshot; one continuous block.

### Required Side Effects
Total duration used in availability; Domain 09 composition rules enforced.

### Negative Checks
Services requiring different professionals blocked; cross-branch services blocked.

### Open Decisions
—

### Source References
booking-composition-confirmation-and-concurrency-model.md; Domain 09

---

## SCN-BOOK-005 — Valid Simple Add-on

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-BOOK-005

### Goal
Add a valid simple add-on with defined price and duration impact.

### Preconditions
Parent service selected; add-on Active and compatible — Domain 09.

### Trigger
Customer selects add-on.

### Steps
1. Customer selects haircut service
2. Customer selects compatible treatment add-on
3. System updates totals
4. Customer confirms booking

### Expected Outcome
Add-on in snapshot; slot length matches total duration.

### Required Side Effects
Duration sum available to availability engine.

### Negative Checks
Add-on without parent blocked.

### Open Decisions
OQ-BOOK-001

### Source References
Domain 09 SCN-SVC-013; FR-BOOK-005

---

## SCN-BOOK-006 — Incompatible Add-on Blocked

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** negative  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-BOOK-005

### Goal
Prevent add-on that invalidates professional or service context.

### Preconditions
Add-on exists but invalid for selected professional or service pairing.

### Trigger
Customer attempts incompatible add-on selection.

### Steps
1. Customer selects service with Professional B
2. Customer attempts add-on valid only for Professional A
3. System evaluates compatibility

### Expected Outcome
Add-on not selectable or selection rejected with reason; booking cannot proceed with invalid add-on.

### Required Side Effects
Bookable integrity maintained.

### Negative Checks
Must not complete booking with invalid add-on; must not hide incompatibility until after confirm.

### Open Decisions
—

### Source References
Domain 09 SCN-SVC-014; FR-BOOK-005; RISK-BOOK-004

---

## SCN-BOOK-007 — Branch Open Professional Unavailable

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** negative  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-BOOK-001, FR-BOOK-006

### Goal
Block booking when Branch is open but selected Professional has no valid slot.

### Preconditions
Branch operational hours allow appointments; selected Professional on leave or outside schedule.

### Trigger
Customer attempts booking with specific Professional.

### Steps
1. Customer selects open branch and service
2. Customer selects Professional on approved leave
3. System calculates availability

### Expected Outcome
No bookable slots for that professional; booking blocked with clear reason.

### Required Side Effects
Branch open status must not imply professional bookable.

### Negative Checks
Must not show false slots for professional on leave; must not confirm without schedule validity.

### Open Decisions
OQ-BOOK-002

### Source References
availability-calculation-and-bookable-slot-model.md; SCN-BOOK-001 contrast

---

## SCN-BOOK-008 — Service Inactive for Professional

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** negative  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-BOOK-001, FR-BOOK-006

### Goal
Block booking when service inactive or professional lacks capability.

### Preconditions
Branch open; professional assigned to branch but capability removed or service paused.

### Trigger
Customer attempts booking for service professional cannot deliver.

### Steps
1. Customer selects service at branch
2. Customer selects professional without capability
3. System validates bookable option

### Expected Outcome
Booking blocked; professional not presented as bookable for service.

### Required Side Effects
Domain 09 bookable option validity enforced.

### Negative Checks
Must not confirm booking without capability; must not rely on branch assignment alone.

### Open Decisions
—

### Source References
Domain 09 FR-SVC-005; availability-calculation-and-bookable-slot-model.md

---

## SCN-BOOK-009 — Concurrent Slot Confirmation

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** concurrency  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-BOOK-009, FR-BOOK-010

### Goal
Handle two customers confirming the same limited slot simultaneously.

### Preconditions
One remaining slot for Professional A at time T.

### Trigger
Two customers submit confirmation at same instant.

### Steps
1. Customer X and Customer Y both select same slot
2. Both reach Pay at Venue confirmation
3. System processes concurrent atomic validations

### Expected Outcome
Exactly one Confirmed booking; other receives conflict outcome with alternatives if available.

### Required Side Effects
Single capacity consumption; conflict audit logged.

### Negative Checks
Two Confirmed bookings for same professional overlap forbidden — RISK-BOOK-001.

### Open Decisions
—

### Source References
SM-BOOK-003; RISK-BOOK-001; booking-composition-confirmation-and-concurrency-model.md

---

## SCN-BOOK-010 — Slot Unavailable Before Confirmation

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** edge case  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-BOOK-002, FR-BOOK-010

### Goal
Handle slot freed between browse and final confirmation.

### Preconditions
Customer selected slot when indicative availability showed open; slot taken before confirm.

### Trigger
Customer submits confirmation after slot lost.

### Steps
1. Customer browses and selects slot
2. Another customer confirms same slot
3. First customer submits confirmation
4. Final recheck runs

### Expected Outcome
Booking not created; clear conflict message; alternative slots offered where available.

### Required Side Effects
No partial reservation; no silent failure.

### Negative Checks
Must not create Confirmed booking after failed recheck; must not use stale browse state — RISK-BOOK-002.

### Open Decisions
OQ-BOOK-022

### Source References
SM-BOOK-001; availability-calculation-and-bookable-slot-model.md; RISK-BOOK-002

---

## SCN-BOOK-011 — Pay at Venue Without Broad Hold

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-BOOK-009, FR-BOOK-012, FR-BOOK-014

### Goal
Create Pay at Venue booking without browsing or selection hold.

### Preconditions
Valid composition and slot; Pay at Venue path.

### Trigger
Customer completes booking flow to confirmation without payment-pending hold.

### Steps
1. Customer browses slots — no hold created
2. Customer selects time — no hold created
3. Customer confirms Pay at Venue
4. Atomic recheck and confirmation execute

### Expected Outcome
Confirmed reservation; no Active slot hold record for browse period.

### Required Side Effects
Immediate Confirmed status; snapshot stored.

### Negative Checks
Broad hold during browse or selection forbidden; hold state must not appear for Pay at Venue V1.

### Open Decisions
OQ-BOOK-016

### Source References
slot-hold-expiry-and-payment-pending-model.md; SM-BOOK-002 blocked transition

---

## SCN-BOOK-012 — Payment Flow Temporary Hold

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** future path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-BOOK-012

### Goal
Create temporary hold in future web payment flow.

### Preconditions
Future payment-pending flow enabled — FUTURE_PHASE; customer entered checkout.

### Trigger
Customer starts web payment for booking.

### Steps
1. Customer selects slot in payment-pending flow
2. System creates Active hold with expiration
3. Customer proceeds to payment

### Expected Outcome
Active hold reduces available capacity; hold visible per OQ-BOOK-017 policy.

### Required Side Effects
Hold audit event; expiration timer started.

### Negative Checks
Hold must not be created in Pay at Venue V1 path; must not be created on browse only.

### Open Decisions
OQ-BOOK-016, OQ-BOOK-017

### Source References
SM-BOOK-002; slot-hold-expiry-and-payment-pending-model.md; RISK-BOOK-024

---

## SCN-BOOK-013 — Temporary Hold Expires

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** lifecycle  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Related Requirements:** FR-BOOK-013

### Goal
Release availability when payment hold expires.

### Preconditions
Active payment-related hold exists; payment not completed before timeout.

### Trigger
Hold expiration timer elapses.

### Steps
1. Hold created in payment flow
2. Customer abandons payment
3. Hold timeout reached
4. Worker releases hold

### Expected Outcome
Hold Expired or Released; slot available for normal booking; no Confirmed reservation.

### Required Side Effects
Capacity restored; hold lifecycle audit complete.

### Negative Checks
Expired hold must not block slot — RISK-BOOK-006; must not create booking on expiry alone.

### Open Decisions
OQ-BOOK-016

### Source References
SM-BOOK-002; RISK-BOOK-005, RISK-BOOK-006

---

## SCN-BOOK-014 — Payment Confirmation Succeeds

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** future path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-BOOK-009, FR-BOOK-011, FR-BOOK-016

### Goal
Convert successful payment-pending flow to confirmed booking.

### Preconditions
Active hold; payment succeeds in future enabled flow — FUTURE_PHASE.

### Trigger
Payment provider returns success.

### Steps
1. Hold active for slot
2. Payment succeeds
3. System attempts idempotent atomic confirmation
4. Reservation becomes Confirmed

### Expected Outcome
Confirmed booking; payment status separate from reservation; hold Consumed or Released.

### Required Side Effects
Payment boundary state updated per Domain 11; no duplicate booking on retry.

### Negative Checks
Payment success must not set reservation status without confirmation step; duplicate booking on retry forbidden — RISK-BOOK-024.

### Open Decisions
OQ-BOOK-012

### Source References
SM-BOOK-002, SM-BOOK-005; FR-BOOK-011

---

## SCN-BOOK-015 — Customer Cancellation Before Cutoff

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-BOOK-019, FR-BOOK-022

### Goal
Cancel confirmed booking before policy cutoff.

### Preconditions
Confirmed booking; current time before cancellation cutoff in policy snapshot.

### Trigger
Customer initiates cancellation.

### Steps
1. Customer opens upcoming appointment
2. Customer requests cancellation
3. System validates cutoff from snapshot
4. Cancellation recorded

### Expected Outcome
Reservation Cancelled; capacity released; history preserved.

### Required Side Effects
Cancellation audit with actor and timestamp; customer notification — ASSUMPTION.

### Negative Checks
Must not delete booking record; must not assume automatic refund — Domain 11.

### Open Decisions
OQ-BOOK-008, OQ-BOOK-010

### Source References
SM-BOOK-006; cancellation-rescheduling-and-policy-snapshot-model.md

---

## SCN-BOOK-016 — Customer Cancellation After Cutoff

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** negative  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-BOOK-019

### Goal
Block customer self-cancellation after policy cutoff.

### Preconditions
Confirmed booking; current time after cancellation cutoff in snapshot.

### Trigger
Customer attempts self-cancellation.

### Steps
1. Customer opens appointment past cutoff
2. Customer requests cancellation
3. System evaluates policy snapshot

### Expected Outcome
Self-cancellation blocked with policy message; reservation remains Confirmed unless provider or support acts.

### Required Side Effects
No unauthorised capacity release.

### Negative Checks
Must not allow self-cancel after cutoff without authorised path — ASSUMPTION.

### Open Decisions
OQ-BOOK-008

### Source References
SM-BOOK-006; cancellation-rescheduling-and-policy-snapshot-model.md

---

## SCN-BOOK-017 — Customer Self-Reschedule Once

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-BOOK-020

### Goal
Reschedule confirmed booking once before cutoff.

### Preconditions
Confirmed booking; no prior customer self-reschedule; before reschedule cutoff.

### Trigger
Customer initiates reschedule.

### Steps
1. Customer selects reschedule
2. Customer picks new valid slot
3. System rechecks availability
4. Booking time updated

### Expected Outcome
Reservation remains Confirmed with new time; reschedule count shows one customer self-reschedule; audit retains prior slot.

### Required Side Effects
Old slot released; new slot consumed.

### Negative Checks
Must not allow second self-reschedule — SCN-BOOK-018.

### Open Decisions
OQ-BOOK-009

### Source References
SM-BOOK-007; cancellation-rescheduling-and-policy-snapshot-model.md

---

## SCN-BOOK-018 — Second Self-Reschedule Blocked

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** negative  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-BOOK-020

### Goal
Block second customer-initiated reschedule.

### Preconditions
Confirmed booking already self-rescheduled once by customer.

### Trigger
Customer attempts second self-reschedule.

### Steps
1. Customer opens appointment with reschedule count one
2. Customer attempts another self-reschedule
3. System evaluates policy

### Expected Outcome
Second self-reschedule blocked; customer directed to contact provider or start new booking journey.

### Required Side Effects
Reschedule count unchanged; original slot preserved.

### Negative Checks
Must not permit unlimited self-reschedule — RISK-BOOK-011.

### Open Decisions
OQ-BOOK-009

### Source References
SM-BOOK-007; RISK-BOOK-011

---

## SCN-BOOK-019 — Provider Cancels With Notification

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Authorised Provider Staff  
**Supporting Actors:** Customer  
**Related Requirements:** FR-BOOK-021, FR-BOOK-029

### Goal
Provider cancels booking with reason, audit and customer notification.

### Preconditions
Confirmed future booking; manager authorised.

### Trigger
Provider initiates cancellation with reason.

### Steps
1. Provider opens appointment
2. Provider selects cancel with recorded reason
3. System creates audit event
4. Customer notified with recovery guidance per policy

### Expected Outcome
Reservation Cancelled; reason and actor stored; customer notified; capacity released.

### Required Side Effects
Cancellation audit; notification event — RISK-BOOK-021.

### Negative Checks
Must not delete record silently; must not skip notification.

### Open Decisions
OQ-BOOK-010, OQ-BOOK-011

### Source References
SM-BOOK-006; RISK-BOOK-009

---

## SCN-BOOK-020 — Provider Silent Cancel Blocked

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** negative  
**Primary Actor:** Authorised Provider Staff  
**Supporting Actors:** System  
**Related Requirements:** FR-BOOK-021

### Goal
Prevent silent provider cancellation or alteration of confirmed booking.

### Preconditions
Confirmed booking exists.

### Trigger
Provider attempts to remove or alter booking without cancellation workflow.

### Steps
1. Provider attempts direct record deletion or silent time change
2. System enforces cancellation or authorised reschedule workflow

### Expected Outcome
Action blocked or routed through audited cancellation; customer retains visibility until proper process.

### Required Side Effects
Audit of blocked attempt — ASSUMPTION.

### Negative Checks
Silent deletion forbidden; schedule change affecting booking without conflict workflow forbidden — RISK-BOOK-010.

### Open Decisions
OQ-BOOK-015

### Source References
schedule-change-leave-and-operational-conflict-model.md; RISK-BOOK-010

---

## SCN-BOOK-021 — Customer Checked In

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Authorised Provider Staff  
**Supporting Actors:** Customer  
**Related Requirements:** FR-BOOK-024, FR-BOOK-015

### Goal
Record customer arrival via check-in.

### Preconditions
Confirmed booking; Attendance Expected; appointment day.

### Trigger
Reception performs check-in.

### Steps
1. Provider staff locates appointment
2. Staff records check-in
3. Attendance moves to Checked In

### Expected Outcome
Attendance Checked In; reservation remains Confirmed; audit with actor and time.

### Required Side Effects
Operational queue updated.

### Negative Checks
Must not change reservation status on check-in; must not check in cancelled booking.

### Open Decisions
—

### Source References
SM-BOOK-004; no-show-check-in-completion-and-walk-in-model.md

---

## SCN-BOOK-022 — Service Marked In Service

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Authorised Provider Staff  
**Supporting Actors:** Customer  
**Related Requirements:** FR-BOOK-015

### Goal
Transition attendance to In Service when delivery starts.

### Preconditions
Attendance Checked In.

### Trigger
Professional starts service.

### Steps
1. Staff or professional marks service started
2. Attendance becomes In Service

### Expected Outcome
Attendance In Service; payment status unchanged.

### Required Side Effects
Workflow timestamp audit.

### Negative Checks
Must not skip from Expected directly to Completed without policy — ASSUMPTION.

### Open Decisions
—

### Source References
SM-BOOK-004; no-show-check-in-completion-and-walk-in-model.md

---

## SCN-BOOK-023 — Appointment Completed

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Authorised Provider Staff  
**Supporting Actors:** Customer  
**Related Requirements:** FR-BOOK-025, FR-BOOK-016

### Goal
Mark service completed with payment independent.

### Preconditions
Attendance In Service or Checked In per workflow.

### Trigger
Provider marks completion.

### Steps
1. Service finishes
2. Authorised role marks Completed
3. Payment remains Pay at Venue Due if unpaid

### Expected Outcome
Attendance Completed; reservation may remain Confirmed historical context; payment status separate.

### Required Side Effects
Review eligibility evaluated per OQ-BOOK-024.

### Negative Checks
Must not mark Paid automatically on completion — RISK-BOOK-008.

### Open Decisions
OQ-BOOK-024

### Source References
SM-BOOK-004, SM-BOOK-005; no-show-check-in-completion-and-walk-in-model.md

---

## SCN-BOOK-024 — Customer No-show

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** attendance  
**Primary Actor:** Authorised Provider Staff  
**Supporting Actors:** Customer  
**Related Requirements:** FR-BOOK-023

### Goal
Record customer no-show as separate attendance outcome.

### Preconditions
Confirmed booking; customer absent at policy window.

### Trigger
Provider records customer no-show.

### Steps
1. Appointment window passes
2. Authorised role records Customer No-show
3. Audit created

### Expected Outcome
Attendance Customer No-show; no V1 automatic penalty; reservation history preserved.

### Required Side Effects
No-show record for support and analytics.

### Negative Checks
Must not mark Provider No-show; must not apply automatic customer penalty — OUT_OF_SCOPE V1.

### Open Decisions
OQ-BOOK-013

### Source References
SM-BOOK-004; RISK-BOOK-012

---

## SCN-BOOK-025 — Provider No-show

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** attendance  
**Primary Actor:** Authorised Provider Staff  
**Supporting Actors:** Customer  
**Related Requirements:** FR-BOOK-023

### Goal
Record provider no-show separately from customer no-show.

### Preconditions
Confirmed booking; provider/professional unavailable to deliver.

### Trigger
Manager records provider no-show.

### Steps
1. Customer arrives or reports provider absence
2. Authorised manager records Provider No-show

### Expected Outcome
Attendance Provider No-show; distinct from Customer No-show.

### Required Side Effects
Support escalation path; audit trail.

### Negative Checks
Professional must not self-mark provider no-show — ASSUMPTION; must not conflate with customer no-show.

### Open Decisions
OQ-BOOK-013

### Source References
SM-BOOK-004; RISK-BOOK-012

---

## SCN-BOOK-026 — Walk-in Consumes Capacity

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Authorised Provider Staff  
**Supporting Actors:** System  
**Related Requirements:** FR-BOOK-026

### Goal
Create walk-in that reserves real operational capacity.

### Preconditions
Branch active; professional capable; slot window available.

### Trigger
Reception creates walk-in appointment.

### Steps
1. Staff opens walk-in creation
2. Staff selects professional, services and time
3. System performs capacity check
4. Walk-in confirmed with source flag

### Expected Outcome
Confirmed walk-in consumes same capacity as self-booking; source indicator walk-in permanent.

### Required Side Effects
Capacity blocked against double booking; audit with actor.

### Negative Checks
Must not bypass capacity check — RISK-BOOK-013; must not omit source indicator.

### Open Decisions
OQ-BOOK-014

### Source References
SM-BOOK-009; RISK-BOOK-013

---

## SCN-BOOK-027 — Professional Leave Conflicts Bookings

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** conflict  
**Primary Actor:** Provider Owner  
**Supporting Actors:** Customer  
**Related Requirements:** FR-BOOK-027, FR-BOOK-028, FR-BOOK-029

### Goal
Detect conflict when professional leave overlaps confirmed bookings.

### Preconditions
Confirmed bookings exist for Professional A; owner adds leave overlapping appointments.

### Trigger
Owner submits leave covering booked intervals.

### Steps
1. Owner adds approved leave
2. System detects overlap with Confirmed bookings
3. Conflict created and shown to provider
4. Resolution requires explicit action

### Expected Outcome
Operational conflict Detected; existing bookings not silently cancelled; customer notified if resolution changes booking.

### Required Side Effects
Conflict queue item; audit of proposed change.

### Negative Checks
Silent cancellation forbidden — RISK-BOOK-010; automated reassignment OUT_OF_SCOPE V1.

### Open Decisions
OQ-BOOK-015

### Source References
SM-BOOK-008; schedule-change-leave-and-operational-conflict-model.md

---

## SCN-BOOK-028 — Branch Hours Change Conflicts

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** conflict  
**Primary Actor:** Provider Owner  
**Supporting Actors:** Customer  
**Related Requirements:** FR-BOOK-027, FR-BOOK-028

### Goal
Detect conflict when branch hours change affects confirmed bookings.

### Preconditions
Confirmed bookings outside new reduced hours.

### Trigger
Owner reduces branch operational hours.

### Steps
1. Owner updates branch hours
2. System identifies affected Confirmed bookings
3. Conflict surfaced to authorised users

### Expected Outcome
Conflict visible; bookings protected until resolution; customer notified if appointment changes.

### Required Side Effects
Schedule change audit.

### Negative Checks
Must not auto-cancel affected bookings — RISK-BOOK-010.

### Open Decisions
OQ-BOOK-015

### Source References
SM-BOOK-008; schedule-change-leave-and-operational-conflict-model.md

---

## SCN-BOOK-029 — Service Duration Change Future Only

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** lifecycle  
**Primary Actor:** Provider Owner  
**Supporting Actors:** Customer  
**Related Requirements:** FR-BOOK-027

### Goal
Apply service duration increase to future availability without altering existing confirmed bookings.

### Preconditions
Confirmed future bookings with prior duration snapshot; owner increases service duration in catalogue.

### Trigger
Owner updates offering duration in Domain 09.

### Steps
1. Owner increases duration for new bookings
2. Future slot generation uses new duration
3. Existing Confirmed bookings retain snapshot duration

### Expected Outcome
Existing appointments unchanged; new bookings use updated duration for slot calculation.

### Required Side Effects
Domain 09 catalogue change audit.

### Negative Checks
Must not silently cancel existing bookings due to duration change.

### Open Decisions
—

### Source References
schedule-change-leave-and-operational-conflict-model.md; Domain 09 FR-SVC-029 contrast

---

## SCN-BOOK-030 — Jalali Calendar Persian Display

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** display  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Related Requirements:** FR-BOOK-032, FR-BOOK-033

### Goal
View booking times in Jalali calendar and Persian locale.

### Preconditions
Confirmed booking with UTC canonical timestamp and branch Asia/Tehran context.

### Trigger
Customer views upcoming appointment.

### Steps
1. Customer opens appointments list
2. System displays date/time in Jalali with Persian locale
3. Canonical UTC storage unchanged

### Expected Outcome
Customer sees culturally appropriate calendar presentation; backend instant unchanged.

### Required Side Effects
Display layer only; no mutation of stored instant.

### Negative Checks
Must not use Jalali string as storage authority — RISK-BOOK-017.

### Open Decisions
OQ-BOOK-025

### Source References
booking-horizon-lead-time-timezone-and-jalali-calendar-model.md; RISK-BOOK-017

---

## SCN-BOOK-031 — Booking Outside Horizon

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** negative  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-BOOK-030

### Goal
Block booking beyond configured horizon.

### Preconditions
Provider horizon and platform cap configured; customer selects date beyond limit.

### Trigger
Customer attempts to book far-future date.

### Steps
1. Customer navigates calendar beyond horizon
2. System evaluates horizon rules
3. No slots offered or selection blocked

### Expected Outcome
Booking cannot proceed beyond horizon; clear boundary message.

### Required Side Effects
Horizon enforcement at slot generation.

### Negative Checks
Must not confirm booking beyond effective horizon — RISK-BOOK-022.

### Open Decisions
OQ-BOOK-005, OQ-BOOK-006

### Source References
booking-horizon-lead-time-timezone-and-jalali-calendar-model.md; RISK-BOOK-022

---

## SCN-BOOK-032 — Booking Inside Prohibited Lead Time

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** negative  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-BOOK-031

### Goal
Block booking inside minimum lead-time window.

### Preconditions
Minimum lead time configured — OQ-BOOK-007.

### Trigger
Customer attempts near-immediate slot inside lead-time window.

### Steps
1. Customer views soonest available times
2. Slots inside lead-time window excluded
3. Customer cannot confirm prohibited slot

### Expected Outcome
No Confirmed booking inside prohibited window; immediate book-for-this-minute unavailable V1.

### Required Side Effects
Lead-time rule applied consistently in discovery and booking.

### Negative Checks
Must not offer or confirm inside lead-time window — RISK-BOOK-023.

### Open Decisions
OQ-BOOK-007

### Source References
booking-horizon-lead-time-timezone-and-jalali-calendar-model.md; RISK-BOOK-023

---

## SCN-BOOK-033 — Customer Joins Waitlist

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-BOOK-034, FR-BOOK-018

### Goal
Join waitlist for service and branch when slots unavailable.

### Preconditions
Desired slots full; waitlist enabled — ASSUMPTION; service and branch active.

### Trigger
Customer selects join waitlist.

### Steps
1. Customer finds no suitable slot
2. Customer enters preferred date range and time window
3. Customer selects professional preference or any suitable
4. Customer submits waitlist entry

### Expected Outcome
Waitlist Entry Active; no slot pre-held; no Confirmed reservation.

### Required Side Effects
Waitlist audit; eligibility validated — Domain 09.

### Negative Checks
Must not create booking on join; must not hold slot — RISK-BOOK-014.

### Open Decisions
OQ-BOOK-019

### Source References
SM-BOOK-010; waitlist-match-offer-and-acceptance-model.md

---

## SCN-BOOK-034 — Waitlist Offer Sent

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Related Requirements:** FR-BOOK-035

### Goal
Send limited-time offer when slot opens for eligible waitlist entry.

### Preconditions
Active waitlist entries; slot becomes available.

### Trigger
Cancellation releases slot or new availability appears.

### Steps
1. Slot becomes available
2. System finds eligible entries
3. System applies matching priority — OQ-BOOK-019
4. Offer sent to one customer with timer — OQ-BOOK-020

### Expected Outcome
Waitlist Offer Sent; no Confirmed booking yet.

### Required Side Effects
Offer audit; notification per OQ-BOOK-021.

### Negative Checks
Must not auto-book on match; must not send to ineligible customer — RISK-BOOK-015.

### Open Decisions
OQ-BOOK-019, OQ-BOOK-020, OQ-BOOK-021

### Source References
SM-BOOK-010; RISK-BOOK-015

---

## SCN-BOOK-035 — Waitlist Offer Accepted With Recheck

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-BOOK-036, FR-BOOK-002

### Goal
Accept waitlist offer with mandatory availability recheck before confirmation.

### Preconditions
Valid Waitlist Offer Sent not expired.

### Trigger
Customer accepts offer.

### Steps
1. Customer receives offer
2. Customer explicitly accepts
3. System performs final recheck
4. Customer completes confirmation flow

### Expected Outcome
On recheck pass, booking confirmation proceeds; on fail, offer fails and next entry considered.

### Required Side Effects
Recheck audit; consultation of matching rules.

### Negative Checks
Must not skip recheck; must not confirm without acceptance.

### Open Decisions
OQ-BOOK-020

### Source References
SM-BOOK-010; waitlist-match-offer-and-acceptance-model.md

---

## SCN-BOOK-036 — Waitlist Offer Expires No Auto-booking

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** negative  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Related Requirements:** FR-BOOK-037

### Goal
Expire waitlist offer without creating booking automatically.

### Preconditions
Waitlist Offer Sent; customer does not accept before timeout.

### Trigger
Offer timer elapses.

### Steps
1. Offer sent to customer
2. Timeout reached without acceptance
3. Offer moves to Expired

### Expected Outcome
No Confirmed reservation; slot available for normal booking or next waitlist entry.

### Required Side Effects
Offer expiry audit.

### Negative Checks
Auto-booking on expiry forbidden — RISK-BOOK-014.

### Open Decisions
OQ-BOOK-020

### Source References
SM-BOOK-010; RISK-BOOK-014

---

## SCN-BOOK-037 — Consultation Converts to Booking

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-BOOK-017, FR-BOOK-002

### Goal
Convert accepted consultation proposal into booking entry flow.

### Preconditions
Consultation proposal accepted not expired — Domain 09 SCN-SVC-021.

### Trigger
Customer accepts proposal and selects slot.

### Steps
1. Customer accepts consultation proposal with locked terms
2. Customer enters Domain 10 booking flow
3. Customer selects slot
4. Final recheck and atomic confirmation execute

### Expected Outcome
Confirmed reservation with consultation terms and service snapshots linked; SM-BOOK-011 complete.

### Required Side Effects
Consultation acceptance audit linked to booking.

### Negative Checks
Must not skip acceptance; must not treat consultation accepted as Confirmed reservation before confirmation.

### Open Decisions
Domain 09 OQ-SVC-013

### Source References
SM-BOOK-011; Domain 09 FR-SVC-021, SCN-SVC-021

---

## SCN-BOOK-038 — Historical Booking Preserved

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** lifecycle  
**Primary Actor:** Customer  
**Supporting Actors:** Provider Owner  
**Related Requirements:** FR-BOOK-038, FR-BOOK-022

### Goal
Preserve historical booking after cancellation, completion or provider change.

### Preconditions
Booking was Confirmed; subsequent cancellation, completion, professional departure or catalogue change occurs.

### Trigger
Customer or provider views past booking record.

### Steps
1. Booking completes or cancels
2. Provider later changes service price or professional leaves
3. Customer views historical appointment

### Expected Outcome
Full snapshot context visible: services, price, duration, policy, professional name, branch, attendance and cancellation audit.

### Required Side Effects
Immutable snapshots; cancelled records retained.

### Negative Checks
Must not delete historical record — RISK-BOOK-019; must not alter snapshot on catalogue change.

### Open Decisions
—

### Source References
SM-BOOK-003; Domain 09 SCN-SVC-024, SCN-SVC-025; RISK-BOOK-019, RISK-BOOK-020

---
