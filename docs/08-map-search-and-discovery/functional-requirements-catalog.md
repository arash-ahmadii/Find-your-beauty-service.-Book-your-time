# Functional Requirements Catalog — Map, Search and Discovery

**Status:** `DECIDED` (catalog format)  
**ID Prefix:** `FR-MAP-`

---

## FR-MAP-001 — Browse Map Without Login

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Map-first discovery, public marketplace  
**Primary Actor:** Unregistered Visitor  
**Supporting Actors:** —  
**Scope:** Public discovery

### Requirement
The system must allow unauthenticated customers to view the Map tab, public map pins, and public provider/branch discovery content.

### Business Purpose
Reduces friction for marketplace discovery per ADR-013.

### Preconditions
- Published providers exist in queried area

### Trigger
Visitor opens Map without session

### Expected Outcome
Public discovery content displayed; no login prompt for browse

### Rules and Constraints
- No private customer or provider data exposed

### Failure or Blocked Conditions
- Non-Published locations never shown

### Privacy and Trust Implications
Anonymous browse; no PII collection required

### Related Scenarios
SCN-MAP-001, SCN-MAP-002

### Source References
ADR-013; FR-IDORG-002; SM-MAP-002

---

## FR-MAP-002 — Location Permission Available

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** User location, map centre  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Scope:** Map context

### Requirement
When location permission is granted, the system must centre the initial map on the user's location and enable distance-based relevance.

### Business Purpose
Improves local discovery relevance.

### Preconditions
- Device location permission granted

### Trigger
Customer opens Map with permission available

### Expected Outcome
Map centred on user; distance shown on results where applicable

### Rules and Constraints
- Location used for discovery only; not shared with providers via browse

### Failure or Blocked Conditions
- Invalid GPS falls back to city context

### Privacy and Trust Implications
Minimise location retention; see OQ-MAP-017

### Related Scenarios
SCN-MAP-001

### Source References
map-first-discovery-model.md; OQ-MAP-005

---

## FR-MAP-003 — Location Permission Unavailable Browse

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Default city, public browse  
**Primary Actor:** Customer or Visitor  
**Supporting Actors:** —  
**Scope:** Map context

### Requirement
When location permission is unavailable or denied, the system must still allow public map browsing centred on last selected city or platform default city without forcing permission.

### Business Purpose
Permission must not block discovery.

### Preconditions
- No location permission

### Trigger
Open Map

### Expected Outcome
Map centred on city; public pins shown

### Rules and Constraints
- "Near me" intents prompt city selection or default

### Failure or Blocked Conditions
- Must not block app with permission modal before browse

### Privacy and Trust Implications
No forced location collection

### Related Scenarios
SCN-MAP-002

### Source References
map-first-discovery-model.md; RISK-MAP-002

---

## FR-MAP-004 — Default and Manual City Selection

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** City context  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Scope:** Discovery context

### Requirement
The system must support platform default city, last selected city, and manual city change updating discovery results.

### Business Purpose
Discovery without GPS in Iran urban context.

### Preconditions
- City list or geocoding available — ASSUMPTION

### Trigger
Customer selects city

### Expected Outcome
Map and results reflect selected city

### Rules and Constraints
- Default city: OQ-MAP-002

### Failure or Blocked Conditions
- Invalid city handled gracefully

### Privacy and Trust Implications
City-level not precise home location

### Related Scenarios
SCN-MAP-003

### Source References
OQ-MAP-002, OQ-MAP-003

---

## FR-MAP-005 — Public Map Pin Eligibility

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Map pin, public bookable location  
**Primary Actor:** System  
**Supporting Actors:** —  
**Scope:** Discovery index

### Requirement
The system must show a map pin only for a public fixed bookable location that meets Published organisation, Active branch, public visibility authorisation, and operational bookability rules.

### Business Purpose
Map pin integrity and customer trust.

