# Service Template, Provider Offering and Bookable Option Model

**Status:** `DECIDED`  
**Related:** [platform-service-taxonomy-and-governance-model.md](platform-service-taxonomy-and-governance-model.md) | [provider-branch-professional-service-configuration-model.md](provider-branch-professional-service-configuration-model.md)

## Definitions

### Service Template

Platform-defined standard service concept with rules, defaults, and governance. Not directly bookable until instantiated as a Provider Service Offering.

### Provider Service Offering

A service actually offered by a Provider Organisation, configured at organisation and/or branch level, mapped to exactly one Service Template.

### Bookable Service Option

The customer-facing option that may proceed toward booking **only when all validity conditions are satisfied**. Existence of an offering does not imply bookability.

## Concept Relationship Diagram

```mermaid
flowchart TB
    CAT[Service Category]
    TMP[Service Template]
    OFF[Provider Service Offering]
    CAP[Professional Capability]
    BSO[Bookable Service Option]

    CAT --> TMP
    TMP --> OFF
    OFF --> CAP
    CAP --> BSO

    CTX[Booking Context]
    BSO --> CTX
    CTX --> ORG[Provider Organisation Published]
    CTX --> BR[Branch Active + Public]
    CTX --> PRO[Professional Assigned]
    CTX --> ELG[Client Eligibility Match]
    CTX --> MODE[Booking Mode Valid]
    CTX --> PRICE[Price + Duration Defined per Policy]
    CTX --> AVAIL[Availability Context - Domain 10]
```

## Validity Conditions for Bookable Service Option

All must be true for direct instant booking path:

| Condition | Source |
|-----------|--------|
| Provider Organisation Published | Domain 07 |
| Branch Active and publicly eligible | Domain 07 |
| Service offering active at branch | This domain |
| Professional Capability assigned (if professional required) | This domain |
| Client eligibility matches customer/recipient | This domain |
| Booking Mode = Instant Booking | This domain |
| Price model satisfied (fixed, from, or package) | This domain |
| Duration disclosed per policy | This domain |
| Availability slot exists | Domain 10 — future |
| Add-ons valid if selected | This domain |

Consultation Required path uses separate workflow — not direct booking.

## Provider Defaults and Allowed Overrides

| Setting | Org default | Branch override | Professional override |
|---------|-------------|-----------------|----------------------|
| Price | Yes | Yes | Yes |
| Duration | Yes | Yes | Yes |
| Booking mode | Yes | Yes | Within policy |
| Client eligibility | Template default | Yes | Within policy |
| Add-ons | Yes | Yes | Yes |

Invalid overrides blocked — see configuration model.

## Customer-Facing Service Information Requirements

Before irreversible booking action, customer must see:

- Service display name and category context
- Provider organisation and branch
- Professional (if applicable)
- Client eligibility
- Booking mode
- Price basis (fixed / from / consultation / package)
- Duration (defined or estimated per policy)
- Booking mode implications

## Service Naming and Display-Name Rules

| Rule | Detail |
|------|--------|
| Template provides canonical search mapping | `DECIDED` |
| Provider display name allowed | `DECIDED` |
| Both may appear — template category + display name | `ASSUMPTION` |
| Misleading names rejected | `DECIDED` |

## Service Discoverability Conditions

| Discoverable in search/map | Requires |
|----------------------------|----------|
| Service offering | Published org + public branch + offering active |
| Not discoverable | Draft org, private branch, retired offering |

Offering discoverability does not equal instant bookability.

## Service Booking Eligibility Conditions

See validity table above and [booking-mode-and-service-availability-policy.md](booking-mode-and-service-availability-policy.md).

## Historical Snapshot Principle

At booking confirmation (future Domain 10), system captures immutable snapshot:

- Template ID and display name at time
- Offering configuration
- Price basis and amounts
- Duration
- Booking mode
- Client eligibility declared
- Professional and branch
- Add-ons and package components

Catalogue changes do not alter past booking records ([FR-SVC-027](functional-requirements-catalog.md#fr-svc-027--historical-booking-snapshot)).

## Visibility Versus Bookability

| State | Visible | Bookable (instant) |
|-------|---------|-------------------|
| Instant Booking + all valid | Yes | Yes |
| Consultation Required | Yes | Consultation path only |
| Temporarily Unavailable | Yes where appropriate | No |
| Offering inactive | No | No |
| Org not Published | No | No |

## Service Duplication Handling

| Case | Rule |
|------|------|
| Same template, two display names at branch | Allowed if distinct offerings — `ASSUMPTION` with moderation |
| Duplicate misleading entries | Operations review — RISK-SVC-002 |

## Service Retirement and Historical Records

Retired offerings: no new bookings; historical snapshots and reviews preserved.

## Service Validity Decision Table

| Offering active | Branch active | Pro capable | Mode | Price ok | Duration ok | BSO instant |
|-----------------|---------------|-------------|------|----------|-------------|-------------|
| Yes | Yes | Yes | Instant | Yes | Yes | Yes |
| Yes | Yes | Yes | Consultation | Yes | Partial | Consultation only |
| Yes | Yes | Yes | Temp Unavail | — | — | No |
| Yes | No | — | — | — | — | No |
| No | — | — | — | — | — | No |

## Visibility Versus Bookability Matrix

| Booking Mode | Public discovery | Provider page | Direct book CTA |
|--------------|------------------|---------------|-----------------|
| Instant Booking | If org published | Yes | If all valid |
| Consultation Required | Yes | Yes | Request consultation |
| Temporarily Unavailable | Optional visibility | Yes with label | Disabled |

## Customer-Facing Disclosure Checklist

- [ ] Service name and category
- [ ] Branch location context
- [ ] Professional if selected
- [ ] Client eligibility
- [ ] Booking mode label
- [ ] Price transparency (fixed/from/consultation/package)
- [ ] Duration
- [ ] Consultation Required explanation when applicable

## Forbidden Bookable States

| State | Why forbidden |
|-------|---------------|
| Consultation Required + instant book CTA | Mode violation |
| No price when fixed model required | Price policy |
| No duration when instant booking | Duration policy |
| Professional not capable at branch | Capability violation |
| Child service without recipient context | Domain 07 |
| Multi-professional package as single book | V1 scope |
| Platform-estimated price | OUT_OF_SCOPE |

## Related Requirements

- [FR-SVC-004](functional-requirements-catalog.md#fr-svc-004--branch-specific-activation) through [FR-SVC-008](functional-requirements-catalog.md#fr-svc-008--duration-disclosure)
- [SM-SVC-006](service-lifecycle-and-state-atlas.md#sm-svc-006--bookable-service-option-validity-lifecycle)
