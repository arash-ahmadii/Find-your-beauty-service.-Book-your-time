# Open Questions Register

**Status:** `OPEN_DECISION` (register itself is living document)  
**Related:** [Documentation Protocol](documentation-protocol.md) | [Decision Register](decision-register.md)

This register lists genuine unresolved technical and platform decisions. Items marked `BLOCKER` must be resolved before dependent implementation proceeds.

---

## Branding and Identifiers

### OQ-TECH-001 — Consumer brand name

| Field | Value |
|-------|-------|
| **Question** | What is the final consumer-facing brand name? |
| **Why it matters** | Affects App Store listing copy, legal entity references in contracts, and customer communications. Does not block backend architecture. |
| **Affected systems** | Customer App, Provider App, Public Website, Operations Console |
| **Blocking level** | Low |
| **Decision owner** | Product / Leadership |
| **Status** | `OPEN_DECISION` |
| **Information needed** | Brand strategy decision, trademark availability review |

### OQ-TECH-002 — iOS bundle identifiers and app display names

| Field | Value |
|-------|-------|
| **Question** | What bundle IDs and App Store display names will Customer and Provider apps use? |
| **Why it matters** | Required before iOS project creation and App Store Connect setup. |
| **Affected systems** | Customer iPhone App, Provider iPhone App |
| **Blocking level** | Medium (blocks iOS repo initialisation) |
| **Decision owner** | Product / iOS lead |
| **Status** | `OPEN_DECISION` |
| **Information needed** | Final brand name or interim App Store naming policy |

### OQ-TECH-003 — API and environment domain strategy

| Field | Value |
|-------|-------|
| **Question** | What domain names will serve API, staging, operations console, and public website? |
| **Why it matters** | Required for TLS certificates, CORS policy, deep links, and web checkout flows. |
| **Affected systems** | Core Backend API, Operations Console, Public Website, Future Web Checkout |
| **Blocking level** | Medium (blocks production deployment) |
| **Decision owner** | Infrastructure / Product |
| **Status** | `OPEN_DECISION` |
| **Information needed** | Domain registration, DNS provider, certificate management approach |

---

## Map Provider

### OQ-TECH-004 — Map provider selection

| Field | Value |
|-------|-------|
| **Question** | Which map provider will power Customer App map surfaces and backend geospatial queries? |
| **Why it matters** | Map is a core product surface. Provider choice affects licensing, Iran availability, SDK integration, and cost. |
| **Affected systems** | Customer iPhone App, map-and-location module, discovery module |
| **Blocking level** | High (blocks Customer App map implementation) |
| **Decision owner** | Product / iOS lead / Backend lead |
| **Status** | `OPEN_DECISION` |
| **Information needed** | Provider availability in Iran, licensing terms, SDK capabilities for iOS 18+, cost model, adapter feasibility evaluation |

---

## SMS Provider

### OQ-TECH-005 — SMS and OTP delivery provider

| Field | Value |
|-------|-------|
| **Question** | Which SMS provider will deliver OTP and transactional SMS in Iran? |
| **Why it matters** | OTP-first authentication depends on reliable SMS delivery. Primary identity flow is blocked without this. |
| **Affected systems** | identity module, notifications module, Customer App, Provider App |
| **Blocking level** | `BLOCKER` (blocks authentication implementation) |
| **Decision owner** | Backend lead / Operations |
| **Status** | `OPEN_DECISION` |
| **Information needed** | Provider contracts, delivery rates in Iran, failover options, cost per message, adapter API documentation |

---

## Email Provider

### OQ-TECH-006 — Transactional email provider

| Field | Value |
|-------|-------|
| **Question** | Which email provider will send transactional and operational emails? |
| **Why it matters** | Optional linked email identity, provider notifications, and operations alerts require a delivery path. |
| **Affected systems** | notifications module, identity module, operations module |
| **Blocking level** | Medium |
| **Decision owner** | Backend lead |
| **Status** | `OPEN_DECISION` |
| **Information needed** | Provider availability, deliverability in Iran, template support, bounce handling |

---

## Payment Provider

### OQ-TECH-007 — Web payment gateway for booking credit

