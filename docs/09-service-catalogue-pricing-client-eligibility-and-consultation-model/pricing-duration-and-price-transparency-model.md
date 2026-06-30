# Pricing, Duration and Price Transparency Model

**Status:** `DECIDED`  
**Related:** [Domain 08 — Price Display](../08-map-search-and-discovery/filters-availability-and-price-discovery-model.md) | [structured-consultation-and-private-media-model.md](structured-consultation-and-private-media-model.md)

## V1 Price Models

| Model | Code | Meaning |
|-------|------|---------|
| Fixed Price | `FIXED` | Concrete defined price for context |
| Starting From Price | `FROM` | Minimum stated; final may vary within disclosed conditions |
| Consultation Required | `CONSULTATION` | Price confirmed via structured consultation before real booking |
| Package Price | `PACKAGE` | Defined bundle price for defined components |

No other V1 price models. Platform does not estimate prices.

## Fixed Price Rules

| Rule | Detail |
|------|--------|
| Provider must define numeric price | `DECIDED` |
| Displayed as definite amount | `DECIDED` |
| Currency per finance domain — ASSUMPTION IRR |
| Shown in discovery when defined — Domain 08 | `DECIDED` |

## Starting From Price Rules

| Rule | Detail |
|------|--------|
| Provider defines minimum | `DECIDED` |
| Display uses "from" label — Persian equivalent | `DECIDED` |
| Must not display as fixed certainty | `DECIDED` |
| Conditions for variability disclosed — `ASSUMPTION` short text |

## Consultation Required Price Rules

| Rule | Detail |
|------|--------|
| No numeric public price until consultation resolves | `DECIDED` |
| Label: consultation required | `DECIDED` |
| Proposed price/range in provider response | `DECIDED` |
| Customer accepts before booking | `DECIDED` |

## Package Price Rules

| Rule | Detail |
|------|--------|
| Package price explicitly defined | `DECIDED` |
| Components listed | `DECIDED` |
| One professional, one branch V1 | `DECIDED` |
| Discount simple provider-defined — limits OQ-SVC-012 | `OPEN_DECISION` |

## Price Transparency Requirements

| Surface | Requirement |
|---------|-------------|
| Search/Map cards | Per Domain 08; no invention |
| Provider page | Full price basis |
| Booking entry | Confirm price basis before commit |
| Consultation path | Show range after provider response |

## Duration Model

| Type | When |
|------|------|
| Defined duration | Fixed minutes for instant booking |
| Estimated duration | Allowed when policy permits — `ASSUMPTION` with label |
| Consultation-dependent | Set in provider consultation response |
| Package duration | Sum or defined total; must be disclosed |

## Defined Versus Estimated Duration

Instant booking requires duration disclosed before booking ([FR-SVC-008](functional-requirements-catalog.md#fr-svc-008--duration-disclosure)). False duration forbidden when configuration incomplete.

## Duration Variation

By provider, branch, professional, add-ons — add-ons extend duration ([add-ons model](add-ons-packages-and-service-composition-model.md)).

Buffer and turnaround: Domain 10 — [OQ-SVC-008](service-catalogue-open-decisions.md#oq-svc-008--buffer-and-turnaround-policy).

## Customer Acknowledgement Principles

| Price model | Acknowledgement |
|-------------|-----------------|
| Fixed | Confirm amount |
| From | Acknowledge variability |
| Consultation | Acknowledge proposed terms on acceptance |
| Package | Confirm package contents and price |

## Historical Price Snapshot

Booking snapshot stores: price model, amounts, currency, display labels at booking time. Immune to later catalogue price changes ([FR-SVC-027](functional-requirements-catalog.md#fr-svc-027--historical-booking-snapshot)).

## Price Change for Future Bookings

| Scenario | Policy |
|----------|--------|
| Price increases after customer holds slot | Domain 10 — `OPEN_DECISION` [OQ-SVC-010](service-catalogue-open-decisions.md#oq-svc-010--price-change-notification-policy) |
| Existing confirmed booking | Snapshot price honored — `DECIDED` |
| Consultation proposal price | Locked on acceptance until expiry |

## Prohibition on Platform-Generated Estimates

`OUT_OF_SCOPE` V1 — [RISK-SVC-005](service-catalogue-risk-register.md#risk-svc-005--misleading-starting-from-price) for misleading display.

## Tax and Finance Boundary

Taxes, invoices, commission: finance domain. This domain references price **display** only, not settlement.

## Price Model Decision Table

| Model | Discovery price | Booking price | Snapshot |
|-------|-----------------|---------------|----------|
| FIXED | Amount | Same | Amount |
| FROM | From amount | Confirm at booking | From + final if known |
| CONSULTATION | Label only | After acceptance | Proposed + accepted |
| PACKAGE | Package amount | Same | Package breakdown |

## Public Price Disclosure Matrix

| Context | FIXED | FROM | CONSULTATION | PACKAGE |
|---------|-------|------|--------------|---------|
| Map card | Yes | From label | Label | Yes |
| Search card | Yes | From label | Label | Yes |
| Provider page | Yes | Yes + note | Explain flow | Yes + components |
| Instant book entry | Yes | Acknowledge | N/A | Yes |

## Price-Change Scenario Table

| Event | Past booking | Future booking | Consultation in flight |
|-------|--------------|----------------|------------------------|
| Owner raises price | Unchanged snapshot | New price | Proposal stands until expiry |
| Switch FIXED→FROM | N/A historical | Requires config | — |
| Template retirement | Snapshot | Wind-down | Complete or cancel |

## Customer-Facing Pricing Integrity Rules

1. Never show fixed label for FROM model
2. Never show numeric price for CONSULTATION before response
3. Never invent price
4. Package shows all components
5. Add-on price changes total transparently

## Related Requirements

- [FR-SVC-009](functional-requirements-catalog.md#fr-svc-009--fixed-price-display) through [FR-SVC-012](functional-requirements-catalog.md#fr-svc-012--package-price-display)
- [SCN-SVC-008](scenario-and-acceptance-catalog.md#scn-svc-008--fixed-price) through [SCN-SVC-011](scenario-and-acceptance-catalog.md#scn-svc-011--package-price)
