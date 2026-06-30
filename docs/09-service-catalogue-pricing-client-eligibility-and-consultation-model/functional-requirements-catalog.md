# Functional Requirements Catalog — Service Catalogue Domain

**Status:** `DECIDED` (catalog format)  
**ID Prefix:** `FR-SVC-`

---

## FR-SVC-001 — Platform-Controlled Service Taxonomy

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Platform Service Taxonomy, Service Category, Service Template  
**Primary Actor:** Platform Operations  
**Supporting Actors:** Provider Owner  
**Scope:** Taxonomy governance

### Requirement
The system must maintain a platform-controlled canonical beauty-service taxonomy used consistently across Search, Map, Booking, Reviews, Portfolio and Reporting.

### Business Purpose
Prevents uncontrolled marketplace categories and ensures discoverability consistency.

### Preconditions
- Platform Operations role exists

### Trigger
Platform Operations creates or updates taxonomy element

### Expected Outcome
Taxonomy element available per lifecycle state; provider cannot create top-level categories

### Rules and Constraints
- Provider Organisations must not create new top-level marketplace categories
- Taxonomy changes preserve historical booking references

### Failure or Blocked Conditions
- Provider attempt to create unapproved top-level category blocked

### Privacy, Trust and Booking Implications
Consistent customer-facing service classification; accurate search filters

### Related Scenarios
SCN-SVC-001, SCN-SVC-004

### Source References
SM-SVC-001; ADR-020; platform-service-taxonomy-and-governance-model.md

---

## FR-SVC-002 — Taxonomy Element Retirement Without History Deletion

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Service Template, historical preservation  
**Primary Actor:** Platform Operations  
**Supporting Actors:** —  
**Scope:** Taxonomy lifecycle

### Requirement
The system must allow Platform Operations to pause, merge, rename or retire taxonomy elements without deleting historical booking records that reference them.

### Business Purpose
Enables taxonomy evolution while preserving audit and customer history.

### Preconditions
- Taxonomy element exists with possible historical references

### Trigger
Platform Operations retires or merges element

### Expected Outcome
Element unavailable for new configuration; historical records retain snapshot reference

### Rules and Constraints
- Retired elements block new offerings
- Merge requires successor mapping — OQ-SVC-023

### Failure or Blocked Conditions
- Merge without successor mapping blocked

### Privacy, Trust and Booking Implications
Customers retain accurate historical appointment context

### Related Scenarios
SCN-SVC-002

### Source References
SM-SVC-001, SM-SVC-002; RISK-SVC-019

---

## FR-SVC-003 — Provider Custom Offering Under Approved Template

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Provider Service Offering, Service Template, display name  
**Primary Actor:** Provider Owner  
**Supporting Actors:** Manager  
**Scope:** Offering creation

### Requirement
The system must allow Provider Organisations to create custom service offerings only under an approved platform Service Category or Service Template, with optional provider display name mapped to the template.

### Business Purpose
Balances provider differentiation with platform governance.

### Preconditions
- Active Service Template exists
- Provider Organisation Approved or Published

### Trigger
Owner creates new Provider Service Offering

### Expected Outcome
Offering created with mandatory template mapping; display name stored separately

### Rules and Constraints
- Custom offering must not bypass platform rules for pricing, booking mode, eligibility, duration, portfolio or consultation
- Display name must remain mapped to valid template

### Failure or Blocked Conditions
- Offering without template mapping rejected
- Misleading display name rejected — OQ-SVC-004

### Privacy, Trust and Booking Implications
Customers see accurate service context in discovery

### Related Scenarios
SCN-SVC-003, SCN-SVC-004

### Source References
SM-SVC-003; RISK-SVC-003

---

## FR-SVC-004 — Branch-Specific Service Activation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Branch activation, Provider Service Offering  
**Primary Actor:** Provider Owner  
**Supporting Actors:** Manager  
**Scope:** Branch configuration

### Requirement
The system must allow a Provider Organisation to activate a service offering in one Branch while keeping it inactive in another Branch.

### Business Purpose
Reflects real-world multi-branch operations.

### Preconditions
- Offering exists at organisation level
- Branch exists under organisation

### Trigger
Owner or Manager toggles branch activation for offering

### Expected Outcome
Offering bookable and discoverable only at activated branches

