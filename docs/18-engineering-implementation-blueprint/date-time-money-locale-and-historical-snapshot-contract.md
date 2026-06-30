# Date, Time, Money, Locale and Historical Snapshot Contract

**Status:** `DECIDED` (UTC, IANA, integer money); canonical unit `OPEN_DECISION`

## Time and Locale Matrix

| Layer | Rule |
|-------|------|
| Storage | UTC timestamps — `DECIDED` |
| Branch operations | IANA timezone — `DECIDED` |
| Customer display | Persian/Jalali where appropriate — `DECIDED` |
| Event ordering | UTC truth — `DECIDED` |

## Money Representation

- Integer-based amounts only — `DECIDED`
- No floating-point — `DECIDED`
- Canonical Rial/Toman unit — `OQ-ENG-016`

## Historical Snapshot Catalogue

| Snapshot | When created | Mutable |
|----------|--------------|---------|
| Price Snapshot | Booking confirm | No |
| Duration Snapshot | Booking confirm | No |
| Policy Snapshot | Booking confirm | No |
| Professional assignment | Booking confirm | No |

## Prohibited Patterns

1. float price in API JSON
2. Jalali string stored as authoritative schedule key
3. Updating Price Snapshot after confirm

