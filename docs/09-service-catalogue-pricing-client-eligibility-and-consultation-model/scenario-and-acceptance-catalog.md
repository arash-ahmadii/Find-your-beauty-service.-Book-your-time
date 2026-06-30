# Scenario and Acceptance Catalog — Service Catalogue Domain

**Status:** `DECIDED` (catalog format)  
**ID Prefix:** `SCN-SVC-`

---

## SCN-SVC-001 — Platform Operations Adds Service Template

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Platform Operations  
**Supporting Actors:** —  
**Related Requirements:** FR-SVC-001

### Goal
Add a new governed Service Template under an approved Service Category.

### Preconditions
- Service Category Active
- Governance process defined — OQ-SVC-002

### Trigger
Platform Operations creates template with rules (booking mode default, eligibility guidance)

### Steps
1. Operations drafts template under category
2. Operations sets default consultation requirement if applicable
3. Operations activates template

### Expected Outcome
Template Active; available for provider offerings; searchable in taxonomy

### Required Side Effects
- Taxonomy index updated for Search/Map
- Audit record created

### Negative Checks
- Template must not appear as bookable without provider offering
- No provider-created top-level category

### Open Decisions
OQ-SVC-001, OQ-SVC-002, OQ-SVC-003

### Source References
SM-SVC-002; SCN-SVC-001

---

## SCN-SVC-002 — Retire Service Template Preserving History

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** lifecycle  
**Primary Actor:** Platform Operations  
**Supporting Actors:** Provider Owner  
**Related Requirements:** FR-SVC-002

### Goal
Retire a Service Template without deleting historical booking records.

### Preconditions
- Template Active with existing offerings and historical bookings

### Trigger
Operations retires template

### Steps
1. Operations marks template Retired with effective date
2. System blocks new offerings on template
3. Existing offerings wind down per policy — ASSUMPTION
4. Historical bookings retain template snapshot

### Expected Outcome
No new offerings; historical records intact

### Required Side Effects
- Discovery removes template from new filter attachment
- Audit trail

### Negative Checks
- Historical booking records must not be deleted
- Must not orphan snapshot references

### Open Decisions
OQ-SVC-023

### Source References
SM-SVC-002; FR-SVC-002

---

## SCN-SVC-003 — Salon Creates Custom Display Service Under Template

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Provider Owner  
**Supporting Actors:** —  
**Related Requirements:** FR-SVC-003

### Goal
Create a provider-branded service mapped to platform template.

### Preconditions
- Organisation Approved or Published
- Active Service Template exists

### Trigger
Owner creates Provider Service Offering

### Steps
1. Owner selects Service Template
2. Owner sets display name (e.g. "Signature Balayage")
3. Owner sets price model, duration, eligibility, booking mode per rules
4. Owner saves offering

### Expected Outcome
Offering created with template mapping; display name stored

### Required Side Effects
- Searchable under template category
- Template rules enforced

### Negative Checks
- Must not bypass consultation requirement when template mandates
- Must not create unmapped offering

### Open Decisions
OQ-SVC-004

### Source References
FR-SVC-003; RISK-SVC-003

---

## SCN-SVC-004 — Provider Attempts Unapproved Top-Level Category

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** negative  
**Primary Actor:** Provider Owner  
**Supporting Actors:** System  
**Related Requirements:** FR-SVC-001, FR-SVC-003

### Goal
Attempt to create marketplace category outside platform taxonomy.

### Preconditions
- Owner has offering management access

### Trigger
Owner attempts to create custom top-level category

### Steps
1. Owner initiates custom category creation
2. System evaluates against taxonomy policy

### Expected Outcome
Creation blocked with explanation; owner directed to select approved template

### Required Side Effects
- Security/audit log of blocked attempt — ASSUMPTION

### Negative Checks
- Unapproved category must not appear in search
- Must not enter discovery index

### Open Decisions
OQ-SVC-004

### Source References
platform-service-taxonomy-and-governance-model.md; RISK-SVC-001

---

## SCN-SVC-005 — Service Active in One Branch Only

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Provider Owner  
**Supporting Actors:** Customer  
**Related Requirements:** FR-SVC-004