| Field | Value |
|-------|-------|
| **Question** | Which payment gateway will process booking credit top-up via web checkout flow? |
| **Why it matters** | V1 requires optional booking credit loaded through web payment. Gateway choice affects legal compliance, settlement, and UX. |
| **Affected systems** | payments module, finance module, Future Web Checkout |
| **Blocking level** | `BLOCKER` (blocks booking credit implementation) |
| **Decision owner** | Product / Finance / Legal |
| **Status** | `OPEN_DECISION` |
| **Information needed** | Licensed payment providers in Iran, integration documentation, fee structure, refund capabilities |

### OQ-TECH-008 — Pay-at-venue confirmation model

| Field | Value |
|-------|-------|
| **Question** | How is pay-at-venue booking payment status confirmed and reconciled? |
| **Why it matters** | V1 supports pay at venue; without a confirmation model, booking and finance states may diverge. |
| **Affected systems** | bookings module, payments module, finance module, Provider App |
| **Blocking level** | High |
| **Decision owner** | Product / Finance |
| **Status** | `OPEN_DECISION` |
| **Information needed** | Product workflow definition, provider confirmation UX, dispute handling policy |

---

## Booking Credit Legal and Operational Policy

### OQ-TECH-009 — Booking credit legal classification

| Field | Value |
|-------|-------|
| **Question** | How is booking credit classified under Iranian financial and consumer regulations? |
| **Why it matters** | Misclassification could create legal exposure. Credit must remain non-transferable, non-withdrawable, and non-cashable. |
| **Affected systems** | payments module, finance module, legal documentation |
| **Blocking level** | `BLOCKER` (blocks booking credit launch) |
| **Decision owner** | Legal / Finance / Product |
| **Status** | `OPEN_DECISION` |
| **Information needed** | Legal review, terms of service draft, regulatory guidance |

### OQ-TECH-010 — Booking credit expiry and refund policy

| Field | Value |
|-------|-------|
| **Question** | Does unused booking credit expire? Under what conditions are refunds issued to booking credit vs original payment method? |
| **Why it matters** | Affects ledger design, customer communications, and finance reconciliation. |
| **Affected systems** | payments module, finance module, bookings module |
| **Blocking level** | High |
| **Decision owner** | Product / Finance / Legal |
| **Status** | `OPEN_DECISION` |
| **Information needed** | Consumer policy decision, legal review |

---

## Payment Settlement Model

### OQ-TECH-011 — Provider settlement model

| Field | Value |
|-------|-------|
| **Question** | How and when does the platform settle revenue with providers for bookings paid via booking credit or pay-at-venue? |
| **Why it matters** | Payment, booking, refund, provider settlement, and platform revenue are separate concepts requiring explicit modelling. |
| **Affected systems** | finance module, payments module, organisations module, operations module |
| **Blocking level** | High |
| **Decision owner** | Finance / Product |
| **Status** | `OPEN_DECISION` |
| **Information needed** | Settlement frequency, fee structure, invoicing requirements, tax treatment |

### OQ-TECH-012 — Platform revenue recognition rules

| Field | Value |
|-------|-------|
| **Question** | What commission or fee model applies, and how is platform revenue recorded separately from provider settlement? |
| **Why it matters** | Finance module and audit trail depend on clear revenue recognition rules. |
| **Affected systems** | finance module, bookings module, payments module |
| **Blocking level** | High |
| **Decision owner** | Finance / Product |
| **Status** | `OPEN_DECISION` |
| **Information needed** | Commercial model decision, accounting policy |

---

## Storage Provider

### OQ-TECH-013 — S3-compatible object storage provider

| Field | Value |
|-------|-------|
| **Question** | Which S3-compatible storage provider will host media, documents, and consultation uploads? |
| **Why it matters** | Media must not live in PostgreSQL. Provider choice affects latency, cost, Iran accessibility, and backup strategy. |
| **Affected systems** | media module, provider-verification module, Core Backend API, Worker |
| **Blocking level** | High (blocks media upload implementation) |
| **Decision owner** | Infrastructure / Backend lead |
| **Status** | `OPEN_DECISION` |
| **Information needed** | Provider options with Iran-compatible access, pricing, S3 API compatibility, encryption support |

---

## Production Server and Hosting Topology

### OQ-TECH-014 — Production hosting topology

