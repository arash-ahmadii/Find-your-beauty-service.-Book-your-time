# Functional Requirements Catalog — Customer Experience, Notifications, Reviews, Complaints and Retention

**Status:** `DECIDED` (catalog format)  
**ID Prefix:** `FR-CX-`  
**Domain:** `12-customer-experience-notifications-reviews-complaints-and-retention-model`

---

## FR-CX-001 — Next Appointment Visibility

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Next Appointment, My Beauty, Confirmed Booking, Upcoming Appointment  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Scope:** My Beauty Next Appointment section

### Requirement
The system must display exactly one Next Appointment in My Beauty when the Customer has at least one Booking in Domain 10 reservation state Confirmed with a future appointment datetime, selecting the most relevant upcoming confirmed appointment per selection rules and excluding cancelled, past, and non-confirmed bookings.

### Business Purpose
Gives the Customer immediate access to the next confirmed visit without mixing future and historical appointment context.

### Preconditions
Customer Account Active; at least one Booking exists in Confirmed state with future datetime per Domain 10.

### Trigger
Customer opens My Beauty or underlying Booking state changes affecting upcoming confirmed appointments.

### Expected Outcome
Next Appointment shows date, time, Provider Organisation, public Branch, assigned Professional, selected services, payment method or status summary where applicable, cancel or reschedule eligibility per Domain 10, and action-required flags when applicable; internal provider operational notes, staff comments, finance internals, and other customer data remain hidden.

### Rules and Constraints
Cancelled bookings must not appear as Next Appointment; completed or past confirmed bookings move to Service History; when multiple future confirmed bookings exist, the system selects the nearest upcoming appointment — OQ-CX-002; My Beauty reflects Domain 10 booking state as source of truth — FR-CX-035.

### Customer Trust, Privacy and Retention Implications
False upcoming display erodes booking trust — RISK-CX-001; customer sees only customer-facing fields from my-beauty-next-appointment-and-active-actions-model.md; historical traceability preserved when appointment leaves Next Appointment.

### Related Scenarios
SCN-CX-001

### Source References
SM-CX-001; my-beauty-next-appointment-and-active-actions-model.md; RISK-CX-001; OQ-CX-002

---

## FR-CX-002 — Active Customer Actions

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Active Requests and Actions, My Beauty, Action Item  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Scope:** My Beauty Active Requests and Actions section

### Requirement
The system must surface items requiring Customer attention in a dedicated Active Requests and Actions section separate from Next Appointment and Service History, where each active item includes a clear reason, current status, required action when applicable, expiration context when relevant, and a valid product destination.

### Business Purpose
Concentrates time-sensitive customer obligations without turning My Beauty into unrestricted messaging or history.

### Preconditions
Customer Account Active; at least one qualifying active item exists from Domain 09 consultation, Domain 10 waitlist or booking change, Domain 11 payment or dispute context when enabled, or this domain support case update.

### Trigger
Qualifying entity enters an active customer-facing state or Customer opens My Beauty.

### Expected Outcome
Active items listed with valid destinations to Booking, Consultation, Waitlist Offer, payment or credit context, or support case; resolved, expired, declined, or withdrawn items removed from active list while retaining historical trace.

### Rules and Constraints
Active Requests must not become an unrestricted messaging inbox; expired, declined, and resolved items must not remain active — SM-CX-002; active item taxonomy defined in my-beauty-next-appointment-and-active-actions-model.md — OQ-CX-001.

### Customer Trust, Privacy and Retention Implications
Stale active items cause missed actions and support burden — RISK-CX-001; customer sees friendly status language, not internal operational codes; separation from history prevents confusion.

### Related Scenarios
SCN-CX-003, SCN-CX-004, SCN-CX-005, SCN-CX-006

### Source References
SM-CX-002, SM-CX-010; my-beauty-next-appointment-and-active-actions-model.md; RISK-CX-001; OQ-CX-001, OQ-CX-025

---

## FR-CX-003 — Consultation Action Visibility

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Consultation, Active Request, Consultation Proposal  
**Primary Actor:** System  
**Supporting Actors:** Customer, Provider  
**Scope:** Consultation items in Active Requests

### Requirement
The system must show consultation-related active items when a Consultation from Domain 09 is awaiting Provider response, has a proposal awaiting Customer acceptance, or is nearing proposal expiry, with status and destination linking to the Consultation record.

### Business Purpose
Ensures consultation-dependent services receive timely Customer action without presenting consultation as a confirmed booking.

### Preconditions
Customer Account Active; Consultation exists in a customer-actionable Domain 09 state.

### Trigger
Consultation state change or Customer opens Active Requests.

### Expected Outcome
Customer sees consultation reason, status, expiry context when applicable, and valid Consultation destination; declined or resolved consultations removed from active list.

### Rules and Constraints
Consultation must not display as Next Appointment or confirmed booking; consultation proposal expiry surfaced as time-sensitive operational context — SM-CX-002; source of truth is Domain 09 consultation state.

### Customer Trust, Privacy and Retention Implications
Hiding consultation status blocks service progression; mislabeling consultation as booking damages trust — RISK-CX-001; private consultation media not exposed in My Beauty summary.

### Related Scenarios
SCN-CX-003, SCN-CX-004

### Source References
SM-CX-002; my-beauty-next-appointment-and-active-actions-model.md; Domain 09; RISK-CX-001

---

## FR-CX-004 — Waitlist Offer Visibility

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Waitlist Offer, Active Request, Waitlist Acceptance  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Scope:** Waitlist offer items in Active Requests

### Requirement
The system must show a Waitlist Offer as an active item when Domain 10 issues an offer awaiting Customer acceptance, including offer status, expiry context, and destination to the Waitlist Offer acceptance flow, and must not present the offer as a confirmed booking until acceptance and recheck succeed.

### Business Purpose
Gives Customers a clear path to accept or decline time-limited waitlist slots without false booking certainty.

### Preconditions
Customer Account Active; active Waitlist Offer exists per Domain 10.

### Trigger
Waitlist Offer issued, expires, is accepted, declined, or Customer opens Active Requests.