### Goal
Offer service at Branch A but not Branch B.

### Preconditions
- Organisation with two Active branches
- Offering exists at org level

### Trigger
Owner activates offering at Branch A only

### Steps
1. Owner enables offering at Branch A
2. Owner leaves Branch B inactive for offering
3. Customer searches near Branch B

### Expected Outcome
Service discoverable and bookable at Branch A; not at Branch B

### Required Side Effects
- Branch-scoped discovery index

### Negative Checks
- Must not show service at Branch B
- Must not allow branch B booking

### Open Decisions
—

### Source References
SM-SVC-004; FR-SVC-004

---

## SCN-SVC-006 — Professional Gains Service Capability at Branch

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Provider Owner  
**Supporting Actors:** Professional, Customer  
**Related Requirements:** FR-SVC-005, FR-SVC-014

### Goal
Make a Professional bookable for a service at a specific branch.

### Preconditions
- Offering active at branch
- Professional assigned to branch

### Trigger
Owner assigns Professional Capability

### Steps
1. Owner assigns capability for offering at branch
2. Customer selects branch and service
3. Professional appears in bookable professional list

### Expected Outcome
Professional bookable for service; others without capability not shown

### Required Side Effects
- Bookable Service Option validity updated

### Negative Checks
- Professional must not appear without capability
- Must not book professional for uncapable service

### Open Decisions
—

### Source References
SM-SVC-007; FR-SVC-005

---

## SCN-SVC-007 — Different Price and Duration per Professional

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** configuration  
**Primary Actor:** Provider Owner  
**Supporting Actors:** Customer  
**Related Requirements:** FR-SVC-006

### Goal
Configure senior stylist at higher price and longer duration than junior stylist.

### Preconditions
- Two professionals capable at same branch for same offering

### Trigger
Owner sets professional-specific price and duration

### Steps
1. Owner sets Professional A: fixed price X, 60 min
2. Owner sets Professional B: fixed price Y, 45 min
3. Customer views service with each professional

### Expected Outcome
Correct price and duration shown per professional selection

### Required Side Effects
- Duration feeds future availability calculation

### Negative Checks
- Must not show undefined price for instant booking
- Must not conflate professional prices

### Open Decisions
OQ-SVC-009

### Source References
FR-SVC-006; SM-SVC-011

---

## SCN-SVC-008 — Customer Views Fixed-Price Service

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** disclosure  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Related Requirements:** FR-SVC-009, FR-SVC-030

### Goal
See definite price before instant booking.

### Preconditions
- Offering Active, Instant Booking, Fixed Price defined

### Trigger
Customer views service in search and provider page

### Steps
1. Customer finds service on Map/Search
2. Customer opens provider page
3. Customer views price and duration

### Expected Outcome
Fixed price amount displayed without variability label

### Required Side Effects
- Domain 08 price card rules applied

### Negative Checks
- No platform-estimated price
- Must not show "from" label

### Open Decisions
—

### Source References
FR-SVC-009; pricing-duration-and-price-transparency-model.md

---

## SCN-SVC-009 — Customer Views Starting-From-Price Service

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** disclosure  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Related Requirements:** FR-SVC-010

### Goal
See minimum price with variability indication.

### Preconditions
- Offering with Starting From Price model

### Trigger
Customer views service

### Steps
1. Customer views discovery card
2. Customer reads price label

### Expected Outcome
Minimum price with explicit "from" indication

### Required Side Effects
- Variability acknowledgement at booking entry — ASSUMPTION

### Negative Checks
- Must not display as fixed final price

### Open Decisions
—

### Source References
FR-SVC-010; RISK-SVC-005

---

## SCN-SVC-010 — Customer Views Consultation-Required Service

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** disclosure  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Related Requirements:** FR-SVC-011, FR-SVC-013, FR-SVC-015

### Goal
Understand service requires consultation before booking.

### Preconditions
- Offering Consultation Required mode and price model

### Trigger
Customer views service

### Steps
1. Customer views service on provider page
2. Customer sees consultation-required label
3. Customer sees request consultation CTA, not instant book

