# Map Interaction and Results Synchronisation Model

**Status:** `DECIDED`  
**Related:** [map-first-discovery-model.md](map-first-discovery-model.md) | [public-location-and-map-pin-policy.md](public-location-and-map-pin-policy.md)

## Initial Map State

| Condition | Initial centre | Initial results |
|-----------|----------------|-----------------|
| First open, permission granted | User location | Published pins in viewport |
| First open, permission denied | Default or last city | Pins in city viewport |
| Return to Map tab | Restore last map context — `ASSUMPTION` | Refresh if stale — see stale handling |

## Location Permission State

See [SM-MAP-002](discovery-state-atlas.md#sm-map-002--map-discovery-context-lifecycle).

| Permission | UX |
|------------|-----|
| Granted | Centre on user; distance available |
| Denied | City selector; no blocking modal before browse |
| Restricted | Same as denied |

## User Map Movement

Pan and zoom update **map canvas only**. Results do **not** auto-reload on continuous movement.

## Pending-Area State

When viewport changes beyond threshold since last confirmed search:

| Element | State |
|---------|-------|
| Results | Still show previous discovery context |
| UI indicator | Pending new area — `ASSUMPTION` |
| Action | "Search this area" (or equivalent Persian label) visible |

## Search This Area Behaviour

| Step | Effect |
|------|--------|
| User taps action | Discovery context viewport ← current map bounds |
| System | Re-query pins and list for new bounds |
| Ranking | Geographic relevance recalculated |
| Pending state | Cleared |

[FR-MAP-020](functional-requirements-catalog.md#fr-map-020--search-this-area).

## Result Refresh Rules

| Event | Refresh results? |
|-------|------------------|
| Pan/zoom alone | No |
| Search this area | Yes |
| Filter change | Yes |
| Text search submit | Yes |
| City change | Yes |
| Return from provider page | No automatic — `ASSUMPTION` |

## Map Viewport Input

Viewport bounds are structured discovery input to PostGIS map-bound queries ([ADR-020](../00-governance/decision-register.md#adr-020--postgresql-search-stack-for-v1-no-external-search-engine)).

## List / Bottom-Sheet Synchronisation

| Action | Map | List |
|--------|-----|------|
| Select list row | Centre/highlight pin | Row selected |
| Select pin | Highlight pin | Scroll to row |
| Cluster expand | Zoom in | Update list |

## Selected Pin Behaviour

| Step | Behaviour |
|------|-----------|
| Tap pin | Pin selected state |
| Preview card | Summary per result presentation model |
| Tap preview | Navigate to provider/branch page |
| Deselect | Tap map away or other pin |

## Preview-Card Behaviour

Preview shows: organisation name, branch name, matching services, rating, distance, earliest availability (if known), price where defined.

## Result-Card Selection Behaviour

Same data as preview; full row in bottom sheet for comparison.

## Map Clustering Product Policy

| Density | Behaviour |
|---------|-------------|
| High | Cluster with count |
| Medium | Individual pins |
| Low | Individual pins; usable at low supply |

Thresholds: `OPEN_DECISION` — OQ-MAP-018.

## Map Loading Behaviour

| Phase | Customer experience |
|-------|---------------------|
| Initial load | Skeleton or loading state — not design spec |
| Partial failure | Show cached city map with retry |
| Zero pins | Empty state taxonomy |

## Stale-Result Handling

| Situation | Handling |
|-----------|----------|
| Provider paused while viewing | Remove on next refresh; toast on return — `ASSUMPTION` |
| Availability stale | Label freshness or refresh on booking entry — OQ-MAP-012 |
| Long idle on map | Soft refresh prompt — `ASSUMPTION` |

## Error Handling

| Error | Product response |
|-------|------------------|
| Discovery API failure | Technical failure empty state |
| Map tile failure | Map provider adapter retry — implementation |
| Timeout | Retry action |

## Performance and Rate-Limit Principles

| Principle | Detail |
|-----------|--------|
| No query on every pan frame | `DECIDED` |
| Debounce search input | `ASSUMPTION` |
| Rate limit public discovery | Per technical foundation |
| Low-supply areas cheap to query | `ASSUMPTION` |

## Map State Persistence

| State | Persist |
|-------|---------|
| Last centre/zoom | Session — `ASSUMPTION` |
| Last city | Yes — OQ-MAP-003 |
| Selected pin | Optional session |

## Accessibility and Non-Map Fallback

| Consideration | Direction |
|---------------|-----------|
| List-first discovery for accessibility | Search results list usable without map interaction — `ASSUMPTION` |
| VoiceOver pin labels | Branch name + organisation — implementation |
| Reduced motion | No mandatory map animation |

## Map Interaction State Diagram

```mermaid
stateDiagram-v2
    [*] --> Initialising
    Initialising --> ShowingResults: Load discovery context
    ShowingResults --> PendingArea: User pans outside threshold
    PendingArea --> ShowingResults: Search this area
    ShowingResults --> ShowingResults: Filter or search change
    ShowingResults --> PinSelected: Tap pin
    PinSelected --> ShowingResults: Deselect
    PinSelected --> ProviderPage: Open preview
    ShowingResults --> Loading: Refresh
    Loading --> ShowingResults: Success
    Loading --> ErrorState: Failure
    ErrorState --> Loading: Retry
```

## Map State Table

| State | Results match viewport | User action available |
|-------|------------------------|----------------------|
| Initialising | N/A | Wait |
| ShowingResults | Yes (confirmed) | Pan, filter, search |
| PendingArea | No (stale viewport) | Search this area |
| PinSelected | Yes | Open preview |
| Loading | Previous or skeleton | Wait |
| ErrorState | Previous or empty | Retry |

## Result Synchronisation Sequence

```mermaid
sequenceDiagram
    participant C as Customer
    participant M as Map Canvas
    participant D as Discovery Layer
    participant L as Result Sheet

    C->>M: Pan map
    M->>M: Enter pending area
    C->>D: Search this area
    D->>D: Query by viewport
    D->>L: Update ranked list
    D->>M: Update pins/clusters
    C->>M: Tap pin
    M->>L: Highlight row
    L->>C: Show preview
```

## Error and Recovery Table

| Error | Message class | Recovery |
|-------|---------------|----------|
| Network | Technical failure | Retry |
| No permission + near me query | Location unavailable | Select city |
| Empty viewport | No providers in area | Expand area |
| Rate limited | Too many requests | Wait and retry |

## Related Requirements

- [FR-MAP-020](functional-requirements-catalog.md#fr-map-020--search-this-area)
- [SCN-MAP-015](scenario-and-acceptance-catalog.md#scn-map-015--map-pan-without-auto-refresh)
