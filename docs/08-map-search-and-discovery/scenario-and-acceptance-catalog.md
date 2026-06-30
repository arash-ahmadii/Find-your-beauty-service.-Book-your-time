# Scenario and Acceptance Catalog — Map, Search and Discovery

**Status:** `DECIDED` (catalog format)  
**ID Prefix:** `SCN-MAP-`

---

## SCN-MAP-001 — First-Time Customer Map With Location Permission

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** First-time Visitor  
**Supporting Actors:** —  
**Related Requirements:** FR-MAP-001, FR-MAP-002

### Goal
Open Map centred on user location and see nearby Published providers.

### Preconditions
- Location permission granted; Published providers near user exist

### Trigger
Visitor opens Map tab

### Steps
1. Visitor opens Customer App Map tab
2. System centres on user location
3. System loads Published pins in viewport
4. Result bottom sheet shows ranked locations

### Expected Outcome
Map centred on user; public pins visible; no login required

### Required Side Effects
Discovery context Ready; distance on cards if applicable

### Negative Checks
- Non-Published providers not shown
- Login not required

### Open Decisions
OQ-MAP-005

### Source References
SM-MAP-002; ADR-013

---

## SCN-MAP-002 — First-Time Customer Map Without Location Permission

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** First-time Visitor  
**Supporting Actors:** —  
**Related Requirements:** FR-MAP-001, FR-MAP-003

### Goal
Browse map without granting location permission.

### Preconditions
- Permission denied or not requested

### Trigger
Open Map

### Steps
1. Visitor opens Map
2. System uses default or last city centre
3. Published pins shown for city viewport
4. No blocking permission gate before browse

### Expected Outcome
Public discovery works without GPS

### Required Side Effects
City context in discovery context

### Negative Checks
- No forced permission modal before pins
- "Near me" not applied without GPS

### Open Decisions
OQ-MAP-002

### Source References
RISK-MAP-002

---

## SCN-MAP-003 — Customer Changes City Manually

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Related Requirements:** FR-MAP-004

### Goal
Discover providers in another city.

### Preconditions
- City selector available

### Trigger
Customer selects different city

### Steps
1. Customer opens city selector
2. Selects new city
3. Map recentres
4. Discovery refreshes for new city

### Expected Outcome
Results reflect selected city; last city persisted per policy

### Required Side Effects
Discovery context updated

### Negative Checks
- Previous city results not mixed

### Open Decisions
OQ-MAP-003

### Source References
map-first-discovery-model.md

---

## SCN-MAP-004 — Customer Sees All Published Providers in Area

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Related Requirements:** FR-MAP-006, FR-MAP-007, FR-MAP-021

### Goal
Default browse shows full Published supply without availability filter.

### Preconditions
- Multiple Published providers; some without immediate slots

### Trigger
Open map in area with default filters

### Steps
1. Customer opens Map
2. Confirms area if needed
3. System returns all Published in viewport
4. Providers without today slots still listed

### Expected Outcome
All Published shown; availability filter off by default

### Required Side Effects
Ranking applied; not distance-only

### Negative Checks
- Providers with no immediate slot not hidden by default

### Open Decisions
None

### Source References
FR-MAP-021; filters document

---

## SCN-MAP-005 — Customer Filters Available Today

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Related Requirements:** FR-MAP-018

### Goal
Narrow to providers with slots today.

### Preconditions
- Subset has today availability

### Trigger
Toggle Available today filter

### Steps
1. Customer views full Published set
2. Enables Available today
3. Results refresh

### Expected Outcome
Only providers with valid today slots shown

### Required Side Effects
Ranking considers bookability

### Negative Checks
- Providers without slots excluded
- No false "available" for excluded providers

### Open Decisions
OQ-MAP-012

### Source References
RISK-MAP-004, RISK-MAP-016

---

## SCN-MAP-006 — Customer Searches by Salon Name

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Related Requirements:** FR-MAP-012

### Goal
Find salon by brand name.

### Preconditions
- Published salon indexed

### Trigger
Enter organisation name in search