### Expected Outcome
No numeric public price; consultation path clear

### Required Side Effects
- Booking mode disclosed

### Negative Checks
- No instant book CTA
- No invented price

### Open Decisions
OQ-SVC-003

### Source References
FR-SVC-011, FR-SVC-015

---

## SCN-SVC-011 — Customer Views One-Professional Package

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** disclosure  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Related Requirements:** FR-SVC-012, FR-SVC-024

### Goal
See package price, components and duration.

### Preconditions
- Valid V1 package: one pro, one branch, defined price and duration

### Trigger
Customer views package offering

### Steps
1. Customer opens package on provider page
2. Customer reviews components and total duration

### Expected Outcome
Package price, components and duration clearly shown

### Required Side Effects
- Instant booking available if mode and conditions valid

### Negative Checks
- Hidden components forbidden
- Must not imply multi-professional delivery

### Open Decisions
OQ-SVC-011

### Source References
FR-SVC-012; add-ons-packages-and-service-composition-model.md

---

## SCN-SVC-012 — Provider Attempts Multi-Professional Package V1

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** negative  
**Primary Actor:** Provider Owner  
**Supporting Actors:** System  
**Related Requirements:** FR-SVC-024, FR-SVC-025

### Goal
Attempt bridal package requiring hair stylist and makeup artist as single V1 booking.

### Preconditions
- Two professionals at branch with different services

### Trigger
Owner creates package with two professional requirements

### Steps
1. Owner selects hair service (Pro A) and makeup service (Pro B)
2. Owner attempts to save as single package

### Expected Outcome
Package creation blocked; clear V1 scope message

### Required Side Effects
- No package enters discovery

### Negative Checks
- Must not allow booking of multi-professional package
- Must not hide multi-pro requirement

### Open Decisions
—

### Source References
FR-SVC-025; RISK-SVC-015

---

## SCN-SVC-013 — Customer Selects Valid Simple Add-on

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Related Requirements:** FR-SVC-022

### Goal
Add compatible add-on to parent service.

### Preconditions
- Parent service selected
- Add-on Active with defined price and duration impact

### Trigger
Customer selects add-on

### Steps
1. Customer selects haircut service
2. Customer selects compatible blow-dry add-on
3. System updates total price and duration

### Expected Outcome
Add-on applied; totals updated before booking confirmation

### Required Side Effects
- Duration sum available for Domain 10

### Negative Checks
- Must not apply add-on without parent

### Open Decisions
OQ-SVC-013

### Source References
FR-SVC-022; SM-SVC-009

---

## SCN-SVC-014 — Customer Attempts Incompatible Add-on

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** negative  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-SVC-023

### Goal
Prevent add-on that invalidates professional or service context.

### Preconditions
- Add-on exists but not valid for selected professional

### Trigger
Customer attempts incompatible add-on selection

### Steps
1. Customer selects service with Professional B
2. Customer attempts add-on only valid for Professional A

### Expected Outcome
Add-on not selectable or selection rejected

### Required Side Effects
- Bookable integrity maintained

### Negative Checks
- Must not complete booking with invalid add-on

### Open Decisions
—

### Source References
FR-SVC-023; RISK-SVC-013

---

## SCN-SVC-015 — Service Visible but Temporarily Unavailable

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** availability  
**Primary Actor:** Provider Owner  
**Supporting Actors:** Customer  
**Related Requirements:** FR-SVC-016, FR-SVC-013

### Goal
Pause new bookings while keeping service visible with clear label.

### Preconditions
- Offering previously Active and discoverable

### Trigger
Owner sets Temporarily Unavailable

### Steps
1. Owner changes booking mode to Temporarily Unavailable
2. Customer views provider page

### Expected Outcome
Service visible with unavailable label; booking CTA disabled

### Required Side Effects
- Audit of mode change
- No new bookings accepted

### Negative Checks
- Must not show active Book Now
- Must not accept new booking requests

### Open Decisions
OQ-SVC-020

### Source References
FR-SVC-016; SM-SVC-005

---

## SCN-SVC-016 — Direct Booking Blocked for Consultation Required

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** negative  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-SVC-015, FR-SVC-014

