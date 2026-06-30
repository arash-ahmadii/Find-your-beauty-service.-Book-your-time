# Scenario and Acceptance Catalog — Customer Experience, Notifications, Reviews, Complaints and Retention

**Status:** `DECIDED` (catalog format)  
**ID Prefix:** `SCN-CX-`  
**Domain:** `12-customer-experience-notifications-reviews-complaints-and-retention-model`

---

## SCN-CX-001 — Customer Opens My Beauty and Sees Upcoming Confirmed Appointment

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-CX-001, FR-CX-035

### Goal
View the most relevant upcoming confirmed appointment in My Beauty Next Appointment section.

### Preconditions
Customer Account Active; at least one Booking in Domain 10 state Confirmed with future appointment datetime.

### Trigger
Customer opens My Beauty.

### Steps
1. Customer navigates to My Beauty
2. System reads authoritative Domain 10 booking state
3. System selects nearest upcoming Confirmed booking per selection rules
4. System renders Next Appointment with customer-visible fields only

### Expected Outcome
Next Appointment displays date, time, Provider Organisation, public Branch, assigned Professional, selected services, payment summary where applicable, and cancel or reschedule eligibility; booking does not appear in Service History.

### Required Side Effects
SM-CX-001 Active state for selected booking; internal operational notes remain hidden; audit reflects booking state source.

### Negative Checks
Cancelled booking must not appear as Next Appointment; past completed booking must not appear as Next Appointment; internal staff comments and finance internals must not display.

### Open Decisions
OQ-CX-002

### Source References
SM-CX-001; my-beauty-next-appointment-and-active-actions-model.md; FR-CX-001, FR-CX-035; RISK-CX-001

---

## SCN-CX-002 — Customer Sees Provider-Side Booking Change Requiring Attention

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** exception path  
**Primary Actor:** Customer  
**Supporting Actors:** System, Provider  
**Related Requirements:** FR-CX-005, FR-CX-002, FR-CX-019, FR-CX-020

### Goal
Become aware of a provider-initiated booking change affecting the Customer appointment.

### Preconditions
Customer Account Active; Booking Confirmed; Provider applies booking change affecting time, Professional, Branch, services, or acknowledgement requirement per Domain 10.

### Trigger
Provider-side booking change committed in Domain 10.

### Steps
1. Provider changes booking attributes in Domain 10
2. System updates authoritative booking state
3. System creates customer-facing change notice in My Beauty and/or Transactional notification
4. System adds Active Request when acknowledgement required
5. Customer opens My Beauty or receives notification

### Expected Outcome
Customer sees friendly change summary with updated appointment facts or active action item; internal schedule conflict detail hidden.

### Required Side Effects
SM-CX-002 Active item when acknowledgement required; Transactional notification classified without marketing; inbox item created per FR-CX-021.

### Negative Checks
No silent change without customer-visible state or notification; no marketing bundled in change notice; internal operational notes must not appear.

### Open Decisions
OQ-CX-002

### Source References
SM-CX-001, SM-CX-002, SM-CX-006; my-beauty-next-appointment-and-active-actions-model.md; FR-CX-005; RISK-CX-001, RISK-CX-007

---

## SCN-CX-003 — Customer Sees Consultation Awaiting Provider Response

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-CX-003, FR-CX-002

### Goal
Track a submitted Consultation while awaiting Provider response.

### Preconditions
Customer Account Active; Consultation in Domain 09 state awaiting Provider response.

### Trigger
Customer opens My Beauty Active Requests or Consultation state becomes awaiting Provider response.

### Steps
1. Customer submits Consultation per Domain 09
2. System marks Consultation awaiting Provider response
3. System creates Active Request with Consultation destination
4. Customer opens Active Requests

### Expected Outcome
Active item shows consultation reason, status, and valid Consultation link; Consultation not shown as Next Appointment or confirmed booking.

### Required Side Effects
SM-CX-002 Active state; historical Consultation trace preserved; item removed when resolved or declined.

### Negative Checks
Consultation must not display as Confirmed booking; must not remain active after declined or resolved without new event.

### Open Decisions
OQ-CX-001

### Source References
SM-CX-002; my-beauty-next-appointment-and-active-actions-model.md; Domain 09; FR-CX-003; RISK-CX-001

---

## SCN-CX-004 — Customer Receives Consultation Proposal Requiring Acceptance

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** System, Provider  
**Related Requirements:** FR-CX-003, FR-CX-002, FR-CX-019

### Goal
Accept or decline a Provider consultation proposal before expiry.

### Preconditions
Consultation has Provider proposal awaiting Customer acceptance with expiry context per Domain 09.

### Trigger
Provider submits consultation proposal or proposal nears expiry.

### Steps
1. Provider submits proposal in Domain 09
2. System creates Active Request with expiry context
3. System classifies Transactional or Time-sensitive Operational notification
4. Customer opens Active Request or notification
5. Customer accepts or declines proposal

### Expected Outcome
Customer sees proposal status, expiry, and valid Consultation destination; acceptance or decline recorded in Domain 09; active item cleared on terminal outcome.

