# My Beauty, Next Appointment and Active Actions Model

**Status:** `DECIDED`  
**Related:** [Domain 10 — Booking](../10-availability-booking-scheduling-cancellation-and-waitlist-model/) | [Domain 11 — Payment summary](../11-payments-booking-credit-refunds-provider-revenue-and-finance-boundaries/)

## My Beauty Product Purpose

**My Beauty** supports the Customer after discovery and booking. It is not merely appointment history — `DECIDED`.

## Next Appointment Definition

The most relevant **upcoming confirmed appointment** clearly accessible to the Customer. Source of truth: Domain 10 reservation state — Confirmed, future datetime.

## Customer Action Flow

```mermaid
flowchart TD
    A[Customer opens My Beauty] --> B{Upcoming Confirmed?}
    B -->|Yes| C[Show Next Appointment]
    B -->|No| D[Show empty or next section]
    C --> E{Active actions exist?}
    E -->|Yes| F[Show Active Requests and Actions]
    E -->|No| G[History / Favourites / Routines]
    F --> H[Customer taps action item]
    H --> I[Valid destination: Booking / Consultation / Waitlist / Support]
```

## Next Appointment Information Matrix

| Field | Customer-visible | Hidden |
|-------|------------------|--------|
| Date and time | Yes | — |
| Provider Organisation | Yes | — |
| Branch / public location | Yes | — |
| Assigned Professional | Yes | — |
| Selected services | Yes | — |
| Payment method/status summary | Yes where appropriate | Finance internals |
| Cancel/reschedule eligibility | Yes per Domain 10 | Internal policy codes |
| Action required | Yes | — |
| Provider operational notes | No | Yes |
| Internal staff comments | No | Yes |
| Internal finance notes | No | Yes |
| Other customer data | No | Yes |

## Active Action Taxonomy

| Active item type | Source domain | Customer action |
|------------------|---------------|-----------------|
| Consultation awaiting Provider response | 09 | View status |
| Consultation proposal awaiting acceptance | 09 | Accept/decline |
| Consultation nearing expiry | 09 | Accept before expiry |
| Waitlist Offer awaiting acceptance | 10 | Accept/decline |
| Payment or Booking Credit issue | 11 — future | Resolve |
| Dispute or support-case update | This domain | View case |
| Provider booking change | 10 | Acknowledge / rebook |

Active Requests must not become an unrestricted messaging inbox — `DECIDED`.

## Active Item Requirements

Each active item must have: clear reason, current status, required action where applicable, expiration context where relevant, valid destination — `DECIDED`.

## Future Versus Historical Separation

| Rule | Detail |
|------|--------|
| Cancelled appointment not shown as future | `DECIDED` |
| Expired/declined/resolved not shown as active | `DECIDED` |
| Historical traceability preserved | `DECIDED` |

## Provider Booking Change Visibility

Provider-side change affecting appointment must be visible via customer-facing state or notification — `DECIDED` — [FR-CX-005](functional-requirements-catalog.md#fr-cx-005--provider-booking-change-visibility).

## Customer-Visible Versus Internal State

| Internal state | Customer sees |
|----------------|---------------|
| Schedule conflict resolution | Friendly change notice |
| Professional reassignment — future | Change notice if booking affected |
| Payment dispute open | Dispute status in support/payment context |
| Operations investigation | Support case update only |

## Invalid Customer-Facing State Examples

1. Showing cancelled booking in Next Appointment
2. Showing consultation as active after declined
3. Exposing internal finance settlement status
4. Presenting waitlist offer as confirmed booking
5. Active inbox item with no valid destination

## Source-of-Truth Rules

My Beauty reflects Domain 10 booking state, Domain 09 consultation state, Domain 11 payment summary — not cached overrides without sync.

## Related Requirements

- [FR-CX-001](functional-requirements-catalog.md#fr-cx-001--next-appointment-visibility)
- [FR-CX-002](functional-requirements-catalog.md#fr-cx-002--active-customer-actions)
- [SM-CX-001](customer-experience-state-atlas.md#sm-cx-001--my-beauty-upcoming-appointment-visibility-lifecycle)