### Goal
Prevent slot booking on consultation-required service.

### Preconditions
- Service booking mode Consultation Required

### Trigger
Customer attempts direct booking or slot selection

### Steps
1. Customer selects consultation-required colour service
2. Customer attempts to pick time slot directly

### Expected Outcome
Direct booking blocked; consultation request offered

### Required Side Effects
- SM-SVC-006 remains Valid for Consultation only

### Negative Checks
- No appointment created without consultation acceptance
- No silent instant book path

### Open Decisions
—

### Source References
FR-SVC-015; RISK-SVC-008

---

## SCN-SVC-017 — Customer Submits Consultation Without Images

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Related Requirements:** FR-SVC-017

### Goal
Submit structured consultation with required fields only.

### Preconditions
- Consultation Required service selected
- Customer Account Active

### Trigger
Customer submits consultation request

### Steps
1. Customer selects service, branch, date range
2. Customer enters structured description
3. Customer skips optional images
4. Customer submits

### Expected Outcome
Consultation Submitted; no booking created

### Required Side Effects
- Provider notified — ASSUMPTION
- Audit trail

### Negative Checks
- No booking created
- No free chat thread created

### Open Decisions
OQ-SVC-012

### Source References
FR-SVC-017; SM-SVC-008

---

## SCN-SVC-018 — Customer Submits Consultation With Private Images

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** privacy  
**Primary Actor:** Customer  
**Supporting Actors:** Authorised Provider Staff  
**Related Requirements:** FR-SVC-017, FR-SVC-019

### Goal
Upload optional reference images with private access only.

### Preconditions
- Consultation request in progress

### Trigger
Customer uploads consultation images

### Steps
1. Customer attaches reference images
2. Customer submits consultation
3. Authorised provider staff views images in consultation context

### Expected Outcome
Images accessible only to customer and authorised provider roles

### Required Side Effects
- Private media storage with access control
- Not in public portfolio

### Negative Checks
- Images must not appear in discovery
- Other customers must not access images

### Open Decisions
OQ-SVC-017, OQ-SVC-018

### Source References
FR-SVC-019; RISK-SVC-010

---

## SCN-SVC-019 — Provider Reviews Consultation Request

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Authorised Provider Staff  
**Supporting Actors:** Customer  
**Related Requirements:** FR-SVC-020

### Goal
Review structured consultation request and private media.

### Preconditions
- Consultation Submitted

### Trigger
Provider opens consultation queue

### Steps
1. Provider views request fields and optional images
2. Provider moves consultation to Under Review

### Expected Outcome
Provider has full structured context; no chat required

### Required Side Effects
- Access logged for media views — ASSUMPTION

### Negative Checks
- Unauthorised staff must not access consultation
- Must not expose images publicly

### Open Decisions
OQ-SVC-012

### Source References
FR-SVC-020; structured-consultation-and-private-media-model.md

---

## SCN-SVC-020 — Provider Proposes Price Duration and Options

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Authorised Provider Staff  
**Supporting Actors:** Customer  
**Related Requirements:** FR-SVC-020

### Goal
Send structured proposal with terms and appointment options.

### Preconditions
- Consultation Under Review

### Trigger
Provider approves consultation with proposal

### Steps
1. Provider sets price or range and duration
2. Provider adds service conditions if needed
3. Provider proposes appointment options
4. Provider sends proposal

### Expected Outcome
Consultation Proposal Sent; customer notified

### Required Side Effects
- Auditable proposal record
- Expiration timer starts — OQ-SVC-013

### Negative Checks
- Must not create booking automatically
- Must not use unstructured chat as response

### Open Decisions
OQ-SVC-013, OQ-SVC-015

### Source References
FR-SVC-020; SM-SVC-008

---

## SCN-SVC-021 — Customer Accepts Proposal and Enters Booking

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-SVC-021

### Goal
Convert accepted consultation to booking journey.

### Preconditions
- Proposal Sent, not expired

### Trigger
Customer accepts proposal

### Steps
1. Customer reviews proposed price, duration, conditions
2. Customer accepts
3. System locks consultation terms
4. Customer enters Domain 10 booking flow