### Required Side Effects
SM-CX-002 lifecycle transition; notification and inbox item per classification; audit of customer decision.

### Negative Checks
Proposal must not appear as confirmed booking; must not remain active after accept, decline, or expiry without correct terminal state.

### Open Decisions
OQ-CX-001

### Source References
SM-CX-002, SM-CX-006; my-beauty-next-appointment-and-active-actions-model.md; Domain 09; FR-CX-003, FR-CX-019

---

## SCN-CX-005 — Customer Receives Waitlist Offer Requiring Acceptance

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-CX-004, FR-CX-002, FR-CX-019

### Goal
Accept or decline a time-limited Waitlist Offer to form a confirmed booking.

### Preconditions
Customer on waitlist per Domain 10; active Waitlist Offer issued awaiting acceptance.

### Trigger
System issues Waitlist Offer or offer approaches expiry.

### Steps
1. Domain 10 creates Waitlist Offer
2. System surfaces Active Request with expiry context
3. System sends Time-sensitive Operational notification
4. Customer opens offer destination
5. Customer accepts or declines
6. On accept, Domain 10 performs final availability recheck

### Expected Outcome
Offer visible as active until accepted, declined, or expired; acceptance with valid recheck yields Confirmed booking; offer never presented as already confirmed.

### Required Side Effects
SM-CX-002 Active during offer window; inbox item created; booking state updated only after successful accept and recheck.

### Negative Checks
Waitlist Offer must not display as Next Appointment before acceptance; expired offer must not allow book action.

### Open Decisions
OQ-CX-001

### Source References
SM-CX-002, SM-CX-006; my-beauty-next-appointment-and-active-actions-model.md; Domain 10; FR-CX-004; RISK-CX-001

---

## SCN-CX-006 — Customer Views Resolved Support Case Update

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** Operations, System  
**Related Requirements:** FR-CX-034, FR-CX-002, FR-CX-032

### Goal
View outcome of a resolved support or payment dispute case.

### Preconditions
Customer Account Active; support case or payment dispute exists with Operations-published customer-visible resolution.

### Trigger
Operations resolves case and publishes customer-visible update or Customer opens case from Active Requests.

### Steps
1. Operations resolves case with customer-visible summary
2. System transitions SM-CX-010 to Update Available or Closed
3. Customer opens Active Request or case history
4. Customer views resolution summary

### Expected Outcome
Customer sees resolution status and summary; case accessible in private history; internal Operations notes hidden; active item cleared when acknowledged or closed.

### Required Side Effects
SM-CX-010 lifecycle completed; case trail preserved per FR-CX-032; Transactional notification optional per event.

### Negative Checks
Internal investigation notes must not display; finance settlement internals must not display; case must not appear on public review surfaces.

### Open Decisions
OQ-CX-025

### Source References
SM-CX-010, SM-CX-002; complaint-support-case-and-private-resolution-model.md; FR-CX-034, FR-CX-032; RISK-CX-018

---

## SCN-CX-007 — Customer Views Completed Service History

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-CX-006, FR-CX-035

### Goal
Review past appointments in Service History separate from upcoming booking.

### Preconditions
Customer Account Active; at least one Booking with Completed, Cancelled, or No-show historical outcome per policy.

### Trigger
Customer opens Service History in My Beauty.

### Steps
1. Customer opens Service History section
2. System loads eligible historical bookings from Domain 10
3. System excludes future Confirmed bookings
4. System displays outcome, provider, branch, professional, services, and historical price context

### Expected Outcome
Historical entries listed with correct outcome; future Confirmed booking remains in Next Appointment only; Rebook entry available on eligible Completed entries.

### Required Side Effects
SM-CX-001 excludes historical bookings from Next Appointment; history preserved for Rebook source.

### Negative Checks
Future Confirmed booking must not appear in history; Next Appointment must not duplicate history entry; internal finance status must not display.

### Open Decisions
None

### Source References
SM-CX-001; service-history-rebook-and-favourites-model.md; FR-CX-006, FR-CX-035; RISK-CX-001

---

## SCN-CX-008 — Customer Rebooks Same Service with Same Professional Where Still Valid

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-CX-007, FR-CX-008, FR-CX-009

### Goal
Create a new booking from history when all original elements remain valid.

### Preconditions
Completed history entry exists; Provider Published; Branch active and public; Professional capable; Service Offering active with valid booking mode.

### Trigger
Customer selects Rebook on eligible Completed history entry.

### Steps
1. Customer initiates Rebook from Service History
2. System loads historical context — SM-CX-003 Context Loaded
3. System revalidates provider, branch, professional, service, add-ons, and eligibility
4. System fetches current price, duration, and Domain 10 availability
5. Customer selects new slot and confirms through standard booking flow

### Expected Outcome
Rebook reaches Ready to Book then Completed with new Booking Confirmed; historical context preserved; new booking uses current price and fresh availability only.

### Required Side Effects
SM-CX-003 validation outcomes audited; source history unchanged; no automatic booking created.