### Rules and Constraints
- Branch must be Active and publicly eligible for public discovery
- Inactive branch activation blocks branch-level bookability

### Failure or Blocked Conditions
- Activation at branch when offering Retired at org level blocked

### Privacy, Trust and Booking Implications
Customers see services only at branches that offer them

### Related Scenarios
SCN-SVC-005

### Source References
SM-SVC-004; provider-branch-professional-service-configuration-model.md

---

## FR-SVC-005 — Professional Capability Assignment

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Professional Capability, Bookable Service Option  
**Primary Actor:** Provider Owner  
**Supporting Actors:** Manager  
**Scope:** Professional configuration

### Requirement
The system must allow explicit assignment of Professional Capability per offering per Branch, and must only present a Professional as bookable for services they are explicitly capable of delivering in the selected Branch context.

### Business Purpose
Prevents incorrect professional-service assignment and customer disappointment.

### Preconditions
- Offering active at branch
- Professional member of organisation with branch assignment

### Trigger
Owner assigns or removes capability

### Expected Outcome
Professional bookability reflects explicit capability only

### Rules and Constraints
- Professional must not appear bookable without capability
- Capability removal blocks new bookings; history preserved

### Failure or Blocked Conditions
- Capability at branch without branch activation blocked

### Privacy, Trust and Booking Implications
Accurate professional selection; trust in booking accuracy

### Related Scenarios
SCN-SVC-006, SCN-SVC-025

### Source References
SM-SVC-007; RISK-SVC-004

---

## FR-SVC-006 — Professional-Specific Price and Duration

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Price model, duration  
**Primary Actor:** Provider Owner  
**Supporting Actors:** Manager  
**Scope:** Offering configuration

### Requirement
The system must allow price and duration to differ by Provider Organisation, Branch and Professional within platform policy, using only provider-defined values.

### Business Purpose
Supports tiered pricing and skill-based duration differences.

### Preconditions
- Offering and capability configured

### Trigger
Owner sets price or duration at org, branch or professional level

### Expected Outcome
Effective price and duration resolved per configuration hierarchy

### Rules and Constraints
- Platform must not invent or estimate values
- Most specific valid override applies per inheritance rules

### Failure or Blocked Conditions
- Instant booking with undefined duration blocked

### Privacy, Trust and Booking Implications
Transparent pricing per professional context

### Related Scenarios
SCN-SVC-007

### Source References
SM-SVC-011; pricing-duration-and-price-transparency-model.md

---

## FR-SVC-007 — Client Eligibility Disclosure

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Client eligibility  
**Primary Actor:** Customer  
**Supporting Actors:** Provider Owner  
**Scope:** Customer disclosure

### Requirement
The system must display client eligibility (women, men, children, mixed) for a service offering before the customer begins an irreversible booking action.

### Business Purpose
Prevents eligibility mismatch and supports informed choice.

### Preconditions
- Service offering visible to customer

### Trigger
Customer views service on provider page or booking entry

### Expected Outcome
Eligibility label visible; mismatch blocked at booking entry

### Rules and Constraints
- Eligibility separate from Service Category
- Provider not excluded from search solely due to broad category

### Failure or Blocked Conditions
- Booking proceeds without eligibility match blocked

### Privacy, Trust and Booking Implications
Minimises unnecessary data collection; lawful service targeting

### Related Scenarios
SCN-SVC-027

### Source References
client-eligibility-and-age-sensitive-service-policy.md; RISK-SVC-016

---

## FR-SVC-008 — Duration Disclosure Before Direct Booking

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Duration model, Instant Booking  
**Primary Actor:** Customer  
**Supporting Actors:** Provider Owner  
**Scope:** Booking entry

### Requirement
The system must display defined or policy-permitted estimated duration before a customer proceeds with direct Instant Booking.

### Business Purpose
Sets customer expectations and provides operational input to availability.

### Preconditions
- Booking mode is Instant Booking
- Price model satisfied

### Trigger
Customer enters instant booking flow

### Expected Outcome
Duration shown; booking blocked if duration undefined for instant path

### Rules and Constraints
- Must not show false duration when configuration incomplete
- Add-ons extend disclosed duration

### Failure or Blocked Conditions
- Instant booking without valid duration blocked

