# Future Compatibility Boundaries

**Status:** `DECIDED` (document); individual items labelled per status  
**Related ADRs:** [ADR-018](../00-governance/decision-register.md#adr-018--no-home-service-in-v1), [ADR-019](../00-governance/decision-register.md#adr-019--no-microservices-in-v1), [ADR-025](../00-governance/decision-register.md#adr-025--android-out-of-scope-with-api-first-compatibility)  
**Related:** [Backend Architecture Baseline](../01-technical-foundation/backend-architecture-baseline.md) | [External Provider Adapter Policy](../05-integration-boundaries/external-provider-adapter-policy.md)

This document defines what must remain flexible now without building premature infrastructure for future capabilities.

---

## Android Future Compatibility

| Attribute | Value |
|-----------|-------|
| **Status** | `FUTURE_PHASE` (client); API compatibility `DECIDED` |
| **Keep flexible now** | OpenAPI contract is platform-neutral; no iOS-only API assumptions; push registration accepts platform identifier |
| **Do not build now** | Android app, Android-specific backend endpoints, shared Kotlin/Swift code |
| **Architectural boundary** | REST JSON API with OpenAPI; adapter pattern for push notifications |
| **Trigger to revisit** | Product decision to enter Android market; validated iOS product-market fit |

---

## Future iPad Possibility

| Attribute | Value |
|-----------|-------|
| **Status** | `OUT_OF_SCOPE` V1; `FUTURE_PHASE` |
| **Keep flexible now** | SwiftUI layouts that can adapt to larger screens without iPad-specific investment |
| **Do not build now** | iPad-optimised layouts, split views, iPad App Store listing |
| **Architectural boundary** | No backend changes required for iPad |
| **Trigger to revisit** | Product analytics show iPad usage demand; provider workflow benefits from larger screen |

---

## Future Home Service Support

| Attribute | Value |
|-----------|-------|
| **Status** | `OUT_OF_SCOPE` V1; `FUTURE_PHASE` |
| **Keep flexible now** | Location model supports location types (fixed branch vs service-area); private addresses never public; branches module extensible |
| **Do not build now** | Home address booking flow, provider travel routing, geofencing, service-area logistics |
| **Architectural boundary** | map-and-location module adapter; separate location visibility rules per location type |
| **Trigger to revisit** | Product decision to launch home service; legal review of address privacy |

---

## Future Direct Online Payment

| Attribute | Value |
|-----------|-------|
| **Status** | `FUTURE_PHASE` |
| **Keep flexible now** | Payment adapter abstraction; payments module separate from bookings; ledger-based credit |
| **Do not build now** | Native in-app payment SDK integration, Apple Pay, direct card capture in iOS |
| **Architectural boundary** | Payment provider adapter ([external-provider-adapter-policy.md](../05-integration-boundaries/external-provider-adapter-policy.md)) |
| **Trigger to revisit** | Legal approval; payment provider availability for native in-app; product decision |

---

## Future Deposit and Refund Flows

| Attribute | Value |
|-----------|-------|
| **Status** | `FUTURE_PHASE` |
| **Keep flexible now** | Immutable ledger supports compensating entries; booking payment state machine extensible |
| **Do not build now** | Deposit capture at booking time, automated refund to original payment method |
| **Architectural boundary** | payments and finance modules; idempotent mutation pattern |
| **Trigger to revisit** | Product policy on deposits; legal review of refund rules ([OQ-TECH-010](../00-governance/open-questions.md#oq-tech-010--booking-credit-expiry-and-refund-policy)) |

---

## Future Installment Provider Integration

| Attribute | Value |
|-----------|-------|
| **Status** | `FUTURE_PHASE` |
| **Keep flexible now** | External financial-provider integration model documented; finance module separate from booking credit |
| **Do not build now** | Installment plans, installment provider SDK, installment ledger |
| **Architectural boundary** | Future installment provider adapter category |
| **Trigger to revisit** | Product decision; licensed installment provider available in Iran |

---

## Future Advanced Search Engine

| Attribute | Value |
|-----------|-------|
| **Status** | `FUTURE_PHASE` |
| **Keep flexible now** | discovery module encapsulates search; PostgreSQL FTS/trigram sufficient for V1 |
| **Do not build now** | Elasticsearch/OpenSearch cluster, semantic search, AI search indexing |
| **Architectural boundary** | discovery module search interface; index rebuild as Worker job |
| **Trigger to revisit** | Search relevance insufficient at scale; query latency unacceptable ([RISK-TECH-010](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-010--poor-search-quality)) |

---

## Future Routing and Navigation

| Attribute | Value |
|-----------|-------|
| **Status** | `OUT_OF_SCOPE` V1; `FUTURE_PHASE` |
| **Keep flexible now** | Map provider adapter does not assume routing capability; map pins are points not routes |
| **Do not build now** | Turn-by-turn navigation, ETA, route display, geofencing |
| **Architectural boundary** | Map provider adapter interface without routing methods in V1 |
| **Trigger to revisit** | Product decision to add navigation to provider locations |

---

## Future Public Provider Web Profiles

| Attribute | Value |
|-----------|-------|
| **Status** | `FUTURE_PHASE` |
| **Keep flexible now** | Public provider data available via API; discovery endpoints platform-neutral |
| **Do not build now** | Public web profile pages, SEO-optimised provider URLs, web booking |
| **Architectural boundary** | Public API endpoints serve any HTTP client |
| **Trigger to revisit** | Marketing/SEO strategy requires web presence for providers |

---

## Future Multi-Language Support

| Attribute | Value |
|-----------|-------|
| **Status** | `FUTURE_PHASE` |
| **Keep flexible now** | Error codes machine-readable; user messages localised client-side; avoid hard-coded Persian in API responses for user display |
| **Do not build now** | Multi-language CMS, translated service catalogue management, RTL web console |
| **Architectural boundary** | Content storage supports locale field when needed |
| **Trigger to revisit** | Product expansion beyond Persian-speaking market |

---

## Future Multi-Currency Support

| Attribute | Value |
|-----------|-------|
| **Status** | `FUTURE_PHASE` |
| **Keep flexible now** | Currency stored explicitly on price and ledger entries (not assumed single currency in schema design) |
| **Do not build now** | Currency conversion, multi-currency display, cross-border payment |
| **Architectural boundary** | finance and payments modules record currency on each entry |
| **Trigger to revisit** | Market expansion; [OQ-TECH-024](../00-governance/open-questions.md#oq-tech-024--initial-currency-rules) resolved for V1 |

---

## Future Multi-City and Multi-Region Deployment

| Attribute | Value |
|-----------|-------|
| **Status** | `FUTURE_PHASE` |
| **Keep flexible now** | Branch locations are geospatially indexed; no single-city hardcoding in domain logic |
| **Do not build now** | Multi-region database replication, CDN per region, city-specific deployments |
| **Architectural boundary** | Single PostgreSQL instance for V1; region is data, not infrastructure |
| **Trigger to revisit** | Scale requires geographic distribution; regulatory data residency requirements |

---

## Future Separated Services if Scale Justifies

| Attribute | Value |
|-----------|-------|
| **Status** | `FUTURE_PHASE` |
| **Keep flexible now** | Strict module boundaries; no cross-module DB writes; domain events for cross-module effects |
| **Do not build now** | Microservices, inter-service HTTP/gRPC, distributed transactions |
| **Architectural boundary** | Modular monolith with module ownership ([ADR-019](../00-governance/decision-register.md#adr-019--no-microservices-in-v1)) |
| **Trigger to revisit** | Specific module becomes independent scaling bottleneck; team size supports service ownership |

---

## Summary Principle

Build for validated V1 needs. Preserve extension points at adapter and module boundaries. Do not invest infrastructure for capabilities without product decision and trigger conditions met.