### Negative Checks
Historical slot must not auto-confirm; historical price must not be used for confirmation; consultation-required service must not bypass Domain 09 conversion.

### Open Decisions
OQ-CX-003

### Source References
SM-CX-003; service-history-rebook-and-favourites-model.md; Domain 09, Domain 10; FR-CX-007, FR-CX-008; RISK-CX-002

---

## SCN-CX-009 — Original Professional Unavailable and Customer Offered Valid Alternatives Without Silent Replacement

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** exception path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-CX-009, FR-CX-007, FR-CX-008

### Goal
Complete Rebook when original Professional is unavailable without silent substitution.

### Preconditions
Customer initiated Rebook; historical Professional no longer capable or assignable.

### Trigger
Rebook validation detects unavailable Professional.

### Steps
1. System loads Rebook context
2. Validation fails for original Professional
3. System enters Alternatives Offered with explicit messaging
4. System presents valid alternative professionals or stops with recovery options
5. Customer explicitly selects alternative or abandons Rebook

### Expected Outcome
No booking confirmed with substituted Professional without Customer selection; Rebook completes only after explicit consent to alternative.

### Required Side Effects
SM-CX-003 Validation Failed or Alternatives Offered states logged; source history preserved on abandon.

### Negative Checks
Silent professional replacement forbidden; different professional assigned without customer selection forbidden; historical professional must not display as currently assigned without validation pass.

### Open Decisions
OQ-CX-003

### Source References
SM-CX-003; service-history-rebook-and-favourites-model.md; FR-CX-009; RISK-CX-003

---

## SCN-CX-010 — Original Service Price Changed and Customer Sees Current Price Before Confirming

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** exception path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-CX-008, FR-CX-007

### Goal
Confirm Rebook only after viewing current price that differs from historical price.

### Preconditions
Rebook context loaded; current Service Offering price differs from historical snapshot on source booking.

### Trigger
Customer proceeds through Rebook toward confirmation.

### Steps
1. System displays historical price as past context only
2. System loads and displays current price from Domain 09 catalogue
3. Customer reviews current price and duration before slot selection
4. Customer confirms new booking only after current price presentation

### Expected Outcome
Confirmation uses current price exclusively; historical price labeled as past context; customer explicitly confirms at current price.

### Required Side Effects
Price validation outcome auditable; booking snapshot stores current price at confirmation.

### Negative Checks
Booking at historical price without current price display forbidden; silent price carryover from history forbidden.

### Open Decisions
OQ-CX-003

### Source References
SM-CX-003; service-history-rebook-and-favourites-model.md; FR-CX-008; RISK-CX-002

---

## SCN-CX-011 — Customer Favourites Public Provider Organisation

**Status:** `DECIDED`  
**Criticality:** medium  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-CX-010, FR-CX-011, FR-CX-013

### Goal
Save a Published Provider Organisation for quick return from favourites.

### Preconditions
Customer Account Active; Provider Organisation Published and publicly discoverable per Domain 08.

### Trigger
Customer adds Provider Organisation favourite from discovery or provider page.

### Steps
1. Customer selects favourite action on Published Provider Organisation
2. System validates public discoverability per FR-CX-013
3. System records favourite in Active state
4. Favourite appears in Customer favourites list with valid discovery link

### Expected Outcome
Provider Organisation favourite Active; auditable add event; valid link to public provider profile.

### Required Side Effects
SM-CX-004 Active state; favourite not used for undisclosed paid ranking in V1.

### Negative Checks
Draft or private provider favourite creation blocked; favourite must not expose non-public relationships.

### Open Decisions
OQ-CX-004

### Source References
SM-CX-004; service-history-rebook-and-favourites-model.md; Domain 08; FR-CX-010, FR-CX-013; RISK-CX-020, RISK-CX-021

---

## SCN-CX-012 — Customer Favourites Valid Public Professional

**Status:** `DECIDED`  
**Criticality:** medium  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-CX-012, FR-CX-013

### Goal
Save a publicly discoverable Professional for quick return.

### Preconditions
Customer Account Active; Professional publicly discoverable at published Branch of Published Provider Organisation.

### Trigger
Customer adds Professional favourite from public discovery context.

### Steps
1. Customer selects favourite on public Professional profile
2. System validates professional public discoverability
3. System records Professional favourite in Active state

### Expected Outcome
Professional favourite Active with valid public discovery destination.

### Required Side Effects
SM-CX-004 Active; add event audited.

### Negative Checks
Private professional favourite blocked; hidden branch assignment must not be revealed via favourite.

### Open Decisions
OQ-CX-004

### Source References
SM-CX-004; service-history-rebook-and-favourites-model.md; Domain 08; FR-CX-012, FR-CX-013; RISK-CX-020

---

## SCN-CX-013 — Customer Attempts to Favourite Private or Non-Public Professional

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** negative path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-CX-013, FR-CX-012

### Goal
Attempt to favourite a Professional who is not publicly discoverable and receive a clear block.