### Privacy, Trust and Booking Implications
Reduces scheduling disputes; availability accuracy — Domain 10

### Related Scenarios
SCN-SVC-008, SCN-SVC-011

### Source References
RISK-SVC-006; SM-SVC-006

---

## FR-SVC-009 — Fixed Price Display

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Fixed Price model  
**Primary Actor:** Customer  
**Supporting Actors:** Provider Owner  
**Scope:** Price transparency

### Requirement
When a service uses Fixed Price model, the system must display the provider-defined concrete price and must not present it as variable or estimated.

### Business Purpose
Price certainty builds trust and meets transparency requirements.

### Preconditions
- Offering configured with Fixed Price

### Trigger
Customer views service in discovery or booking entry

### Expected Outcome
Definite price amount displayed with fixed-price indication

### Rules and Constraints
- Platform must not invent price
- Domain 08 governs discovery card display

### Failure or Blocked Conditions
- Fixed label on Starting From price forbidden

### Privacy, Trust and Booking Implications
Customer trust in stated price

### Related Scenarios
SCN-SVC-008

### Source References
pricing-duration-and-price-transparency-model.md; FR-MAP-018

---

## FR-SVC-010 — Starting From Price Display

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Starting From Price model  
**Primary Actor:** Customer  
**Supporting Actors:** Provider Owner  
**Scope:** Price transparency

### Requirement
When a service uses Starting From Price model, the system must display the provider-defined minimum price with explicit variability indication and must not present it as a fixed final price.

### Business Purpose
Honest disclosure of price variability.

### Preconditions
- Offering configured with Starting From Price

### Trigger
Customer views service

### Expected Outcome
"From" price label and minimum amount shown

### Rules and Constraints
- Variability conditions disclosed where policy requires — ASSUMPTION

### Failure or Blocked Conditions
- Display as fixed certainty blocked

### Privacy, Trust and Booking Implications
Prevents misleading price perception — RISK-SVC-005

### Related Scenarios
SCN-SVC-009

### Source References
RISK-SVC-005; pricing-duration-and-price-transparency-model.md

---

## FR-SVC-011 — Consultation Required Price Display

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Consultation Required price model  
**Primary Actor:** Customer  
**Supporting Actors:** Provider Owner  
**Scope:** Price transparency

### Requirement
When a service uses Consultation Required price model, the system must not display a numeric public price until provider consultation response; it must display consultation-required indication instead.

### Business Purpose
Prevents false price certainty for variable-complexity services.

### Preconditions
- Booking mode or price model requires consultation

### Trigger
Customer views service

### Expected Outcome
Consultation-required label; no invented numeric price

### Rules and Constraints
- Proposed price shown only in consultation response context

### Failure or Blocked Conditions
- Numeric price in public discovery without provider definition blocked

### Privacy, Trust and Booking Implications
Accurate expectation setting

### Related Scenarios
SCN-SVC-010

### Source References
structured-consultation-and-private-media-model.md

---

## FR-SVC-012 — Package Price Display

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Package Price model  
**Primary Actor:** Customer  
**Supporting Actors:** Provider Owner  
**Scope:** Package transparency

### Requirement
When a service is a Package, the system must display the stated package price, all component services, and defined or determinable package duration.

### Business Purpose
Customers understand bundle contents and total commitment.

### Preconditions
- Valid V1 package configured

### Trigger
Customer views package offering

### Expected Outcome
Package price, components and duration disclosed

### Rules and Constraints
- One professional, one branch V1

### Failure or Blocked Conditions
- Package without defined price blocked from instant booking

### Privacy, Trust and Booking Implications
Prevents hidden bundle components — RISK-SVC-014

### Related Scenarios
SCN-SVC-011

### Source References
add-ons-packages-and-service-composition-model.md

---

## FR-SVC-013 — Booking Mode Disclosure

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Booking Mode  
**Primary Actor:** Customer  
**Supporting Actors:** Provider Owner  
**Scope:** Customer disclosure

### Requirement
The system must display the booking mode (Instant Booking, Consultation Required, Temporarily Unavailable) before the customer begins an irreversible booking action.

### Business Purpose
Prevents confusion between bookable and non-bookable paths.

### Preconditions
- Service offering visible

### Trigger
Customer views booking entry point

