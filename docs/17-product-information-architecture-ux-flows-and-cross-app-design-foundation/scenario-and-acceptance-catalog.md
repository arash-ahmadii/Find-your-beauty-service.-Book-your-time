# Scenario and Acceptance Catalog — Product Information Architecture, UX Flows and Cross-App Design Foundation

**Status:** `DECIDED` (catalog format)  
**ID Prefix:** `SCN-IAUX-`  
**Domain:** `17-product-information-architecture-ux-flows-and-cross-app-design-foundation`

---

## SCN-IAUX-001 — Discovery Without Location Permission

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Customer discovery  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-IAUX-003; FR-IAUX-030; FR-IAUX-029

### Goal
Reach خدمات discovery without GPS permission.

### Preconditions
Customer authenticated; location permission denied.

### Trigger
Customer opens خدمات.

### Steps
1. Customer lands on خدمات.
2. System applies Domain 08 city fallback.
3. Map and search remain usable.

### Expected Outcome
Discovery continues with fallback city; recovery path to change city available.

### Required Side Effects
No false current-location centre; no dead end.

### Negative Checks
Map tab not created; app does not block discovery entirely.

### Open Decisions
OQ-IAUX-005

### Source References
Domain 08; SCN-IAUX-001

---

## SCN-IAUX-002 — Customer Searches Service From خدمات

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Customer discovery  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-IAUX-003; FR-IAUX-005

### Goal
Find services via search inside خدمات.

### Preconditions
Customer on خدمات.

### Trigger
Customer enters search query.

### Steps
1. Customer types service query.
2. Results update map and Bottom Sheet.
3. Customer selects result.

### Expected Outcome
Relevant eligible results shown.

### Required Side Effects
Search not a primary tab.

### Negative Checks
Unpublished entities not shown.

### Open Decisions
OQ-IAUX-004

### Source References
Domain 08

---

## SCN-IAUX-003 — Compare Providers Via Results Bottom Sheet

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** Customer discovery  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-IAUX-037

### Goal
Compare multiple Providers without pin-by-pin inspection.

### Preconditions
Multiple matches in area.

### Trigger
Search or filter applied.

### Steps
1. Bottom Sheet lists matches.
2. Customer compares key attributes.
3. Customer opens detail from sheet.

### Expected Outcome
Comparison completed from sheet.

### Required Side Effects
Map pins sync with sheet selection.

### Negative Checks
Customer not forced through single-pin loop only.

### Open Decisions
None

### Source References
Domain 08

---

## SCN-IAUX-004 — Open Provider Profile From Map Discovery

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** Customer discovery  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-IAUX-038

### Goal
View Provider detail from discovery.

### Preconditions
Eligible Provider in results.

### Trigger
Customer selects Provider.

### Steps
1. Customer opens Provider detail.
2. Branches and services visible.
3. Booking entry available if bookable.

### Expected Outcome
Valid Provider context for next step.

### Required Side Effects
None documented.

### Negative Checks
Suspended Provider not discoverable.

### Open Decisions
OQ-IAUX-010

### Source References
Domain 08; Domain 09

---

## SCN-IAUX-005 — Start Instant Booking With Full Context

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Booking  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-IAUX-008; FR-IAUX-012

### Goal
Book with visible Provider, Branch and Service.

### Preconditions
Bookable offering selected.

### Trigger
Customer starts Instant Booking.

### Steps
1. Context shown at each step.
2. Customer selects Professional or Any Suitable.
3. Customer selects slot and Add-ons.
4. Customer reviews and confirms.

### Expected Outcome
Appointment created after validation or explicit error.

### Required Side Effects
Context preserved throughout.

### Negative Checks
No silent Provider change.

### Open Decisions
None

### Source References
Domain 10

---

## SCN-IAUX-006 — Any Suitable Professional Assignment Before Confirm

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Booking  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-IAUX-012

### Goal
See assigned Professional before final confirm when Any Suitable selected.

### Preconditions
Offering allows Any Suitable.

### Trigger
Customer selects Any Suitable.

### Steps
1. Customer selects Any Suitable.
2. System resolves assignable Professional before confirm.
3. Customer sees assigned Professional on review.

### Expected Outcome
Named Professional visible before confirmation.