### Preconditions
Customer Account Active; target Professional is private or non-public per Domain 08 visibility rules.

### Trigger
Customer attempts favourite action on non-public Professional record.

### Steps
1. Customer attempts favourite on private or non-public Professional
2. System evaluates favourite eligibility per FR-CX-013
3. System rejects favourite creation
4. Customer receives explicit block reason

### Expected Outcome
No favourite record created; customer informed that entity is not favouritable; no leakage of private assignment detail.

### Required Side Effects
SM-CX-004 transition to favourite not created; audit of blocked attempt optional per policy.

### Negative Checks
Favourite must not be created; private relationship must not be inferred through error messaging beyond block reason.

### Open Decisions
OQ-CX-004

### Source References
SM-CX-004; service-history-rebook-and-favourites-model.md; Domain 08; FR-CX-013; RISK-CX-020

---

## SCN-CX-014 — Customer Enables Routine Based on Completed Service History

**Status:** `DECIDED`  
**Criticality:** medium  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-CX-014, FR-CX-016, FR-CX-018

### Goal
Enable an optional beauty routine informed by completed service history.

### Preconditions
Customer Account Active; Completed service history exists; optional template suggestion available.

### Trigger
Customer explicitly enables routine from routine setup flow.

### Steps
1. Customer reviews optional suggestion from completed history or template
2. Customer sets timing and confirms enable action
3. System creates routine in Enabled state — SM-CX-005
4. System schedules reminders per Customer timing and retention preference

### Expected Outcome
Routine Enabled; reminders use allowed language only; no automatic booking created.

### Required Side Effects
Preference and enable events audited; provider not notified of routine detail — ASSUMPTION per model.

### Negative Checks
Provider cannot enable routine without consent; mandatory enrollment forbidden; medical claim language forbidden.

### Open Decisions
OQ-CX-005, OQ-CX-006

### Source References
SM-CX-005; beauty-routines-and-customer-controlled-reminders-model.md; FR-CX-014, FR-CX-016; RISK-CX-004, RISK-CX-005

---

## SCN-CX-015 — Customer Pauses Routine

**Status:** `DECIDED`  
**Criticality:** medium  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-CX-015

### Goal
Temporarily stop routine reminders without deleting configuration.

### Preconditions
Routine exists in Enabled state.

### Trigger
Customer selects pause on active routine.

### Steps
1. Customer pauses routine
2. System transitions SM-CX-005 to Paused
3. System suppresses scheduled routine reminders

### Expected Outcome
Routine Paused; no routine reminders sent until resume; configuration retained.

### Required Side Effects
Pause event audited; routine remains resumable by Customer only.

### Negative Checks
Provider cannot resume paused routine; paused routine must not send retention reminders.

### Open Decisions
OQ-CX-005

### Source References
SM-CX-005; beauty-routines-and-customer-controlled-reminders-model.md; FR-CX-015; RISK-CX-004

---

## SCN-CX-016 — Customer Deletes Routine

**Status:** `DECIDED`  
**Criticality:** medium  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-CX-017

### Goal
Permanently stop a routine and its future reminders.

### Preconditions
Routine exists in Enabled or Paused state.

### Trigger
Customer confirms routine deletion.

### Steps
1. Customer selects delete on routine
2. Customer confirms deletion
3. System transitions SM-CX-005 to Deleted
4. System cancels future routine reminders

### Expected Outcome
Routine Deleted; no further routine reminders; deletion auditable; deleted trace retained per retention policy.

### Required Side Effects
Future retention reminders from deleted routine cease; provider cannot recreate without Customer consent.

### Negative Checks
Deleted routine must not auto-re-enable; reminders must not continue after deletion.

### Open Decisions
OQ-CX-005

### Source References
SM-CX-005; beauty-routines-and-customer-controlled-reminders-model.md; FR-CX-017; RISK-CX-004, RISK-CX-021

---

## SCN-CX-017 — Provider Attempts Recurring Marketing Reminders Without Customer Consent

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** negative path  
**Primary Actor:** Provider  
**Supporting Actors:** System  
**Related Requirements:** FR-CX-014, FR-CX-018, FR-CX-019

### Goal
Attempt provider-initiated recurring marketing reminders and confirm system blocks unauthorized activation.

### Preconditions
Customer Account Active; Provider has no Customer consent for provider-created recurring marketing reminders.

### Trigger
Provider attempts to create or activate recurring customer reminders outside product transactional events.

### Steps
1. Provider attempts recurring marketing reminder configuration targeting Customer
2. System evaluates consent and V1 scope boundary
3. System rejects provider-initiated recurring marketing activation
4. No retention notification scheduled from provider action

### Expected Outcome
No provider-created recurring marketing reminders without Customer consent; routine remains Customer-controlled only.

### Required Side Effects
Blocked attempt logged; Customer routine state unchanged.

### Negative Checks
Provider marketing without consent OUT_OF_SCOPE V1; provider cannot transition routine to Enabled without Customer — SM-CX-005 blocked transition.

### Open Decisions
OQ-CX-006

