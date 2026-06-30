# Customer Account — Profile, Settings, Privacy and Security Model

**Status:** `DECIDED`  
**Related:** [Domain 14](../14-platform-operations-module-inside-existing-nextjs-website/) · [Domain 15](../15-trust-safety-privacy-abuse-prevention-and-platform-governance-model/)

## Purpose of `حساب کاربری`

Owns **account-level** management — identity, preferences, privacy, security — not active booking management or primary appointment history — `DECIDED`.

## Account Capability Matrix

| Capability | In scope | Notes |
|------------|----------|-------|
| Personal profile | Yes | Customer-facing fields |
| Linked sign-in methods | Yes | Where applicable |
| Notification preferences | Yes | — |
| Privacy preferences | Yes | — |
| Routine notification controls | Yes | Linked to routines in `من` |
| Session and security | Yes | — |
| Account recovery entry | Yes | High-risk — Domain 14/15 |
| Account deletion request | Yes | High-risk |
| Help and support entry | Yes | Active case updates remain in `من` |
| Legal / policy entry | Yes | Where applicable |
| Appointment history | No primary | History in `من` |
| Active booking management | No | `من` |

## Account Versus `من` Ownership

| Topic | `حساب کاربری` | `من` |
|-------|---------------|------|
| Password / session | Primary | — |
| Next appointment | — | Primary |
| Support case requiring action | Entry only | Primary visibility |
| Notification prefs | Primary | Inbox may link here — OQ |

## High-Risk Account Action Flow

Account recovery, merge and deletion governed by Domain 14 and Domain 15 — `DECIDED`. Must not expose internal account-risk, moderation or Operations notes — `DECIDED`.

## Prohibited Account Behaviours

1. Primary appointment history list
2. Internal trust-and-safety risk scores
3. Hiding urgent booking issue deep in settings
4. Provider Organisation settings

## Related Requirements

- [FR-IAUX-005](functional-requirements-catalog.md#fr-iaux-005--account-tab-ownership-boundary) through [FR-IAUX-016](functional-requirements-catalog.md#fr-iaux-016--customer-support-entry-versus-active-case-context)