### Preconditions
- Location indexed from domain 07 rules

### Trigger
Map or discovery query

### Expected Outcome
Only eligible locations pinned

### Rules and Constraints
- Pin equals location not professional

### Failure or Blocked Conditions
- Ineligible locations excluded

### Privacy and Trust Implications
No private residences

### Related Scenarios
SCN-MAP-004, SCN-MAP-019, SCN-MAP-020

### Source References
ADR-012; public-location-and-map-pin-policy.md; SM-MAP-001

---

## FR-MAP-006 — Published Provider Visibility

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Published state  
**Primary Actor:** System  
**Supporting Actors:** —  
**Scope:** Discovery

### Requirement
The system must include only Provider Organisations in Published state in public discovery results.

### Business Purpose
Enforces approval and publication gates from domain 07.

### Preconditions
- Discovery query executed

### Trigger
Any public discovery

### Expected Outcome
Draft, Approved-only, paused, suspended, archived excluded

### Rules and Constraints
- Approved ≠ Published

### Failure or Blocked Conditions
- Stale index must refresh — RISK-MAP-013

### Privacy and Trust Implications
— 

### Related Scenarios
SCN-MAP-004, SCN-MAP-021

### Source References
FR-IDORG-009, FR-IDORG-010; SM-MAP-001

---

## FR-MAP-007 — Branch Visibility in Discovery

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Branch  
**Primary Actor:** System  
**Supporting Actors:** —  
**Scope:** Discovery

### Requirement
The system must represent each eligible Active public branch as a distinct discoverable location; paused or closed branches excluded.

### Business Purpose
Accurate multi-branch discovery.

### Preconditions
- Published organisation

### Trigger
Discovery query

### Expected Outcome
One result per eligible branch

### Rules and Constraints
- Multi-branch org may have multiple pins

### Failure or Blocked Conditions
- Inactive branch never pinned

### Privacy and Trust Implications
— 

### Related Scenarios
SCN-MAP-004

### Source References
provider-organisation-and-branch-model.md (domain 07)

---

## FR-MAP-008 — Multi-Branch Map Representation

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Multi-branch  
**Primary Actor:** System  
**Supporting Actors:** —  
**Scope:** Map

### Requirement
The system must display separate map pins for separate public branches of the same Provider Organisation.

### Business Purpose
Customer finds nearest branch.

### Preconditions
- Org with multiple eligible branches

### Trigger
Map load in area with multi-branch org

### Expected Outcome
Multiple pins; each opens correct branch context

### Rules and Constraints
- Not collapsed into single pin unless same coordinates — dedup ASSUMPTION

### Failure or Blocked Conditions
— 

### Privacy and Trust Implications
— 

### Related Scenarios
SCN-MAP-004

### Source References
public-location-and-map-pin-policy.md

---

## FR-MAP-009 — Private Location Exclusion

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Private address  
**Primary Actor:** System  
**Supporting Actors:** —  
**Scope:** Discovery

### Requirement
The system must never display private homes, private residential addresses, or undisclosed provider locations in public map or search results.

### Business Purpose
Safety and privacy.

### Preconditions
- Any discovery query

### Trigger
Index or query time

### Expected Outcome
Zero private locations in public results

### Rules and Constraints
- Home service OUT_OF_SCOPE V1

### Failure or Blocked Conditions
- Misclassified address flagged in verification — domain 07

### Privacy and Trust Implications
Critical privacy rule; RISK-MAP-003

### Related Scenarios
SCN-MAP-020

### Source References
ADR-018; RISK-MAP-003

---

## FR-MAP-010 — No Duplicate Professional Pins in Branch

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Professional, salon  
**Primary Actor:** System  
**Supporting Actors:** —  
**Scope:** Map

### Requirement
The system must not create separate map pins for individual professionals working inside the same salon branch.

### Business Purpose
Map pin equals location policy.

### Preconditions
- Salon with multiple professionals

