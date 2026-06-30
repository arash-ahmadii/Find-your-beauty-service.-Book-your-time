# Host Application and Platform Operations Module Boundary

**Status:** `DECIDED`  
**Related:** [Domain 13 — Provider Operations](../13-provider-operating-system-team-workflows-and-daily-operations-model/)

## Existing Next.js Host Application Definition

The **Host Application** is the existing Next.js website with many current capabilities unrelated to the Marketplace product. It remains the deployment surface and is **not** replaced, converted into a dedicated Marketplace dashboard, or split into a new application — `DECIDED`.

## Platform Operations Module Definition

The **Platform Operations Module** is a new **bounded internal capability** inside the Host Application — an additional internal option, section, route group, navigation item or feature-flagged capability for authorised Marketplace internal staff — `DECIDED`.

## Host Application and Module Boundary

```mermaid
flowchart TB
    subgraph host [Existing Next.js Host Application]
        EXISTING[Existing unrelated capabilities]
        PUBLIC[Public website sections]
        MODULE[Platform Operations Module]
    end
    subgraph external [External]
        CBA[Core Backend API]
        CUST[Customer App]
        PROV[Provider App]
    end
    EXISTING --> host
    PUBLIC --> host
    MODULE -->|authorised API client only| CBA
    CBA --> CUST
    CBA --> PROV
    MODULE -.->|must not access| DB[(Marketplace data stores)]
```

## Responsibility Matrix

| Responsibility | Host Application (general) | Platform Operations Module | Core Backend API |
|----------------|------------------------------|----------------------------|------------------|
| Existing unrelated features | Owns and preserves | Must not alter | N/A |
| Internal Marketplace operations UI | Hosts module only | Owns bounded UX shell | Owns logic |
| Marketplace permissions | Bridge — OQ-OPS-004 | Requests; does not decide | Decides |
| Audit events | Displays via API | Submits actions | Creates records |
| Public customer website | May include | Not part of module scope | Serves data |

## Preservation Versus Extension Table

| Item | Preservation rule | Extension rule |
|------|-------------------|----------------|
| Unrelated website features | No removal, migration, redesign — `DECIDED` | No forced Marketplace coupling |
| Public website sections | Remain independent of module | Module hidden from public users |
| Host auth/session | Existing mechanics preserved | Entitlement bridge — `OPEN_DECISION` |
| Navigation | Existing nav unchanged for generic users | Module entry — `OPEN_DECISION` OQ-OPS-002 |
| Layout/design system | Not assumed | Integration — `OPEN_DECISION` OQ-OPS-007 |

## Allowed and Prohibited Changes

| Allowed | Prohibited |
|---------|------------|
| Add bounded internal module capability | Replace Host Application |
| Feature-flag or permission-gate module | Remove unrelated features |
| API client integration to Core Backend | Direct database access |
| Internal routes for authorised staff | Assume Host is admin-only tool |

## Module Isolation Rules

1. Module must not take ownership of entire Host Application — `DECIDED`
2. Module must not require changing unrelated capabilities — `DECIDED`
3. Generic Host Application users must not see module by default — `DECIDED`
4. Module must be hideable behind access controls or feature flags — `DECIDED`

## Prohibited Host Application Assumptions

1. Host Application is exclusively an internal admin tool
2. All Next.js users are Marketplace internal staff
3. Specific routing, auth, layout or database connection exists
4. Public website sections are Marketplace operations

## Host Application Capability Inventory

Exact inventory of existing Host Application capabilities is prerequisite for safe integration — `OPEN_DECISION` / `BLOCKER` — [OQ-OPS-001](platform-operations-open-decisions.md#oq-ops-001--exact-existing-nextjs-host-application-capability-inventory-prerequisite).

## Related Requirements

- [FR-OPS-001](functional-requirements-catalog.md#fr-ops-001--host-application-preservation) through [FR-OPS-003](functional-requirements-catalog.md#fr-ops-003--no-separate-operations-console-or-dashboard)
