# Add-ons, Packages and Service Composition Model

**Status:** `DECIDED`  
**Related:** [pricing-duration-and-price-transparency-model.md](pricing-duration-and-price-transparency-model.md) | [provider-branch-professional-service-configuration-model.md](provider-branch-professional-service-configuration-model.md)

## Simple Add-on Definition (V1)

An **Add-on** is an optional supplementary service element with:

- Explicit compatible parent service or services
- Explicit price impact
- Explicit duration impact
- Valid branch and professional applicability

## Add-on Compatibility Rules

| Rule | Detail |
|------|--------|
| Parent service must be selected | `DECIDED` |
| Add-on active at branch | `DECIDED` |
| Professional capable of add-on if required | `DECIDED` |
| Incompatible add-on not selectable | `DECIDED` |

## Price and Duration Impact

Add-ons contribute to total price and booking duration calculation (Domain 10). Display updated totals before booking confirmation.

## Add-on Visibility and Selection Rules

Shown only when parent service selected and add-on valid for context. Hidden when invalid.

## Invalid Add-on Prevention

| Invalid case | Blocked |
|--------------|---------|
| Add-on without parent | Yes |
| Add-on for wrong professional | Yes |
| Add-on at inactive branch | Yes |
| Conditional rule engine add-on | V1 out of scope |

## Add-on Validity Matrix

| Parent active | Add-on active | Branch match | Pro capable | Selectable |
|---------------|---------------|--------------|-------------|------------|
| Yes | Yes | Yes | Yes | Yes |
| Yes | Yes | Yes | No | No |
| Yes | No | — | — | No |
| No | Yes | — | — | No |

## Package Definition (V1)

A **Package** is a clearly defined collection of compatible services with:

- Stated package price
- Defined or safely determinable duration
- All services deliverable by **one Professional** in **one Branch** context

## Package Eligibility

| Criterion | Required |
|-----------|----------|
| Component services defined | Yes |
| Package price defined | Yes |
| Duration defined or computable | Yes |
| Single professional | Yes V1 |
| Single branch | Yes V1 |

## One-Professional One-Branch Rule

`DECIDED` — multi-professional packages `OUT_OF_SCOPE` V1. Cross-branch packages `OUT_OF_SCOPE` V1.

## Package Price and Duration Disclosure

Customer sees package price, component list, total duration before booking.

## Package Component Visibility

All package components disclosed on provider page and booking entry.

## Package Eligibility Decision Table

| Components | One pro | One branch | Price set | Duration set | V1 package |
|------------|---------|------------|-----------|--------------|------------|
| 2 services same pro | Yes | Yes | Yes | Yes | Allowed |
| 2 services 2 pros | No | Yes | Yes | Yes | Blocked |
| Services 2 branches | Yes | No | Yes | Yes | Blocked |
| Mix-and-match builder | — | — | — | — | FUTURE_PHASE |

## Service Composition Examples

| Example | V1 status |
|---------|-----------|
| Haircut + blow dry add-on | Allowed |
| Manicure + nail art add-on | Allowed |
| Bridal hair + makeup same stylist | Package if one pro |
| Bridal hair + makeup two pros | Blocked as single package |
| Hair colour + cut package one colourist | Allowed if capable |

## Forbidden Composition Examples

1. Package requiring stylist A and makeup artist B same booking
2. Package with services at two branches same day
3. Dynamic "pick any 3 services" bundle
4. Add-on that changes eligibility to children without parent service allowing
5. Cross-professional add-on scheduling

## Future Composition Backlog

| Feature | Status |
|---------|--------|
| Conditional add-ons | FUTURE_PHASE |
| Multi-professional packages | FUTURE_PHASE |
| Cross-branch packages | FUTURE_PHASE |
| Flexible mix-and-match | FUTURE_PHASE |
| Complex bundle builder | FUTURE_PHASE |

## Provider Responsibility Boundaries

Provider defines add-ons and packages within platform policy. Platform enforces composition rules.

## Package Discount Limits

`OPEN_DECISION` — [OQ-SVC-011](service-catalogue-open-decisions.md#oq-svc-011--package-discount-limits).

## Add-on Limits

`OPEN_DECISION` — [OQ-SVC-013](service-catalogue-open-decisions.md#oq-svc-013--add-on-limits).

## Historical Booking Snapshot Rules

Bookings store selected add-ons and package components with price and duration at booking time.

## Related Requirements

- [FR-SVC-022](functional-requirements-catalog.md#fr-svc-022--add-on-validation) through [FR-SVC-025](functional-requirements-catalog.md#fr-svc-025--no-multi-professional-package)
- [SM-SVC-009](service-lifecycle-and-state-atlas.md#sm-svc-009--add-on-lifecycle), [SM-SVC-010](service-lifecycle-and-state-atlas.md#sm-svc-010--package-lifecycle)