### Trigger
Map render

### Expected Outcome
Single pin per branch

### Rules and Constraints
- Professionals on branch page and search only

### Failure or Blocked Conditions
- Duplicate pin generation forbidden

### Privacy and Trust Implications
— 

### Related Scenarios
SCN-MAP-018

### Source References
public-location-and-map-pin-policy.md; FR-IDORG-013 (domain 07)

---

## FR-MAP-011 — Professional Search With Location Context

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Professional search  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Scope:** Search

### Requirement
When a professional appears in search results, the system must display the valid public bookable branch/location for booking and must not create an additional map pin for that professional at a salon.

### Business Purpose
Clear booking context.

### Preconditions
- Professional actively assigned to Published branch

### Trigger
Search by professional name

### Expected Outcome
Professional result with organisation and branch names

### Rules and Constraints
- Services scoped to professional at branch

### Failure or Blocked Conditions
- Professional without public assignment excluded

### Privacy and Trust Implications
No private employment exposure

### Related Scenarios
SCN-MAP-007, SCN-MAP-018

### Source References
provider-professional-and-branch-discovery-model.md

---

## FR-MAP-012 — Search by Provider Organisation

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Exact search  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Scope:** Search

### Requirement
The system must support search by Provider Organisation name returning relevant public location results.

### Business Purpose
Brand-driven discovery.

### Preconditions
- Published providers indexed

### Trigger
User enters organisation name

### Expected Outcome
Matching branches/locations ranked by relevance

### Rules and Constraints
- FTS/trigram per ADR-020

### Failure or Blocked Conditions
- No match triggers no-result recovery

### Privacy and Trust Implications
— 

### Related Scenarios
SCN-MAP-006

### Source References
ADR-020; search-intent-and-query-understanding-model.md

---

## FR-MAP-013 — Map Pin Preview on Selection

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Preview card, bottom sheet  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Scope:** Map interaction

### Requirement
When a customer selects a map pin, the system must present a preview summary before full provider/branch page navigation.

### Business Purpose
Comparison without leaving map.

### Preconditions
- Pin selected

### Trigger
Tap pin

### Expected Outcome
Preview with organisation, branch, services match, rating, distance, availability hint, price where defined

### Rules and Constraints
- No invented price or availability

### Failure or Blocked Conditions
— 

### Privacy and Trust Implications
— 

### Related Scenarios
SCN-MAP-016

### Source References
SM-MAP-006; map-first-discovery-model.md

---

## FR-MAP-014 — Provider Page Entry From Map

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Navigation to detail  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Scope:** Map interaction

### Requirement
The system must allow navigation from map preview or result card to the appropriate provider or branch public page.

### Business Purpose
Path to booking.

### Preconditions
- Published location

### Trigger
Tap preview or result row

### Expected Outcome
Correct branch/provider context loaded

### Rules and Constraints
- Booking actions require login on page

### Failure or Blocked Conditions
- Paused provider page shows appropriate state — ASSUMPTION

### Privacy and Trust Implications
— 

### Related Scenarios
SCN-MAP-017

### Source References
provider-professional-and-branch-discovery-model.md

---

## FR-MAP-015 — Search by Service

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Service search  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Scope:** Search

### Requirement
The system must support search by service name and category returning locations offering matching services in scope.

### Business Purpose
Service-driven discovery.

### Preconditions
- Service catalogue indexed — domain 09

### Trigger
Service query

### Expected Outcome
Location results with matching service indicators

### Rules and Constraints
- Only services actually offered at branch

### Failure or Blocked Conditions
- EMPTY-003 recovery

### Privacy and Trust Implications
— 

### Related Scenarios
SCN-MAP-008

### Source References
ADR-020

---

## FR-MAP-016 — Intent Query Parsing

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Intent-aware search, Persian  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Scope:** Search