### Steps
1. Customer enters salon name
2. System exact/trigram match
3. Location results displayed on map and list

### Expected Outcome
Matching salon branch(es) returned

### Required Side Effects
Search query lifecycle Results

### Negative Checks
- Draft salon not returned

### Open Decisions
None

### Source References
ADR-020

---

## SCN-MAP-007 — Customer Searches by Professional Name

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Related Requirements:** FR-MAP-011, FR-MAP-012

### Goal
Find stylist by name with booking location clear.

### Preconditions
- Professional assigned to Published branch

### Trigger
Search professional name

### Steps
1. Customer searches name
2. Professional result shown with org and branch
3. No new map pin created at salon

### Expected Outcome
Professional discoverable with location context

### Required Side Effects
— 

### Negative Checks
- No duplicate pin for professional
- Deactivated professional excluded

### Open Decisions
None

### Source References
SCN-IDORG-016 equivalent; domain 07

---

## SCN-MAP-008 — Customer Searches by Service

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Related Requirements:** FR-MAP-015

### Goal
Find locations offering a service.

### Preconditions
- Service in catalogue at branches

### Trigger
Service name search

### Steps
1. Customer searches service
2. Locations with service match returned
3. Cards show matching service

### Expected Outcome
Relevant branches ranked

### Required Side Effects
— 

### Negative Checks
- Branch without service not ranked for service query

### Open Decisions
Domain 09 catalogue

### Source References
search-intent model

---

## SCN-MAP-009 — Persian Intent Query Service Location Availability

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Related Requirements:** FR-MAP-016, FR-MAP-018

### Goal
Natural Persian query applies multiple intents.

### Preconditions
- Query e.g. "فید نزدیک سعادت‌آباد با وقت امروز"

### Trigger
Submit query

### Steps
1. Customer enters Persian intent query
2. Parser extracts service, location, availability
3. Filters applied with text fallback
4. Results in سعادت‌آباد with فید and today filter

### Expected Outcome
Structured intents reflected in results

### Required Side Effects
Intent parse logged for analytics — policy OQ-MAP-017

### Negative Checks
- No chatbot follow-up
- Unsupported intents not falsely claimed

### Open Decisions
OQ-MAP-009, OQ-MAP-010

### Source References
search-intent-and-query-understanding-model.md

---

## SCN-MAP-010 — Ambiguous Service Wording

**Status:** `DECIDED`  
**Criticality:** medium  
**Scenario Type:** alternate path  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Related Requirements:** FR-MAP-016

### Goal
Ambiguous colloquial term still yields useful results.

### Preconditions
- Synonym mapping exists or partial

### Trigger
Ambiguous service term search

### Steps
1. Customer searches colloquial term
2. Parser confidence medium or low
3. Text search + related suggestions

### Expected Outcome
Results without false precision; recovery if empty

### Required Side Effects
— 

### Negative Checks
- Must not claim exact intent if low confidence

### Open Decisions
OQ-MAP-009

### Source References
RISK-MAP-009

---

## SCN-MAP-011 — Client Eligibility Filters

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Related Requirements:** FR-MAP-017

### Goal
Filter to children-eligible providers.

### Preconditions
- Eligibility metadata on services

### Trigger
Select children eligibility filter

### Steps
1. Customer enables children filter
2. Results narrow to eligible providers

### Expected Outcome
Only children-serving locations shown

### Required Side Effects
— 

### Negative Checks
- Ineligible providers excluded

### Open Decisions
Domain 09 eligibility

### Source References
filters document

---

## SCN-MAP-012 — Filter by Provider Type

**Status:** `DECIDED`  
**Criticality:** medium  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Related Requirements:** FR-MAP-017

### Goal
Show only salons or independent professionals.

### Preconditions
- Typed organisations indexed

### Trigger
Provider type filter

### Steps
1. Customer selects Salon filter
2. Results refresh

### Expected Outcome
Only matching organisation types

### Required Side Effects
— 

### Negative Checks
- Studios not shown when salon-only selected — per taxonomy

### Open Decisions
None

### Source References
domain 07 org types

---