### Expected Outcome
Booking journey started with consultation context; terms auditable

### Required Side Effects
- Consultation Accepted state
- Terms linked to booking attempt

### Negative Checks
- Must not skip acceptance
- Must not use expired proposal

### Open Decisions
OQ-SVC-013

### Source References
FR-SVC-021; SM-SVC-008

---

## SCN-SVC-022 — Customer Declines or Proposal Expires

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** alternative path  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-SVC-021

### Goal
Close consultation without booking when declined or expired.

### Preconditions
- Proposal Sent

### Trigger
Customer declines OR expiration period elapses

### Steps
1. Customer declines proposal OR system marks expired
2. Consultation moves to terminal state

### Expected Outcome
No booking created; consultation auditable as closed

### Required Side Effects
- No slot reserved — Domain 10

### Negative Checks
- Must not convert expired/declined proposal to booking — RISK-SVC-012

### Open Decisions
OQ-SVC-013, OQ-SVC-014

### Source References
FR-SVC-021; RISK-SVC-012

---

## SCN-SVC-023 — Provider Attempts Consultation Media as Portfolio

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** negative  
**Primary Actor:** Provider Owner  
**Supporting Actors:** System  
**Related Requirements:** FR-SVC-026, FR-SVC-019

### Goal
Block publishing consultation customer images to public portfolio.

### Preconditions
- Consultation with customer images exists

### Trigger
Owner attempts to add consultation image to public portfolio

### Steps
1. Owner selects consultation image for portfolio publish
2. System evaluates media class

### Expected Outcome
Action blocked without separate explicit customer consent

### Required Side Effects
- Privacy policy enforcement

### Negative Checks
- Image must not appear in public discovery feed
- Must not bypass consent — OQ-SVC-018

### Open Decisions
OQ-SVC-018, OQ-SVC-022

### Source References
FR-SVC-026; RISK-SVC-010

---

## SCN-SVC-024 — Price Changes After Future Booking Exists

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** edge case  
**Primary Actor:** Provider Owner  
**Supporting Actors:** Customer  
**Related Requirements:** FR-SVC-029, FR-SVC-027

### Goal
Preserve confirmed booking price when catalogue price changes.

### Preconditions
- Customer has confirmed future booking with price snapshot
- Owner increases service price

### Trigger
Owner updates offering price

### Steps
1. Owner changes fixed price from X to Y
2. System applies change to new bookings only
3. Existing confirmed booking retains snapshot X

### Expected Outcome
Historical and confirmed bookings unchanged; new bookings use Y

### Required Side Effects
- Audit of price change
- Notification policy per OQ-SVC-010 for edge cases

### Negative Checks
- Must not silently change confirmed booking price
- Must not conflate finance status with catalogue — RISK-SVC-021

### Open Decisions
OQ-SVC-010

### Source References
FR-SVC-029; SM-SVC-011

---

## SCN-SVC-025 — Professional Departs Historical Appointments Retain Context

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** lifecycle  
**Primary Actor:** Provider Owner  
**Supporting Actors:** Customer  
**Related Requirements:** FR-SVC-005, FR-SVC-027

### Goal
Remove professional bookability while preserving past appointment service context.

### Preconditions
- Professional has historical bookings
- Professional removed from organisation

### Trigger
Owner removes professional capability and membership

### Steps
1. Owner deactivates capabilities
2. Owner removes professional from branch
3. Customer views past appointment

### Expected Outcome
Past appointments show professional name and service snapshot; no new bookings for departed professional

### Required Side Effects
- Capability Removed state
- Snapshot preserved

### Negative Checks
- Must not delete historical service context
- Must not allow new bookings for removed professional

### Open Decisions
—

### Source References
Domain 07 SCN-IDORG-023; FR-SVC-027

---

## SCN-SVC-026 — Child Service Booked via Guardian Account

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Guardian (Customer Account)  
**Supporting Actors:** —  
**Related Requirements:** FR-SVC-018, FR-SVC-007

### Goal
Book children-eligible service for appointment recipient.