### Expected Outcome
Active item visible while offer awaits acceptance; removed when accepted, declined, or expired; linked destination valid until expiry.

### Rules and Constraints
Waitlist Offer presentation must distinguish offer from Confirmed booking — SM-CX-002; acceptance requires Domain 10 final availability recheck; expired offers show expired state, not book action.

### Customer Trust, Privacy and Retention Implications
Presenting waitlist offer as confirmed booking is a prohibited invalid customer-facing state — RISK-CX-001; expiry context prevents false urgency beyond real offer window.

### Related Scenarios
SCN-CX-005

### Source References
SM-CX-002; my-beauty-next-appointment-and-active-actions-model.md; Domain 10; RISK-CX-001

---

## FR-CX-005 — Provider Booking Change Visibility

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Provider Booking Change, Booking Reschedule, Professional Reassignment  
**Primary Actor:** System  
**Supporting Actors:** Customer, Provider  
**Scope:** Customer visibility of provider-initiated booking changes

### Requirement
The system must make provider-side changes affecting a Customer Booking visible through customer-facing state in My Beauty and/or a transactional notification when the change affects appointment time, assigned Professional, Branch, services, or requires Customer acknowledgement per Domain 10.

### Business Purpose
Prevents silent schedule changes that leave Customers unaware of their appointment context.

### Preconditions
Booking exists in customer-visible state; Provider or system applies a booking change per Domain 10.

### Trigger
Provider-side booking change committed affecting customer-visible appointment attributes.

### Expected Outcome
Customer sees friendly change notice with updated appointment summary or active action requiring acknowledgement; internal schedule conflict resolution detail remains hidden.

### Rules and Constraints
Internal operational notes must not appear in customer change notice; change must appear in Active Requests when acknowledgement required — SM-CX-002; notification category Transactional — FR-CX-019, FR-CX-020.

### Customer Trust, Privacy and Retention Implications
Undisclosed booking changes destroy appointment trust — RISK-CX-001; customer receives accurate transactional notice without marketing bundling.

### Related Scenarios
SCN-CX-002

### Source References
SM-CX-001, SM-CX-002; my-beauty-next-appointment-and-active-actions-model.md; Domain 10; RISK-CX-001

---

## FR-CX-006 — Historical Service Visibility

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Service History, Completed Booking, Cancelled Booking, No-Show  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Scope:** Service History section in My Beauty

### Requirement
The system must list eligible historical appointments in Service History separate from Next Appointment and Active Requests, including Completed, Cancelled, and No-show outcomes per policy, while excluding future Confirmed bookings from history.

### Business Purpose
Preserves appointment context for customer reference and Rebook initiation without conflating past and future state.

### Preconditions
Customer Account Active; at least one booking with eligible historical outcome exists.

### Trigger
Customer opens Service History or booking reaches eligible historical outcome.

### Expected Outcome
History entries show provider, branch, professional, services, outcome, and historical price or duration as past context; future confirmed bookings remain in Next Appointment only.

### Rules and Constraints
Service History must not duplicate Next Appointment; cancelled and no-show entries are Rebook context only unless policy allows — service-history-rebook-and-favourites-model.md; historical traceability preserved.

### Customer Trust, Privacy and Retention Implications
Mixing history with upcoming appointments creates a confusing history dump — RISK-CX-001; customer sees own history only; internal finance settlement status not exposed.

### Related Scenarios
SCN-CX-007

### Source References
SM-CX-001; service-history-rebook-and-favourites-model.md; RISK-CX-001

---

## FR-CX-007 — Rebook Context Reconstruction

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Rebook, Service History, Booking Context  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Rebook initiation from Service History

### Requirement
The system must load historical booking context when Customer initiates Rebook from Service History, reconstructing Provider Organisation, Branch, Professional, Service Offering, and add-ons from the source booking while marking all elements subject to current validation.

### Business Purpose
Accelerates repeat booking while making explicit that historical context is informative, not authoritative for new confirmation.

### Preconditions
Customer Account Active; eligible history entry exists; Customer initiates Rebook.

### Trigger
Customer selects Rebook on a history entry.

### Expected Outcome
Rebook flow enters Context Loaded state with historical elements displayed; availability, price, and eligibility not taken from history alone — SM-CX-003.

### Rules and Constraints
Rebook is not a blind clone of the historical booking; consultation-required services must not use instant rebook path without Domain 09 conversion; source history preserved on abandonment — SM-CX-003.

### Customer Trust, Privacy and Retention Implications
Implying historical slot or price is still valid misleads Customers — RISK-CX-002; reconstruction transparency supports informed rebooking.

### Related Scenarios
SCN-CX-008, SCN-CX-009, SCN-CX-010

### Source References
SM-CX-003; service-history-rebook-and-favourites-model.md; RISK-CX-002, RISK-CX-003; OQ-CX-003

---

## FR-CX-008 — Rebook Current Validation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Rebook Validation, Current Price, Availability Recheck  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Scope:** Rebook validation before new booking confirmation

### Requirement
The system must revalidate on Rebook that Provider Organisation is Published, Branch is active and public, Professional is capable and assignable, Service Offering is active with valid booking mode, add-ons remain compatible, client eligibility passes Domain 09 rules, and current price and duration replace historical values before Customer confirms a new booking.

### Business Purpose
Ensures every Rebook confirmation reflects live catalogue, eligibility, and availability truth.

### Preconditions
Rebook initiated and context loaded from FR-CX-007.

### Trigger
System executes Rebook validation after context load or Customer proceeds toward confirmation.

### Expected Outcome
Validation passes to Ready to Book with current price, duration, and fresh Domain 10 availability; or Validation Failed with explicit messages and alternatives per FR-CX-009.

### Rules and Constraints
Historical price displayed only as past context; confirmation uses current price only; availability recalculated via Domain 10, not reused from history; validation outcomes audited — SM-CX-003.

### Customer Trust, Privacy and Retention Implications
Confirming at stale price or invalid professional context damages trust — RISK-CX-002; customer must see current price before confirming — SCN-CX-010.

