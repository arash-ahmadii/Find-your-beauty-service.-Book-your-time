# Read-only Analytics, Reporting and Data Minimisation Model

**Status:** `DECIDED`  
**Related:** [Domain 08 — Search](../08-map-search-and-discovery/) · [Domain 03 — Privacy](../03-data-security-and-privacy/)

## Read-only Analyst Purpose

Read-only Analyst access is **minimised and purpose-limited** — aggregated, anonymised or minimised data where appropriate — `DECIDED`.

## Analyst Data Access Matrix

| Data | Analyst access |
|------|----------------|
| Booking trends — aggregate | Yes |
| Supply and demand gaps | Yes |
| Cancellation patterns — aggregate | Yes |
| Search conversion — aggregate | Yes |
| Provider activation funnel | Yes |
| Category performance | Yes |
| Queue volume metrics | Yes |
| Marketplace health indicators | Yes |
| Customer phone numbers | No default |
| Private media | No |
| Consultation images | No |
| Verification documents | No |
| Detailed payment records | No |
| Complaint evidence | No |
| Unrestricted case notes | No |

## Allowed Versus Restricted Metrics Table

| Metric type | Allowed form | Restricted form |
|-------------|--------------|-----------------|
| Bookings | Counts by category/region | Per-customer PII list |
| Cancellations | Rate trends | Individual blame profiling |
| Search | Conversion aggregates | Raw query + identity |
| Providers | Activation funnel stages | Verification document access |

## Aggregation and Minimisation Rules

1. Default to aggregate reporting
2. Suppress small-N cells that re-identify — OQ-OPS-026
3. No export of raw PII by default — OQ-OPS-027
4. Future data warehouse — `FUTURE_PHASE`

## Prohibited Analytics Access Examples

1. Analyst downloads customer phone export — SCN-OPS-028
2. Analyst views complaint evidence gallery
3. Analyst accesses private Portfolio consultation media

## Related Requirements

- [FR-OPS-040](functional-requirements-catalog.md#fr-ops-040--read-only-analyst-data-minimisation)