### Required Side Effects
None documented.

### Negative Checks
No anonymous confirm without assignment visibility.

### Open Decisions
None

### Source References
Domain 10

---

## SCN-IAUX-007 — No Available Slots Recovery

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** Booking  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-IAUX-028; FR-IAUX-031

### Goal
Recover when no slots available.

### Preconditions
Service selected; no slots in horizon.

### Trigger
Customer reaches slot selection.

### Steps
1. System shows no slots state.
2. Recovery options offered: other dates, Professionals, or return to discovery.

### Expected Outcome
Customer has valid next action.

### Required Side Effects
None documented.

### Negative Checks
No false slot selection; no internal reason leak.

### Open Decisions
None

### Source References
Domain 10

---

## SCN-IAUX-008 — Submit Consultation With Optional Private Media

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Consultation  
**Primary Actor:** Customer  
**Supporting Actors:** Provider  
**Related Requirements:** FR-IAUX-013

### Goal
Submit structured consultation with optional images.

### Preconditions
Consultation-required offering.

### Trigger
Customer starts Consultation.

### Steps
1. Customer provides structured details.
2. Customer attaches optional private images.
3. Customer submits.
4. Await state shown in من.

### Expected Outcome
Consultation submitted; images private.

### Required Side Effects
None documented.

### Negative Checks
Images not public Portfolio; not open chat.

### Open Decisions
None

### Source References
Domain 09; Domain 15

---

## SCN-IAUX-009 — Accept Consultation Proposal With Revalidation

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Consultation  
**Primary Actor:** Customer  
**Supporting Actors:** Provider  
**Related Requirements:** FR-IAUX-013; FR-IAUX-014

### Goal
Accept valid proposal and complete booking.

### Preconditions
Provider proposal active.

### Trigger
Customer reviews proposal in من.

### Steps
1. Customer opens proposal action.
2. Customer reviews terms.
3. System revalidates availability.
4. Customer confirms booking.

### Expected Outcome
Booking confirmed or validation error shown.

### Required Side Effects
None documented.

### Negative Checks
Acceptance does not bypass availability check.

### Open Decisions
None

### Source References
Domain 09; Domain 10

---

## SCN-IAUX-010 — من Shows Next Appointment First

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Customer hub  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-IAUX-002; FR-IAUX-036

### Goal
See upcoming appointment at top of من.

### Preconditions
Confirmed future appointment exists.

### Trigger
Customer opens من.

### Steps
1. Customer opens من.
2. Next Appointment section appears first.
3. History below active sections.

### Expected Outcome
Action-first layout with next appointment prominent.

### Required Side Effects
None documented.

### Negative Checks
History not above next appointment.

### Open Decisions
None

### Source References
Domain 12

---

## SCN-IAUX-011 — Provider Booking Change Requires Customer Review

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Post-booking  
**Primary Actor:** Customer  
**Supporting Actors:** Provider  
**Related Requirements:** FR-IAUX-007

### Goal
Review Provider-initiated booking change.

### Preconditions
Provider proposed change.

### Trigger
Change notification or من active item.

### Steps
1. Active action appears in من.
2. Customer opens change detail.
3. Customer accepts or declines per Domain 10 rules.

### Expected Outcome
Change resolved with correct booking state.

### Required Side Effects
Active item in من not hidden in Account.

### Negative Checks
Change not only in notification inbox without من visibility.

### Open Decisions
None

### Source References
Domain 10

---

## SCN-IAUX-012 — Expired Waitlist Offer In Historical Context

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** Customer hub  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-IAUX-007

### Goal
Expired offer not shown as active action.

### Preconditions
Waitlist Offer expired.

### Trigger
Customer opens من.

### Steps
1. System classifies offer expired.
2. Offer removed from Active section.
3. Historical reference only if shown.

### Expected Outcome
No active action for expired offer.

### Required Side Effects
None documented.

### Negative Checks
Expired offer not in Active Requests.

### Open Decisions
None

### Source References
Domain 10

---

## SCN-IAUX-013 — Rebook With Full Revalidation

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Rebook  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-IAUX-009

### Goal
Rebook prior service with current validity.

### Preconditions
Completed appointment in history.

### Trigger
Customer selects Rebook from من.

