# External Provider Adapter Policy

**Status:** `DECIDED` (adapter model); provider selections `OPEN_DECISION` unless noted  
**Related ADRs:** [ADR-008](../00-governance/decision-register.md#adr-008--s3-compatible-object-storage-for-media), [ADR-012](../00-governance/decision-register.md#adr-012--map-provider-adapter-boundary), [ADR-014](../00-governance/decision-register.md#adr-014--otp-first-authentication-with-optional-linked-identities), [ADR-016](../00-governance/decision-register.md#adr-016--v1-payment-scope-pay-at-venue-and-booking-credit)  
**Related:** [System Context](../01-technical-foundation/system-context.md) | [Open Questions](../00-governance/open-questions.md)

## Adapter Model Principles

| Principle | Detail |
|-----------|--------|
| Boundary ID | `BOUNDARY-001` — all external services accessed through adapters |
| Domain isolation | Core domain logic must not import provider SDKs or call provider APIs directly |
| Interface first | Adapter interface defined before provider selection where possible |
| Swappability | Provider change requires adapter implementation change only, not domain rewrite |
| Configuration | Provider credentials via environment variables; never in code |
| Testing | Adapters mockable for unit and integration tests |
| Failure handling | Adapter defines retry, timeout, and fallback semantics |

## What Must Not Leak Into Core Domain Logic

- Provider-specific error codes or response shapes
- Provider SDK types in domain entities or DTOs
- Provider-specific identifiers as primary domain keys
- Provider pricing, rate limits, or quota details in business rules
- Hard-coded provider endpoints or API versions

---

## Adapter Categories

### Maps

| Attribute | Value |
|-----------|-------|
| **Provider selection** | `OPEN_DECISION` — [OQ-TECH-004](../00-governance/open-questions.md#oq-tech-004--map-provider-selection) |
| **Platform needs** | Map tile/display SDK for Customer App; geocoding if required; no routing in V1 |
| **Must be abstracted** | SDK initialization, coordinate conversion helpers, map styling hooks |
| **Backend adapter** | Spatial queries remain in PostGIS; map provider adapter primarily client-side with optional backend geocoding |
| **Must not leak** | Provider map style IDs, API keys in client beyond configured SDK, provider-specific tile URLs in API responses |
| **Fallback and migration** | Adapter interface allows provider swap; pin data from backend is provider-agnostic |
| **Data privacy** | Only public fixed bookable locations exposed; private addresses never sent to map provider as public pins |
| **Operational risks** | Provider unavailable in Iran; licensing cost; SDK breaking changes — [RISK-TECH-007](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-007--map-provider-dependency) |

### SMS

| Attribute | Value |
|-----------|-------|
| **Provider selection** | `OPEN_DECISION` — [OQ-TECH-005](../00-governance/open-questions.md#oq-tech-005--sms-and-otp-delivery-provider) |
| **Platform needs** | OTP delivery, transactional SMS, delivery status callback |
| **Must be abstracted** | Send message, delivery status, template parameters, sender ID |
| **Must not leak** | Provider message format, provider account IDs, raw phone number formatting rules beyond E.164 normalisation |
| **Fallback and migration** | Secondary provider adapter as `FUTURE_PHASE`; primary failure triggers retry then alert |
| **Data privacy** | Phone numbers are PII; not logged in plaintext |
| **Operational risks** | Delivery failure blocks authentication — [RISK-TECH-008](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-008--sms-delivery-failures) |

### Email

| Attribute | Value |
|-----------|-------|
| **Provider selection** | `OPEN_DECISION` — [OQ-TECH-006](../00-governance/open-questions.md#oq-tech-006--transactional-email-provider) |
| **Platform needs** | Transactional email, template rendering, bounce handling |
| **Must be abstracted** | Send email, template ID or body, recipient, attachments |
| **Must not leak** | Provider template engine syntax in domain code |
| **Fallback and migration** | Retry via Worker; dead-letter on persistent failure |
| **Data privacy** | Email addresses are PII; minimal content in logs |
| **Operational risks** | Deliverability in Iran; lower priority than SMS for V1 |

### Payment

| Attribute | Value |
|-----------|-------|
| **Provider selection** | `OPEN_DECISION` — [OQ-TECH-007](../00-governance/open-questions.md#oq-tech-007--web-payment-gateway-for-booking-credit) |
| **Platform needs** | Web checkout initiation, payment callback verification, refund initiation (when policy defined) |
| **Must be abstracted** | Initiate payment, verify callback signature, query payment status, initiate refund |
| **Must not leak** | Provider-specific payment state enums in domain; gateway response objects in booking module |
| **Fallback and migration** | Payment provider change requires ledger migration plan; no orphaned payment records |
| **Data privacy** | No card numbers stored on platform for V1 web checkout (provider-hosted) |
| **Operational risks** | Legal classification uncertainty — [RISK-TECH-004](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-004--payment-and-credit-legal-uncertainty), ledger inconsistency — [RISK-TECH-018](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-018--financial-ledger-inconsistency) |

### Storage

| Attribute | Value |
|-----------|-------|
| **Provider selection** | `OPEN_DECISION` — [OQ-TECH-013](../00-governance/open-questions.md#oq-tech-013--s3-compatible-object-storage-provider) |
| **Pattern** | `DECIDED` — S3-compatible object storage |
| **Platform needs** | Upload, download, delete, signed URL generation, metadata HEAD |
| **Must be abstracted** | Bucket operations, key naming, signed URL TTL, multipart upload |
| **Must not leak** | Bucket names or keys in domain entities beyond opaque storage reference ID |
| **Fallback and migration** | Storage reference ID indirection allows bucket migration; media module owns key strategy |
| **Data privacy** | Sensitive media via signed URL only; separate buckets or prefixes for verification vs portfolio vs consultation |
| **Operational risks** | Accidental public bucket policy — [RISK-TECH-017](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-017--accidental-public-media-access) |

### Push Notifications

| Attribute | Value |
|-----------|-------|
| **Provider selection** | `OPEN_DECISION` — Apple Push Notification service is `ASSUMPTION` for iOS; provider abstraction still required |
| **Platform needs** | Device token registration, push send, delivery failure handling |
| **Must be abstracted** | Send push, platform identifier (iOS now; Android later), payload structure |
| **Must not leak** | APNs-specific payload keys in domain notification templates |
| **Fallback and migration** | Android adapter added in future without domain change |
| **Data privacy** | Push payload must not contain sensitive consultation or financial data |
| **Operational risks** | Delivery failure — [RISK-TECH-009](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-009--notification-delivery-failures) |

### Analytics

| Attribute | Value |
|-----------|-------|
| **Provider selection** | `OPEN_DECISION` |
| **Platform needs** | Event tracking, funnel analysis, product metrics |
| **Must be abstracted** | Event name, properties, user/session identifier |
| **Must not leak** | Analytics SDK calls in domain services; analytics in Worker critical path |
| **Fallback and migration** | Provider swap via adapter; event schema owned by product |
| **Data privacy** | No PII in analytics events without consent; consultation data never in analytics |
| **Operational risks** | Low for V1; defer detailed selection |

### Crash Reporting

| Attribute | Value |
|-----------|-------|
| **Provider selection** | `OPEN_DECISION` — [OQ-TECH-018](../00-governance/open-questions.md#oq-tech-018--mobile-crash-reporting) |
| **Platform needs** | iOS crash capture, symbolicated stack traces, release tracking |
| **Must be abstracted** | Client-side SDK only; no backend adapter required for V1 |
| **Must not leak** | Backend domain code unaffected |
| **Fallback and migration** | SDK swap in iOS repos |
| **Data privacy** | Crash reports may contain user context; review provider data handling |
| **Operational risks** | Iran accessibility of crash reporting service |

### Identity Providers

| Attribute | Value |
|-----------|-------|
| **Provider selection** | Sign in with Apple: `DECIDED` as optional linked identity; Google: `FUTURE_PHASE` |
| **Platform needs** | OAuth/token exchange for Apple; email verification for linked email |
| **Must be abstracted** | Link identity, unlink identity, verify token from provider |
| **Must not leak** | Apple/Google token formats in domain entities |
| **Fallback and migration** | Primary identity remains mobile OTP; linked identities are supplementary |
| **Data privacy** | Provider tokens stored securely; not logged |
| **Operational risks** | Apple identity linking failure is non-blocking for OTP users |

### Future Installment Providers

| Attribute | Value |
|-----------|-------|
| **Provider selection** | `FUTURE_PHASE` |
| **Platform needs** | Installment plan creation, status query, settlement callback |
| **Must be abstracted** | Full adapter interface deferred until product decision |
| **Must not leak** | Installment logic in booking credit ledger |
| **Fallback and migration** | Separate from payment adapter; finance module owns relationship |
| **Data privacy** | Financial data subject to finance data visibility boundary |
| **Operational risks** | Regulatory review required before any implementation |

---

## Adapter Implementation Rules

1. **One adapter interface per category** — defined in infrastructure layer
2. **Dependency injection** — NestJS provider binding selects implementation at runtime
3. **No adapter in entity layer** — adapters called from application services or infrastructure services only
4. **Provider errors mapped** — to domain-agnostic error types before reaching API layer
5. **Circuit breaker** — `ASSUMPTION` for SMS and payment adapters at implementation
6. **Adapter versioning** — adapter interface versioned if breaking change needed

## Adapter Selection Process

Before selecting a provider:

1. Document evaluation in open-question resolution
2. Confirm Iran availability and legal review where applicable
3. Update open-question status to resolved
4. Create ADR if selection affects architecture
5. Implement adapter without domain module changes

## Related Documents

- [Future Compatibility Boundaries](../02-architecture-decisions/future-compatibility-boundaries.md)
- [Security and Privacy Baseline](../03-data-security-and-privacy/security-and-privacy-baseline.md)
- [Technical Risk Register](../06-technical-risks-and-readiness/technical-risk-register.md)
