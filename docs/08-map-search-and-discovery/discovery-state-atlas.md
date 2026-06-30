# Discovery State Atlas

**Status:** `DECIDED`  
**Related:** All discovery domain documents

---

## SM-MAP-001 — Public Location Visibility Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track map pin eligibility and visibility for a public bookable location |
| **States** | NotEligible, EligibleUnpublished, Visible, Hidden, Removed |
| **Related requirements** | FR-MAP-005, FR-MAP-006, FR-MAP-008 |
| **Related scenarios** | SCN-MAP-010, SCN-MAP-021 |
| **Open decisions** | OQ-MAP-004 |
| **Risks** | RISK-MAP-003 |

See [public-location-and-map-pin-policy.md](public-location-and-map-pin-policy.md#map-pin-lifecycle-state-diagram).

| Transition | Actor | Audit |
|------------|-------|-------|
| → Visible | Owner publish + operational ready | Index update |
| → Hidden | Owner pause or platform suspend | Index update |
| → Removed | Archive/close | Index purge |

**Privacy:** Only public coordinates at policy precision.

---

## SM-MAP-002 — Map Discovery Context Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track customer's active discovery context on Map tab |
| **States** | Initialising, Ready, PendingArea, Refreshing, Error |
| **Related requirements** | FR-MAP-002, FR-MAP-003, FR-MAP-020 |
| **Related scenarios** | SCN-MAP-001, SCN-MAP-015 |
| **Open decisions** | OQ-MAP-002, OQ-MAP-003 |
| **Risks** | RISK-MAP-002, RISK-MAP-013 |

```mermaid
stateDiagram-v2
    [*] --> Initialising
    Initialising --> Ready: Context loaded
    Ready --> PendingArea: Map moved beyond threshold
    PendingArea --> Refreshing: Search this area
    Ready --> Refreshing: Filter or search change
    Refreshing --> Ready: Success
    Refreshing --> Error: Failure
    Error --> Refreshing: Retry
```

**Downstream:** Discovery query uses context snapshot.

---

## SM-MAP-003 — Search Query Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Track text search from entry to results |
| **States** | Empty, Composing, Parsing, Executing, Results, NoResults, Failed |
| **Related requirements** | FR-MAP-012–FR-MAP-016 |
| **Related scenarios** | SCN-MAP-006–SCN-MAP-010, SCN-MAP-026 |
| **Open decisions** | OQ-MAP-009, OQ-MAP-010 |
| **Risks** | RISK-MAP-009 |

| Blocked | Reason |
|---------|--------|
| Executing → Results with private data | Privacy rules |

**Privacy:** Queries not shown to providers.

---

## SM-MAP-004 — Filter State Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Active filter set on discovery |
| **States** | Default, Modified, Conflicting, Applied |
| **Related requirements** | FR-MAP-017–FR-MAP-021 |
| **Related scenarios** | SCN-MAP-005, SCN-MAP-024 |
| **Open decisions** | OQ-MAP-013 |
| **Risks** | RISK-MAP-010 |

| Transition | Effect |
|------------|--------|
| Default → Modified | User toggles filter |
| Modified → Applied | Discovery refresh |
| Conflicting → Modified | User resolves conflict |

---

## SM-MAP-005 — Map Movement and Pending-Area Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Decouple map canvas movement from result refresh |
| **States** | Synchronised, PendingArea, Confirming |
| **Related requirements** | FR-MAP-020 |
| **Related scenarios** | SCN-MAP-015 |
| **Open decisions** | — |
| **Risks** | RISK-MAP-013, RISK-MAP-014 |

```mermaid
stateDiagram-v2
    [*] --> Synchronised
    Synchronised --> PendingArea: Pan/zoom past threshold
    PendingArea --> Confirming: User taps Search this area
    Confirming --> Synchronised: Results updated
    PendingArea --> Synchronised: User changes city or resets
```

---

## SM-MAP-006 — Selected Result Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Pin/list selection and preview |
| **States** | None, PinSelected, PreviewOpen, NavigatingToDetail |
| **Related requirements** | FR-MAP-013, FR-MAP-014 |
| **Related scenarios** | SCN-MAP-016, SCN-MAP-017 |
| **Open decisions** | — |
| **Risks** | — |

| Transition | Downstream |
|------------|------------|
| PreviewOpen → NavigatingToDetail | Provider page load |
| NavigatingToDetail | Booking entry possible |

---

## SM-MAP-007 — Favourite Relationship Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Customer saved provider/branch |
| **States** | NotFavourited, Favourited, Removed |
| **Related requirements** | FR-MAP-026 (in catalog) |
| **Related scenarios** | SCN-MAP-027, SCN-MAP-028 |
| **Open decisions** | OQ-MAP-014, OQ-MAP-015 |
| **Risks** | — |

| Rule | Detail |
|------|--------|
| Login required | `DECIDED` |
| Public discovery without favourite filter | Unauthenticated OK |

---

## SM-MAP-008 — Future Saved-Search / Notify-Me Lifecycle

| Attribute | Value |
|-----------|-------|
| **Purpose** | Document future alert subscription states |
| **States** | NotSubscribed, PendingConsent, Active, Triggered, Expired, Cancelled |
| **Related requirements** | FR-MAP-025 |
| **Related scenarios** | SCN-MAP-030 |
| **Open decisions** | OQ-MAP-016 |
| **Risks** | RISK-MAP-017 |

**Status:** `FUTURE_PHASE` — not implemented V1.

```mermaid
stateDiagram-v2
    [*] --> NotSubscribed
    NotSubscribed --> PendingConsent: User opts in - FUTURE
    PendingConsent --> Active: Consent granted
    Active --> Triggered: Supply appears
    Triggered --> Active: Re-arm - ASSUMPTION
    Active --> Cancelled: User cancels
    Active --> Expired: TTL
```

---

## State Machine Index

| ID | Name | States |
|----|------|--------|
| SM-MAP-001 | Public Location Visibility | 5 |
| SM-MAP-002 | Map Discovery Context | 5 |
| SM-MAP-003 | Search Query | 7 |
| SM-MAP-004 | Filter State | 4 |
| SM-MAP-005 | Pending Area | 3 |
| SM-MAP-006 | Selected Result | 4 |
| SM-MAP-007 | Favourite Relationship | 3 |
| SM-MAP-008 | Notify-Me (future) | 6 |
| **Total** | **8** | **37** |
