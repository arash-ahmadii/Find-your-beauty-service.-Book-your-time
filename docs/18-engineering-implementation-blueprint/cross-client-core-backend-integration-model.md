# Cross-Client Core Backend Integration Model

**Status:** `DECIDED`  
**Related:** [Domain 14](../14-platform-operations-module-inside-existing-nextjs-website/) · [Domain 17](../17-product-information-architecture-ux-flows-and-cross-app-design-foundation/)

## Client Interaction Diagram

```mermaid
flowchart LR
    CUST[Customer App] -->|HTTPS /v1/| API[Core Backend API]
    PROV[Provider App] -->|HTTPS /v1/| API
    HOST[Next.js Host + Ops Module] -->|HTTPS /v1/| API
    API --> PG[(PostgreSQL)]
    CUST -.->|forbidden| PG
    PROV -.->|forbidden| PG
    HOST -.->|forbidden| PG
```

## Client Capability Matrix

| Capability | Customer App | Provider App | Ops Module |
|------------|--------------|--------------|------------|
| Discovery query | Yes | No | No |
| Booking create | Yes | No | No |
| Check-in | No | Yes | No |
| Internal Case | No | No | Yes — entitled |
| Direct DB | No | No | No |

## Degraded-Mode and Recovery Matrix

| Condition | Client behaviour |
|-----------|------------------|
| API 503 retryable | Retry with idempotency key |
| Stale booking context | Revalidate per Domain 17 |
| Auth expired | Re-authenticate |
| Host without entitlement | Module hidden — Domain 14 |

## Prohibited Client Integration Patterns

1. Marketplace logic in Next.js server beyond API client
2. iOS local booking confirmation without server ack
3. Shared internal API keys in mobile apps
4. Private storage URLs without backend grant

## Related Requirements

- [FR-ENG-005](functional-requirements-catalog.md) · [FR-ENG-030](functional-requirements-catalog.md)