### Expected Outcome
Correct mode label and appropriate call-to-action

### Rules and Constraints
- Generic Request Only mode not in V1

### Failure or Blocked Conditions
- Misleading instant CTA on consultation service blocked

### Privacy, Trust and Booking Implications
Customer trust — RISK-SVC-008

### Related Scenarios
SCN-SVC-015, SCN-SVC-016

### Source References
SM-SVC-005; booking-mode-and-service-availability-policy.md

---

## FR-SVC-014 — Instant Booking Eligibility

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Bookable Service Option, Instant Booking  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Booking eligibility

### Requirement
The system must permit Instant Booking path only when all validity conditions are satisfied: published provider, active branch, active offering, professional capability if required, eligibility match, Instant Booking mode, valid price and duration, and future availability slot.

### Business Purpose
Existence of offering does not imply bookability.

### Preconditions
- Customer selects service for booking

### Trigger
Customer attempts instant booking

### Expected Outcome
Booking flow entered only when SM-SVC-006 state is Valid for Instant Booking

### Rules and Constraints
- Availability slot validation deferred to Domain 10
- This domain defines preconditions only

### Failure or Blocked Conditions
- Any failed precondition blocks instant path with clear reason

### Privacy, Trust and Booking Implications
Accurate bookability representation

### Related Scenarios
SCN-SVC-006, SCN-SVC-016

### Source References
SM-SVC-006; service-template-provider-offering-and-bookable-option-model.md

---

## FR-SVC-015 — Consultation Required Blocks Direct Booking

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Consultation Required booking mode  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Booking mode enforcement

### Requirement
The system must block direct availability selection and appointment creation for services with Consultation Required booking mode and must route the customer to structured consultation request instead.

### Business Purpose
Ensures complex services receive proper scoping before booking.

### Preconditions
- Booking mode is Consultation Required

### Trigger
Customer attempts direct booking

### Expected Outcome
Consultation request flow offered; direct booking blocked

### Rules and Constraints
- No silent appearance as instant bookable

### Failure or Blocked Conditions
- Direct slot booking on consultation service blocked

### Privacy, Trust and Booking Implications
Service suitability and price accuracy

### Related Scenarios
SCN-SVC-016

### Source References
SM-SVC-005; RISK-SVC-008

---

## FR-SVC-016 — Temporarily Unavailable Service State

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Temporarily Unavailable booking mode  
**Primary Actor:** Provider Owner  
**Supporting Actors:** Customer  
**Scope:** Service availability

### Requirement
The system must allow a service to remain visible where appropriate with Temporarily Unavailable booking mode while blocking all new booking requests.

### Business Purpose
Communicates pause without removing service from catalogue.

### Preconditions
- Offering otherwise valid

### Trigger
Owner sets Temporarily Unavailable or pauses offering

### Expected Outcome
Unavailable label shown; new bookings blocked; historical records preserved

### Rules and Constraints
- Paused service must not accept new direct bookings

### Failure or Blocked Conditions
- Active booking CTA while temporarily unavailable blocked

### Privacy, Trust and Booking Implications
Clear customer expectation

### Related Scenarios
SCN-SVC-015, SCN-SVC-028

### Source References
SM-SVC-003, SM-SVC-005

---

## FR-SVC-017 — Structured Consultation Request

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Structured consultation  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Scope:** Consultation workflow

### Requirement
The system must allow customers to submit structured consultation requests containing selected service, provider/branch, optional professional, preferred date range, structured description, and optional private images.

### Business Purpose
Formal consultation replaces free chat for V1.

### Preconditions
- Service booking mode Consultation Required or policy allows

### Trigger
Customer initiates consultation request

### Expected Outcome
Consultation record in Submitted state; no booking created

### Rules and Constraints
- No unrestricted chat thread as primary mechanism
- Images optional

### Failure or Blocked Conditions
- Consultation on instant-only service without policy blocked

### Privacy, Trust and Booking Implications
Consultation media treated as sensitive private data

### Related Scenarios
SCN-SVC-017, SCN-SVC-018

### Source References
SM-SVC-008; structured-consultation-and-private-media-model.md

---

## FR-SVC-018 — Child Service Eligibility via Guardian

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Client eligibility, Appointment Recipient  
**Primary Actor:** Guardian (Customer Account)  
**Supporting Actors:** —  
**Scope:** Child booking