## SCN-MAP-013 — Filter by Price Range

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Related Requirements:** FR-MAP-019, FR-MAP-017

### Goal
Filter by affordable defined prices only.

### Preconditions
- Providers with defined prices

### Trigger
Price range filter

### Steps
1. Customer sets price range
2. Services with defined prices matched
3. Consultation-only may exclude — ASSUMPTION

### Expected Outcome
No invented prices; variable shows from-price

### Required Side Effects
Price relevance in ranking

### Negative Checks
- No estimated prices
- Undefined price services handled per policy

### Open Decisions
OQ-MAP-011

### Source References
RISK-MAP-005

---

## SCN-MAP-014 — Verified Providers Filter

**Status:** `DECIDED`  
**Criticality:** medium  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Related Requirements:** FR-MAP-024

### Goal
Trust-focused narrowing.

### Preconditions
- Verified Published providers exist

### Trigger
Verified only filter

### Steps
1. Customer enables verified only
2. Unverified Published excluded — if any

### Expected Outcome
Only verified providers

### Required Side Effects
— 

### Negative Checks
— 

### Open Decisions
None

### Source References
FR-MAP-024

---

## SCN-MAP-015 — Map Pan Without Auto Refresh

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Related Requirements:** FR-MAP-020

### Goal
Pan map without immediate result churn.

### Preconditions
- Results loaded for area A

### Trigger
Pan to area B

### Steps
1. Customer pans map away
2. Results remain area A until confirm
3. "Search this area" appears
4. Customer confirms
5. Results update to area B

### Expected Outcome
Pending area then synchronised results

### Required Side Effects
SM-MAP-005 transition

### Negative Checks
- No auto-refresh on every pan event

### Open Decisions
None

### Source References
map-interaction model; RISK-MAP-013

---

## SCN-MAP-016 — Select Pin and Compare Preview

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Related Requirements:** FR-MAP-013, FR-MAP-029

### Goal
Compare options via pin preview and list sync.

### Preconditions
- Multiple pins in viewport

### Trigger
Tap pin

### Steps
1. Customer taps pin
2. Preview card shown
3. List row highlighted
4. Customer taps another pin without leaving map

### Expected Outcome
Comparison without full page navigation

### Required Side Effects
SM-MAP-006 PinSelected

### Negative Checks
- List and map stay consistent

### Open Decisions
None

### Source References
FR-MAP-029

---

## SCN-MAP-017 — Open Provider Page From Map

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Related Requirements:** FR-MAP-014

### Goal
Navigate to detail for booking consideration.

### Preconditions
- Published location selected

### Trigger
Tap preview to open

### Steps
1. Customer opens preview from pin
2. Navigates to branch/provider page
3. Public catalogue visible

### Expected Outcome
Correct branch context; booking requires login

### Required Side Effects
— 

### Negative Checks
- Wrong branch not loaded

### Open Decisions
None

### Source References
provider-professional discovery model

---

## SCN-MAP-018 — Salon Professional Search No Duplicate Pin

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** negative check  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Related Requirements:** FR-MAP-010, FR-MAP-011

### Goal
Professional search does not multiply pins.

### Preconditions
- Salon with 3 professionals, 1 branch pin

### Trigger
Search each professional name

### Steps
1. Search professional A — result with salon branch
2. View map — still one pin
3. Search professional B — same

### Expected Outcome
One pin; multiple professional search hits

### Required Side Effects
— 

### Negative Checks
- No second pin at same coordinates per professional

### Open Decisions
None

### Source References
public-location-and-map-pin-policy.md

---

## SCN-MAP-019 — Independent Professional on Map

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Related Requirements:** FR-MAP-005, FR-MAP-011

### Goal
Solo professional public studio appears as location.

### Preconditions
- Independent org Published with public studio

### Trigger
Browse map or search

### Steps
1. Customer views map in area
2. Single pin for studio
3. Professional visible on branch page

### Expected Outcome
Same pin rules as salon branch

### Required Side Effects
— 

### Negative Checks
- Not treated as non-organisation entity

### Open Decisions
None

