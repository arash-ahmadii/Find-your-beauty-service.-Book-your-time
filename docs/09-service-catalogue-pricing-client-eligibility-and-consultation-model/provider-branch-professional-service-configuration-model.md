# Provider, Branch and Professional Service Configuration Model

**Status:** `DECIDED`  
**Related:** [Domain 07](../07-identity-organisation-and-provider-model/professional-membership-and-assignment-model.md) | [service-template-provider-offering-and-bookable-option-model.md](service-template-provider-offering-and-bookable-option-model.md)

## Configuration Hierarchy

```mermaid
flowchart TB
    ORG[Provider Organisation Defaults]
    ORG --> BR1[Branch A Configuration]
    ORG --> BR2[Branch B Configuration]
    BR1 --> P1[Professional A Capability]
    BR1 --> P2[Professional B Capability]
    BR2 --> P3[Professional C Capability]
```

Inheritance: organisation defaults apply unless branch or professional override is explicitly set and valid.

## Provider-Level Service Configuration

| Element | Owner configures |
|---------|------------------|
| Offerings under templates | Owner |
| Organisation-wide default price/duration | Owner |
| Default booking mode per offering | Owner |
| Default client eligibility | Owner |
| Which branches activate offering | Owner |

## Branch-Level Service Activation

| Rule | Detail |
|------|--------|
| Offering may be active in Branch A only | `DECIDED` |
| Branch activation required for branch bookability | `DECIDED` |
| Branch not public → offering not publicly discoverable | `DECIDED` |

## Professional Capability Assignment

**Professional Capability** defines which Professional can deliver which Provider Service Offering in which Branch.

| Rule | Detail |
|------|--------|
| Professional bookable only for assigned capabilities | `DECIDED` |
| Same service, different professionals, different price/duration | `DECIDED` |
| Professional departure preserves history | `DECIDED` — Domain 07 |

## Price and Duration Variation

Variation allowed by organisation, branch, and professional within platform policy. Must not display without provider-defined values.

## Availability Dependency Boundary

This domain defines **duration as operational input** to availability. Slot generation, buffers, turnaround belong to Domain 10. Service configuration does not compute slots.

## Service Activation and Deactivation

| Action | New bookings | Discovery | History |
|--------|--------------|-----------|---------|
| Activate offering at branch | Allowed if other conditions met | Yes | — |
| Deactivate offering | Blocked | Removed from discovery | Preserved |
| Pause offering (temp unavailable mode) | Blocked | May remain visible | Preserved |

## Service Pause Behaviour

Temporarily Unavailable booking mode or offering-level pause — see [SM-SVC-005](service-lifecycle-and-state-atlas.md#sm-svc-005--booking-mode-lifecycle). Pause reason policy: `OPEN_DECISION` — [OQ-SVC-020](service-catalogue-open-decisions.md#oq-svc-020--service-availability-pause-reason-policy).

## Professional Departure Implications

| Event | Configuration | Historical bookings |
|-------|---------------|---------------------|
| Professional removed | Capability deactivated | Snapshot preserved |
| Professional on leave | Capability paused | — |

## Configuration Inheritance and Override Rules

| Setting | Org | Branch override | Pro override |
|---------|-----|-----------------|--------------|
| Price | Default | Allowed | Allowed |
| Duration | Default | Allowed | Allowed |
| Booking mode | Default | Allowed | Restricted — `ASSUMPTION` org approval for consultation→instant |
| Eligibility | Template default | Allowed | Rare — policy |
| Active at branch | — | Required | — |

## Invalid Configuration Prevention

| Invalid combo | Blocked |
|---------------|---------|
| Instant booking + no fixed/from/package price | Yes |
| Instant booking + no duration | Yes |
| Professional capable at branch without branch activation | Yes |
| Add-on without parent service | Yes |
| Package spanning multiple professionals | Yes V1 |
| Package spanning branches | Yes V1 |
| Eligibility children without child-capable flag | Yes |

## Role Responsibility Boundaries

| Action | Owner | Manager | Professional |
|--------|-------|---------|--------------|
| Create offering | Yes | Delegated — ASSUMPTION | No |
| Branch activation | Yes | In scope | No |
| Own capability profile | Yes | No | Update own portfolio — ASSUMPTION |
| Price change | Yes | Delegated | No |
| Booking mode change | Yes | Escalation | No |

High-risk changes audited — [FR-SVC-028](functional-requirements-catalog.md#fr-svc-028--audit-service-configuration-changes).

## Provider / Branch / Professional Override Matrix

| Config field | Org only | Branch | Professional |
|--------------|----------|--------|--------------|
| Offering exists | ✓ | — | — |
| Active at branch | — | ✓ | — |
| Capable professional | — | ✓ | ✓ |
| Price | ✓ default | ✓ | ✓ |
| Duration | ✓ default | ✓ | ✓ |
| Booking mode | ✓ | ✓ | — |
| Add-ons enabled | ✓ | ✓ | ✓ |

## Service Activation State Table

| Offering state | Branch state | Capability | Public discovery |
|----------------|--------------|------------|------------------|
| Active | Active | Active | If org published |
| Active | Inactive at branch | — | No at branch |
| Paused | Active | Active | Label unavailable |
| Retired | — | — | No |

## Invalid Configuration Examples

1. Instant booking on bleaching template without consultation override approval when template mandates consultation
2. Fixed price empty on instant booking offering
3. Professional assigned service not activated at their branch
4. Child-eligible service with men-only branch policy without explicit mixed rules
5. Package listing two professionals' services as one V1 package

## Related Requirements

- [FR-SVC-004](functional-requirements-catalog.md#fr-svc-004--branch-specific-activation) through [FR-SVC-006](functional-requirements-catalog.md#fr-svc-006--professional-specific-price-duration)
- [SCN-SVC-005](scenario-and-acceptance-catalog.md#scn-svc-005--service-active-one-branch-only) through [SCN-SVC-007](scenario-and-acceptance-catalog.md#scn-svc-007--different-price-per-professional)