### Related Scenarios
SCN-CX-008, SCN-CX-010

### Source References
SM-CX-003; service-history-rebook-and-favourites-model.md; Domain 09, Domain 10; RISK-CX-002; OQ-CX-003

---

## FR-CX-009 — No Silent Substitution During Rebook

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Rebook, Alternative Offer, Professional Substitution  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Scope:** Unavailable Rebook element handling

### Requirement
The system must not silently substitute Provider Organisation, Branch, Professional, Service Offering, price, or availability during Rebook; when the original element is unavailable, the system must stop or offer valid alternatives requiring explicit Customer selection and consent.

### Business Purpose
Prevents perceived bait-and-switch during repeat booking flows.

### Preconditions
Rebook validation detects unavailable original Provider, Branch, Professional, or Service Offering.

### Trigger
Rebook validation failure for one or more reconstructed elements.

### Expected Outcome
Rebook enters Alternatives Offered or Validation Failed with clear messaging; new booking proceeds only after Customer explicitly selects alternatives; no confirmed booking at historical price without current price display.

### Rules and Constraints
Forbidden outcomes include silent professional replacement, booking at historical price without current price display, skipping eligibility checks, and instant rebook for consultation-required services — service-history-rebook-and-favourites-model.md; recommendation logic — OQ-CX-003.

### Customer Trust, Privacy and Retention Implications
Silent substitution is a primary trust failure mode — RISK-CX-003; alternatives must be transparent and optional.

### Related Scenarios
SCN-CX-009

### Source References
SM-CX-003; service-history-rebook-and-favourites-model.md; RISK-CX-003; OQ-CX-003

---

## FR-CX-010 — Favourite Provider Organisation

**Status:** `DECIDED`  
**Criticality:** medium  
**Related Concepts:** Favourite, Provider Organisation, Public Discovery  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Favouriting published Provider Organisation

### Requirement
The system must allow Customer to add and remove a Favourite on a Provider Organisation that is Published and publicly discoverable per Domain 08, persisting the favourite in Active state until Customer removes it or entity becomes invalid per FR-CX-013.

### Business Purpose
Enables quick return to trusted providers without undisclosed ranking manipulation.

### Preconditions
Customer Account Active; target Provider Organisation is Published and publicly discoverable.

### Trigger
Customer adds or removes Provider Organisation favourite.

### Expected Outcome
Favourite recorded or removed with auditable add/remove event; Active favourite appears in Customer favourites list with valid discovery link.

### Rules and Constraints
Draft or private providers not favouritable; V1 must not use favourites for undisclosed paid ranking — customer-trust-retention-and-communication-boundaries.md; archival on unpublish — OQ-CX-004.

### Customer Trust, Privacy and Retention Implications
Favourites must not expose private provider relationships — RISK-CX-020; transparent use builds retention without dark patterns — RISK-CX-021.

### Related Scenarios
SCN-CX-011

### Source References
SM-CX-004; service-history-rebook-and-favourites-model.md; Domain 08; RISK-CX-020, RISK-CX-021; OQ-CX-004

---

## FR-CX-011 — Favourite Branch

**Status:** `DECIDED`  
**Criticality:** medium  
**Related Concepts:** Favourite, Branch, Public Location  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Favouriting public active Branch

### Requirement
The system must allow Customer to add and remove a Favourite on a Branch that is active, public, and associated with a Published Provider Organisation, excluding private address or non-public branch records.

### Business Purpose
Supports branch-level convenience for Customers who prefer a specific location.

### Preconditions
Customer Account Active; Branch is active, public, and linked to Published Provider Organisation.

### Trigger
Customer adds or removes Branch favourite.

### Expected Outcome
Branch favourite stored in Active state with valid public discovery destination; removed on Customer action or invalidation per FR-CX-013.

### Rules and Constraints
Private address branches blocked; archived unavailable context must not remain as active favourite; favourite removal auditable — SM-CX-004.

### Customer Trust, Privacy and Retention Implications
Favouriting non-public locations would expose hidden assignments — RISK-CX-020; customer controls add and remove.

### Related Scenarios
SCN-CX-011

### Source References
SM-CX-004; service-history-rebook-and-favourites-model.md; Domain 08; RISK-CX-020; OQ-CX-004

---

## FR-CX-012 — Favourite Professional

**Status:** `DECIDED`  
**Criticality:** medium  
**Related Concepts:** Favourite, Professional, Public Discoverability  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Favouriting publicly discoverable Professional

### Requirement
The system must allow Customer to add and remove a Favourite on a Professional who is publicly discoverable at a published Branch of a Published Provider Organisation.

### Business Purpose
Lets Customers return to preferred professionals when still publicly bookable.

### Preconditions
Customer Account Active; Professional is publicly discoverable per Domain 08 at a valid Branch.

### Trigger
Customer adds or removes Professional favourite.

### Expected Outcome
Professional favourite active with valid discovery link; blocked when professional is private or non-public.

### Rules and Constraints
Non-public professional records not favouritable; favourite must not reveal hidden branch assignments — service-history-rebook-and-favourites-model.md.

### Customer Trust, Privacy and Retention Implications
Private professional favouriting would expose non-public relationships — RISK-CX-020; customer retains full add/remove control.

### Related Scenarios
SCN-CX-012, SCN-CX-013

### Source References
SM-CX-004; service-history-rebook-and-favourites-model.md; Domain 08; RISK-CX-020; OQ-CX-004

---

## FR-CX-013 — Favourite Visibility Validation

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Favourite Invalidation, Public Discoverability  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Scope:** Favourite eligibility enforcement and invalidation

### Requirement
The system must block creation of Favourites for draft, private, or non-public entities and must transition existing Favourites to Invalidated or Removed when the underlying entity loses public discoverability or active published status, with Customer-visible indication when a favourite is no longer valid.

### Business Purpose
Keeps favourites aligned with public discovery boundaries and prevents stale or misleading shortcuts.

### Preconditions
Customer attempts favourite add or underlying entity publication status changes.

