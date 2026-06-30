# Migration, Compatibility, Reference Data and Seed Policy

**Status:** `DECIDED`

## Migration Lifecycle

Forward-only controlled migrations — `DECIDED`. No ORM auto-sync production — `DECIDED`. Framework — `OQ-ENG-018`.

## Compatibility Matrix

| Change type | Mobile client | API |
|-------------|---------------|-----|
| Additive column | Independent release | Backward compatible |
| New required field | Coordinate | Version or default |
| Destructive | Blocked without plan | Deprecation policy OQ |

## Reference Data Governance

Service Taxonomy seed versioned — `DECIDED`. Production updates via controlled process — `DECIDED`. Dev fixtures separate — `DECIDED`.

## Prohibited Migration Behaviours

1. Destructive change without recovery plan
2. Seed script bypassing production governance
3. Test data in production reference tables