### Requirement
The system must allow booking of children-eligible services only through a guardian Account with a valid Appointment Recipient record, enforcing children eligibility on the service offering.

### Business Purpose
Connects eligibility to Domain 07 recipient model without child Accounts.

### Preconditions
- Guardian Account Active
- Appointment Recipient defined
- Service marked children-eligible

### Trigger
Guardian books child-eligible service

### Expected Outcome
Booking attributed to recipient; eligibility validated

### Rules and Constraints
- Minimum child data per Domain 07
- No unnecessary sensitive data collection

### Failure or Blocked Conditions
- Adult-only service for child recipient blocked
- Child service without recipient blocked

### Privacy, Trust and Booking Implications
Child data protection — RISK-SVC-017

### Related Scenarios
SCN-SVC-026

### Source References
Domain 07 FR-IDORG; OQ-SVC-005, OQ-SVC-006

---

## FR-SVC-019 — Consultation Private Media Access Control

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Consultation media, private data  
**Primary Actor:** Authorised Provider Staff  
**Supporting Actors:** Customer  
**Scope:** Media privacy

### Requirement
The system must restrict consultation images to the uploading customer and authorised provider roles in the selected provider context; consultation media must not appear in public discovery or public portfolio.

### Business Purpose
Protects sensitive customer images.

### Preconditions
- Consultation request with optional images submitted

### Trigger
Authorised user requests consultation media access

### Expected Outcome
Access granted only to authorised parties via controlled access mechanism

### Rules and Constraints
- No public URLs for consultation media
- Portfolio publication requires separate consent

### Failure or Blocked Conditions
- Public exposure of consultation media blocked — RISK-SVC-010

### Privacy, Trust and Booking Implications
Critical privacy control; regulatory trust

### Related Scenarios
SCN-SVC-018, SCN-SVC-023

### Source References
Domain 03 security baseline; RISK-SVC-010

---

## FR-SVC-020 — Consultation Provider Response

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Structured consultation response  
**Primary Actor:** Authorised Provider Staff  
**Supporting Actors:** —  
**Scope:** Consultation workflow

### Requirement
The system must allow authorised provider staff to submit structured consultation responses including decision, proposed price or range, expected duration, service conditions, proposed appointment options, or limited request for additional information.

### Business Purpose
Structured response replaces unstructured negotiation.

### Preconditions
- Consultation in Submitted or Under Review state

### Trigger
Provider submits response

### Expected Outcome
Consultation moves to Proposal Sent or Declined; auditable response stored

### Rules and Constraints
- Not an unrestricted conversation thread
- Response time policy — OQ-SVC-012

### Failure or Blocked Conditions
- Empty approve response without price/duration when required blocked

### Privacy, Trust and Booking Implications
Customer receives clear proposal terms

### Related Scenarios
SCN-SVC-019, SCN-SVC-020

### Source References
SM-SVC-008; RISK-SVC-011

---

## FR-SVC-021 — Consultation Acceptance and Booking Conversion

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Consultation acceptance, booking conversion  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Scope:** Consultation to booking

### Requirement
The system must convert an approved consultation proposal into a valid booking journey only upon explicit customer acceptance before proposal expiration, preserving proposed price, duration and conditions in an auditable record.

### Business Purpose
Prevents unauthorised booking creation from consultation.

### Preconditions
- Consultation in Proposal Sent state
- Proposal not expired

### Trigger
Customer accepts proposal

### Expected Outcome
Customer enters Domain 10 booking flow with locked consultation terms

### Rules and Constraints
- Unaccepted or expired proposal must not create booking — RISK-SVC-012
- Slot validation remains Domain 10

### Failure or Blocked Conditions
- Auto-conversion without acceptance blocked
- Conversion of expired proposal blocked

### Privacy, Trust and Booking Implications
Audit trail for accepted terms

### Related Scenarios
SCN-SVC-021, SCN-SVC-022

### Source References
SM-SVC-008; OQ-SVC-013

---

## FR-SVC-022 — Simple Add-on Validation

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Add-on  
**Primary Actor:** Customer  
**Supporting Actors:** Provider Owner  
**Scope:** Service composition

