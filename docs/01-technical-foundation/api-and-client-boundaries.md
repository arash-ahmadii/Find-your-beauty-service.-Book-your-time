# API and Client Boundaries

**Status:** `DECIDED`  
**Related ADRs:** [ADR-009](../00-governance/decision-register.md#adr-009--versioned-rest-api-with-openapi-contract-discipline), [ADR-013](../00-governance/decision-register.md#adr-013--public-browse-before-login), [ADR-014](../00-governance/decision-register.md#adr-014--otp-first-authentication-with-optional-linked-identities), [ADR-025](../00-governance/decision-register.md#adr-025--android-out-of-scope-with-api-first-compatibility)  
**Related:** [Backend Architecture Baseline](backend-architecture-baseline.md) | [External Provider Adapter Policy](../05-integration-boundaries/external-provider-adapter-policy.md)

## API Style

| Attribute | Value |
|-----------|-------|
| Protocol | HTTPS |
| Style | REST with JSON request and response bodies |
| Versioning | URL path prefix (e.g., `/v1/`) — exact format at implementation |
| Contract | OpenAPI specification generated and published |
| GraphQL | `OUT_OF_SCOPE` V1 |

## OpenAPI Contract Discipline

1. OpenAPI spec is the authoritative contract between backend and all clients
2. Spec changes require review when affecting mobile clients
3. Breaking changes require new API version
4. Spec published for Customer App, Provider App, and Operations Console teams
5. Generated client stubs may be used but must not embed business logic

## Client Types

| Client | Repository | Auth Required | Primary Use |
|--------|-----------|---------------|-------------|
| Customer iPhone App | Separate private repo | Partial (public browse allowed) | Discovery, booking, account |
| Provider iPhone App | Separate private repo | Yes | Business management, bookings |
| Next.js Operations Console | Separate deployment | Yes (staff) | Provider approval, support, admin |
| Future Web Checkout | `FUTURE_PHASE` | Context-dependent | Booking credit top-up |
| Public Website | Separate concern | No (marketing) | Company information only |

## Authentication Boundary

| Rule | Detail |
|------|--------|
| Primary identity | Mobile number + OTP ([ADR-014](../00-governance/decision-register.md#adr-014--otp-first-authentication-with-optional-linked-identities)) |
| Token format | `OPEN_DECISION` — [OQ-TECH-025](../00-governance/open-questions.md#oq-tech-025--session-and-token-format) |
| Session properties | Secure, revocable, device-aware |
| Public endpoints | No authentication; rate limited |
| Authenticated endpoints | Valid session required; 401 on missing/invalid |
| Staff endpoints | Separate staff auth model — [OQ-TECH-026](../00-governance/open-questions.md#oq-tech-026--operations-console-authentication-model) |

Clients must not:

- Store credentials in plaintext
- Implement OTP generation or validation locally
- Bypass server authorization by caching stale permission state indefinitely

## Authorization Boundary

| Rule | Detail |
|------|--------|
| Enforcement location | Server-side only, in Core Backend API |
| Role model | roles-and-permissions module |
| Customer access | Own data and public marketplace data only |
| Provider access | Own organisation/branch/professional data only |
| Staff access | Least-privilege per role |
| Resource ownership | Every mutation validates actor owns or administers target resource |

Authorization failures return 403, not 404, only where enumeration risk is accepted by security review.

## Pagination Direction

| Attribute | Value |
|-----------|-------|
| Style | Cursor-based pagination preferred for large lists |
| Offset pagination | Acceptable for small, stable admin lists |
| Default page size | Defined at implementation; client may request within max |
| Response envelope | Items array + pagination metadata (next cursor, hasMore) |

## Filtering and Sorting Direction

| Attribute | Value |
|-----------|-------|
| Discovery filters | Structured query parameters; validated server-side |
| Spatial filters | Map bounds, radius, distance — via map-and-location module |
| Text search | PostgreSQL FTS/trigram — query parameter with sanitisation |
| Sort options | Explicit allowlist per endpoint; no arbitrary sort fields |

## Error Response Discipline

All error responses follow a consistent JSON structure:

| Field | Purpose |
|-------|---------|
| `code` | Machine-readable error code (stable across versions) |
| `message` | Human-readable message (Persian for user-facing via client localisation) |
| `details` | Optional structured validation errors |
| `requestId` | Correlation ID for support and logging |

HTTP status codes used semantically:

- 400 — validation failure
- 401 — unauthenticated
- 403 — unauthorized
- 404 — resource not found
- 409 — conflict (e.g., slot no longer available)
- 422 — business rule violation
- 429 — rate limited
- 500 — internal error (no sensitive detail exposed)

## Idempotency Key Requirement

Required for high-risk mutations:

| Operation Category | Idempotency |
|-------------------|-------------|
| Booking creation | Required |
| Booking cancellation | Required |
| Payment initiation | Required |
| Booking credit top-up | Required |
| Booking credit spend | Required |
| Provider approval actions | Required |
| Refund initiation | Required |

Clients send idempotency key in request header. Server stores outcome keyed by idempotency key for defined TTL. Duplicate requests return original outcome.

## Rate Limiting Principle

| Surface | Direction |
|---------|-----------|
| Public discovery endpoints | Rate limited by IP and/or device fingerprint |
| OTP endpoints | Strict rate limiting to prevent abuse |
| Authenticated endpoints | Rate limited per account |
| Staff endpoints | Rate limited per staff account |

Exact limits defined at implementation. Redis-backed rate limiting expected.

## Webhooks and Third-Party Callback Boundary

| Rule | Detail |
|------|--------|
| Payment callbacks | Received by API or dedicated callback handler; verified via adapter |
| Webhook endpoints | Not exposed to mobile clients |
| Signature verification | Required for all third-party callbacks |
| Idempotency | Callback handlers must be idempotent |

## API Compatibility Policy

| Change Type | Policy |
|-------------|--------|
| Additive (new optional field) | Allowed in current version |
| Additive (new endpoint) | Allowed in current version |
| Remove field or endpoint | Requires new version |
| Change field semantics | Requires new version |
| Change authentication | Requires new version and client coordination |

Mobile apps must tolerate unknown fields in responses (forward compatibility).

## Deprecation Policy

1. Deprecated endpoints documented in OpenAPI with `deprecated: true`
2. Minimum deprecation period before removal: defined at implementation (recommendation: one mobile release cycle)
3. Deprecation communicated to client teams before enforcement
4. Sunset date recorded in ADR or changelog

## Public vs Authenticated Endpoints

| Access Level | Examples (conceptual, not paths) |
|--------------|----------------------------------|
| Public | Provider discovery, public provider profiles, service catalogue browse, map pins |
| Authenticated customer | Booking, favourites, reviews, consultation upload, complaints, account |
| Authenticated provider | Availability, booking management, verification submission, profile |
| Authenticated staff | Provider approval, support cases, audit queries, platform config |

Classification documented per endpoint in OpenAPI `security` definitions at implementation.

## Preventing Client-Specific Business Logic Duplication

| Rule | Detail |
|------|--------|
| Business rules live in backend | Booking eligibility, credit rules, approval state — server only |
| Clients handle presentation | Formatting, localisation, UI state |
| Clients must not compute | Availability truth, pricing finality, credit balance (may display server value) |
| Validation | Client-side validation for UX; server validation is authoritative |
| Shared logic | If duplicated across Customer and Provider apps, consider future shared Swift package — not in V1 |

## Android and Future Client Compatibility

API design must not assume iOS-only clients ([ADR-025](../00-governance/decision-register.md#adr-025--android-out-of-scope-with-api-first-compatibility)):

- No Apple-specific headers required for core functionality
- OpenAPI contract is platform-neutral
- Push notification device registration accepts platform identifier

## Related Risks

- [RISK-TECH-015](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-015--app-and-backend-contract-drift) — Contract drift
- [RISK-TECH-014](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-014--weak-authorization-boundaries) — Authorization weaknesses
