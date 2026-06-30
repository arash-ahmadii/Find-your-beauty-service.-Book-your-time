# Platform Service Taxonomy and Governance Model

**Status:** `DECIDED`  
**Related:** [Domain 08 — Search](../08-map-search-and-discovery/search-intent-and-query-understanding-model.md) | [ADR-020](../00-governance/decision-register.md#adr-020--postgresql-search-stack-for-v1-no-external-search-engine)

## Platform Service Taxonomy Purpose

The **Platform Service Taxonomy** is the platform-controlled hierarchy used for:

- Discovery and search ([Domain 08](../08-map-search-and-discovery/))
- Booking service selection (future Domain 10)
- Reviews and portfolio tagging
- Operations reporting and governance
- Consistent customer language across Iran market

Providers must not create uncontrolled top-level marketplace categories.

## Controlled Category Hierarchy

```mermaid
flowchart TB
    TAX[Platform Service Taxonomy]
    TAX --> CAT1[Service Category]
    TAX --> CAT2[Service Category]
    CAT1 --> TMP1[Service Template]
    CAT1 --> TMP2[Service Template]
    TMP1 --> OFF1[Provider Service Offering]
    TMP2 --> OFF2[Provider Service Offering]
```

## Service Category Definition

A **Service Category** is a broad platform grouping such as hair, nails, makeup, lashes, brows, skin, or grooming.

| Attribute | Rule |
|-----------|------|
| Ownership | Platform |
| Provider creation | Forbidden at category level |
| Used for | Search filters, reporting, portfolio tagging |
| Not used for | Provider type, gender, client eligibility, location |

Exact initial category list: `OPEN_DECISION` — [OQ-SVC-001](service-catalogue-open-decisions.md#oq-svc-001--exact-initial-service-taxonomy).

## Service Template Definition

A **Service Template** is a platform-defined standard service concept with:

- Default guidance on duration range
- Allowed price models
- Default booking mode guidance
- Client eligibility defaults (overridable within policy)
- Consultation requirement guidance
- Search synonyms linkage — [OQ-SVC-002](service-catalogue-open-decisions.md#oq-svc-002--service-template-governance-process)

## Taxonomy Governance

| Rule | Status |
|------|--------|
| Platform controls canonical taxonomy | `DECIDED` |
| Provider custom offerings only under approved category/template | `DECIDED` |
| Custom service cannot bypass pricing, booking, eligibility rules | `DECIDED` |
| Taxonomy changes auditable | `DECIDED` |
| Historical bookings preserve taxonomy snapshot | `DECIDED` |

## Provider Custom-Service Boundaries

| Allowed | Forbidden |
|---------|-----------|
| Custom display name mapped to template | New top-level category |
| Provider description within policy | Free-text category as taxonomy |
| Branch-specific offering under template | Offering without template mapping |
| Display name in Persian | Display name implying false eligibility |

Moderation rules: `OPEN_DECISION` — [OQ-SVC-004](service-catalogue-open-decisions.md#oq-svc-004--provider-custom-service-moderation-rules).

## Provider Display-Name Policy

| Rule | Detail |
|------|--------|
| Display name must map to valid template | `DECIDED` |
| Display name visible to customers | `DECIDED` |
| Platform may reject misleading names | `DECIDED` |
| Character/length limits | `OPEN_DECISION` — [OQ-SVC-004](service-catalogue-open-decisions.md#oq-svc-004--display-name-limits-and-policy) |

## Taxonomy Versioning and Historical Preservation

| Event | Historical bookings |
|-------|---------------------|
| Category renamed | Snapshot retains old label |
| Template merged | Snapshot retains template ID at booking time |
| Template retired | New offerings blocked; history preserved |
| Category paused | New offerings blocked in category |

## Category Lifecycle: Add, Merge, Rename, Pause, Retire

See [SM-SVC-001](service-lifecycle-and-state-atlas.md#sm-svc-001--service-taxonomy-lifecycle) and [SM-SVC-002](service-lifecycle-and-state-atlas.md#sm-svc-002--service-template-lifecycle).

| Action | New offerings | Existing offerings | Historical data |
|--------|---------------|-------------------|-----------------|
| Add category/template | Allowed | — | — |
| Pause template | Blocked for new | Existing per policy — `OPEN_DECISION` OQ-SVC-022 | Preserved |
| Merge templates | Map to successor | Migration policy OQ-SVC-022 | Preserved |
| Rename | Display update | Continuity | Snapshot unchanged |
| Retire | Blocked | Wind-down policy | Preserved |

## Search and Reporting Relationship

- Categories and templates indexed for FTS/trigram ([ADR-020](../00-governance/decision-register.md#adr-020--postgresql-search-stack-for-v1-no-external-search-engine))
- Provider display names searchable when mapped to template
- Reporting uses platform taxonomy IDs, not display names alone

## Moderation and Quality Control

| Activity | Owner |
|----------|-------|
| Template creation/retirement | Platform Operations |
| Custom offering approval | `OPEN_DECISION` — OQ-SVC-003, OQ-SVC-021 |
| Misleading display name rejection | Platform Operations / Moderator |
| Synonym maintenance | Platform Operations — links to OQ-MAP-009 (domain 08) |

## Client Eligibility Separation

Service Category does not imply client eligibility. A "hair" category template may be offered to women, men, or children per provider configuration — see [client-eligibility-and-age-sensitive-service-policy.md](client-eligibility-and-age-sensitive-service-policy.md).

## Provider-Type Separation

Salon, studio, and independent professional are organisation types ([Domain 07](../07-identity-organisation-and-provider-model/)), not service categories.

## Taxonomy Ownership Responsibilities

| Role | Responsibility |
|------|----------------|
| Platform Operations | Taxonomy CRUD, template rules, retirement |
| Provider Owner | Offerings under templates; not taxonomy |
| Verification Reviewer | Not taxonomy owner |
| Customer | Consumes taxonomy via discovery |

## Future Category Expansion

New categories and templates added without new incompatible service model ([FR-SVC-001](functional-requirements-catalog.md#fr-svc-001--platform-controlled-taxonomy)). Extensible metadata on templates — `ASSUMPTION` at implementation.

## Taxonomy Change Audit Requirements

All taxonomy mutations (add, pause, merge, rename, retire) produce audit events with actor, timestamp, before/after reference.

## Platform Taxonomy vs Provider Custom Service

| Dimension | Platform Taxonomy | Provider Custom Offering |
|-----------|-------------------|--------------------------|
| Owner | Platform | Provider Organisation |
| Top-level category | Yes | No |
| Template mapping | Is the template | Must reference template |
| Price/booking rules | Template defaults | Must comply |
| Display name | Template name + provider override | Provider display name |
| Retirement | Platform action | Provider deactivation |

## Taxonomy Lifecycle State Diagram

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Active: Platform publishes
    Active --> Paused: Platform pauses
    Paused --> Active: Resume
    Active --> Retired: Platform retires
    Paused --> Retired: Retire
    Retired --> [*]
```

Applies to categories and templates with same pattern; see state atlas for detail.

## Taxonomy Responsibility Matrix

| Action | Platform Ops | Provider Owner | Manager | Professional |
|--------|-------------|----------------|---------|--------------|
| Create category | Yes | No | No | No |
| Create template | Yes | No | No | No |
| Create offering | No | Yes | Delegated — ASSUMPTION | No |
| Map offering to template | Enforced | Yes | Delegated | No |
| Custom display name | Approve — OQ-SVC-003 | Propose | No | No |

## Forbidden Taxonomy Behaviours

| ID | Forbidden behaviour |
|----|---------------------|
| TAX-F-001 | Provider creates top-level category |
| TAX-F-002 | Free-text category as marketplace taxonomy |
| TAX-F-003 | Category used as client eligibility substitute |
| TAX-F-004 | Category used as provider-type substitute |
| TAX-F-005 | Custom offering without template mapping |
| TAX-F-006 | Taxonomy change without audit |
| TAX-F-007 | Deleting historical taxonomy breaking booking snapshots |

## Related Requirements

- [FR-SVC-001](functional-requirements-catalog.md#fr-svc-001--platform-controlled-taxonomy) through [FR-SVC-003](functional-requirements-catalog.md#fr-svc-003--service-template-mapping)
- [SCN-SVC-001](scenario-and-acceptance-catalog.md#scn-svc-001--platform-adds-service-template) through [SCN-SVC-004](scenario-and-acceptance-catalog.md#scn-svc-004--provider-attempts-unapproved-category)
