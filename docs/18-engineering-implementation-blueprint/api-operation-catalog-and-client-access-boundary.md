# API Operation Catalog and Client Access Boundary

**Status:** `DECIDED`  
**Operation group count:** 29

**Not executable endpoints. No OpenAPI files. Conceptual `/v1/` operation groups.**

## Client-to-Operation Access Matrix

| Client | Permitted groups | Forbidden |
|--------|------------------|-----------|
| Customer App | API-ENG-001–015, 028 (scoped) | 022–027 internal |
| Provider App | API-ENG-016–021, 028 (scoped) | 022–027 without role |
| Ops Module | API-ENG-022–029 (entitled) | Customer booking as routine |

## Operation Group Catalog

### API-ENG-001 — Customer identity and account

| Field | Value |
|-------|-------|
| **Conceptual REST group** | `/v1/...` namespace per OpenAPI governance |
| **Primary actor** | Customer |
| **Owning modules** | MOD-ENG-001; MOD-ENG-002 |
| **Idempotency required** | Queries — no |
| **Authorisation** | Backend actor-context enforcement |
| **Audit** | Required for high-risk commands |
| **Outbox expectation** | On successful state-changing commands |
| **Forbidden callers** | Clients outside actor column |

### API-ENG-002 — Customer profile and preferences

| Field | Value |
|-------|-------|
| **Conceptual REST group** | `/v1/...` namespace per OpenAPI governance |
| **Primary actor** | Customer |
| **Owning modules** | MOD-ENG-002; MOD-ENG-011 |
| **Idempotency required** | Queries — no |
| **Authorisation** | Backend actor-context enforcement |
| **Audit** | Required for high-risk commands |
| **Outbox expectation** | On successful state-changing commands |
| **Forbidden callers** | Clients outside actor column |

### API-ENG-003 — Discovery search and map

| Field | Value |
|-------|-------|
| **Conceptual REST group** | `/v1/...` namespace per OpenAPI governance |
| **Primary actor** | Customer |
| **Owning modules** | MOD-ENG-007 |
| **Idempotency required** | Queries — no |
| **Authorisation** | Backend actor-context enforcement |
| **Audit** | Required for high-risk commands |
| **Outbox expectation** | On successful state-changing commands |
| **Forbidden callers** | Clients outside actor column |

### API-ENG-004 — Public Provider Branch Professional detail

| Field | Value |
|-------|-------|
| **Conceptual REST group** | `/v1/...` namespace per OpenAPI governance |
| **Primary actor** | Customer |
| **Owning modules** | MOD-ENG-007; MOD-ENG-003 |
| **Idempotency required** | Queries — no |
| **Authorisation** | Backend actor-context enforcement |
| **Audit** | Required for high-risk commands |
| **Outbox expectation** | On successful state-changing commands |
| **Forbidden callers** | Clients outside actor column |

### API-ENG-005 — Service and offering detail

| Field | Value |
|-------|-------|
| **Conceptual REST group** | `/v1/...` namespace per OpenAPI governance |
| **Primary actor** | Customer |
| **Owning modules** | MOD-ENG-005 |
| **Idempotency required** | Queries — no |
| **Authorisation** | Backend actor-context enforcement |
| **Audit** | Required for high-risk commands |
| **Outbox expectation** | On successful state-changing commands |
| **Forbidden callers** | Clients outside actor column |

### API-ENG-006 — Availability lookup

| Field | Value |
|-------|-------|
| **Conceptual REST group** | `/v1/...` namespace per OpenAPI governance |
| **Primary actor** | Customer |
| **Owning modules** | MOD-ENG-006; MOD-ENG-008 |
| **Idempotency required** | Queries — no |
| **Authorisation** | Backend actor-context enforcement |
| **Audit** | Required for high-risk commands |
| **Outbox expectation** | On successful state-changing commands |
| **Forbidden callers** | Clients outside actor column |

### API-ENG-007 — Instant Booking commands