### Requirement
The system must allow selection of add-ons only when parent service is selected, add-on is Active, branch and professional applicability are valid, and price and duration impacts are defined.

### Business Purpose
Prevents invalid service compositions.

### Preconditions
- Parent service selected in booking context
- Add-on configured

### Trigger
Customer selects add-on

### Expected Outcome
Add-on applied with updated price and duration totals

### Rules and Constraints
- V1 simple add-ons only
- No conditional rules engine

### Failure or Blocked Conditions
- Incompatible add-on not selectable

### Privacy, Trust and Booking Implications
Accurate duration for availability — Domain 10

### Related Scenarios
SCN-SVC-013

### Source References
SM-SVC-009; RISK-SVC-013

---

## FR-SVC-023 — Incompatible Add-on Prevention

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Add-on compatibility  
**Primary Actor:** System  
**Supporting Actors:** Customer  
**Scope:** Service composition

### Requirement
The system must prevent selection of add-ons that would invalidate the selected service, Professional or Branch context.

### Business Purpose
Maintains bookable integrity.

### Preconditions
- Customer attempts add-on selection

### Trigger
Add-on compatibility check

### Expected Outcome
Invalid add-ons hidden or rejected with reason

### Rules and Constraints
- Add-on must not make professional invalid for combined service

### Failure or Blocked Conditions
- Selection of incompatible add-on blocked

### Privacy, Trust and Booking Implications
Booking accuracy

### Related Scenarios
SCN-SVC-014

### Source References
add-ons-packages-and-service-composition-model.md

---

## FR-SVC-024 — Package Validation

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Package  
**Primary Actor:** Provider Owner  
**Supporting Actors:** System  
**Scope:** Package configuration

### Requirement
The system must allow package creation only when component services are defined, package price and duration are defined or determinable, and all components are deliverable by one Professional in one Branch.

### Business Purpose
Enforces V1 package simplicity rules.

### Preconditions
- Owner creates package

### Trigger
Package save or activation

### Expected Outcome
Valid package Active; invalid composition rejected

### Rules and Constraints
- Multi-professional and cross-branch packages blocked V1

### Failure or Blocked Conditions
- Invalid package composition blocked — FR-SVC-025

### Privacy, Trust and Booking Implications
Customer receives honest bundle definition

### Related Scenarios
SCN-SVC-011, SCN-SVC-012

### Source References
SM-SVC-010; RISK-SVC-015

---

## FR-SVC-025 — Multi-Professional Package Prohibition

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Package composition  
**Primary Actor:** System  
**Supporting Actors:** Provider Owner  
**Scope:** V1 scope boundary

### Requirement
The system must block creation and booking of packages that require multiple Professionals or multiple Branches as a single V1 booking.

### Business Purpose
Avoids scheduling complexity outside V1 scope.

### Preconditions
- Owner attempts multi-professional or cross-branch package

### Trigger
Package validation

### Expected Outcome
Package rejected with clear scope message

### Rules and Constraints
- OUT_OF_SCOPE V1 for multi-professional packages
- OUT_OF_SCOPE V1 for cross-branch packages

### Failure or Blocked Conditions
- Multi-professional package activation blocked

### Privacy, Trust and Booking Implications
Prevents impossible V1 booking promises — RISK-SVC-015

### Related Scenarios
SCN-SVC-012

### Source References
add-ons-packages-and-service-composition-model.md

---

## FR-SVC-026 — Portfolio and Consultation Media Separation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Portfolio, consultation media  
**Primary Actor:** Provider Owner  
**Supporting Actors:** Platform Operations  
**Scope:** Media visibility

### Requirement
The system must keep public portfolio media separate from consultation images and customer private uploads; consultation media must not be published to public portfolio without separate explicit consent.

### Business Purpose
Protects customer privacy and portfolio integrity.

### Preconditions
- Consultation media exists
- Provider maintains portfolio

### Trigger
Provider attempts portfolio publish or customer views discovery

### Expected Outcome
Only approved public portfolio in discovery; consultation media private

### Rules and Constraints
- Portfolio association does not imply bookability

### Failure or Blocked Conditions
- Consultation image in public portfolio feed blocked

### Privacy, Trust and Booking Implications
Critical trust boundary — RISK-SVC-010, RISK-SVC-018

### Related Scenarios
SCN-SVC-023, SCN-SVC-030

