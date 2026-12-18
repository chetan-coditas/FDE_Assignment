# ADR-004: Cook capacity enforcement

**Status:** Accepted
**Date:** 2026-12-17

## Context
The client was explicit and emphatic on the discovery call: the platform
must never commit more meals to a cook than their declared daily capacity.
Two cooks were lost in the pilot because this wasn't enforced. This is a
non-negotiable correctness boundary, not a nice-to-have — it belongs in
Phase 1 (walking skeleton), not deferred to later polish.

## Decision
Enforce capacity at **two points, both backed by a database transaction**,
not just application-level logic:
1. **At subscription signup:** before accepting a new subscriber for a
   cook, check that cook's current committed load for the relevant days
   against `max_daily_capacity`. If full, the customer sees a waitlist
   option instead of being allowed to subscribe.
2. **At nightly daily-order generation:** the job that creates tomorrow's
   `DailyOrder` rows stops at each cook's `max_daily_capacity`, inside a
   transaction with row-level locking, so concurrent signups or job runs
   cannot race past the limit.

## Alternatives considered
1. **Soft warning, ops team watches capacity manually** — rejected
   outright: this is the exact manual-process failure mode that caused
   cook churn in the pilot.
2. **Application-layer check only, no DB-level guard** — rejected: under
   concurrent signups (two customers subscribing to the same near-full
   cook at once), a race condition could still oversell without a
   transactional/locking guarantee at the database level.
3. **Chosen: transactional capacity check at both signup and order
   generation, with row-level locking.**

## Consequences
- Adds a "waitlist" state to the signup flow — slightly more product
  surface than a naive signup form, but directly addresses the client's
  stated #1 pilot failure.
- Requires careful handling of concurrent writes (locking) — a real
  correctness detail to get right during Phase 1, verified with an actual
  concurrent-signup test case, not just a happy-path demo.

## Approval
- Proposed by: Claude (FDE partner)
- Approved by (client/user): chetan-coditas
- Date approved: 2026-12-17