### Trigger
Favourite add attempt or entity unpublish, archive, or visibility change.

### Expected Outcome
Invalid favourite creation rejected with clear reason; existing favourites invalidated or removed per policy with auditable event — OQ-CX-004.

### Rules and Constraints
Favourite eligibility matrix in service-history-rebook-and-favourites-model.md is authoritative; archived unavailable context must not display as active favourite.

### Customer Trust, Privacy and Retention Implications
Allowing private entity favourites breaches discovery privacy — RISK-CX-020; stale favourites imply false availability — RISK-CX-021.

### Related Scenarios
SCN-CX-013

### Source References
SM-CX-004; service-history-rebook-and-favourites-model.md; RISK-CX-020, RISK-CX-021; OQ-CX-004

---

## FR-CX-014 — Routine Enable

**Status:** `DECIDED`  
**Criticality:** medium  
**Related Concepts:** Beauty Routine, Customer-Controlled Reminder, Routine Enable  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Customer-initiated routine creation and enablement

### Requirement
The system must allow Customer to enable a beauty routine only through explicit Customer action, optionally informed by completed service history or platform service-template guidance, with Customer-selected timing and notification preference taking highest priority.

### Business Purpose
Delivers optional retention reminders under Customer control, not provider or platform mandate.

### Preconditions
Customer Account Active; optional completed service history or template suggestion available.

### Trigger
Customer enables a routine.

### Expected Outcome
Routine enters Enabled state; reminders scheduled per Customer timing; no automatic booking created — SM-CX-005.

### Rules and Constraints
Provider must not activate routine or periodic reminders without Customer consent; platform template guidance is suggest-only — OQ-CX-005; provider-suggested interval subordinate to Customer — OQ-CX-006; retention notifications require preference allowance — FR-CX-018.

### Customer Trust, Privacy and Retention Implications
Mandatory routine enrollment is a prohibited manipulation pattern — RISK-CX-004, RISK-CX-021; routines must not imply medical or mandatory treatment — RISK-CX-005.

### Related Scenarios
SCN-CX-014, SCN-CX-017

### Source References
SM-CX-005; beauty-routines-and-customer-controlled-reminders-model.md; RISK-CX-004, RISK-CX-005, RISK-CX-006; OQ-CX-005, OQ-CX-006

---

## FR-CX-015 — Routine Pause

**Status:** `DECIDED`  
**Criticality:** medium  
**Related Concepts:** Beauty Routine, Routine Pause  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Temporary routine suspension

### Requirement
The system must allow Customer to pause an Enabled routine, suppressing routine reminders until Customer resumes, without deleting routine configuration.

### Business Purpose
Gives Customers temporary control without forcing reconfiguration.

### Preconditions
Routine exists in Enabled state.

### Trigger
Customer pauses routine.

### Expected Outcome
Routine enters Paused state; no routine reminders sent while Paused; Customer can resume to Enabled.

### Rules and Constraints
Only Customer may pause; provider cannot resume or enable on Customer behalf — SM-CX-005; paused routines do not create bookings.

### Customer Trust, Privacy and Retention Implications
Easy pause prevents reminder fatigue classified as spam — RISK-CX-004; supports customer control principle.

### Related Scenarios
SCN-CX-015

### Source References
SM-CX-005; beauty-routines-and-customer-controlled-reminders-model.md; RISK-CX-004

---

## FR-CX-016 — Routine Edit

**Status:** `DECIDED`  
**Criticality:** medium  
**Related Concepts:** Beauty Routine, Routine Timing, Notification Preference  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Customer modification of routine parameters

### Requirement
The system must allow Customer to edit timing, label, and linked service context of an Enabled or Paused routine, applying changes to future reminders only and recording preference change audit events.

### Business Purpose
Keeps routines aligned with changing Customer preferences without provider override.

### Preconditions
Routine exists in Enabled or Paused state.

### Trigger
Customer saves routine edits.

### Expected Outcome
Routine configuration updated; subsequent reminders use new timing; past reminder history unchanged.

### Rules and Constraints
Edited routine returns to Enabled from Edited per SM-CX-005; reminder language must follow allowed versus prohibited examples in beauty-routines-and-customer-controlled-reminders-model.md.

### Customer Trust, Privacy and Retention Implications
Customer preference priority prevents provider-driven interval override — RISK-CX-006; edits must not introduce medical claims — RISK-CX-005.

### Related Scenarios
SCN-CX-014

### Source References
SM-CX-005; beauty-routines-and-customer-controlled-reminders-model.md; RISK-CX-005, RISK-CX-006; OQ-CX-005, OQ-CX-006

---

## FR-CX-017 — Routine Deletion

**Status:** `DECIDED`  
**Criticality:** medium  
**Related Concepts:** Beauty Routine, Routine Deletion  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Permanent routine removal

### Requirement
The system must allow Customer to delete a routine from Enabled or Paused state, permanently stopping future reminders and removing active routine configuration while retaining deleted routine trace per retention policy.

### Business Purpose
Provides definitive opt-out from routine-based retention contact.

### Preconditions
Routine exists in Enabled or Paused state.

### Trigger
Customer deletes routine.

### Expected Outcome
Routine enters Deleted state; no further routine reminders scheduled; deletion auditable.

### Rules and Constraints
Deleted routines must not auto-re-enable; provider cannot recreate routine without Customer consent — SM-CX-005.

### Customer Trust, Privacy and Retention Implications
Deletion must fully stop retention reminders — RISK-CX-004; supports no dark-pattern retention — RISK-CX-021.

### Related Scenarios
SCN-CX-016

### Source References
SM-CX-005; beauty-routines-and-customer-controlled-reminders-model.md; RISK-CX-004, RISK-CX-021

---

## FR-CX-018 — Customer Notification Preference Control

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Notification Preference, Retention Notification, Operational Reminder  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Customer notification opt-in and opt-out

### Requirement
The system must allow Customer to control Optional Retention and Marketing notifications fully, to control Time-sensitive Operational reminders partially per policy, and must not allow disablement of core Transactional notifications required for booking, consultation, payment, and support facts.