| Field | Value |
|-------|-------|
| **Conceptual REST group** | `/v1/...` namespace per OpenAPI governance |
| **Primary actor** | Customer |
| **Owning modules** | MOD-ENG-008 |
| **Idempotency required** | Yes for commands |
| **Authorisation** | Backend actor-context enforcement |
| **Audit** | Required for high-risk commands |
| **Outbox expectation** | On successful state-changing commands |
| **Forbidden callers** | Clients outside actor column |

### API-ENG-008 — Consultation commands

| Field | Value |
|-------|-------|
| **Conceptual REST group** | `/v1/...` namespace per OpenAPI governance |
| **Primary actor** | Customer; Provider |
| **Owning modules** | MOD-ENG-009 |
| **Idempotency required** | Yes for commands |
| **Authorisation** | Backend actor-context enforcement |
| **Audit** | Required for high-risk commands |
| **Outbox expectation** | On successful state-changing commands |
| **Forbidden callers** | Clients outside actor column |

### API-ENG-009 — Waitlist commands

| Field | Value |
|-------|-------|
| **Conceptual REST group** | `/v1/...` namespace per OpenAPI governance |
| **Primary actor** | Customer |
| **Owning modules** | MOD-ENG-011 |
| **Idempotency required** | Yes for commands |
| **Authorisation** | Backend actor-context enforcement |
| **Audit** | Required for high-risk commands |
| **Outbox expectation** | On successful state-changing commands |
| **Forbidden callers** | Clients outside actor column |

### API-ENG-010 — Booking manage cancel reschedule

| Field | Value |
|-------|-------|
| **Conceptual REST group** | `/v1/...` namespace per OpenAPI governance |
| **Primary actor** | Customer; Provider |
| **Owning modules** | MOD-ENG-008 |
| **Idempotency required** | Yes for commands |
| **Authorisation** | Backend actor-context enforcement |
| **Audit** | Required for high-risk commands |
| **Outbox expectation** | On successful state-changing commands |
| **Forbidden callers** | Clients outside actor column |

### API-ENG-011 — Favourites and routines

| Field | Value |
|-------|-------|
| **Conceptual REST group** | `/v1/...` namespace per OpenAPI governance |
| **Primary actor** | Customer |
| **Owning modules** | MOD-ENG-011 |
| **Idempotency required** | Queries — no |
| **Authorisation** | Backend actor-context enforcement |
| **Audit** | Required for high-risk commands |
| **Outbox expectation** | On successful state-changing commands |
| **Forbidden callers** | Clients outside actor column |

### API-ENG-012 — Notification inbox

| Field | Value |
|-------|-------|
| **Conceptual REST group** | `/v1/...` namespace per OpenAPI governance |
| **Primary actor** | Customer; Provider |
| **Owning modules** | MOD-ENG-011 |
| **Idempotency required** | Queries — no |
| **Authorisation** | Backend actor-context enforcement |
| **Audit** | Required for high-risk commands |
| **Outbox expectation** | On successful state-changing commands |
| **Forbidden callers** | Clients outside actor column |

### API-ENG-013 — Reviews

| Field | Value |
|-------|-------|
| **Conceptual REST group** | `/v1/...` namespace per OpenAPI governance |
| **Primary actor** | Customer |
| **Owning modules** | MOD-ENG-012 |
| **Idempotency required** | Yes for commands |
| **Authorisation** | Backend actor-context enforcement |
| **Audit** | Required for high-risk commands |
| **Outbox expectation** | On successful state-changing commands |
| **Forbidden callers** | Clients outside actor column |

### API-ENG-014 — Complaints and support

| Field | Value |
|-------|-------|
| **Conceptual REST group** | `/v1/...` namespace per OpenAPI governance |
| **Primary actor** | Customer |
| **Owning modules** | MOD-ENG-012 |
| **Idempotency required** | Yes for commands |
| **Authorisation** | Backend actor-context enforcement |
| **Audit** | Required for high-risk commands |
| **Outbox expectation** | On successful state-changing commands |
| **Forbidden callers** | Clients outside actor column |

### API-ENG-015 — Safety reports

