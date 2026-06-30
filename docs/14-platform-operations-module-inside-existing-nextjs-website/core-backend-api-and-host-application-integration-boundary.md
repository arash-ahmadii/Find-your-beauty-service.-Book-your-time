# Core Backend API and Host Application Integration Boundary

**Status:** `DECIDED`  
**Related:** [Integration Boundaries](../05-integration-boundaries/)

## Core Backend API as Marketplace Source of Truth

Core Backend API owns Marketplace business logic, state transitions, permission decisions, audit-event creation and controlled Marketplace actions — `DECIDED`.

## Platform Operations Module as Authorised API Client

The module is an **authorised internal API client** of Core Backend API. It may display authorised information and submit authorised internal actions. It must not duplicate business rules or directly access Marketplace PostgreSQL, Redis, object storage or worker queues — `DECIDED`.

## Host Application to Core Backend Interaction

```mermaid
sequenceDiagram
    participant User as Internal staff
    participant Host as Host Application shell
    participant Module as Platform Operations Module
    participant API as Core Backend API
    participant Audit as Audit store via API

    User->>Host: Access module entry point
    Host->>Module: Render bounded module UI
    Module->>API: Request data or action with auth context
    API->>API: Validate role scope permission
    alt authorised
        API->>Audit: Create audit event if high-risk
        API-->>Module: Result or data
        Module-->>User: Display outcome
    else denied
        API-->>Module: Denied with reason
        Module-->>User: Access denied no escalation
    end
```

## Responsibility Split Table

| Concern | Core Backend API | Platform Operations Module |
|---------|------------------|----------------------------|
| Booking validity | Calculates | Displays only |
| Payment / Booking Credit state | Owns | Reviews via case when enabled |
| Provider publication status | Owns transitions | Submits authorised actions |
| Review eligibility | Owns rules | Moderates per policy |
| Permission outcome | Decides | Never overrides client-side |
| Audit record | Creates | Never fabricates locally |

## Action Validation Flow

1. Module submits action request with actor and case context
2. Core Backend validates internal role, scope and case eligibility
3. Core Backend applies state transition or rejects
4. Audit event created for high-risk actions
5. Module displays API result; no client-side authority escalation — `DECIDED`

## Data-Access Boundary Table

| Data class | Module may | Module must not |
|------------|------------|-----------------|
| Case-assigned customer context | Display API-returned fields | Query DB directly |
| Provider verification docs | Display to authorised role via API | Store copies in Host DB |
| Finance dispute | Display case-scoped summary | Edit balances locally |
| Audit timeline | Display from API | Omit denied actions silently |

## API Integration Failure and Recovery Matrix

| Condition | Module behaviour | User impact |
|-----------|------------------|-------------|
| API timeout on read | Degraded display; retry — OQ-OPS-032 | No stale authority |
| API denial | Show denial; no retry escalation | No false success |
| API outage on high-risk action | Block action completion — `DECIDED` | Host Application remains stable — SCN-OPS-034 |
| Partial data | Show explicit incomplete state | No guessed permissions |

## Identity and Session Bridge

Authentication bridge between Host Application identity and Marketplace internal roles — `OPEN_DECISION` — [OQ-OPS-003](platform-operations-open-decisions.md#oq-ops-003--exact-host-application-authentication-bridge), [OQ-OPS-004](platform-operations-open-decisions.md#oq-ops-004--exact-entitlement-bridge-between-host-application-and-marketplace-internal-roles).

## Prohibited Direct-Access Examples

1. Next.js server route querying Marketplace PostgreSQL
2. Module computing Booking Credit balance in Host code
3. Client-side permission bypass when API returns denied
4. Caching sensitive Marketplace data in unrelated Host storage — RISK-OPS-024

## Related Requirements

- [FR-OPS-004](functional-requirements-catalog.md#fr-ops-004--core-backend-api-as-marketplace-source-of-truth) through [FR-OPS-006](functional-requirements-catalog.md#fr-ops-006--no-duplicate-marketplace-business-logic-in-host-application)