### Steps
1. Prior context loaded.
2. System revalidates all dimensions.
3. Customer continues booking flow with current data.

### Expected Outcome
New booking attempt with revalidated context.

### Required Side Effects
None documented.

### Negative Checks
No blind clone of old booking.

### Open Decisions
None

### Source References
Domain 10

---

## SCN-IAUX-014 — Rebook Alternatives Clearly Labelled

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** Rebook  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-IAUX-009

### Goal
See alternatives when original context invalid.

### Preconditions
Original Professional unavailable.

### Trigger
Customer Rebooks.

### Steps
1. System detects invalid original Professional.
2. Alternatives presented with clear labels.
3. Customer selects consciously.

### Expected Outcome
Customer understands substitution is not identical replay.

### Required Side Effects
None documented.

### Negative Checks
Alternatives not presented as exact original.

### Open Decisions
None

### Source References
Domain 10

---

## SCN-IAUX-015 — View Favourites From من

**Status:** `DECIDED`  
**Criticality:** medium  
**Scenario Type:** Customer hub  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-IAUX-010

### Goal
Access favourites without primary tab.

### Preconditions
Customer has favourites.

### Trigger
Customer opens Favourites in من.

### Steps
1. Customer scrolls to Favourites.
2. Customer opens favourite entity.
3. Navigation to خدمات detail or booking.

### Expected Outcome
Favourites accessible from من.

### Required Side Effects
None documented.

### Negative Checks
No Favourites primary tab.

### Open Decisions
OQ-IAUX-011

### Source References
Domain 08

---

## SCN-IAUX-016 — Manage Beauty Routine

**Status:** `DECIDED`  
**Criticality:** medium  
**Scenario Type:** Customer hub  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-IAUX-011

### Goal
Enable, pause and remove routine.

### Preconditions
Customer account active.

### Trigger
Customer opens routine in من.

### Steps
1. Customer creates or opens routine.
2. Customer pauses or removes.
3. Notification prefs adjustable from Account.

### Expected Outcome
Routine state updated.

### Required Side Effects
None documented.

### Negative Checks
Routine not a primary tab.

### Open Decisions
OQ-IAUX-012

### Source References
Domain 12

---

## SCN-IAUX-017 — Update Notification Preferences From Account

**Status:** `DECIDED`  
**Criticality:** medium  
**Scenario Type:** Account  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-IAUX-006

### Goal
Configure notifications from حساب کاربری.

### Preconditions
Customer authenticated.

### Trigger
Customer opens notification prefs.

### Steps
1. Customer opens حساب کاربری.
2. Customer updates notification preferences.
3. Preferences saved.

### Expected Outcome
Prefs updated without affecting من action priority.

### Required Side Effects
None documented.

### Negative Checks
Active actions not hidden by prefs screen.

### Open Decisions
OQ-IAUX-003

### Source References
Domain 12

---

## SCN-IAUX-018 — Start Account Recovery From Account

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Account high-risk  
**Primary Actor:** Customer  
**Supporting Actors:** Internal staff  
**Related Requirements:** FR-IAUX-006

### Goal
Enter controlled recovery from Account.

### Preconditions
Recovery needed.

### Trigger
Customer selects recovery entry.

### Steps
1. Customer opens recovery from حساب کاربری.
2. Controlled flow per Domain 14/15 begins.
3. Operations may assist if escalated.

### Expected Outcome
Recovery initiated without internal notes exposure.

### Required Side Effects
None documented.

### Negative Checks
Internal risk data not shown.

### Open Decisions
None

### Source References
Domain 14; Domain 15

---

## SCN-IAUX-019 — Support Entry From Account With Active Case In من

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** Support  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-IAUX-016

### Goal
Start help from Account while active case visible in من.

### Preconditions
Active support case exists.

### Trigger
Customer opens Help from Account.

### Steps
1. Customer enters support from حساب کاربری.
2. Active case update remains in من Active section.
3. Customer can act from either valid entry.

### Expected Outcome
Dual entry without losing urgent visibility.

### Required Side Effects
None documented.

### Negative Checks
Active case not only buried in Account.

### Open Decisions
OQ-IAUX-004

### Source References
Domain 12

---