| Field | Value |
|-------|-------|
| **Conceptual REST group** | `/v1/...` namespace per OpenAPI governance |
| **Primary actor** | Customer |
| **Owning modules** | MOD-ENG-013 |
| **Idempotency required** | Yes for commands |
| **Authorisation** | Backend actor-context enforcement |
| **Audit** | Required for high-risk commands |
| **Outbox expectation** | On successful state-changing commands |
| **Forbidden callers** | Clients outside actor column |

### API-ENG-016 — Provider setup

| Field | Value |
|-------|-------|
| **Conceptual REST group** | `/v1/...` namespace per OpenAPI governance |
| **Primary actor** | Provider |
| **Owning modules** | MOD-ENG-003; MOD-ENG-014 |
| **Idempotency required** | Queries — no |
| **Authorisation** | Backend actor-context enforcement |
| **Audit** | Required for high-risk commands |
| **Outbox expectation** | On successful state-changing commands |
| **Forbidden callers** | Clients outside actor column |

### API-ENG-017 — Provider Today and attendance

| Field | Value |
|-------|-------|
| **Conceptual REST group** | `/v1/...` namespace per OpenAPI governance |
| **Primary actor** | Provider |
| **Owning modules** | MOD-ENG-008 |
| **Idempotency required** | Yes for commands |
| **Authorisation** | Backend actor-context enforcement |
| **Audit** | Required for high-risk commands |
| **Outbox expectation** | On successful state-changing commands |
| **Forbidden callers** | Clients outside actor column |

### API-ENG-018 — Provider Calendar

| Field | Value |
|-------|-------|
| **Conceptual REST group** | `/v1/...` namespace per OpenAPI governance |
| **Primary actor** | Provider |
| **Owning modules** | MOD-ENG-006; MOD-ENG-008 |
| **Idempotency required** | Queries — no |
| **Authorisation** | Backend actor-context enforcement |
| **Audit** | Required for high-risk commands |
| **Outbox expectation** | On successful state-changing commands |
| **Forbidden callers** | Clients outside actor column |

### API-ENG-019 — Walk-in creation

| Field | Value |
|-------|-------|
| **Conceptual REST group** | `/v1/...` namespace per OpenAPI governance |
| **Primary actor** | Provider |
| **Owning modules** | MOD-ENG-008 |
| **Idempotency required** | Yes for commands |
| **Authorisation** | Backend actor-context enforcement |
| **Audit** | Required for high-risk commands |
| **Outbox expectation** | On successful state-changing commands |
| **Forbidden callers** | Clients outside actor column |

### API-ENG-020 — Provider team roles services schedule

| Field | Value |
|-------|-------|
| **Conceptual REST group** | `/v1/...` namespace per OpenAPI governance |
| **Primary actor** | Provider |
| **Owning modules** | MOD-ENG-003; MOD-ENG-005; MOD-ENG-006 |
| **Idempotency required** | Yes for commands |
| **Authorisation** | Backend actor-context enforcement |
| **Audit** | Required for high-risk commands |
| **Outbox expectation** | On successful state-changing commands |
| **Forbidden callers** | Clients outside actor column |

### API-ENG-021 — Provider finance summary

| Field | Value |
|-------|-------|
| **Conceptual REST group** | `/v1/...` namespace per OpenAPI governance |
| **Primary actor** | Provider |
| **Owning modules** | MOD-ENG-010 |
| **Idempotency required** | Queries — no |
| **Authorisation** | Backend actor-context enforcement |
| **Audit** | Required for high-risk commands |
| **Outbox expectation** | On successful state-changing commands |
| **Forbidden callers** | Clients outside actor column |

### API-ENG-022 — Platform Operations queues and cases

| Field | Value |
|-------|-------|
| **Conceptual REST group** | `/v1/...` namespace per OpenAPI governance |
| **Primary actor** | Internal |
| **Owning modules** | MOD-ENG-014 |
| **Idempotency required** | Yes for commands |
| **Authorisation** | Backend actor-context enforcement |
| **Audit** | Required for high-risk commands |
| **Outbox expectation** | On successful state-changing commands |
| **Forbidden callers** | Clients outside actor column |

