# Backend Modular Monolith and Runtime Boundary

**Status:** `DECIDED`  
**Related:** [ADR foundation](../02-architecture-decisions/) · [Domain 05](../05-integration-boundaries/)

## Modular Monolith Definition

One **Core Backend codebase** owns all marketplace business rules. Logical modules enforce boundaries inside the monolith. Independent microservice deployment is not the default — `DECIDED`.

## Runtime Context

```mermaid
flowchart TB
    subgraph clients [API Clients]
        CUST[Customer App]
        PROV[Provider App]
        OPS[Platform Operations Module]
    end
    subgraph core [Core Backend Codebase]
        API[API Process]
        WORK[Worker Process]
        DOM[Shared Domain Modules]
    end
    subgraph infra [Infrastructure]
        PG[(PostgreSQL + PostGIS)]
        RD[(Redis)]
        BQ[BullMQ]
        S3[Object Storage]
    end
    CUST --> API
    PROV --> API
    OPS --> API
    API --> DOM
    WORK --> DOM
    DOM --> PG
    DOM --> RD
    WORK --> BQ
    API --> RD
    DOM --> S3
```

## API Versus Worker Responsibility Matrix

| Responsibility | API Process | Worker Process |
|----------------|-------------|----------------|
| REST `/v1/` request handling | Yes | No |
| Synchronous authorisation | Yes | Internal only |
| Atomic business transactions | Yes | Via domain services when needed |
| Outbox consumption | No | Yes |
| Notification orchestration | Trigger via outbox | Deliver / retry |
| Reminder and expiry jobs | No | Yes |
| Media processing follow-up | Initiate metadata | Process async |
| Client-facing error responses | Yes | N/A |

## Storage and Runtime Responsibility Table

| Component | Authority | May cache/coordinate | Must not be final truth for |
|-----------|-----------|----------------------|----------------------------|
| PostgreSQL | Yes — marketplace state | — | — |
| PostGIS | Geographic queries on PG | — | — |
| Redis | No | Cache, locks, rate limit, temp workflow | Bookings, payments, roles, audit |
| BullMQ | No | Job dispatch | Business outcomes |
| Object storage | Blob bytes | CDN for public media | Permissions, metadata, relationships |

## Future Extraction Criteria

A module may become a separate service only when documented need exists: independent scaling, regulatory isolation, or team boundary — with explicit ADR. Default remains monolith — `DECIDED`.

## Prohibited Architecture Patterns

1. Customer App direct PostgreSQL access
2. Provider App duplicating booking validation
3. Host Application duplicating permission logic
4. Redis as booking confirmation authority
5. Microservices split without documented criteria
6. Worker processing before source transaction commit

## Related Requirements

- [FR-ENG-001](functional-requirements-catalog.md) through [FR-ENG-005](functional-requirements-catalog.md)