### Business Purpose
Balances customer autonomy with delivery of legally and operationally necessary transactional facts.

### Preconditions
Customer Account Active; notification categories classified per FR-CX-019.

### Trigger
Customer updates notification preferences or system evaluates send eligibility.

### Expected Outcome
Retention and marketing sends respect Customer opt-out; transactional sends proceed when source event requires; operational sends follow partial control rules — OQ-CX-007.

### Rules and Constraints
Preference matrix in notification-classification-delivery-and-preference-model.md; routine reminders depend on routine enabled and retention preference; channel selection — OQ-CX-008.

### Customer Trust, Privacy and Retention Implications
Blocking transactional booking facts harms safety; over-contact erodes trust — RISK-CX-007, RISK-CX-021; customer control over optional retention is a trust principle.

### Related Scenarios
SCN-CX-020

### Source References
SM-CX-006; notification-classification-delivery-and-preference-model.md; RISK-CX-007, RISK-CX-021; OQ-CX-007, OQ-CX-008

---

## FR-CX-019 — Notification Classification

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Transactional Notification, Operational Notification, Retention Notification  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Scope:** Notification category assignment

### Requirement
The system must classify every notification into exactly one of Transactional, Time-sensitive Operational, or Optional Retention and Marketing based on source event type, assigning category before delivery and inbox persistence, and must include source event reference, recipient, reason, delivery destination, and customer action destination when applicable.

### Business Purpose
Enables correct preference enforcement, inbox presentation, and prohibition of marketing bundling.

### Preconditions
Qualifying source event occurs in Domain 09, 10, 11, or this domain.

### Trigger
System creates notification from source event.

### Expected Outcome
Notification record carries immutable category; classification matrix rules applied; marketing bundle flag false for Transactional and Operational events.

### Rules and Constraints
Booking confirmed, cancelled, rescheduled, provider booking change, consultation events, payment-status update, and support-case update are Transactional or Operational per matrix; routine and rebook reminders are Retention — notification-classification-delivery-and-preference-model.md.

### Customer Trust, Privacy and Retention Implications
Misclassification enables marketing in transactional channel — RISK-CX-007; accurate classification supports audit expectations — customer-trust-retention-and-communication-boundaries.md.

### Related Scenarios
SCN-CX-018, SCN-CX-019, SCN-CX-020

### Source References
SM-CX-006; notification-classification-delivery-and-preference-model.md; RISK-CX-007; OQ-CX-008

---

## FR-CX-020 — Transactional Notification Protection

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Transactional Notification, Marketing Bundling, Delivery Failure  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Scope:** Transactional notification content and delivery guarantees

### Requirement
The system must deliver Transactional notifications without bundled marketing, upsell, or promotional content, must create in-app inbox items for high-value transactional events even when push, SMS, or email delivery fails, and must not treat notification delivery as Customer acknowledgement of payment, dispute resolution, or booking change.

### Business Purpose
Protects critical customer facts from dilution, loss on channel failure, or false acknowledgement inference.

### Preconditions
Transactional source event occurs; notification classified per FR-CX-019.

### Trigger
Transactional notification send attempted.

### Expected Outcome
Transactional body contains only event-relevant facts; inbox item created on delivery failure — SCN-CX-021; delivery state separate from Customer acknowledgement — FR-CX-023.

### Rules and Constraints
Prohibited behaviours in notification-classification-delivery-and-preference-model.md; retry policy — OQ-CX-009; deduplication must not suppress distinct transactional facts.

### Customer Trust, Privacy and Retention Implications
Mixed marketing in booking confirmation is prohibited — RISK-CX-007; hidden critical events on delivery failure — RISK-CX-008; notification is not payment proof — customer-trust-retention-and-communication-boundaries.md.

### Related Scenarios
SCN-CX-018, SCN-CX-020, SCN-CX-021

### Source References
SM-CX-006, SM-CX-007; notification-classification-delivery-and-preference-model.md; in-app-notification-inbox-model.md; RISK-CX-007, RISK-CX-008; OQ-CX-009

---

## FR-CX-021 — In-app Notification Inbox

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** In-app Notification Inbox, Notification Item, Durable Record  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Scope:** V1 in-app notification inbox

### Requirement
The system must maintain a durable in-app Notification Inbox for the Customer containing relevant classified notifications with source event reference, category, customer-language title or summary, timestamp, read state, separate delivery state, and action-required flag when applicable.

### Business Purpose
Provides reliable customer-visible notification history independent of push, SMS, or email success.

### Preconditions
Customer Account Active; classified notification created per FR-CX-019.

### Trigger
Notification created or delivery attempted.

### Expected Outcome
Inbox item persisted for required categories per mapping table; Customer can view chronological inbox history subject to retention — OQ-CX-010.

### Rules and Constraints
Inbox is not a chat channel; internal operational notes forbidden in inbox body — in-app-notification-inbox-model.md; retention and grouping — OQ-CX-010, OQ-CX-011, OQ-CX-012.

### Customer Trust, Privacy and Retention Implications
Inbox exposing internal notes breaches privacy — RISK-CX-009; durable inbox prevents silent loss of critical events — RISK-CX-008.

### Related Scenarios
SCN-CX-021, SCN-CX-022

### Source References
SM-CX-007; in-app-notification-inbox-model.md; RISK-CX-008, RISK-CX-009; OQ-CX-010, OQ-CX-011, OQ-CX-012

---

## FR-CX-022 — Inbox Action Linking

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Context Link, Action-Required Inbox Item  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Scope:** Inbox item destinations

### Requirement
The system must link each action-required or context-bearing inbox item to a valid product destination among Booking, Consultation, Waitlist Offer, payment or credit status, review entry, routine or Rebook flow, or support case, and must disable or mark expired links when underlying context expires.

### Business Purpose
Lets Customers act on notifications without dead-end or misleading destinations.

### Preconditions
Inbox item created with applicable source event.

### Trigger
Customer opens inbox item or linked context expires.

### Expected Outcome
Valid link navigates to correct entity; expired waitlist offer shows expired state without book action; missing link forbidden for action-required transactional items.

