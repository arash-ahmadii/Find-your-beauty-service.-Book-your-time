# Authentication, Authorisation, Scope and Permission Enforcement Model

**Status:** `DECIDED` (enforcement model); authentication mechanism `OPEN_DECISION`  
**Related:** [Domain 07](../07-identity-organisation-and-provider-model/) · [Domain 14](../14-platform-operations-module-inside-existing-nextjs-website/)

## Actor Context Contract

Backend must receive and validate:

| Context element | Applies to |
|-----------------|------------|
| Authenticated Account | All authenticated calls |
| Actor type | Customer, Provider-side, Internal |
| Platform role | Internal staff |
| Provider Organisation scope | Provider-side |
| Branch scope | Provider-side |
| Professional scope | Professional role |
| Case assignment | Internal case operations |
| Internal access reason | Sensitive operations |

## Authorisation Decision Flow

```mermaid
flowchart TD
    A[Request received] --> B{Authenticated?}
    B -->|No| C[401]
    B -->|Yes| D[Load actor context]
    D --> E{Operation permitted for role+scope?}
    E -->|No| F[403 safe denial]
    E -->|Yes| G{Sensitive action audit+Case ok?}
    G -->|No| F
    G -->|Yes| H[Execute domain command]
```

## Role and Scope Enforcement Matrix (Summary)

| Actor | Customer booking | Provider check-in | Internal suspension |
|-------|------------------|-------------------|---------------------|
| Customer | Yes — own | No | No |
| Reception | No | Yes — Branch scope | No |
| Internal Ops | No | No | Yes — Case context |

UI visibility is not permission enforcement — `DECIDED`.

## Prohibited Authorisation Patterns

1. Customer obtains Provider authority via API
2. Provider obtains Platform Operations authority
3. Internal role auto-inherits Provider ownership
4. Stale role cached without revocation check

## Open Decisions

- Authentication mechanism — `OQ-ENG-001`
- Host session bridge — `OQ-ENG-003`

## Related Requirements

- [FR-ENG-010](functional-requirements-catalog.md) through [FR-ENG-013](functional-requirements-catalog.md)