| Field | Value |
|-------|-------|
| **Question** | What is the production server topology beyond the initial 6 GB / 6 CPU development server? |
| **Why it matters** | Current server is suitable for dev/staging/constrained testing only, not permanent large-scale production. |
| **Affected systems** | All backend infrastructure |
| **Blocking level** | High (blocks public production launch) |
| **Decision owner** | Infrastructure / Leadership |
| **Status** | `OPEN_DECISION` |
| **Information needed** | Capacity planning, budget, HA requirements, geographic placement |

### OQ-TECH-015 — Operations Console hosting location

| Field | Value |
|-------|-------|
| **Question** | Where is the Next.js Operations Console deployed relative to the Core Backend API? |
| **Why it matters** | Affects network boundaries, authentication, and deployment pipeline. |
| **Affected systems** | Operations Console, Core Backend API |
| **Blocking level** | Medium |
| **Decision owner** | Infrastructure |
| **Status** | `OPEN_DECISION` |
| **Information needed** | Same-server vs separate deployment decision |

---

## Reverse Proxy Choice

### OQ-TECH-016 — Reverse proxy and TLS termination

| Field | Value |
|-------|-------|
| **Question** | Which reverse proxy will terminate TLS and route traffic to API, Worker health endpoints, and Operations Console? |
| **Why it matters** | Required for production deployment, rate limiting at edge, and certificate management. |
| **Affected systems** | All deployed services |
| **Blocking level** | Medium (blocks production deployment) |
| **Decision owner** | Infrastructure |
| **Status** | `OPEN_DECISION` |
| **Information needed** | Team familiarity, Docker compatibility, Let's Encrypt integration |

---

## Monitoring Provider

### OQ-TECH-017 — Application and infrastructure monitoring

| Field | Value |
|-------|-------|
| **Question** | Which monitoring solution will track API, Worker, database, and Redis health? |
| **Why it matters** | Required for operational visibility before production traffic. |
| **Affected systems** | Core Backend API, Background Worker, PostgreSQL, Redis |
| **Blocking level** | Medium |
| **Decision owner** | Infrastructure / Backend lead |
| **Status** | `OPEN_DECISION` |
| **Information needed** | Self-hosted vs managed, alerting channels, cost |

---

## Crash Reporting Provider

### OQ-TECH-018 — Mobile crash reporting

| Field | Value |
|-------|-------|
| **Question** | Which crash reporting service will Customer and Provider iPhone apps use? |
| **Why it matters** | Required for production app stability visibility. Not a backend repository decision but affects adapter policy. |
| **Affected systems** | Customer iPhone App, Provider iPhone App |
| **Blocking level** | Low (blocks App Store production release) |
| **Decision owner** | iOS lead |
| **Status** | `OPEN_DECISION` |
| **Information needed** | SDK options, privacy implications, Iran accessibility |

---

## Data Retention Policy

### OQ-TECH-019 — Platform-wide data retention periods

| Field | Value |
|-------|-------|
| **Question** | What are the retention periods for customer personal data, booking history, audit logs, and provider verification documents? |
| **Why it matters** | Affects storage costs, legal compliance, and cleanup job design. |
| **Affected systems** | All modules, Worker cleanup jobs |
| **Blocking level** | High |
| **Decision owner** | Legal / Product / Security |
| **Status** | `OPEN_DECISION` |
| **Information needed** | Legal review, regulatory requirements, product policy |

### OQ-TECH-020 — Account deletion scope and timeline

| Field | Value |
|-------|-------|
| **Question** | What data is deleted vs anonymised when a customer or provider requests account deletion? |
| **Why it matters** | Affects identity, bookings, finance, and audit modules. Financial records may require retention despite account deletion. |
| **Affected systems** | identity module, customers module, finance module, audit module |
| **Blocking level** | High |
| **Decision owner** | Legal / Product |
| **Status** | `OPEN_DECISION` |
| **Information needed** | Legal review, finance retention requirements |

---

## Provider Verification Requirements

### OQ-TECH-021 — Provider verification document requirements

| Field | Value |
|-------|-------|
| **Question** | What documents and checks are required before a provider becomes publicly visible? |
| **Why it matters** | Provider manual approval depends on defined verification criteria. Affects provider-verification module design. |
| **Affected systems** | provider-verification module, operations module, media module |
| **Blocking level** | High (blocks provider onboarding flow) |
| **Decision owner** | Product / Operations / Legal |
| **Status** | `OPEN_DECISION` |
| **Information needed** | Business licence requirements, identity verification standards, manual review checklist |