### Requirement
The system must parse natural Persian queries into structured intents (service, location, availability, price, eligibility, provider type) without chatbot conversation and apply supported intents to discovery.

### Business Purpose
Persian marketplace usability.

### Preconditions
- Query submitted

### Trigger
Search with multi-intent Persian phrase

### Expected Outcome
Structured filters + text search applied; unsupported parts fallback

### Rules and Constraints
- No AI chatbot; no unsupported promise

### Failure or Blocked Conditions
- Low confidence → text search fallback

### Privacy and Trust Implications
Query logging policy OQ-MAP-017

### Related Scenarios
SCN-MAP-009, SCN-MAP-010

### Source References
search-intent-and-query-understanding-model.md; RISK-MAP-009

---

## FR-MAP-017 — Structured Filtering

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** V1 filters  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Scope:** Discovery

### Requirement
The system must apply V1 filters consistently across map and search results.

### Business Purpose
Predictable narrowing.

### Preconditions
- Filter toggled

### Trigger
Filter change

### Expected Outcome
Results match all active filters (AND)

### Rules and Constraints
- Filter catalogue per filters document

### Failure or Blocked Conditions
- EMPTY-002 recovery

### Privacy and Trust Implications
— 

### Related Scenarios
SCN-MAP-011, SCN-MAP-012, SCN-MAP-024

### Source References
filters-availability-and-price-discovery-model.md; SM-MAP-004

---

## FR-MAP-018 — Availability Filtering

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Available today, this week  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Scope:** Discovery

### Requirement
When availability filters are active, the system must narrow results to providers with matching availability per availability domain rules; when inactive, must not hide Published providers solely for lacking immediate slots.

### Business Purpose
Balance discovery breadth and time intent.

### Preconditions
- Availability index — future domain

### Trigger
Availability filter or intent

### Expected Outcome
Filtered or full set per rules

### Rules and Constraints
- No false "available" claims — RISK-MAP-016

### Failure or Blocked Conditions
- EMPTY-004 recovery

### Privacy and Trust Implications
— 

### Related Scenarios
SCN-MAP-005, SCN-MAP-022, SCN-MAP-025

### Source References
FR-MAP-021; OQ-MAP-012; RISK-MAP-004

---

## FR-MAP-019 — Price Handling No Invention

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Price display  
**Primary Actor:** System  
**Supporting Actors:** Provider  
**Scope:** Discovery

### Requirement
The system must display prices only as defined by providers (fixed, from-price, consultation-required) and must not invent, estimate, or imply false price certainty.

### Business Purpose
Trust and legal accuracy.

### Preconditions
- Price metadata from catalogue

### Trigger
Result render

### Expected Outcome
Correct price label or none

### Rules and Constraints
- Price range filter only where prices exist

### Failure or Blocked Conditions
- Misleading display forbidden — RISK-MAP-005

### Privacy and Trust Implications
— 

### Related Scenarios
SCN-MAP-013

### Source References
filters-availability-and-price-discovery-model.md

---

## FR-MAP-020 — Search This Area

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Pending area, viewport  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Scope:** Map interaction

### Requirement
The system must not automatically refresh discovery results on continuous map panning; results update only when the customer confirms the visible area (e.g., "Search this area") or changes city, search, or filters.

### Business Purpose
Performance and intentional discovery.

### Preconditions
- Map panned beyond threshold

### Trigger
Confirm area search

### Expected Outcome
Results match confirmed viewport

### Rules and Constraints
- SM-MAP-005

### Failure or Blocked Conditions
- Rate limits on rapid confirm — ASSUMPTION

### Privacy and Trust Implications
— 

### Related Scenarios
SCN-MAP-015

### Source References
map-interaction-and-results-synchronisation-model.md; RISK-MAP-013

---

## FR-MAP-021 — Discover Without Immediate Availability

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Default browse  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Scope:** Discovery

### Requirement
By default, the system must show all Published providers in the discovery area regardless of immediate slot availability.