## SCN-IAUX-020 — Draft Provider Enters Setup Mode

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Provider onboarding  
**Primary Actor:** Owner  
**Supporting Actors:** System  
**Related Requirements:** FR-IAUX-020

### Goal
See Setup Mode not empty live dashboard.

### Preconditions
Organisation in Draft.

### Trigger
Owner opens Provider App.

### Steps
1. App detects Draft state.
2. Setup checklist and missing actions shown.
3. Live ops not primary empty view.

### Expected Outcome
Clear setup path forward.

### Required Side Effects
None documented.

### Negative Checks
Empty Today dashboard as primary.

### Open Decisions
OQ-IAUX-017

### Source References
Domain 13

---

## SCN-IAUX-021 — Published Owner Opens Today Operations

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Provider operations  
**Primary Actor:** Owner  
**Supporting Actors:** System  
**Related Requirements:** FR-IAUX-018; FR-IAUX-022

### Goal
Operational Today for authorised Branch.

### Preconditions
Published org; Owner role; Branch authorised.

### Trigger
Owner opens Today.

### Steps
1. Live Operations Mode active.
2. Today Operations shows appointments and ops items.
3. Branch scope respected.

### Expected Outcome
Operational surface for Owner.

### Required Side Effects
None documented.

### Negative Checks
Setup checklist not blocking live ops.

### Open Decisions
OQ-IAUX-014

### Source References
Domain 13

---

## SCN-IAUX-022 — Reception Checks In Customer

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Provider operations  
**Primary Actor:** Reception  
**Supporting Actors:** Customer  
**Related Requirements:** FR-IAUX-018; FR-IAUX-023

### Goal
Check in arriving Customer.

### Preconditions
Appointment today; Reception role.

### Trigger
Reception opens Reception Desk.

### Steps
1. Reception sees arrival queue.
2. Reception checks in Customer.
3. Appointment state updates.

### Expected Outcome
Checked-in state recorded.

### Required Side Effects
None documented.

### Negative Checks
Customer App does not perform check-in.

### Open Decisions
None

### Source References
Domain 13

---

## SCN-IAUX-023 — Professional My Day Own Appointments Only

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Provider operations  
**Primary Actor:** Professional  
**Supporting Actors:** System  
**Related Requirements:** FR-IAUX-018

### Goal
Professional sees only own day context.

### Preconditions
Professional role.

### Trigger
Professional opens Today.

### Steps
1. My Day surface loads.
2. Only own appointments shown.
3. Service actions available for own appointments.

### Expected Outcome
Scoped Professional view.

### Required Side Effects
None documented.

### Negative Checks
Other Professionals' appointments not listed.

### Open Decisions
None

### Source References
Domain 13

---

## SCN-IAUX-024 — Professional Denied Unrelated Calendar

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** Permission  
**Primary Actor:** Professional  
**Supporting Actors:** System  
**Related Requirements:** FR-IAUX-019; FR-IAUX-033

### Goal
Cannot view unrelated Professional schedule.

### Preconditions
Professional role; another Professional exists.

### Trigger
Professional attempts unauthorised calendar view.

### Steps
1. Professional navigates Calendar.
2. System limits to own schedule.
3. Unauthorised access denied without data leak.

### Expected Outcome
Permission denied with safe message.

### Required Side Effects
None documented.

### Negative Checks
Unrelated schedules not visible.

### Open Decisions
None

### Source References
Domain 13

---

## SCN-IAUX-025 — Reception Denied Restricted Business Settings

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Permission  
**Primary Actor:** Reception  
**Supporting Actors:** System  
**Related Requirements:** FR-IAUX-021; FR-IAUX-033

### Goal
Reception cannot modify restricted service or finance settings.

### Preconditions
Reception role.

### Trigger
Reception attempts restricted Business action.

### Steps
1. Reception opens Business.
2. Restricted areas hidden or denied.
3. Action blocked if attempted.

### Expected Outcome
No unauthorised configuration change.

### Required Side Effects
None documented.

### Negative Checks
Service pricing not editable by default Reception.

### Open Decisions
None

### Source References
Domain 13

---

## SCN-IAUX-026 — Calendar Schedule Conflict Visibility

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** Provider operations  
**Primary Actor:** Manager  
**Supporting Actors:** System  
**Related Requirements:** FR-IAUX-019