### Source References
domain 07 independent professional model

---

## SCN-MAP-020 — Private Address Excluded From Map

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** negative check  
**Primary Actor:** Customer  
**Supporting Actors:** Provider Owner  
**Related Requirements:** FR-MAP-009

### Goal
Home-based provider without public authorisation invisible.

### Preconditions
- Provider operates from private home without public flag

### Trigger
Map and search in area

### Steps
1. Customer browses map covering private address
2. System evaluates eligibility
3. No pin or search result

### Expected Outcome
Zero public exposure

### Required Side Effects
— 

### Negative Checks
- Address never on map
- Search by owner name does not reveal home — ASSUMPTION if not Published

### Open Decisions
OQ-MAP-004

### Source References
RISK-MAP-003; ADR-018

---

## SCN-MAP-021 — Paused Provider Disappears From Discovery

**Status:** `DECIDED`  
**Criticality:** critical  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** Owner  
**Related Requirements:** FR-MAP-006

### Goal
Paused organisation removed from public discovery immediately.

### Preconditions
- Provider was Published then Paused by Owner

### Trigger
Owner pauses; customer refreshes discovery

### Steps
1. Provider visible on map
2. Owner pauses organisation
3. Customer map refreshes or reopens
4. Pins removed

### Expected Outcome
Not in search or map

### Required Side Effects
Index update

### Negative Checks
- Not bookable publicly

### Open Decisions
None

### Source References
SM-MAP-001; domain 07 pause

---

## SCN-MAP-022 — Provider Without Immediate Availability Still Discoverable

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** happy path  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Related Requirements:** FR-MAP-021

### Goal
Quality provider without today slot still visible by default.

### Preconditions
- Published provider; no slot today; slots later week

### Trigger
Default map browse

### Steps
1. Customer opens map without availability filter
2. Provider appears in results
3. Earliest availability may show if known

### Expected Outcome
Provider listed; not hidden

### Required Side Effects
— 

### Negative Checks
- Not excluded solely for no today slot

### Open Decisions
OQ-MAP-012 for display freshness

### Source References
filters-availability model

---

## SCN-MAP-023 — No Providers in Selected Area

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** empty state  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Related Requirements:** FR-MAP-023, FR-MAP-028

### Goal
Honest empty state with expand recovery.

### Preconditions
- Viewport with zero Published providers

### Trigger
Search this area in empty region

### Steps
1. Customer searches remote area
2. Zero results
3. EMPTY-001 message
4. Offer expand area

### Expected Outcome
Recovery path; supply gap logged aggregated

### Required Side Effects
Analytics aggregate — OQ-MAP-017

### Negative Checks
- Not shown as technical error

### Open Decisions
OQ-MAP-021 low-supply threshold

### Source References
RISK-MAP-001; no-result model

---

## SCN-MAP-024 — Providers Exist None Match Filters

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** empty state  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Related Requirements:** FR-MAP-017, FR-MAP-023

### Goal
Filter empty state suggests clearing filters.

### Preconditions
- Providers in area; restrictive filter combo

### Trigger
Apply filters excluding all

### Steps
1. Customer applies multiple filters
2. Zero matches
3. EMPTY-002 shown
4. Suggest clear filters

### Expected Outcome
Recovery without dead end

### Required Side Effects
— 

### Negative Checks
- Must not claim no providers in city

### Open Decisions
None

### Source References
empty-state matrix

---

## SCN-MAP-025 — Service Match But Availability Mismatch

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** empty state  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Related Requirements:** FR-MAP-018, FR-MAP-023

### Goal
Distinguish availability mismatch from no service.

### Preconditions
- Service exists; no today slots

### Trigger
Service search + Available today

### Steps
1. Customer searches service with today filter
2. Providers with service but no today slot excluded
3. EMPTY-004 or suggest remove today filter

### Expected Outcome
Clear messaging; suggest show all with service

### Required Side Effects
— 

### Negative Checks
- Do not claim service unavailable in city if only time mismatch

### Open Decisions
OQ-MAP-012

### Source References
no-result taxonomy

---