### Source References
SM-CX-005; beauty-routines-and-customer-controlled-reminders-model.md; notification-classification-delivery-and-preference-model.md; FR-CX-014, FR-CX-018; RISK-CX-006, RISK-CX-007

---

## SCN-CX-018 — Customer Receives Transactional Booking Confirmation

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-CX-019, FR-CX-020, FR-CX-021

### Goal
Receive booking confirmation classified as Transactional without promotional content.

### Preconditions
Customer Account Active; Booking reaches Confirmed per Domain 10.

### Trigger
Booking confirmation succeeds.

### Steps
1. Domain 10 confirms booking
2. System classifies notification as Transactional — FR-CX-019
3. System sends notification without marketing bundle — FR-CX-020
4. System creates inbox item with booking context link

### Expected Outcome
Customer receives transactional confirmation with booking facts only; inbox item persisted; category Transactional visible.

### Required Side Effects
SM-CX-006 Created through Delivered or Failed with inbox fallback; Next Appointment updated per FR-CX-001.

### Negative Checks
Marketing or upsell content inside confirmation forbidden; delivery must not be treated as payment acknowledgement.

### Open Decisions
OQ-CX-008, OQ-CX-009

### Source References
SM-CX-006, SM-CX-007; notification-classification-delivery-and-preference-model.md; in-app-notification-inbox-model.md; FR-CX-019, FR-CX-020, FR-CX-021; RISK-CX-007

---

## SCN-CX-019 — Customer Receives Appointment Reminder

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-CX-019, FR-CX-018, FR-CX-021

### Goal
Receive time-sensitive appointment reminder before upcoming Confirmed booking.

### Preconditions
Customer Account Active; Booking Confirmed with future datetime; operational reminder preference allows send per policy.

### Trigger
Scheduled reminder time reached for upcoming appointment.

### Steps
1. System identifies upcoming Confirmed booking
2. System classifies reminder as Time-sensitive Operational
3. System evaluates partial operational preference control — OQ-CX-007
4. System delivers reminder and creates inbox item

### Expected Outcome
Reminder contains appointment facts and valid booking link; classified Operational; no marketing content.

### Required Side Effects
SM-CX-006 notification lifecycle; inbox item with booking context.

### Negative Checks
Reminder must not bundle promotional content; false countdown without real appointment forbidden.

### Open Decisions
OQ-CX-007, OQ-CX-008

### Source References
SM-CX-006; notification-classification-delivery-and-preference-model.md; FR-CX-019, FR-CX-018; RISK-CX-007, RISK-CX-021

---

## SCN-CX-020 — Customer Disables Optional Retention Notifications but Still Receives Transactional Notices

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-CX-018, FR-CX-020, FR-CX-019

### Goal
Opt out of retention notifications while continuing to receive required transactional notices.

### Preconditions
Customer Account Active; Customer previously received both transactional and retention notifications.

### Trigger
Customer disables Optional Retention and Marketing notifications in preferences.

### Steps
1. Customer disables retention notification preference
2. System stores preference update
3. Routine or rebook retention event occurs
4. System suppresses retention send
5. Booking confirmation or cancellation transactional event occurs
6. System delivers transactional notification regardless of retention opt-out

### Expected Outcome
Retention notifications suppressed; transactional notifications still delivered and inboxed; preference change audited.

### Required Side Effects
SM-CX-006 respects category versus preference matrix; FR-CX-020 protects transactional sends.

### Negative Checks
Transactional core must not be fully disabled; retention opt-out must not block booking cancellation notice.

### Open Decisions
OQ-CX-007, OQ-CX-008

### Source References
SM-CX-006; notification-classification-delivery-and-preference-model.md; FR-CX-018, FR-CX-020; RISK-CX-007

---

## SCN-CX-021 — Push Notification Delivery Fails but Customer Sees Event in In-app Notification Inbox

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** exception path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-CX-020, FR-CX-021, FR-CX-023

### Goal
Access a critical transactional event in inbox when push delivery fails.

### Preconditions
Customer Account Active; high-value transactional source event occurred; push channel configured.

### Trigger
Push delivery attempt fails for transactional notification.

### Steps
1. System creates classified transactional notification
2. Push delivery fails — SM-CX-006 Failed
3. System persists inbox item regardless of push outcome — FR-CX-020
4. Customer opens in-app Notification Inbox
5. Customer views unread inbox item

### Expected Outcome
Inbox item present with correct category and summary; delivery state shows push failed; read state Unread until opened.

### Required Side Effects
Source event retained; delivery state separate from read state — FR-CX-023; retry policy per OQ-CX-009 without erasing event.

### Negative Checks
Delivery failure must not delete source event or inbox item; customer must not lose access to booking confirmation fact.

### Open Decisions
OQ-CX-009, OQ-CX-010

### Source References
SM-CX-006, SM-CX-007; notification-classification-delivery-and-preference-model.md; in-app-notification-inbox-model.md; FR-CX-020, FR-CX-021, FR-CX-023; RISK-CX-008

---