### Goal
Identify conflict affecting confirmed booking.

### Preconditions
Schedule change creates conflict.

### Trigger
Manager views Calendar.

### Steps
1. Manager opens Calendar.
2. Conflict indicator visible.
3. Manager resolves per Domain 10/13 rules.

### Expected Outcome
Conflict visible and actionable.

### Required Side Effects
None documented.

### Negative Checks
Silent overwrite of confirmed booking.

### Open Decisions
OQ-IAUX-016

### Source References
Domain 10; Domain 13

---

## SCN-IAUX-027 — Walk-in After Capacity Validation

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** Provider operations  
**Primary Actor:** Reception  
**Supporting Actors:** System  
**Related Requirements:** FR-IAUX-018

### Goal
Create Walk-in only when valid.

### Preconditions
Walk-in authorised; capacity rules apply.

### Trigger
Reception starts Walk-in.

### Steps
1. Reception enters Walk-in flow.
2. System validates capacity and Professional assignment.
3. Walk-in created on success.

### Expected Outcome
Valid Walk-in appointment.

### Required Side Effects
None documented.

### Negative Checks
Walk-in not created without capacity.

### Open Decisions
None

### Source References
Domain 13

---

## SCN-IAUX-028 — Finance Access Summary Without Business Authority

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** Permission  
**Primary Actor:** Finance Access  
**Supporting Actors:** System  
**Related Requirements:** FR-IAUX-021

### Goal
View finance summary without team management.

### Preconditions
Finance Access role.

### Trigger
User opens Today finance summary.

### Steps
1. Finance summary visible.
2. Business team management not granted.
3. Restricted Business actions denied.

### Expected Outcome
Finance visibility without authority leakage.

### Required Side Effects
None documented.

### Negative Checks
Finance user cannot manage team via summary screen.

### Open Decisions
None

### Source References
Domain 13

---

## SCN-IAUX-029 — Generic Host User Cannot See Operations Module

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Host boundary  
**Primary Actor:** Generic Host user  
**Supporting Actors:** System  
**Related Requirements:** FR-IAUX-026

### Goal
No internal Marketplace ops visible.

### Preconditions
User logged into Host without internal entitlement.

### Trigger
User browses Host Application.

### Steps
1. Host renders navigation.
2. Operations Module entry absent or access denied.
3. Unrelated Host features work normally.

### Expected Outcome
No internal module exposure.

### Required Side Effects
None documented.

### Negative Checks
Marketplace ops link in public nav.

### Open Decisions
OQ-IAUX-018

### Source References
Domain 14

---

## SCN-IAUX-030 — Authorised Internal User Enters Operations Module

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Host boundary  
**Primary Actor:** Internal staff  
**Supporting Actors:** System  
**Related Requirements:** FR-IAUX-026

### Goal
Access bounded internal module.

### Preconditions
Internal entitlement granted.

### Trigger
Staff opens Operations entry.

### Steps
1. Module entry visible to entitled user.
2. Staff enters work queues or cases.
3. Actions via Core Backend API.

### Expected Outcome
Internal operations accessible.

### Required Side Effects
None documented.

### Negative Checks
No separate standalone dashboard site.

### Open Decisions
OQ-IAUX-018; OQ-IAUX-019

### Source References
Domain 14

---

## SCN-IAUX-031 — Internal Case Authorised Context Only

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Operations  
**Primary Actor:** Internal staff  
**Supporting Actors:** System  
**Related Requirements:** FR-IAUX-027; FR-IAUX-035

### Goal
Case shows only authorised context.

### Preconditions
Staff has case entitlement.

### Trigger
Staff opens Case.

### Steps
1. Case loads via API.
2. Only scoped evidence and notes shown.
3. Denied sections not leaked via error.

### Expected Outcome
Authorised case view.

### Required Side Effects
None documented.

### Negative Checks
Full marketplace DB dump; unrelated customer history.

### Open Decisions
None

### Source References
Domain 14; Domain 15

---

## SCN-IAUX-032 — Core Backend Denies High-Risk Action Host Stable

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Operations  
**Primary Actor:** Internal staff  
**Supporting Actors:** System  
**Related Requirements:** FR-IAUX-024; FR-IAUX-034

### Goal
Denied action does not corrupt Host or show false success.

