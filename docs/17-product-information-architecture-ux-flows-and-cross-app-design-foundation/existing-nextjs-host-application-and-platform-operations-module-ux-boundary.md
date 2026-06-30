# Existing Next.js Host Application and Platform Operations Module UX Boundary

**Status:** `DECIDED`  
**Related:** [Domain 14](../14-platform-operations-module-inside-existing-nextjs-website/)

## Host Application Preservation

Existing Next.js website remains Host Application — unrelated capabilities intact — `DECIDED`. No redesign of unrelated website — `DECIDED`.

## Platform Operations Module

Bounded internal capability inside Host Application — not a separate standalone dashboard — `DECIDED`. Visible only to authorised internal users — `DECIDED`.

```mermaid
flowchart LR
    HOST[Next.js Host Application]
    HOST --> PUBLIC[Public and unrelated areas]
    HOST --> OPS[Platform Operations Module]
    OPS --> API[Core Backend API]
    OPS -.->|no direct access| DB[(Marketplace DB)]
```

## Internal Capability Visibility Matrix

| Capability | Authorised internal | Generic Host user |
|------------|---------------------|-------------------|
| Work queues | Yes | No |
| Cases | Yes | No |
| Provider verification | Yes | No |
| Moderation | Yes | No |
| Controlled finance review | Yes | No |
| Taxonomy governance | Yes | No |

## Open Decisions

| Topic | ID |
|-------|-----|
| Route namespace | OQ-IAUX-019 |
| Navigation integration | OQ-IAUX-018 |
| Session / entitlement bridge | OQ-IAUX-020 |

## Prohibited Host Application Changes

1. Separate Operations Console website
2. Direct Marketplace database access from module
3. Disrupting unrelated Host features
4. Marketplace internal option visible to generic users

## Related Requirements

- [FR-IAUX-025](functional-requirements-catalog.md#fr-iaux-025--existing-nextjs-host-application-preservation) through [FR-IAUX-028](functional-requirements-catalog.md#fr-iaux-028--no-direct-database-access-from-host-application-module)