### Business Purpose
Avoid hiding quality supply.

### Preconditions
- No availability filter active

### Trigger
Default map/search load

### Expected Outcome
Full Published set ranked; earliest availability shown if known without excluding others

### Rules and Constraints
- Availability filter optional

### Failure or Blocked Conditions
— 

### Privacy and Trust Implications
— 

### Related Scenarios
SCN-MAP-004, SCN-MAP-022

### Source References
filters-availability-and-price-discovery-model.md

---

## FR-MAP-022 — Ranking Without Distance Only

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Ranking policy  
**Primary Actor:** System  
**Supporting Actors:** —  
**Scope:** Discovery

### Requirement
The system must rank results using the defined priority order (bookability when filtered, relevance, geography, reviews, verification, completeness, price only when requested) and must not use distance as the sole ranking signal.

### Business Purpose
Relevant discovery not just nearest.

### Preconditions
- Multiple candidates

### Trigger
Any ranked discovery

### Expected Outcome
Ordered per policy

### Rules and Constraints
- No paid boost V1

### Failure or Blocked Conditions
— 

### Privacy and Trust Implications
— 

### Related Scenarios
SCN-MAP-029

### Source References
search-results-ranking-and-explainability-policy.md; OQ-MAP-006

---

## FR-MAP-023 — No-Result Recovery

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Empty states  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Scope:** Discovery

### Requirement
The system must classify no-result situations and offer appropriate recovery actions that do not terminate the customer journey.

### Business Purpose
Retention and honest UX.

### Preconditions
- Zero or insufficient results

### Trigger
Discovery returns empty

### Expected Outcome
Typed empty state + recovery per taxonomy

### Rules and Constraints
- Honest messaging

### Failure or Blocked Conditions
— 

### Privacy and Trust Implications
— 

### Related Scenarios
SCN-MAP-023, SCN-MAP-024, SCN-MAP-025

### Source References
no-result-low-supply-and-recovery-model.md; RISK-MAP-017

---

## FR-MAP-024 — Verified-Only Filtering

**Status:** `DECIDED`  
**Criticality:** medium  
**Related Concepts:** Verified filter  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Scope:** Discovery

### Requirement
The system must support a verified-only filter limiting results to platform-verified Published providers.

### Business Purpose
Trust-sensitive customer choice.

### Preconditions
- Verification state indexed

### Trigger
Filter enabled

### Expected Outcome
Only verified providers shown

### Rules and Constraints
— 

### Failure or Blocked Conditions
- Empty if none verified — recovery

### Privacy and Trust Implications
— 

### Related Scenarios
SCN-MAP-014

### Source References
filters-availability-and-price-discovery-model.md

---

## FR-MAP-025 — Future Notify-Me Readiness

**Status:** `FUTURE_PHASE`  
**Criticality:** low  
**Related Concepts:** Notify-me, supply gap  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Scope:** Discovery

### Requirement
The system architecture must allow future capture of service-and-area notify-me intent without implementing notifications in V1.

### Business Purpose
Preserve product evolution for low-supply areas.

### Preconditions
- V1: conceptual only

### Trigger
User opts in — future

### Expected Outcome
V1: no functional notify; data model direction documented

### Rules and Constraints
- Not in V1 scope

### Failure or Blocked Conditions
— 

### Privacy and Trust Implications
Consent OQ-MAP-016

### Related Scenarios
SCN-MAP-030

### Source References
INNOV-MAP-003; SM-MAP-008

---

## FR-MAP-026 — Favourite After Login

**Status:** `DECIDED`  
**Criticality:** medium  
**Related Concepts:** Favourites  
**Primary Actor:** Authenticated Customer  
**Supporting Actors:** —  
**Scope:** Customer

### Requirement
The system must allow authenticated customers to favourite providers/branches from discovery context; favourites require login.

### Business Purpose
Personal beauty list.