### OQ-TECH-022 — Provider verification SLA and escalation

| Field | Value |
|-------|-------|
| **Question** | What is the target review time for provider approval, and what escalation path exists for delays? |
| **Why it matters** | Affects provider onboarding UX and operations staffing. |
| **Affected systems** | operations module, provider-verification module, notifications module |
| **Blocking level** | Medium |
| **Decision owner** | Operations / Product |
| **Status** | `OPEN_DECISION` |
| **Information needed** | Operations capacity planning |

---

## Financial and Tax Treatment for Iran

### OQ-TECH-023 — Iranian tax and invoicing requirements

| Field | Value |
|-------|-------|
| **Question** | What tax reporting, invoicing, and receipt requirements apply to platform transactions in Iran? |
| **Why it matters** | Finance module must support legally required documentation. |
| **Affected systems** | finance module, payments module, operations module |
| **Blocking level** | `BLOCKER` (blocks finance module implementation) |
| **Decision owner** | Finance / Legal |
| **Status** | `OPEN_DECISION` |
| **Information needed** | Tax advisor review, invoice format requirements |

### OQ-TECH-024 — Initial currency rules

| Field | Value |
|-------|-------|
| **Question** | What currency denomination applies to displayed prices, booking credit, and settlement? |
| **Why it matters** | Launch market is Iran; currency and payment rules require separate finance documentation. |
| **Affected systems** | payments module, finance module, service-catalogue module |
| **Blocking level** | High |
| **Decision owner** | Finance / Product |
| **Status** | `OPEN_DECISION` |
| **Information needed** | Finance and legal documentation (separate from this register) |

---

## Exact Session and Token Design

### OQ-TECH-025 — Session and token format

| Field | Value |
|-------|-------|
| **Question** | What token format, rotation policy, and session storage mechanics will secure, revocable, device-aware sessions use? |
| **Why it matters** | Authentication is OTP-first; exact session design affects security, mobile UX, and revocation capability. |
| **Affected systems** | identity module, Customer App, Provider App, Operations Console |
| **Blocking level** | High (blocks auth implementation) |
| **Decision owner** | Backend lead / Security |
| **Status** | `OPEN_DECISION` |
| **Information needed** | Security review, token TTL policy, refresh rotation strategy, device binding approach |

### OQ-TECH-026 — Operations Console authentication model

| Field | Value |
|-------|-------|
| **Question** | How do internal staff authenticate to the Operations Console? Same identity system or separate staff identity? |
| **Why it matters** | Internal access requires stronger controls than customer/provider sessions. |
| **Affected systems** | identity module, roles-and-permissions module, Operations Console |
| **Blocking level** | High |
| **Decision owner** | Backend lead / Security / Operations |
| **Status** | `OPEN_DECISION` |
| **Information needed** | Staff identity policy, MFA requirements |

---

## Consultation Media Retention and Consent Policy

### OQ-TECH-027 — Consultation media retention period

| Field | Value |
|-------|-------|
| **Question** | How long are consultation images retained after a booking or consultation request is completed? |
| **Why it matters** | Consultation images are sensitive private data; retention affects storage, privacy, and cleanup jobs. |
| **Affected systems** | media module, bookings module, complaints-and-support module |
| **Blocking level** | High |
| **Decision owner** | Legal / Product / Security |
| **Status** | `OPEN_DECISION` |
| **Information needed** | Privacy policy, medical/beauty consultation norms, legal review |

### OQ-TECH-028 — Portfolio consent workflow

| Field | Value |
|-------|-------|
| **Question** | What explicit consent flow is required before provider portfolio media uses customer-related content? |
| **Why it matters** | Public portfolio use requires separate consent; public before-and-after photos are not V1. |
| **Affected systems** | media module, provider-verification module, reviews module |
| **Blocking level** | Medium |
| **Decision owner** | Product / Legal |
| **Status** | `OPEN_DECISION` |
| **Information needed** | Consent UX design, legal wording |

---

## Summary

| Blocking level | Count |
|----------------|-------|
| `BLOCKER` | 4 |
| High | 14 |
| Medium | 8 |
| Low | 2 |
| **Total open questions** | **28** |