### Preconditions
Staff attempts high-risk action.

### Trigger
API denies action.

### Steps
1. Staff submits controlled action.
2. Core Backend denies.
3. Module shows denial; Host remains stable.

### Expected Outcome
Clear denial; audit preserved.

### Required Side Effects
None documented.

### Negative Checks
False success UI; Host crash.

### Open Decisions
None

### Source References
Domain 14

---

## SCN-IAUX-033 — Notification Opens Valid Booking Context

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Notifications  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-IAUX-015

### Goal
Deep link reaches valid action surface.

### Preconditions
Booking notification delivered.

### Trigger
Customer taps notification.

### Steps
1. Customer opens notification.
2. App routes to booking or من active context.
3. If stale, recovery state shown.

### Expected Outcome
Valid context or graceful unavailable.

### Required Side Effects
None documented.

### Negative Checks
Invalid route or unauthorised Provider view.

### Open Decisions
OQ-IAUX-002

### Source References
Domain 12

---

## SCN-IAUX-034 — Provider Suspension Operations-Led Customer Protection

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Cross-app escalation  
**Primary Actor:** Internal staff  
**Supporting Actors:** Customer; Provider  
**Related Requirements:** FR-IAUX-024

### Goal
Suspension handled by Operations without app duplication.

### Preconditions
Provider suspended with future bookings.

### Trigger
Operations executes suspension workflow.

### Steps
1. Operations case opened.
2. Customer-protection workflow runs.
3. Customer and Provider apps show policy-appropriate states only.

### Expected Outcome
Protection workflow complete; no duplicate enforcement UIs.

### Required Side Effects
None documented.

### Negative Checks
Provider App platform-wide block; Customer App suspension controls.

### Open Decisions
None

### Source References
Domain 14; Domain 15

---

## SCN-IAUX-035 — Stale Booking Selection Revalidation

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Booking  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-IAUX-032

### Goal
Revalidate before confirm on stale context.

### Preconditions
Slot taken or price changed during flow.

### Trigger
Customer taps confirm.

### Steps
1. System detects stale context.
2. Revalidation runs.
3. Customer sees updated data or error.

### Expected Outcome
No confirm on stale data.

### Required Side Effects
None documented.

### Negative Checks
False confirmation.

### Open Decisions
None

### Source References
Domain 10

---

## SCN-IAUX-036 — Connectivity Degrades During Customer Booking

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Degraded mode  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-IAUX-034

### Goal
No false booking confirmation on network failure.

### Preconditions
Customer in booking flow.

### Trigger
Network fails at confirm.

### Steps
1. Customer confirms.
2. Request fails.
3. Ambiguous or failure state shown with retry guidance.

### Expected Outcome
Customer knows booking not confirmed until success.

### Required Side Effects
None documented.

### Negative Checks
Success screen without server confirm.

### Open Decisions
OQ-IAUX-024

### Source References
Domain 17 state model

---

## SCN-IAUX-037 — Provider Operational Action Connectivity Loss

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Degraded mode  
**Primary Actor:** Professional  
**Supporting Actors:** System  
**Related Requirements:** FR-IAUX-034

### Goal
No false completion on connection loss.

### Preconditions
Professional marking service complete.

### Trigger
Connection lost during submit.

### Steps
1. Professional submits completion.
2. Request fails.
3. Failure or pending state shown.

### Expected Outcome
Appointment not shown completed without server ack.

### Required Side Effects
None documented.

### Negative Checks
False completed state.

### Open Decisions
OQ-IAUX-024

### Source References
Domain 13

---

## SCN-IAUX-038 — Operations Sensitive Action Audit Failure

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** Operations  
**Primary Actor:** Internal staff  
**Supporting Actors:** System  
**Related Requirements:** FR-IAUX-024; FR-IAUX-034

### Goal
Sensitive action blocked when audit write fails.

### Preconditions
Staff performs sensitive action.

### Trigger
Audit creation fails.

### Steps
1. Staff submits action.
2. Audit write fails.
3. Action not completed; staff informed.

### Expected Outcome
No sensitive change without audit.

### Required Side Effects
None documented.

### Negative Checks
Action succeeds without audit record.

### Open Decisions
None

### Source References
Domain 14; Domain 15

---