### Source References
service-portfolio-context-and-public-visibility-policy.md

---

## FR-SVC-027 — Historical Booking Service Snapshot

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Historical preservation  
**Primary Actor:** System  
**Supporting Actors:** —  
**Scope:** Booking records — Domain 10 integration

### Requirement
The system must preserve immutable snapshot of service offering, template mapping, display name, price basis, amounts, duration, booking mode, client eligibility, professional, branch, add-ons and package components at booking confirmation time.

### Business Purpose
Catalogue changes must not alter past booking truth.

### Preconditions
- Booking confirmed — Domain 10

### Trigger
Booking confirmation event

### Expected Outcome
Snapshot stored with booking record

### Rules and Constraints
- Taxonomy retirement does not delete snapshot references
- Professional departure does not remove snapshot context

### Failure or Blocked Conditions
- Booking without service snapshot forbidden — ASSUMPTION implementation phase

### Privacy, Trust and Booking Implications
Customer and provider dispute resolution; reporting accuracy

### Related Scenarios
SCN-SVC-024, SCN-SVC-025, SCN-SVC-028

### Source References
RISK-SVC-019; SM-SVC-003

---

## FR-SVC-028 — Audit High-Risk Service Configuration Changes

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Service configuration audit  
**Primary Actor:** Provider Owner  
**Supporting Actors:** Platform Reviewer  
**Scope:** Governance

### Requirement
The system must audit high-risk service configuration changes including booking mode changes, price model changes, major price changes, eligibility changes, and taxonomy-linked offering changes, recording actor, timestamp, prior and new values.

### Business Purpose
Supports operations review and dispute resolution.

### Preconditions
- Configuration change attempted

### Trigger
High-risk field update

### Expected Outcome
Audit record created; Platform Reviewer may access — ASSUMPTION

### Rules and Constraints
- Approval rules for changes — OQ-SVC-021

### Failure or Blocked Conditions
- Unaudited high-risk change forbidden — ASSUMPTION

### Privacy, Trust and Booking Implications
Accountability for customer-facing changes

### Related Scenarios
SCN-SVC-029

### Source References
OQ-SVC-021; provider-branch-professional-service-configuration-model.md

---

## FR-SVC-029 — Confirmed Booking Price Immunity

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Price change, snapshot  
**Primary Actor:** System  
**Supporting Actors:** Provider Owner, Customer  
**Scope:** Price change handling

### Requirement
The system must apply catalogue price changes only to new bookings and must not alter the price snapshot of already-confirmed future bookings without explicit policy-defined customer notification and consent — notification policy OQ-SVC-010.

### Business Purpose
Separates catalogue pricing from committed booking terms.

### Preconditions
- Confirmed future booking exists with price snapshot
- Provider changes offering price

### Trigger
Price configuration change

### Expected Outcome
Existing booking retains snapshot price; new bookings use new price

### Rules and Constraints
- Finance and payment status separate from catalogue — RISK-SVC-021

### Failure or Blocked Conditions
- Silent price change on confirmed booking blocked — `DECIDED` for snapshot honor

### Privacy, Trust and Booking Implications
Customer trust in confirmed appointments

### Related Scenarios
SCN-SVC-024

### Source References
SM-SVC-011; OQ-SVC-010; RISK-SVC-020

---

## FR-SVC-030 — Prohibit Platform Price Estimation

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Price transparency  
**Primary Actor:** System  
**Supporting Actors:** —  
**Scope:** V1 scope boundary

### Requirement
The system must not invent, estimate or display a price that the provider has not explicitly defined for the service context.

### Business Purpose
Platform truth must reflect provider-defined pricing only.

### Preconditions
- Service displayed in any customer-facing surface

### Trigger
Price display rendering

### Expected Outcome
Only provider-defined prices shown per price model rules

### Rules and Constraints
- OUT_OF_SCOPE V1 for platform price estimation

### Failure or Blocked Conditions
- Algorithmic price fill blocked

### Privacy, Trust and Booking Implications
Prevents misleading marketplace pricing — RISK-SVC-005

### Related Scenarios
SCN-SVC-008, SCN-SVC-009, SCN-SVC-010

### Source References
pricing-duration-and-price-transparency-model.md; confirmed scope boundaries