### Rules and Constraints
Expired-action handling table in in-app-notification-inbox-model.md; active inbox item with no valid destination is invalid customer-facing state.

### Customer Trust, Privacy and Retention Implications
Broken action links block dispute and booking resolution — RISK-CX-008; inbox must not become reply thread to provider — RISK-CX-009.

### Related Scenarios
SCN-CX-022

### Source References
SM-CX-007; in-app-notification-inbox-model.md; RISK-CX-008, RISK-CX-009; OQ-CX-011, OQ-CX-012

---

## FR-CX-023 — Delivery-State and Read-State Separation

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Delivery State, Read State, Customer Acknowledgement  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Scope:** Inbox and channel state tracking

### Requirement
The system must record delivery state — push, SMS, email sent or failed — separately from read state — Customer opened inbox item — and must not infer Customer acknowledgement of booking change, payment, or dispute outcome from delivery success alone.

### Business Purpose
Preserves accurate engagement metrics and prevents false legal or operational acknowledgement.

### Preconditions
Notification exists with inbox item.

### Trigger
Channel delivery attempt completes or Customer opens inbox item.

### Expected Outcome
Delivery state and read state updated independently; Actioned state recorded only when Customer completes linked action where tracked — SM-CX-007.

### Rules and Constraints
Delivery ≠ acknowledgement — in-app-notification-inbox-model.md; read-state rules — OQ-CX-011.

### Customer Trust, Privacy and Retention Implications
Treating push delivery as dispute acceptance is prohibited — RISK-CX-008; supports honest communication audit — customer-trust-retention-and-communication-boundaries.md.

### Related Scenarios
SCN-CX-021, SCN-CX-022

### Source References
SM-CX-007; in-app-notification-inbox-model.md; RISK-CX-008; OQ-CX-011

---

## FR-CX-024 — Verified Review Eligibility After Completed Appointment

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Verified Review, Completed Attendance, Review Eligibility  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Scope:** Review eligibility gating

### Requirement
The system must permit Review submission only when Booking Attendance Status is Completed per Domain 10, submission window policy is satisfied, and no blocking eligibility rule applies, and must block Review for cancelled bookings and no-show without completion.

### Business Purpose
Ensures public reviews reflect verified completed service experiences.

### Preconditions
Booking exists with resolved attendance outcome.

### Trigger
Booking attendance reaches Completed or Customer attempts review entry.

### Expected Outcome
Eligible state allows Draft or submission; Not Eligible state blocks with explicit reason; cancelled and no-show without completion remain Not Eligible.

### Rules and Constraints
Attendance gate — RISK-CX-010; submission window — OQ-CX-013; eligibility flow in verified-review-eligibility-submission-and-public-display-model.md — SM-CX-008.

### Customer Trust, Privacy and Retention Implications
Reviews without completed service destroy review integrity — RISK-CX-010; customers see eligibility status for own reviews only until published.

### Related Scenarios
SCN-CX-023, SCN-CX-024

### Source References
SM-CX-008; verified-review-eligibility-submission-and-public-display-model.md; Domain 10; RISK-CX-010; OQ-CX-013

---

## FR-CX-025 — One Review Per Booking

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Review Duplication, Booking Association  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Scope:** V1 one-review-per-booking enforcement

### Requirement
The system must allow at most one Customer Review per completed Booking in V1, blocking second submission for the same booking identifier while retaining association to Provider Organisation, Branch, Professional, and service context.

### Business Purpose
Prevents duplicate scoring inflation and review spam on a single visit.

### Preconditions
Booking Completed; Customer eligible per FR-CX-024.

### Trigger
Customer submits Review or attempts second submission.

### Expected Outcome
First submission accepted to Submitted state; second submission rejected with explicit duplicate rule message — SM-CX-008.

### Rules and Constraints
Second Submitted same booking blocked; review structure requires overall rating 1–5, optional structured tags, optional public text — verified-review-eligibility-submission-and-public-display-model.md.

### Customer Trust, Privacy and Retention Implications
Duplicate reviews distort provider scores — RISK-CX-011; coerced or fraudulent patterns escalated via moderation — OQ-CX-019, RISK-CX-013.

### Related Scenarios
SCN-CX-025, SCN-CX-026

### Source References
SM-CX-008; verified-review-eligibility-submission-and-public-display-model.md; RISK-CX-011, RISK-CX-013; OQ-CX-019

---

## FR-CX-026 — Review Public Display Boundary

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Published Review, Public Discovery, Provider Profile  
**Primary Actor:** System  
**Supporting Actors:** Customer, Operations  
**Scope:** Public review visibility rules

### Requirement
The system must expose Reviews publicly on Provider and Branch discovery surfaces only when Review state is Published per moderation outcome, must withhold Submitted, Rejected, Eligible-not-submitted, and Draft reviews from public display, and must not allow Provider public reply to Review in V1.

### Business Purpose
Balances trustworthy public feedback with moderation, fairness, and V1 scope control.

### Preconditions
Review exists in Submitted or Published state.

### Trigger
Moderation decision or public profile render.

### Expected Outcome
Published reviews visible per policy; pending and rejected hidden from public; professional-level public rating display optional V1 — OQ-CX-018; material edits tracked after publication window — OQ-CX-014.

### Rules and Constraints
Publication timing and moderation — OQ-CX-015, OQ-CX-016, OQ-CX-017; low-volume professional rating threshold before public pro rating — RISK-CX-012; provider public reply OUT_OF_SCOPE V1.

### Customer Trust, Privacy and Retention Implications
Premature publication without moderation risks fraud — RISK-CX-013; unfair low-volume pro exposure — RISK-CX-012; review integrity is a trust principle.

### Related Scenarios
SCN-CX-025, SCN-CX-027

### Source References
SM-CX-008; verified-review-eligibility-submission-and-public-display-model.md; RISK-CX-012, RISK-CX-013; OQ-CX-014, OQ-CX-015, OQ-CX-016, OQ-CX-017, OQ-CX-018

---