### API-ENG-023 — Verification and publication governance

| Field | Value |
|-------|-------|
| **Conceptual REST group** | `/v1/...` namespace per OpenAPI governance |
| **Primary actor** | Internal |
| **Owning modules** | MOD-ENG-014 |
| **Idempotency required** | Yes for commands |
| **Authorisation** | Backend actor-context enforcement |
| **Audit** | Required for high-risk commands |
| **Outbox expectation** | On successful state-changing commands |
| **Forbidden callers** | Clients outside actor column |

### API-ENG-024 — Moderation

| Field | Value |
|-------|-------|
| **Conceptual REST group** | `/v1/...` namespace per OpenAPI governance |
| **Primary actor** | Internal |
| **Owning modules** | MOD-ENG-013 |
| **Idempotency required** | Yes for commands |
| **Authorisation** | Backend actor-context enforcement |
| **Audit** | Required for high-risk commands |
| **Outbox expectation** | On successful state-changing commands |
| **Forbidden callers** | Clients outside actor column |

### API-ENG-025 — Controlled finance review

| Field | Value |
|-------|-------|
| **Conceptual REST group** | `/v1/...` namespace per OpenAPI governance |
| **Primary actor** | Internal |
| **Owning modules** | MOD-ENG-010; MOD-ENG-014 |
| **Idempotency required** | Yes for commands |
| **Authorisation** | Backend actor-context enforcement |
| **Audit** | Required for high-risk commands |
| **Outbox expectation** | On successful state-changing commands |
| **Forbidden callers** | Clients outside actor column |

### API-ENG-026 — Controlled account identity workflows

| Field | Value |
|-------|-------|
| **Conceptual REST group** | `/v1/...` namespace per OpenAPI governance |
| **Primary actor** | Internal; Customer |
| **Owning modules** | MOD-ENG-001; MOD-ENG-014 |
| **Idempotency required** | Yes for commands |
| **Authorisation** | Backend actor-context enforcement |
| **Audit** | Required for high-risk commands |
| **Outbox expectation** | On successful state-changing commands |
| **Forbidden callers** | Clients outside actor column |

### API-ENG-027 — Audit and security review

| Field | Value |
|-------|-------|
| **Conceptual REST group** | `/v1/...` namespace per OpenAPI governance |
| **Primary actor** | Internal |
| **Owning modules** | MOD-ENG-016 |
| **Idempotency required** | Queries — no |
| **Authorisation** | Backend actor-context enforcement |
| **Audit** | Required for high-risk commands |
| **Outbox expectation** | On successful state-changing commands |
| **Forbidden callers** | Clients outside actor column |

### API-ENG-028 — Media upload attach access

| Field | Value |
|-------|-------|
| **Conceptual REST group** | `/v1/...` namespace per OpenAPI governance |
| **Primary actor** | All authorised |
| **Owning modules** | MOD-ENG-015 |
| **Idempotency required** | Yes for commands |
| **Authorisation** | Backend actor-context enforcement |
| **Audit** | Required for high-risk commands |
| **Outbox expectation** | On successful state-changing commands |
| **Forbidden callers** | Clients outside actor column |

### API-ENG-029 — Policy and configuration versions

| Field | Value |
|-------|-------|
| **Conceptual REST group** | `/v1/...` namespace per OpenAPI governance |
| **Primary actor** | Internal; read clients |
| **Owning modules** | MOD-ENG-018 |
| **Idempotency required** | Queries — no |
| **Authorisation** | Backend actor-context enforcement |
| **Audit** | Required for high-risk commands |
| **Outbox expectation** | On successful state-changing commands |
| **Forbidden callers** | Clients outside actor column |

## Idempotency-Required Operation Groups

API-ENG-007, 008, 009, 010, 013, 014, 015, 017, 019, 020, 022, 023, 024, 025, 026, 028 (commands).

## Prohibited Client Operation Examples

1. Customer calling internal suspension API
2. Provider manipulating Complaint evidence API without Case
3. Host module direct SQL for Case list
4. Unauthenticated private media download