### Preconditions
- Active session

### Trigger
Favourite action

### Expected Outcome
Favourite stored; optional map filter shortcut

### Rules and Constraints
- Target granularity OQ-MAP-014

### Failure or Blocked Conditions
- Unauthenticated prompt login

### Privacy and Trust Implications
Favourite list private to customer

### Related Scenarios
SCN-MAP-027, SCN-MAP-028

### Source References
SM-MAP-007; domain 07 customer model

---

## FR-MAP-027 — Search by Location and Neighbourhood

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Location search  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Scope:** Search

### Requirement
The system must support search by city, neighbourhood, region, and map viewport bounds using PostGIS geographic filtering.

### Business Purpose
Location-first marketplace.

### Preconditions
- Geographic index

### Trigger
Location term or viewport confirm

### Expected Outcome
Results within geographic scope

### Rules and Constraints
- ADR-020 PostGIS

### Failure or Blocked Conditions
- Expand area recovery

### Privacy and Trust Implications
— 

### Related Scenarios
SCN-MAP-009, SCN-MAP-015

### Source References
ADR-006, ADR-020

---

## FR-MAP-028 — Privacy-Safe Discovery Analytics

**Status:** `DECIDED`  
**Criticality:** medium  
**Related Concepts:** Analytics  
**Primary Actor:** System  
**Supporting Actors:** Operations  
**Scope:** Platform

### Requirement
The system must support aggregated discovery analytics (zero-result areas, popular intents) without exposing individual customer search queries to providers or unnecessary PII retention.

### Business Purpose
Supply planning and search quality.

### Preconditions
- Analytics pipeline — future implementation

### Trigger
Discovery events

### Expected Outcome
Aggregated metrics; retention per OQ-MAP-017

### Rules and Constraints
- No sale of query data

### Failure or Blocked Conditions
— 

### Privacy and Trust Implications
RISK-MAP-018

### Related Scenarios
SCN-MAP-023, SCN-MAP-029

### Source References
search-intent-and-query-understanding-model.md; OQ-MAP-017

---

## FR-MAP-029 — Map and Search Result Consistency

**Status:** `DECIDED`  
**Criticality:** critical  
**Related Concepts:** Synchronisation  
**Primary Actor:** System  
**Supporting Actors:** —  
**Scope:** Discovery

### Requirement
The system must use the same discovery rules, filters, and ranking for map bottom-sheet results and search list results for equivalent discovery context.

### Business Purpose
Prevent contradictory UX.

### Preconditions
- Same context

### Trigger
Parallel map and search views

### Expected Outcome
Identical result set ordering — ASSUMPTION allow presentation differences

### Rules and Constraints
- Single discovery engine

### Failure or Blocked Conditions
- Desync is defect — RISK-MAP-014

### Privacy and Trust Implications
— 

### Related Scenarios
SCN-MAP-016

### Source References
RISK-MAP-014; map-interaction-and-results-synchronisation-model.md

---

## FR-MAP-030 — Technical Failure Recovery

**Status:** `DECIDED`  
**Criticality:** high  
**Related Concepts:** Error state  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Scope:** Discovery

### Requirement
The system must present a distinct technical-failure empty state with retry when discovery services fail, separate from genuine no-supply states.

### Business Purpose
Honest error handling.

### Preconditions
- Discovery error

### Trigger
API/index failure

### Expected Outcome
EMPTY-006 state with retry

### Rules and Constraints
- Do not show as "no salons"

### Failure or Blocked Conditions
— 

### Privacy and Trust Implications
— 

### Related Scenarios
SCN-MAP-026

### Source References
no-result-low-supply-and-recovery-model.md

---

## Catalog Summary

| Metric | Count |
|--------|-------|
| Total FR-MAP | 30 |
| DECIDED | 29 |
| FUTURE_PHASE | 1 (FR-MAP-025) |
| Critical | 16 |