## FR-CX-027 — Review and Complaint Separation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Review, Complaint, Private Resolution  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Scope:** Distinct review versus complaint pathways

### Requirement
The system must maintain separate product pathways for public Review and private Complaint such that Complaint submission does not create or overwrite public Review content, Complaint remains private, and Review does not substitute for structured Complaint resolution.

### Business Purpose
Prevents public shaming via complaints and prevents support issues from corrupting verified review signals.

### Preconditions
Customer has issue context or completed service context.

### Trigger
Customer initiates Review or Complaint flow.

### Expected Outcome
Review route enforces FR-CX-024 through FR-CX-026; Complaint route enforces FR-CX-028 through FR-CX-033; cross-contamination blocked.

### Rules and Constraints
Complaint auto-creates public negative review forbidden; complaint exposed publicly forbidden — complaint-support-case-and-private-resolution-model.md; resolution must not silently change public review without moderation — SM-CX-009.

### Customer Trust, Privacy and Retention Implications
Conflating complaint and review breaches privacy and review integrity — RISK-CX-014, RISK-CX-010; customers receive clear pathway choice.

### Related Scenarios
SCN-CX-028, SCN-CX-032

### Source References
SM-CX-008, SM-CX-009; complaint-support-case-and-private-resolution-model.md; verified-review-eligibility-submission-and-public-display-model.md; RISK-CX-010, RISK-CX-014

---

## FR-CX-028 — Structured Complaint Creation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Complaint, Support Case, Structured Submission  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Complaint intake

### Requirement
The system must allow Customer to create a structured Complaint by selecting a defined category, providing structured text, and linking valid context among Booking, payment record, Provider Organisation, Branch, Professional, Consultation, review moderation issue, or account or technical issue, without using unrestricted chat as the primary mechanism.

### Business Purpose
Enables actionable private support cases with consistent categorization and traceability.

### Preconditions
Customer Account Active; valid complaint context exists per complaint-support-case-and-private-resolution-model.md.

### Trigger
Customer submits Complaint from Draft to Submitted.

### Expected Outcome
Complaint record created in Submitted state with category, context link, and customer statement; enters SM-CX-009 lifecycle.

### Rules and Constraints
V1 categories include booking issue, provider cancellation, payment issue, service quality, professional conduct, location or hygiene, private media concern, account or technical; unrestricted chat thread as primary mechanism prohibited.

### Customer Trust, Privacy and Retention Implications
Complaint as chat erodes operability and privacy — RISK-CX-017; structured intake supports historical traceability — FR-CX-032.

### Related Scenarios
SCN-CX-028, SCN-CX-033

### Source References
SM-CX-009; complaint-support-case-and-private-resolution-model.md; RISK-CX-017

---

## FR-CX-029 — Complaint Evidence Privacy

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Complaint Evidence, Private Media, Image Upload  
**Primary Actor:** Customer  
**Supporting Actors:** Operations, Provider  
**Scope:** Evidence collection and exposure limits

### Requirement
The system must accept structured text and limited image evidence per policy for Complaints, must protect private consultation media by reference without granting Provider direct access, and must apply evidence type and size limits per open policy — OQ-CX-020.

### Business Purpose
Balances investigatory needs with minimal necessary exposure of sensitive material.

### Preconditions
Customer composes Complaint with optional evidence.

### Trigger
Customer attaches evidence or references private media context.

### Expected Outcome
Customer sees own uploads; Provider sees necessary portions only; Operations sees full evidence; private consultation media escalated to Operations only.

### Rules and Constraints
Evidence handling table in complaint-support-case-and-private-resolution-model.md; provider must not receive unnecessary sensitive evidence — RISK-CX-015.

### Customer Trust, Privacy and Retention Implications
Over-sharing complaint evidence to Provider harms customer safety — RISK-CX-015; private media protection is mandatory.

### Related Scenarios
SCN-CX-029

### Source References
SM-CX-009; complaint-support-case-and-private-resolution-model.md; RISK-CX-015; OQ-CX-020

---

## FR-CX-030 — Provider Complaint Visibility Limitation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Provider Complaint View, Necessary Information Only  
**Primary Actor:** System  
**Supporting Actors:** Provider, Customer, Operations  
**Scope:** Provider-facing complaint data

### Requirement
The system must expose to Provider only Complaint information necessary to respond to the case, including relevant customer statement portions and case status, and must withhold platform internal notes, unrelated customer data, and full Operations investigation detail.

### Business Purpose
Enables provider participation in resolution without leaking investigation strategy or sensitive customer data.

### Preconditions
Complaint in Under Review, Awaiting Provider, or equivalent state.

### Trigger
Provider accesses Complaint case view.

### Expected Outcome
Provider view filtered to necessary fields; internal platform notes absent; payment dispute detail limited per visibility matrix.

### Rules and Constraints
Visibility and data-access matrix in complaint-support-case-and-private-resolution-model.md; provider access to internal investigation notes prohibited — RISK-CX-016.

### Customer Trust, Privacy and Retention Implications
Internal note leak to Provider destroys investigation integrity — RISK-CX-016; customer informed what provider can see through case model boundaries.

### Related Scenarios
SCN-CX-030

### Source References
SM-CX-009; complaint-support-case-and-private-resolution-model.md; RISK-CX-016

---

## FR-CX-031 — Platform Internal-Note Privacy

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Internal Note, Operations Investigation, Complaint  
**Primary Actor:** Operations  
**Supporting Actors:** System  
**Scope:** Operations-only complaint notes

### Requirement
The system must store platform internal notes on Complaints accessible only to Operations, excluded from Customer and Provider views, with retention per policy — OQ-CX-024, and audit events on note creation.

### Business Purpose
Supports candid Operations investigation without customer or provider exposure.

### Preconditions
Complaint case exists; Operations user authorized.

### Trigger
Operations adds internal note or Customer or Provider views case.

### Expected Outcome
Internal notes visible only in Operations view; never rendered in inbox, My Beauty, or Provider complaint UI.

### Rules and Constraints
Prohibited complaint behaviours include provider access to internal investigation notes; inbox must not contain internal notes — FR-CX-021.

