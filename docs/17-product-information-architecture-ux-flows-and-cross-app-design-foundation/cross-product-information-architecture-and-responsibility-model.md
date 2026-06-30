# Cross-Product Information Architecture and Responsibility Model

**Status:** `DECIDED`  
**Related:** [Domain 05 — Integration](../05-integration-boundaries/) · [Domain 14](../14-platform-operations-module-inside-existing-nextjs-website/)

## Whole-Product Architecture

```mermaid
flowchart TB
    subgraph customer [Customer App]
        ME[من]
        SVC[خدمات]
        ACC[حساب کاربری]
    end
    subgraph provider [Provider App]
        TODAY[Today]
        CAL[Calendar]
        BIZ[Business]
        PACC[Account]
    end
    subgraph host [Existing Next.js Host Application]
        EXIST[Unrelated capabilities]
        OPS[Platform Operations Module]
    end
    API[Core Backend API]
    customer --> API
    provider --> API
    OPS --> API
    EXIST -.->|preserved| host
```

## Actor-to-Product-Surface Matrix

| Actor | Primary surface | Must not use for |
|-------|-----------------|------------------|
| Customer | Customer App | Provider ops, internal module |
| Provider-side user | Provider App | Customer booking creation, platform enforcement |
| Internal staff | Platform Operations Module | Customer booking as ordinary workflow |
| Generic Host user | Host public/unrelated areas | Operations Module without entitlement |

## Capability Ownership Matrix

| Capability | Customer App | Provider App | Platform Ops Module |
|------------|--------------|--------------|---------------------|
| Map-first discovery | `خدمات` | — | — |
| Booking creation | Yes | — | — |
| Check-in, completion | — | Today/Calendar | — |
| Walk-in creation | — | Today — authorised | — |
| Consultation submit | Yes | Respond — Business | — |
| Provider verification | — | Setup view | Yes |
| Suspension | — | — | Yes — case-based |
| Account settings | `حساب کاربری` | Account | — |
| Active booking actions | `من` | Today | — |

## Duplicate-Capability Prevention

A capability must not be duplicated across apps without explicit cross-domain reason — `DECIDED`. High-risk override remains case-based and auditable.

## Prohibited Cross-App Ownership Examples

1. Customer App manages Provider team roles
2. Provider App performs platform-wide Customer block
3. Operations Module creates Customer bookings as routine workflow
4. Provider App exposes internal trust-and-safety evidence
5. Customer App shows Operations queue views

## Persian-First Boundary

Customer App is Persian-first — `DECIDED`. Jalali and timezone presentation per Domain 10 where relevant.

## Future Boundaries

| Surface | Status |
|---------|--------|
| Web Customer experience | `FUTURE_PHASE` |
| Android / iPad adaptation | `FUTURE_PHASE` |

## Related Requirements

- [FR-IAUX-001](functional-requirements-catalog.md#fr-iaux-001--customer-app-three-tab-primary-navigation) through [FR-IAUX-030](functional-requirements-catalog.md#fr-iaux-030--cross-app-high-risk-intervention-separation)
