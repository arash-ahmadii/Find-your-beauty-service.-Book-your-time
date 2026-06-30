# Public Location and Map Pin Policy

**Status:** `DECIDED`  
**Related:** [Domain 07 — Branch and Map Pin](../07-identity-organisation-and-provider-model/provider-organisation-and-branch-model.md) | [ADR-012](../00-governance/decision-register.md#adr-012--map-provider-adapter-boundary), [ADR-015](../00-governance/decision-register.md#adr-015--provider-manual-approval-before-public-visibility)  
**Related:** [FR-MAP-005](functional-requirements-catalog.md#fr-map-005--public-map-pin-eligibility)

## Public Bookable Location Definition

A **public bookable location** is a fixed physical place where a customer can make a real appointment, explicitly authorised for public marketplace visibility, belonging to a **Published** Provider Organisation with an **Active** eligible branch.

Home addresses, private residences, and undisclosed locations are **never** public bookable locations in V1.

## Eligible Location Types

| Type | Map Pin Eligible | Notes |
|------|------------------|-------|
| Salon branch | Yes | One pin per public branch |
| Studio (public) | Yes | Single or multi-professional |
| Independent professional public studio | Yes | Organisation type Independent Professional; one eligible location |
| Private home | Never | `OUT_OF_SCOPE` V1 |
| Home service area | Never | `OUT_OF_SCOPE` V1 |
| Draft / unverified location | Never | Until Published |

## Map Pin Eligibility Rules

| Rule ID | Rule | Status |
|---------|------|--------|
| PIN-001 | Map Pin equals public bookable location, not a person | `DECIDED` |
| PIN-002 | Provider Organisation must be Published | `DECIDED` |
| PIN-003 | Branch must be Active and publicly eligible | `DECIDED` |
| PIN-004 | Organisation must be operationally bookable | `DECIDED` — services/availability from future domains |
| PIN-005 | Private residential address forbidden | `DECIDED` |
| PIN-006 | Private studio requires explicit public visibility authorisation | `DECIDED` |
| PIN-007 | Paused, suspended, rejected, archived excluded | `DECIDED` |
| PIN-008 | Approved-but-not-Published excluded | `DECIDED` |
| PIN-009 | One pin per eligible branch; not per professional in salon | `DECIDED` |

## Provider Publication Relationship

| Organisation State | Map Pin |
|--------------------|---------|
| Draft, Pending, Changes Requested | No |
| Approved (not Published) | No |
| Published | Yes, per eligible branch |
| Paused by Owner | No |
| Suspended by Platform | No |
| Rejected, Archived | No |

Approved and Published remain separate ([Domain 07](../07-identity-organisation-and-provider-model/provider-onboarding-verification-and-publication-model.md)).

## Branch Status Relationship

| Branch State | Pin if Org Published |
|--------------|---------------------|
| Draft, Pending Review | No |
| Active | Yes |
| Paused, Closed, Archived | No |

## Private Location Exclusion

| Case | Public discovery |
|------|------------------|
| Provider works from home without public authorisation | Excluded |
| Address submitted for verification only | Not shown until eligible |
| Exact unit/floor in residential building | Policy precision `OPEN_DECISION` — [OQ-MAP-004](map-search-open-decisions.md#oq-map-004--address-precision-policy) |

## Map Pin Lifecycle

See [SM-MAP-001](discovery-state-atlas.md#sm-map-001--public-location-visibility-lifecycle).

States: Not Eligible, Eligible (unpublished), Visible, Hidden (paused/suspended), Removed.

## Visibility and Removal Rules

| Event | Pin behaviour |
|-------|---------------|
| Owner publishes organisation | Pins appear for eligible branches |
| Owner pauses | Pins hidden immediately |
| Platform suspends | Pins hidden immediately |
| Branch paused/closed | That pin hidden |
| Organisation archived | All pins removed from discovery index |

## Multi-Branch Representation

| Organisation | Pins |
|--------------|------|
| Salon with 3 public branches | Up to 3 pins |
| Multi-branch business | One pin per public branch |
| Customer discovery | Each pin opens branch context within organisation |

## Independent Professional Representation

| Model | Representation |
|-------|----------------|
| Solo professional with public studio | One organisation, one branch, one pin |
| Not a separate "independent" pin type | Same pin rules as salon branch |
| Professional discoverable | On branch/organisation page and professional search |

## Professional-Within-Salon Representation

| Surface | Shows professional |
|---------|-------------------|
| Map pin | No (shows location only) |
| Branch page | Professionals assigned to branch |
| Professional search result | Profile with **clear booking location** (branch name) |
| Duplicate pin at same coordinates for each stylist | Forbidden |

## Cluster Policy (Product Level)

| Condition | Behaviour |
|-----------|-----------|
| High pin density in viewport | Cluster pins into count badge |
| Cluster tap | Zoom or expand list — implementation detail |
| Low density | Individual pins |
| Exact thresholds | `OPEN_DECISION` — [OQ-MAP-018](map-search-open-decisions.md#oq-map-018--map-clustering-thresholds) |

## Public Map Data Minimisation

| Exposed on map/preview | Withheld |
|------------------------|----------|
| Pin coordinate (policy precision) | Full verified document address if narrower |
| Branch/display name | Owner personal mobile |
| Organisation name | Internal verification notes |
| Distance from user (if location known) | Customer data |

## Address Precision and Privacy Policy

| Display context | Precision direction |
|-----------------|---------------------|
| Map pin | Sufficient to locate public business; not residential leak |
| Preview card | Branch name + area/neighbourhood — `OPEN_DECISION` exact format |
| Full address on provider page | Provider-controlled public address field |

See [OQ-MAP-004](map-search-open-decisions.md#oq-map-004--address-precision-policy).

## Map Pin Trust Indicators

| Indicator | Meaning | When shown |
|-----------|---------|------------|
| Verified provider | Platform verification satisfied | Published + verification complete |
| Rating / review count | Public aggregate | When reviews exist |
| Portfolio available | Public portfolio content exists | When filter-relevant |

Trust indicators must not imply "best" without transparent criteria.

## Future Home-Service Boundary

| Capability | V1 |
|------------|-----|
| Home service pins | `OUT_OF_SCOPE` |
| Service-area circles | `FUTURE_PHASE` |
| Private address booking | `FUTURE_PHASE` |

## Map Pin Eligibility Matrix

| Org State | Branch State | Public auth | Operational ready | Pin |
|-----------|--------------|-------------|-------------------|-----|
| Published | Active | Yes | Yes | Yes |
| Published | Active | Yes | No | No — not bookable |
| Published | Paused | Yes | — | No |
| Approved | Active | Yes | Yes | No |
| Published | Active | No (private) | — | No |
| Suspended | Any | — | — | No |

## Map Pin Lifecycle State Diagram

```mermaid
stateDiagram-v2
    [*] --> NotEligible
    NotEligible --> EligibleUnpublished: Branch created and meets rules
    EligibleUnpublished --> Visible: Organisation Published and operational ready
    Visible --> Hidden: Pause or suspend
    Hidden --> Visible: Resume or reinstate
    Visible --> Removed: Archive or close branch
    Hidden --> Removed: Archive
    Removed --> [*]
```

## Provider / Branch / Professional Map Representation Table

| Entity | Map pin | Search (location result) | Search (professional) |
|--------|---------|--------------------------|------------------------|
| Provider Organisation | No (org is container) | Via branches | No standalone pin |
| Branch | Yes | Yes (primary) | Context only |
| Professional in salon | No | Via branch | Yes, with branch context |
| Independent pro location | Yes (as branch) | Yes | Yes, with same location |

## Visibility Failure Cases

| Failure | Customer sees | Recovery |
|---------|---------------|----------|
| Org not Published | No pin | Provider not in market yet |
| Branch not Active | No pin | — |
| Private address | No pin | — |
| Operational not ready | No pin | Provider completing setup |
| Stale index lag | `RISK` — brief wrong state | Index refresh; see RISK-MAP-013 |

## Related Requirements and Risks

- [FR-MAP-005](functional-requirements-catalog.md#fr-map-005--public-map-pin-eligibility) through [FR-MAP-009](functional-requirements-catalog.md#fr-map-009--private-location-exclusion)
- [RISK-MAP-003](map-search-risk-register.md#risk-map-003--incorrect-public-address-exposure)