## SCN-CX-022 — Customer Opens Inbox Item and Reaches Linked Booking Context

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-CX-022, FR-CX-023, FR-CX-021

### Goal
Navigate from inbox item to the correct booking context.

### Preconditions
Customer Account Active; inbox item exists with valid Booking context link and non-expired underlying booking.

### Trigger
Customer opens inbox item from Notification Inbox.

### Steps
1. Customer opens unread inbox item
2. System marks read state Read — delivery state unchanged
3. Customer selects context link
4. System navigates to authoritative Booking record

### Expected Outcome
Customer reaches correct Booking detail; read state updated; action-required flag cleared when action completed if tracked.

### Required Side Effects
SM-CX-007 Unread to Read transition; link validation against current booking state.

### Negative Checks
Dead link for action-required transactional item forbidden; inbox must not open provider chat thread.

### Open Decisions
OQ-CX-011, OQ-CX-012

### Source References
SM-CX-007; in-app-notification-inbox-model.md; FR-CX-022, FR-CX-023; RISK-CX-008, RISK-CX-009

---

## SCN-CX-023 — Customer Becomes Eligible to Review Only After Service Completion

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-CX-024

### Goal
Gain review eligibility only after Attendance Completed.

### Preconditions
Customer Account Active; Booking exists; Attendance not yet Completed.

### Trigger
Domain 10 marks Attendance Status Completed.

### Steps
1. Service completes with Attendance Completed in Domain 10
2. System evaluates review eligibility — SM-CX-008
3. System transitions review state to Eligible within submission window policy
4. Customer sees review entry option for eligible booking

### Expected Outcome
Review Eligible after Completed attendance; Not Eligible before completion; eligibility associated with correct booking context.

### Required Side Effects
Eligibility audit event; association to Provider, Branch, Professional, and service retained.

### Negative Checks
Review must not be Eligible before Completed; cancelled booking must remain Not Eligible.

### Open Decisions
OQ-CX-013

### Source References
SM-CX-008; verified-review-eligibility-submission-and-public-display-model.md; Domain 10; FR-CX-024; RISK-CX-010

---

## SCN-CX-024 — Customer Attempts to Review Cancelled or No-Show Appointment

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** negative path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-CX-024

### Goal
Attempt review on ineligible booking and receive block.

### Preconditions
Booking outcome Cancelled or No-show without Completed attendance.

### Trigger
Customer attempts to open or submit review for ineligible booking.

### Steps
1. Customer selects review entry on cancelled or no-show booking
2. System evaluates eligibility — SM-CX-008 Not Eligible
3. System blocks review submission
4. Customer receives explicit ineligibility reason

### Expected Outcome
Review remains Not Eligible; no Draft or Submitted review created; no public review surface affected.

### Required Side Effects
Blocked attempt logged; booking remains in history only.

### Negative Checks
Public review for cancelled appointment forbidden; public review for no-show without completion forbidden.

### Open Decisions
OQ-CX-013

### Source References
SM-CX-008; verified-review-eligibility-submission-and-public-display-model.md; FR-CX-024; RISK-CX-010

---

## SCN-CX-025 — Customer Submits One Verified Review with Rating Tags and Optional Text

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** System, Operations  
**Related Requirements:** FR-CX-025, FR-CX-024, FR-CX-026

### Goal
Submit a single verified review after completed service.

### Preconditions
Booking Attendance Completed; review Eligible; no existing review for booking; within submission window.

### Trigger
Customer submits review with required overall rating 1–5, optional structured tags, and optional public text.

### Steps
1. Customer opens eligible review entry
2. Customer enters overall rating, optional tags, optional text
3. Customer submits review
4. System records Submitted state — SM-CX-008
5. Operations moderation processes per policy — OQ-CX-015

### Expected Outcome
One Submitted review per booking; associations to Provider, Branch, Professional, and service stored; public display withheld until Published.

### Required Side Effects
Review audit trail created; moderation queue entry if applicable.

### Negative Checks
Second review same booking blocked; provider public reply V1 blocked.

### Open Decisions
OQ-CX-013, OQ-CX-015, OQ-CX-016, OQ-CX-017

### Source References
SM-CX-008; verified-review-eligibility-submission-and-public-display-model.md; FR-CX-024, FR-CX-025, FR-CX-026; RISK-CX-011, RISK-CX-013

---

## SCN-CX-026 — Customer Attempts to Submit Second Review for Same Booking

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** negative path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-CX-025

### Goal
Attempt duplicate review on same completed booking and receive block.

### Preconditions
Booking Completed; one review already Submitted or Published for same booking identifier.

### Trigger
Customer attempts second review submission for same booking.

### Steps
1. Customer opens review flow for booking with existing review
2. System detects existing review record
3. System blocks second submission — SM-CX-008 blocked transition
4. Customer receives duplicate rule message

### Expected Outcome
Second submission rejected; first review unchanged; no duplicate public score impact.

### Required Side Effects
Blocked attempt logged; one-review-per-booking rule enforced.

### Negative Checks
Second Submitted same booking forbidden; duplicate public reviews forbidden.

