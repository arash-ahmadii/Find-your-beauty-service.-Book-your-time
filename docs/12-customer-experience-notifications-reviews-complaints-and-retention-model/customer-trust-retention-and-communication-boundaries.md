# Customer Trust, Retention and Communication Boundaries

**Status:** `DECIDED`  
**Related:** All domain documents

## Customer Trust Principles

| Principle | Rule |
|-----------|------|
| Honest booking and payment messaging | No false certainty — Domains 10–11 |
| Customer control over retention messages | Preference required |
| No dark patterns | No pressured booking |
| Review integrity | Verified completion only |
| Complaint privacy | Private resolution |
| Provider communication limits | No public chat V1 |

## Trust Principles Matrix

| Mechanism | Builds trust when | Erodes trust when |
|-----------|-------------------|-------------------|
| Rebook | Shows current price, validates context | Silent substitution |
| Routines | Customer opts in | Provider spam |
| Notifications | Accurate, categorized | Mixed marketing |
| Reviews | Post-completion verified | Fake or duplicate |
| Favourites | Transparent use | Undisclosed paid ranking |

## Retention Mechanism Comparison

| Mechanism | V1 | Customer control | Auto-book |
|-----------|-----|------------------|-----------|
| Service history | Yes | View | No |
| Rebook | Yes | Confirm each step | No |
| Favourites | Yes | Add/remove | No |
| Routines | Yes | Enable/pause/delete | No |
| Retention notifications | Yes | Opt-in/out | No |
| Loyalty/referral | FUTURE_PHASE | TBD | No |

## Communication Permission Matrix

| Sender | Transactional | Operational | Retention |
|--------|---------------|-------------|-----------|
| Platform system | Yes | Yes | With preference |
| Provider to customer | Via product events only V1 | No bulk marketing | No without consent |

## Prohibited Manipulation Patterns

1. Countdown pressure without real expiry
2. Hiding cancel path
3. Mandatory routine enrollment
4. Medical claims in reminders
5. Fake scarcity from favourites
6. Notification as payment proof

## Future Growth Integration Boundary

Coupons, referrals, loyalty: future Growth domain. Finance records must remain extensible without corrupting payment/settlement — Domain 11.

## Customer Communications Audit Expectations

Notification sends, complaint state changes, review moderation actions auditable — `DECIDED`.

## Related Requirements

- All FR-CX trust-related requirements
- [RISK-CX-021](customer-experience-risk-register.md#risk-cx-021--retention-logic-creates-dark-patterns) through [RISK-CX-022](customer-experience-risk-register.md#risk-cx-022--personalisation-becomes-undisclosed-paid-ranking)
