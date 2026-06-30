# API Contract Conventions, Versioning and Error Model

**Status:** `DECIDED`  
**Related:** [Domain 17](../17-product-information-architecture-ux-flows-and-cross-app-design-foundation/)

## REST and Versioning

- Marketplace APIs follow **REST** conventions — `DECIDED`
- Version-one namespace: **`/v1/...`** — `DECIDED`
- **OpenAPI** is the shared contract source for Core Backend and all clients — `DECIDED`
- This domain defines conventions only; **no executable OpenAPI files** — `OUT_OF_SCOPE`

## Resource Versus Command Principles

| Pattern | Use when |
|---------|----------|
| Resource-oriented `GET` | Queries with stable read models |
| Command-style `POST` | State transitions, idempotent commands |
| `PATCH` | Limited mutable profile/preference updates |

API must not expose internal database structure — `DECIDED`.

## Logical Standard Error Contract

Every error response must include at minimum:

| Field | Purpose |
|-------|---------|
| `error_code` | Stable machine-readable code (catalog — OQ-ENG-004) |
| `message` | Human-readable safe message |
| `correlation_id` | Request trace reference |
| `fields` | Field-level validation details where safe |
| `retryable` | Boolean direction for client retry |
| `stale_or_conflict` | Direction when slot/context invalid |
| `support_reference` | Optional safe reference for support |

## HTTP Semantic Direction Table

| Situation | HTTP direction |
|-----------|----------------|
| Validation failure | 400 |
| Unauthenticated | 401 |
| Forbidden / scope denied | 403 |
| Not found (no leak) | 404 |
| Conflict / stale slot | 409 |
| Idempotency replay | 200 with original outcome |
| Rate limited | 429 |
| Unavailable / retryable | 503 |

## Client Recovery Matrix

| Error class | Client action |
|-------------|---------------|
| Validation | Fix input |
| Stale/conflict | Revalidate availability; refresh context |
| Forbidden | Do not retry; refresh permissions |
| Retryable | Retry with same idempotency key |
| Unavailable | Degraded UI; no false success |

## Prohibited API Contract Patterns

1. Internal DB column names in JSON
2. Trusting client visibility as authorisation
3. Floating-point money fields
4. Sensitive evidence in public discovery responses
5. Provider-specific error payloads to clients

## Related Requirements

- [FR-ENG-007](functional-requirements-catalog.md) through [FR-ENG-009](functional-requirements-catalog.md)