### Customer Trust, Privacy and Retention Implications
Internal note leak is a severe privacy failure — RISK-CX-016; supports auditable communications expectations.

### Related Scenarios
SCN-CX-030

### Source References
SM-CX-009; complaint-support-case-and-private-resolution-model.md; in-app-notification-inbox-model.md; RISK-CX-016; OQ-CX-024

---

## FR-CX-032 — Complaint Historical Traceability

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Complaint History, Audit Trail, Retention  
**Primary Actor:** System  
**Supporting Actors:** Customer, Operations  
**Scope:** Complaint and review record retention

### Requirement
The system must preserve full Complaint case trail including state transitions, customer and provider statements, resolution outcome, and linked Review identifiers without public exposure, and must preserve historical Review and Complaint records under applicable retention rules after closure.

### Business Purpose
Supports dispute replay, regulatory audit, and customer support continuity.

### Preconditions
Complaint or Review record exists.

### Trigger
Case state change, resolution, or retention policy application.

### Expected Outcome
Customer accesses own closed case summary; Operations accesses full history; public surfaces show only Published reviews; records retained per policy — OQ-CX-024.

### Rules and Constraints
Support case not historically traceable is a documented risk — RISK-CX-018; complaint resolution must not silently overwrite review content — SM-CX-009.

### Customer Trust, Privacy and Retention Implications
Lost case history blocks fair appeal and operations accountability — RISK-CX-018; privacy preserved while retaining internal audit.

### Related Scenarios
SCN-CX-032, SCN-CX-034

### Source References
SM-CX-009, SM-CX-008; complaint-support-case-and-private-resolution-model.md; customer-trust-retention-and-communication-boundaries.md; RISK-CX-018; OQ-CX-024

---

## FR-CX-033 — No Automatic Provider Suspension From One Complaint

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Provider Suspension, Complaint, Fair Process  
**Primary Actor:** System  
**Supporting Actors:** Operations, Provider  
**Scope:** Complaint outcome boundaries

### Requirement
The system must not automatically suspend, unpublish, or penalize a Provider Organisation, Branch, or Professional based solely on submission of a single Complaint, and must route suspension or visibility changes through explicit Operations decision outside automatic complaint intake.

### Business Purpose
Prevents unfair provider harm from unverified or malicious single reports while preserving investigation capability.

### Preconditions
Customer submits Complaint.

### Trigger
Complaint enters Submitted or Under Review state.

### Expected Outcome
Provider remains operational unless separate Operations action taken; complaint state progresses per SM-CX-009 without auto-suspension side effect.

### Rules and Constraints
Blocked transition One complaint → Provider suspended in SM-CX-009; escalation process — OQ-CX-022; response deadline — OQ-CX-021.

### Customer Trust, Privacy and Retention Implications
Automatic suspension from one case is unfair and damages marketplace trust — RISK-CX-018; complaint still enables private resolution.

### Related Scenarios
SCN-CX-031

### Source References
SM-CX-009; complaint-support-case-and-private-resolution-model.md; RISK-CX-018; OQ-CX-021, OQ-CX-022

---

## FR-CX-034 — Support Case Update Active Visibility

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Support Case Update, Active Request, Payment Dispute  
**Primary Actor:** System  
**Supporting Actors:** Customer, Operations  
**Scope:** Customer-visible support and dispute updates

### Requirement
The system must surface support case and payment dispute updates requiring Customer attention in Active Requests when Operations or system publishes a customer-visible update, linking to the private case summary until acknowledged or closed per SM-CX-010.

### Business Purpose
Ensures Customers receive dispute and complaint progress without public exposure or chat semantics.

### Preconditions
Support case or payment dispute exists with customer-visible update pending.

### Trigger
Operations publishes case update or case reaches resolved state requiring customer view.

### Expected Outcome
Active item appears with Update Available state; transitions to Acknowledged or Closed; resolved cases remain historically accessible — FR-CX-032.

### Rules and Constraints
Customer sees dispute status in support or payment context only, not internal finance settlement detail — my-beauty-next-appointment-and-active-actions-model.md; OQ-CX-025.

### Customer Trust, Privacy and Retention Implications
Hidden dispute updates cause escalated chargebacks and trust loss — RISK-CX-018; minimises data shown to customer-facing summary only.

### Related Scenarios
SCN-CX-006

### Source References
SM-CX-010, SM-CX-002; my-beauty-next-appointment-and-active-actions-model.md; complaint-support-case-and-private-resolution-model.md; RISK-CX-018; OQ-CX-025

---

## FR-CX-035 — My Beauty Domain Source-of-Truth Reflection

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Source of Truth, My Beauty, State Synchronization  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Scope:** Cross-domain My Beauty data accuracy

### Requirement
The system must render My Beauty sections from authoritative Domain 10 booking state, Domain 09 consultation state, Domain 11 payment summary, and this domain review, complaint, notification, favourite, and routine state without customer-visible cached overrides that contradict source systems.

### Business Purpose
Prevents stale or fabricated My Beauty presentation that contradicts booking and payment reality.

### Preconditions
Integrated domain events and reads available to customer experience layer.

### Trigger
Customer opens My Beauty or authoritative domain state changes.

### Expected Outcome
Next Appointment, Active Requests, Service History, favourites, and routines reflect current authoritative state; invalid customer-facing states listed in my-beauty-next-appointment-and-active-actions-model.md do not occur.

### Rules and Constraints
My Beauty reflects source domains, not unvalidated local overrides; professional reassignment shown only when booking affected; payment dispute open shown as support context, not settlement internals.

### Customer Trust, Privacy and Retention Implications
Stale My Beauty state is indistinguishable from platform dishonesty — RISK-CX-001, RISK-CX-002; underpins all customer retention surfaces.

### Related Scenarios
SCN-CX-001, SCN-CX-007

### Source References
SM-CX-001, SM-CX-002; my-beauty-next-appointment-and-active-actions-model.md; customer-trust-retention-and-communication-boundaries.md; RISK-CX-001, RISK-CX-002
