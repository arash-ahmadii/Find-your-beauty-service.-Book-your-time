# Implementation Dependency Graph and Build Sequence

**Status:** `DECIDED`

## Dependency Graph

```mermaid
flowchart LR
    A[Phase A Foundation] --> B[Phase B Identity Provider]
    B --> C[Phase C Services Discovery]
    C --> D[Phase D Booking Core]
    D --> E[Phase E Consultation CX]
    D --> F[Phase F Provider Ops]
    E --> G[Phase G Trust Ops]
    F --> G
    G --> H[Phase H Client Integration]
```

## Phase Summary

| Phase | ID | Modules | Exit criteria |
|-------|-----|---------|---------------|
| Foundation | PH-ENG-A | Error model, auth boundary, audit baseline | Common contracts testable |
| Identity Provider | PH-ENG-B | MOD-001–004, 003 | Provider setup API |
| Services Discovery | PH-ENG-C | MOD-005–007 | Discovery API without booking |
| Booking Core | PH-ENG-D | MOD-008, 016 | Atomic confirm + outbox |
| Consultation CX | PH-ENG-E | MOD-009, 011, 012 | End-to-end consultation |
| Provider Ops | PH-ENG-F | MOD-006, 008 | Today/Calendar APIs |
| Trust Ops | PH-ENG-G | MOD-013–015, 014 | Case + media + audit |
| Client Integration | PH-ENG-H | All clients | Contract tests pass |

## Critical Path

Phase A → B → C → D is blocking for marketplace MVP booking.

## Prohibited Out-of-Order Examples

1. Booking module before scheduling foundations
2. Public discovery before publication rules
3. Worker consumers before outbox schema
4. Payment capture before booking snapshots

