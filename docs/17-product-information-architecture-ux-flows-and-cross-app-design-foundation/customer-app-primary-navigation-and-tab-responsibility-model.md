# Customer App Primary Navigation and Tab Responsibility Model

**Status:** `DECIDED`  
**Related:** [Domain 12 — My Beauty / من](../12-customer-experience-notifications-reviews-complaints-and-retention-model/my-beauty-next-appointment-and-active-actions-model.md)

## Exact Primary Tabs

| Tab | Persian label | Ownership |
|-----|---------------|-----------|
| Personal action hub | `من` | Action-first personal hub — replaces conceptual “My Beauty” |
| Services discovery | `خدمات` | Map-first discovery and booking entry |
| Account | `حساب کاربری` | Identity, settings, privacy, security |

Exactly three primary tabs — `DECIDED`. No standalone tabs for Map, Search, Booking History, Favourites, Notifications, Support, or Payments — `DECIDED`.

## Customer App Information Architecture

```mermaid
flowchart TB
    subgraph tabs [Primary Tabs]
        ME[من]
        SVC[خدمات]
        ACC[حساب کاربری]
    end
    ME --> NEXT[Next Appointment]
    ME --> ACTIVE[Active Actions]
    ME --> HIST[Service History]
    ME --> FAV[Favourites]
    ME --> ROUT[Routines]
    SVC --> MAP[Map Canvas]
    SVC --> SEARCH[Search and Filters]
    SVC --> SHEET[Results Bottom Sheet]
    SVC --> BOOK[Booking Entry]
    ACC --> PROF[Profile]
    ACC --> PRIV[Privacy and Security]
    ACC --> HELP[Help Entry]
```

## Tab Responsibility Matrix

| Capability | `من` | `خدمات` | `حساب کاربری` |
|------------|------|---------|---------------|
| Next Appointment | Primary | — | — |
| Active actions | Primary | — | — |
| Service History | Yes | — | No primary |
| Favourites | Yes | Entry from discovery | — |
| Routines | Yes | — | Preferences link |
| Map discovery | — | Primary | — |
| Search | — | Primary | — |
| Booking entry | Contextual return | Primary | — |
| Notification inbox | Contextual — OQ-IAUX-003 | — | Optional entry |
| Support active updates | Primary visibility | — | Entry only |
| Profile settings | — | — | Primary |

## Valid Cross-Tab Handoffs

| From | To | Example |
|------|-----|---------|
| `خدمات` | `من` | Post-booking confirmation |
| `من` | `خدمات` | Rebook starts discovery |
| `حساب کاربری` | `من` | Return to active case update |
| Notification | `من` or contextual | Deep link — OQ-IAUX-002 |

## Prohibited Customer Navigation Patterns

1. Fourth primary tab for Map or Search
2. `من` as generic profile duplicating `حساب کاربری`
3. Booking history as primary tab
4. Active support case only in Account settings
5. Internal Provider or Operations data in any Customer tab

## Related Requirements

- [FR-IAUX-001](functional-requirements-catalog.md#fr-iaux-001--customer-app-three-tab-primary-navigation) through [FR-IAUX-006](functional-requirements-catalog.md#fr-iaux-006--customer-active-action-visibility)
