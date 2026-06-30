# External Provider Adapter and Integration Boundary Model

**Status:** `DECIDED`; provider selection `OPEN_DECISION`

## Adapter Architecture

```mermaid
flowchart LR
    DOM[Core Domain Modules]
    ADP[MOD-ENG-017 Adapters]
    SMS[SMS]
    PUSH[Push]
    EMAIL[Email]
    PAY[Payment]
    STO[Storage]
    DOM --> ADP
    ADP --> SMS
    ADP --> PUSH
    ADP --> EMAIL
    ADP --> PAY
    ADP --> STO
```

## Core Domain Versus Adapter Responsibility

| Concern | Core domain | Adapter |
|---------|-------------|---------|
| Payment obligation state | Yes | No |
| Provider message delivery | Orchestrates | Executes |
| Storage permission | Yes | Stores bytes |
| Provider SDK types | No | Internal only |

## Prohibited Integration Patterns

1. Stripe/PayPal types in public API
2. Domain entity depending on SMS provider enum
3. Adapter writing Booking rows

