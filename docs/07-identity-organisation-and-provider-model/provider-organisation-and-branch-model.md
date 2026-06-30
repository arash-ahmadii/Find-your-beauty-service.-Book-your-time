# Provider Organisation and Branch Model

**Status:** `DECIDED`  
**Related ADRs:** [ADR-015](../00-governance/decision-register.md#adr-015--provider-manual-approval-before-public-visibility), [ADR-018](../00-governance/decision-register.md#adr-018--no-home-service-in-v1), [ADR-012](../00-governance/decision-register.md#adr-012--map-provider-adapter-boundary)  
**Related:** [professional-membership-and-assignment-model.md](professional-membership-and-assignment-model.md) | [provider-onboarding-verification-and-publication-model.md](provider-onboarding-verification-and-publication-model.md)

## Provider Organisation Definition

A **Provider Organisation** is the business and operational container for a beauty-services provider on the platform. It owns:

- Team membership and role assignments
- Branches and bookable locations
- Service catalogue (defined in future domain)
- Organisation and branch settings
- Finance access delegation
- Public visibility state
- Verification and publication lifecycle

Every provider business is represented as a Provider Organisation. There is no parallel "independent professional" system model.

## Organisation Types

| Type | Description | V1 Support |
|------|-------------|------------|
| **Independent Professional** | Organisation with one or more members, services, and potentially one bookable location | `DECIDED` — simplified UI |
| **Salon** | Multi-professional business, typically one or more branches | `DECIDED` |
| **Studio** | Professional workspace, may be single or multi-professional | `DECIDED` |
| **Multi-Branch Beauty Business** | Organisation with multiple public branches | `DECIDED` — data model ready; UI may simplify V1 |

An Independent Professional **is** a Provider Organisation, not a separate entity type.

## Growth Path

A Provider Organisation may grow from Independent Professional → Salon/Studio → Multi-Branch Business **without losing**:

- Booking history
- Reviews
- Customer relationships
- Media and portfolio
- Financial records

The data model must not prevent team or branch growth ([FR-IDORG-012](functional-requirements-catalog.md#fr-idorg-012--organisation-growth-without-data-loss)).

## Organisation Lifecycle

See [SM-IDORG-002](identity-and-organisation-state-atlas.md#sm-idorg-002--provider-organisation-lifecycle).

States: Draft, Pending Verification, Changes Requested, Approved, Published, Paused by Owner, Suspended by Platform, Rejected, Archived.

**Approved** and **Published** are separate ([FR-IDORG-009](functional-requirements-catalog.md#fr-idorg-009--approved-distinct-from-published)).

## Organisation Ownership

| Rule | Status |
|------|--------|
| Every Provider Organisation has at least one Owner | `DECIDED` |
| Owner is a Person via Account with Owner role assignment | `DECIDED` |
| Owner may or may not also be a Professional | `DECIDED` — not assumed |
| Ownership transfer | `OUT_OF_SCOPE` V1 — [OQ-IDORG-008](identity-organisation-open-decisions.md#oq-idorg-008--ownership-transfer-process) |
| Multi-owner equity | `OUT_OF_SCOPE` V1 |

## Branch or Bookable Location Definition

A **Branch** (or **Bookable Location**) is a place where a customer can make a real appointment.

| Attribute | Detail |
|-----------|--------|
| Physical presence | Fixed address associated with branch |
| Appointment destination | Customer travels to branch for service |
| Map representation | One public Map Pin per public branch — not per professional |
| Professional association | Professionals assigned to branch; discoverable within branch page |

## Public and Private Location Boundaries

| Location Type | Public Map Pin | Public Discovery |
|---------------|----------------|------------------|
| Public branch of salon/studio | Yes, when Published | Yes |
| Independent professional's public studio | Yes, when authorised and Published | Yes |
| Private home address | Never | Never |
| Provider without fixed bookable location | Never | Not publicly discoverable V1 |
| Home service location | `OUT_OF_SCOPE` V1 | `OUT_OF_SCOPE` V1 |

Private home addresses and personal residential locations must never be public map pins ([ADR-018](../00-governance/decision-register.md#adr-018--no-home-service-in-v1)).

A private studio may become publicly discoverable only if the provider explicitly authorises public location visibility and meets platform verification requirements.

## Public Map Pin Rules

| Rule | Detail |
|------|--------|
| Map Pin represents branch/location | `DECIDED` — not individual professional |
| Salon with multiple branches | One pin per public branch | `DECIDED` |
| Professional inside salon | Discoverable on branch page, not separate pin | `DECIDED` |
| Pin visibility requires Published state | `DECIDED` |
| Pin hidden when Paused or Suspended | `DECIDED` |

## Branch Status Model

See [SM-IDORG-003](identity-and-organisation-state-atlas.md#sm-idorg-003--branch-lifecycle).

| State | Meaning |
|-------|---------|
| Draft | Branch created but not ready for public visibility |
| Pending Review | Submitted as part of organisation verification |
| Active | Operational within organisation |
| Paused | Temporarily not accepting new public bookings at this branch |
| Closed | No longer accepting bookings; historical data preserved |
| Archived | Permanently inactive; historical data preserved |

## Branch Visibility Model

| Visibility Level | Meaning |
|------------------|---------|
| Private (internal) | Visible to organisation team only |
| Public (marketplace) | Visible on map and search when organisation is Published |
| Hidden | Not shown publicly; may still be used internally — `ASSUMPTION` for admin-only branches |

Branch public visibility requires organisation Published state AND branch meeting readiness requirements.

## Organisation-Level Versus Branch-Level Settings

| Setting Category | Organisation Level | Branch Level |
|------------------|-------------------|--------------|
| Business name and profile | Yes | Branch name override |
| Verification status | Yes | Branch address verification |
| Public visibility | Organisation gate | Branch pin eligibility |
| Team membership default | Yes | Branch assignment |
| Operating hours | Default template | Branch-specific hours |
| Booking policies | Organisation default | Branch override allowed — `ASSUMPTION` |
| Finance and settlement | Organisation level | `DECIDED` |

## Provider Public Profile Relationship

| Entity | Public Profile |
|--------|-----------------|
| Provider Organisation | Organisation name, description, aggregate rating, branch list |
| Branch | Location, hours, services available at branch, professionals at branch |
| Professional | Individual profile within branch/organisation context |

Public profile content requires Published state.

## Branch Closure, Pause, and Archival Behaviour

| Action | New Bookings | Existing Future Bookings | Historical Data | Map Pin |
|--------|--------------|--------------------------|-----------------|---------|
| Branch Paused | Blocked at branch | Preserved; policy for modification — `ASSUMPTION` | Preserved | Hidden |
| Branch Closed | Blocked | Handled per booking policy — future domain | Preserved | Hidden |
| Organisation Paused by Owner | Blocked org-wide | Preserved | Preserved | Hidden |
| Organisation Suspended by Platform | Blocked | Escalation required — [FR-IDORG-011](functional-requirements-catalog.md#fr-idorg-011--platform-suspension-with-future-bookings) | Preserved | Hidden |
| Organisation Archived | Blocked | Completed or cancelled per policy | Preserved permanently | Removed |

## Historical Data Preservation

| Data Type | On Archival |
|-----------|-------------|
| Booking history | Preserved |
| Financial records | Preserved |
| Audit events | Preserved |
| Reviews | Preserved |
| Verification documents | Retained per retention policy — `OPEN_DECISION` |

## Future Multi-City and Multi-Branch Expansion

| Capability | V1 | Future |
|------------|-----|--------|
| Multiple branches per organisation | Data model supports | Full UI |
| Branches in different cities | Data model supports | `FUTURE_PHASE` operational tooling |
| City-specific discovery filters | Future domain | `FUTURE_PHASE` |
| Franchise management | `OUT_OF_SCOPE` | `FUTURE_PHASE` |

## Conceptual Hierarchy Diagram

```mermaid
flowchart TB
    PO[Provider Organisation]
    PO --> B1[Branch A<br/>Public Map Pin]
    PO --> B2[Branch B<br/>Public Map Pin]
    PO --> TM[Team Members]
    PO --> SVC[Services - Future Domain]
    PO --> FIN[Finance Context]

    B1 --> P1[Professional Assignment]
    B1 --> P2[Professional Assignment]
    B2 --> P3[Professional Assignment]

    TM --> OWNER[Owner Role]
    TM --> MGR[Manager Role]
    TM --> REC[Reception Role]
    TM --> FA[Finance Access]
```

## Organisation Lifecycle State Diagram

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> PendingVerification: Submit for review
    PendingVerification --> ChangesRequested: Reviewer requests changes
    ChangesRequested --> PendingVerification: Resubmit
    PendingVerification --> Approved: Platform approves
    PendingVerification --> Rejected: Platform rejects
    Approved --> Published: Owner publishes
    Published --> PausedByOwner: Owner pauses
    PausedByOwner --> Published: Owner resumes
    Published --> SuspendedByPlatform: Platform suspends
    SuspendedByPlatform --> Published: Reinstatement - OPEN_DECISION
    Published --> Archived: Owner or platform archives
    PausedByOwner --> Archived: Archive
    SuspendedByPlatform --> Archived: Archive
    Rejected --> Draft: Reapply - OPEN_DECISION
    Archived --> [*]
```

## Branch Visibility Rules Table

| Organisation State | Branch State | Branch Public Visibility | Map Pin |
|-------------------|--------------|-------------------------|---------|
| Draft | Any | No | No |
| Pending Verification | Any | No | No |
| Approved | Draft | No | No |
| Approved | Active | No (not yet Published) | No |
| Published | Active | Yes | Yes |
| Published | Paused | No | No |
| Paused by Owner | Active | No | No |
| Suspended by Platform | Any | No | No |
| Archived | Any | No | No |

## Organisation Versus Branch Responsibility Matrix

| Responsibility | Organisation | Branch |
|----------------|-------------|--------|
| Verification submission | Initiates | Provides address/location data |
| Public publication gate | Yes | Must be Active |
| Team membership | Yes | Assignment target |
| Service catalogue ownership | Yes | Branch availability scope |
| Map pin | Indirect (gate) | Direct (pin entity) |
| Booking acceptance | Policy | Operational availability |
| Finance settlement | Yes | No |
| Audit trail | Yes | Branch-level events |

## Related Requirements

- [FR-IDORG-005](functional-requirements-catalog.md#fr-idorg-005--provider-self-registration) through [FR-IDORG-012](functional-requirements-catalog.md#fr-idorg-012--organisation-growth-without-data-loss)
- [SCN-IDORG-004](scenario-and-acceptance-catalog.md#scn-idorg-004--independent-professional-creates-organisation) through [SCN-IDORG-012](scenario-and-acceptance-catalog.md#scn-idorg-012--platform-suspends-provider-with-future-bookings)