### Open Decisions
OQ-CX-019

### Source References
SM-CX-008; verified-review-eligibility-submission-and-public-display-model.md; FR-CX-025; RISK-CX-011

---

## SCN-CX-027 — Provider Attempts to Publish Public Response to Review in V1

**Status:** `DECIDED`  
**Criticality:** medium  
**Scenario Type:** negative path  
**Primary Actor:** Provider  
**Supporting Actors:** System  
**Related Requirements:** FR-CX-026

### Goal
Attempt provider public review reply in V1 and confirm feature is out of scope.

### Preconditions
Published review exists on Provider profile; V1 product scope active.

### Trigger
Provider attempts to publish public response to customer review.

### Steps
1. Provider attempts public reply action on published review
2. System evaluates V1 scope boundary
3. System rejects public reply capability
4. No provider public response published

### Expected Outcome
No provider public reply visible; published review content unchanged by provider reply action.

### Required Side Effects
Blocked attempt logged if applicable; review display remains customer-authored content only.

### Negative Checks
Provider public reply V1 OUT_OF_SCOPE; reply must not appear on discovery surfaces.

### Open Decisions
Future provider review response policy — open decisions register

### Source References
SM-CX-008; verified-review-eligibility-submission-and-public-display-model.md; FR-CX-026; README.md V1 exclusions

---

## SCN-CX-028 — Customer Creates Structured Complaint About Service Quality

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** System, Operations  
**Related Requirements:** FR-CX-028, FR-CX-027

### Goal
Open a private structured complaint about service quality linked to valid booking context.

### Preconditions
Customer Account Active; valid Booking or service context exists; issue category service quality selected.

### Trigger
Customer submits structured Complaint from Draft to Submitted.

### Steps
1. Customer selects service quality category
2. Customer provides structured text and links Booking context
3. Customer submits Complaint
4. System creates Submitted case — SM-CX-009
5. Operations receives case for review

### Expected Outcome
Private Complaint Submitted; no public review created; case enters Under Review per workflow.

### Required Side Effects
Full case trail started; customer sees own case in private support context; provider sees only necessary information when required — FR-CX-030.

### Negative Checks
Complaint must not publish publicly; must not auto-create negative public review; must not auto-suspend provider — FR-CX-033.

### Open Decisions
OQ-CX-021, OQ-CX-022

### Source References
SM-CX-009; complaint-support-case-and-private-resolution-model.md; FR-CX-027, FR-CX-028; RISK-CX-014, RISK-CX-017

---

## SCN-CX-029 — Customer Creates Complaint Concerning Private Media

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** Operations, System  
**Related Requirements:** FR-CX-029, FR-CX-028

### Goal
Report a private media concern without exposing consultation media to Provider.

### Preconditions
Customer Account Active; complaint context includes private consultation media reference or private media concern category.

### Trigger
Customer submits Complaint with private media concern category and optional limited evidence.

### Steps
1. Customer selects private media concern or related category
2. Customer references consultation media without provider direct access
3. Customer submits Complaint with structured text and permitted evidence
4. System routes case to Operations with full evidence view
5. Provider view excludes private consultation media direct access

### Expected Outcome
Complaint Submitted; Operations sees full evidence; Provider sees only necessary non-sensitive portions; private media protected.

### Required Side Effects
Evidence handling per matrix; escalation path for sensitive media — FR-CX-029.

### Negative Checks
Provider direct access to private consultation media forbidden; unnecessary sensitive evidence to Provider forbidden — RISK-CX-015.

### Open Decisions
OQ-CX-020

### Source References
SM-CX-009; complaint-support-case-and-private-resolution-model.md; FR-CX-029; RISK-CX-015

---

## SCN-CX-030 — Provider Sees Only Necessary Complaint Information and Not Internal Platform Notes

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Provider  
**Supporting Actors:** Customer, Operations, System  
**Related Requirements:** FR-CX-030, FR-CX-031

### Goal
Respond to Complaint with filtered provider view excluding internal Operations notes.

### Preconditions
Complaint Submitted or Under Review requiring Provider input; Operations added internal notes to case.

### Trigger
Provider opens Complaint case assigned for response.

### Steps
1. Operations adds internal investigation notes — FR-CX-031
2. Provider opens provider complaint view
3. System filters to necessary customer statement portions and case status
4. Provider submits response within boundary

### Expected Outcome
Provider sees necessary complaint information only; internal platform notes absent; Customer sees provider response in case timeline.

### Required Side Effects
Visibility matrix enforced; internal notes Operations-only; audit of provider response.

### Negative Checks
Internal platform notes must not render in provider view; full Operations investigation detail must not leak — RISK-CX-016.

### Open Decisions
OQ-CX-024

### Source References
SM-CX-009; complaint-support-case-and-private-resolution-model.md; FR-CX-030, FR-CX-031; RISK-CX-016

---

## SCN-CX-031 — Operations Reviews Complaint Without Automatically Suspending Provider

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Operations  
**Supporting Actors:** System, Provider, Customer  
**Related Requirements:** FR-CX-033, FR-CX-028