## SCN-MAP-026 — Technical Search Failure

**Status:** `DECIDED`  
**Criticality:** high  
**Scenario Type:** error path  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Related Requirements:** FR-MAP-030

### Goal
Distinguish system error from empty supply.

### Preconditions
- Discovery service failure simulated

### Trigger
Search or map load

### Steps
1. Customer triggers discovery
2. Request fails
3. EMPTY-006 shown with retry

### Expected Outcome
Retry offered; not "no salons"

### Required Side Effects
Error logged operations

### Negative Checks
- Not confused with EMPTY-001

### Open Decisions
None

### Source References
FR-MAP-030

---

## SCN-MAP-027 — Customer Favourites Provider After Login

**Status:** `DECIDED`  
**Criticality:** medium  
**Scenario Type:** happy path  
**Primary Actor:** Authenticated Customer  
**Supporting Actors:** —  
**Related Requirements:** FR-MAP-026

### Goal
Save provider from discovery.

### Preconditions
- Customer logged in; viewing Published provider

### Trigger
Favourite action

### Steps
1. Customer favourites provider/branch
2. Favourite stored
3. Visible in personal area

### Expected Outcome
Favourited state; SM-MAP-007

### Required Side Effects
— 

### Negative Checks
- Unauthenticated cannot favourite

### Open Decisions
OQ-MAP-014

### Source References
domain 07 favourites

---

## SCN-MAP-028 — Favourite Shortcut on Map Return

**Status:** `DECIDED`  
**Criticality:** low  
**Scenario Type:** happy path  
**Primary Actor:** Authenticated Customer  
**Supporting Actors:** —  
**Related Requirements:** FR-MAP-026

### Goal
Quick access to favourited providers from map context.

### Preconditions
- Customer has favourites

### Trigger
Return to Map with favourites filter or shortcut — ASSUMPTION

### Steps
1. Customer opens Map
2. Applies favourites filter or shortcut
3. Only favourited Published locations shown

### Expected Outcome
Personalised subset on map

### Required Side Effects
— 

### Negative Checks
- Non-favourited not shown when filter on

### Open Decisions
OQ-MAP-015 favourite retention

### Source References
SM-MAP-007

---

## SCN-MAP-029 — Operations Reviews Ranking Explanation

**Status:** `DECIDED`  
**Criticality:** medium  
**Scenario Type:** operations  
**Primary Actor:** Operations Admin  
**Supporting Actors:** —  
**Related Requirements:** FR-MAP-022, FR-MAP-028

### Goal
Internal explainability for ranking dispute.

### Preconditions
- Operations tooling with explainability — future

### Trigger
Review ranking for query

### Steps
1. Admin enters query reproduction
2. Views ranked results with signal tags
3. Identifies why provider ranked position N

### Expected Outcome
Qualitative signal breakdown available

### Required Side Effects
Audit log of review

### Negative Checks
- No undisclosed paid boost

### Open Decisions
OQ-MAP-006 weights

### Source References
ranking explainability policy

---

## SCN-MAP-030 — Future Notify-Me Conceptual Only

**Status:** `FUTURE_PHASE`  
**Criticality:** low  
**Scenario Type:** future  
**Primary Actor:** Customer  
**Supporting Actors:** —  
**Related Requirements:** FR-MAP-025

### Goal
Document future notify-me without V1 implementation.

### Preconditions
- EMPTY-001 in low-supply area; V1

### Trigger
Customer would opt in — future UI

### Steps
1. Customer sees no providers for service in area
2. V1: recovery actions only (expand, related)
3. Future: notify-me capture per SM-MAP-008

### Expected Outcome
V1: no notification subscription created

### Required Side Effects
V1: supply gap analytics only

### Negative Checks
- V1 must not promise notification delivery

### Open Decisions
OQ-MAP-016

### Source References
INNOV-MAP-003; FR-MAP-025

---

## Catalog Summary

| Metric | Count |
|--------|-------|
| Total scenarios | 30 |
| DECIDED | 29 |
| FUTURE_PHASE | 1 |
| Critical | 14 |
