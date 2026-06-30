# Customer Instant Booking, Consultation, Rebook and Post-Booking Flow Model

**Status:** `DECIDED`  
**Related:** [Domain 09](../09-service-catalogue-pricing-client-eligibility-and-consultation-model/) · [Domain 10](../10-availability-booking-scheduling-cancellation-and-waitlist-model/) · [Domain 11](../11-payments-booking-credit-refunds-provider-revenue-and-finance-boundaries/)

## Instant Booking Flow

```mermaid
flowchart TD
    A[Select Service] --> B[Select Professional or Any Suitable]
    B --> C[Select Date and Time]
    C --> D[Select Valid Add-ons]
    D --> E[Review Booking]
    E --> F{Revalidate price duration availability}
    F -->|Pass| G[Confirm Booking]
    F -->|Fail| H[Error with recovery]
    G --> I[Confirmation Outcome]
    I --> J[Return to من]
```

Must not create appointment before final controlled availability validation — `DECIDED`.

## Consultation Flow

```mermaid
flowchart TD
    A[Select consultation-required offering] --> B[Provider and Branch context]
    B --> C[Preferred timing]
    C --> D[Structured details]
    D --> E[Optional private images]
    E --> F[Submit consultation]
    F --> G[Await Provider proposal]
    G --> H[Review proposal]
    H --> I{Accept or decline}
    I -->|Accept| J[Booking confirmation with revalidation]
    I -->|Decline| K[End or alternative]
```

Consultation must not become unrestricted chat — `DECIDED`. Private images must not become public Portfolio — `DECIDED`.

## Rebook Flow

```mermaid
flowchart TD
    A[Rebook from من or contextual] --> B[Reconstruct prior context]
    B --> C{Revalidate all dimensions}
    C -->|Valid| D[Continue booking flow]
    C -->|Partial invalid| E[Clearly labelled alternatives]
    C -->|Invalid| F[Explain unavailability]
```

Must not silently substitute Provider, Branch, Professional, Service, Add-ons, price or availability — `DECIDED`.

## Selected Booking Context Matrix

| Context element | Must persist through flow |
|-----------------|---------------------------|
| Provider Organisation | Yes |
| Branch | Yes |
| Professional / Any Suitable | Yes |
| Service Offering | Yes |
| Valid Add-ons | Yes |
| Price context | Revalidated before confirm |
| Duration context | Revalidated before confirm |
| Date and time | Where applicable |

## Post-Booking Lifecycle Navigation

| Event | Primary surface |
|-------|-----------------|
| Confirmation | Outcome screen → `من` |
| Provider change | `من` active action |
| Cancellation | `من` + notification |
| Review eligibility | `من` |
| Complaint entry | Contextual + `حساب کاربری` help |

## Prohibited Booking-Flow Behaviours

1. Silent context change mid-flow
2. Stale price shown as final
3. Consultation chat without structure
4. Blind clone of historical booking on Rebook

## Related Requirements

- [FR-IAUX-008](functional-requirements-catalog.md#fr-iaux-008--customer-booking-context-persistence) through [FR-IAUX-015](functional-requirements-catalog.md#fr-iaux-015--notification-deep-link-responsibility)