### Preconditions
- Guardian Account Active
- Appointment Recipient (child) defined
- Service children-eligible

### Trigger
Guardian books child haircut

### Steps
1. Guardian selects children-eligible service
2. Guardian selects child recipient
3. System validates eligibility
4. Guardian proceeds to booking flow

### Expected Outcome
Booking attributed to child recipient; eligibility enforced

### Required Side Effects
- Minimum recipient data only
- Eligibility disclosed before booking

### Negative Checks
- Must not require child Account
- Must not collect unnecessary sensitive data — RISK-SVC-017

### Open Decisions
OQ-SVC-005, OQ-SVC-006, OQ-SVC-007

### Source References
FR-SVC-018; Domain 07

---

## SCN-SVC-027 — Eligibility Mismatch Blocked at Booking

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** negative  
**Primary Actor:** Customer  
**Supporting Actors:** System  
**Related Requirements:** FR-SVC-007

### Goal
Block booking when customer context does not match service eligibility.

### Preconditions
- Women-only service offering
- Male customer self-booking

### Trigger
Customer attempts booking

### Steps
1. Customer selects women-only service
2. System evaluates customer/recipient eligibility
3. System blocks booking

### Expected Outcome
Booking blocked with clear eligibility message; no sensitive data collected

### Required Side Effects
- Suggest eligible alternatives where possible — ASSUMPTION

### Negative Checks
- Must not complete booking
- Must not use discriminatory messaging

### Open Decisions
Legal review — client-eligibility doc

### Source References
FR-SVC-007; RISK-SVC-016

---

## SCN-SVC-028 — Paused Service Blocks New Bookings Preserves History

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** lifecycle  
**Primary Actor:** Provider Owner  
**Supporting Actors:** Customer  
**Related Requirements:** FR-SVC-016, FR-SVC-027

### Goal
Pause service without destroying historical records.

### Preconditions
- Offering with past and possible future bookings

### Trigger
Owner pauses offering or sets Temporarily Unavailable

### Steps
1. Owner pauses service
2. New booking attempts blocked
3. Past bookings remain viewable with snapshot

### Expected Outcome
No new bookings; historical records intact

### Required Side Effects
- Mode/activation audit
- Discovery updated

### Negative Checks
- Must not delete historical offerings from past bookings
- Must not accept new bookings

### Open Decisions
OQ-SVC-020

### Source References
FR-SVC-016; SM-SVC-003

---

## SCN-SVC-029 — Platform Reviewer Audits High-Risk Configuration Change

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** governance  
**Primary Actor:** Platform Reviewer  
**Supporting Actors:** Provider Owner  
**Related Requirements:** FR-SVC-028

### Goal
Review audited high-risk service configuration change.

### Preconditions
- Owner changed booking mode from Instant to Consultation Required on popular offering
- Audit record exists

### Trigger
Reviewer opens configuration audit log

### Steps
1. Reviewer locates change record
2. Reviewer inspects prior and new values, actor, timestamp
3. Reviewer confirms change compliant or escalates

### Expected Outcome
Audit trail complete and accessible to authorised reviewer

### Required Side Effects
- Accountability for customer-facing change

### Negative Checks
- Change must not exist without audit record for high-risk fields

### Open Decisions
OQ-SVC-021

### Source References
FR-SVC-028

---

## SCN-SVC-030 — Portfolio View Without Bookability Assumption

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** trust  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Related Requirements:** FR-SVC-026

### Goal
View portfolio associated with service without assuming current bookability.

### Preconditions
- Portfolio images tagged to offering
- Offering currently Consultation Required or Temporarily Unavailable

### Trigger
Customer views portfolio gallery from provider page

### Steps
1. Customer browses portfolio images for balayage offering
2. Customer notes booking mode label separately from images

### Expected Outcome
Portfolio displayed; bookability determined by configuration not images

### Required Side Effects
- Booking mode and price labels independent of portfolio

### Negative Checks
- Portfolio must not imply instant availability
- Must not hide consultation requirement because of portfolio

### Open Decisions
OQ-SVC-022

### Source References
service-portfolio-context-and-public-visibility-policy.md; RISK-SVC-018