### Goal
Investigate Complaint while provider remains operational until explicit Operations decision.

### Preconditions
Complaint Submitted against Provider Organisation, Branch, or Professional; no prior automatic suspension rule triggered.

### Trigger
Operations opens Complaint for review.

### Steps
1. Complaint enters Under Review — SM-CX-009
2. Operations reviews case including internal notes
3. System does not auto-suspend or unpublish Provider on submit alone
4. Operations records investigation outcome without mandatory suspension side effect

### Expected Outcome
Provider remains Published and bookable unless separate explicit Operations suspension action taken; Complaint progresses through lifecycle.

### Required Side Effects
Case state transitions audited; provider visibility unchanged by intake alone.

### Negative Checks
Automatic suspension from one Complaint forbidden — SM-CX-009 blocked transition; silent public rating change forbidden.

### Open Decisions
OQ-CX-021, OQ-CX-022

### Source References
SM-CX-009; complaint-support-case-and-private-resolution-model.md; FR-CX-033; RISK-CX-018

---

## SCN-CX-032 — Complaint Resolution Remains Private and Does Not Automatically Overwrite Review Content

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Operations  
**Supporting Actors:** Customer, System  
**Related Requirements:** FR-CX-032, FR-CX-027, FR-CX-026

### Goal
Resolve Complaint without silently altering published Review content.

### Preconditions
Complaint linked to Booking that may have Published review; Complaint reaches Resolved state.

### Trigger
Operations marks Complaint Resolved with customer-visible outcome.

### Steps
1. Operations resolves Complaint with private outcome summary
2. System records Resolved then Closed — SM-CX-009
3. System preserves Published review content unchanged
4. Customer receives private resolution summary

### Expected Outcome
Complaint resolution private; Published review unchanged without separate moderation process; case history preserved — FR-CX-032.

### Required Side Effects
Resolution audit trail; review moderation path separate if content change ever required.

### Negative Checks
Complaint resolution must not silently overwrite review; complaint must not become public negative review.

### Open Decisions
OQ-CX-023, OQ-CX-024

### Source References
SM-CX-009, SM-CX-008; complaint-support-case-and-private-resolution-model.md; verified-review-eligibility-submission-and-public-display-model.md; FR-CX-027, FR-CX-032; RISK-CX-014

---

## SCN-CX-033 — Customer Attempts to Use Complaint System as Unrestricted Chat

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** negative path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-CX-028, FR-CX-027

### Goal
Attempt unstructured chat-style complaint and confirm structured case model enforced.

### Preconditions
Customer Account Active; valid complaint context exists.

### Trigger
Customer attempts to send free-form chat messages without structured case category and context.

### Steps
1. Customer opens complaint intake
2. Customer attempts unrestricted chat thread as primary interaction
3. System requires category, structured text, and valid context link
4. System blocks chat-only submission path

### Expected Outcome
No unrestricted chat thread created; Customer guided to structured Complaint submission or blocked with requirement message.

### Required Side Effects
SM-CX-009 not entered without structured Submitted case; inbox not used as chat channel.

### Negative Checks
Unrestricted chat as primary mechanism forbidden; inbox reply thread to provider forbidden — RISK-CX-017.

### Open Decisions
OQ-CX-020

### Source References
SM-CX-009; complaint-support-case-and-private-resolution-model.md; in-app-notification-inbox-model.md; FR-CX-028, FR-CX-027; RISK-CX-017

---

## SCN-CX-034 — Historical Review and Complaint Records Remain Preserved Under Applicable Retention Rules

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** System  
**Supporting Actors:** Customer, Operations  
**Related Requirements:** FR-CX-032, FR-CX-026

### Goal
Retain closed Complaint and Review records per retention policy for audit and customer history access.

### Preconditions
At least one Closed Complaint and one Published or Rejected Review exist for Customer; retention policy defined.

### Trigger
Retention policy evaluation period elapses or Customer or Operations requests historical record.

### Steps
1. Complaint reaches Closed state with full trail
2. Review reaches terminal Published, Rejected, or Edit Closed state
3. System applies retention rules without public exposure of private Complaint
4. Customer accesses own closed case summary; Operations accesses full history
5. Public discovery shows only Published reviews

### Expected Outcome
Historical records preserved per policy — OQ-CX-024; private Complaint remains private; Published reviews remain on public surfaces per display rules.

### Required Side Effects
Audit trail intact — RISK-CX-018 prevention; archived inbox items per OQ-CX-010 where applicable.

### Negative Checks
Support case history must not be deleted before retention allows; private Complaint must not appear on public provider page; complaint must not erase review without moderation.

### Open Decisions
OQ-CX-024, OQ-CX-010

### Source References
SM-CX-008, SM-CX-009; complaint-support-case-and-private-resolution-model.md; verified-review-eligibility-submission-and-public-display-model.md; customer-trust-retention-and-communication-boundaries.md; FR-CX-032, FR-CX-026; RISK-CX-018
