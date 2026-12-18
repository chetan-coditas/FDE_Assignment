# ADR-005: Rider offline-first sync

**Status:** Accepted
**Date:** 2026-12-17

## Context
The rider app must keep working in network dead zones (named example: an
IT park basement) without losing delivery-confirmation data. Today, riders
report the app "hangs" and they can't tell if a delivery was marked done —
a direct, named pain point from the call.

## Decision
The rider's PWA view queues delivery actions (picked-up, delivered,
issue-reported) locally in IndexedDB when offline, and syncs to the server
via the Background Sync API where supported, with a manual retry-on-
reconnect fallback for browsers that don't support it. Each queued action
carries a client-generated idempotency key so a retried sync can never
double-count the same delivery. The UI always shows riders a clear
"pending sync" indicator rather than silently failing.

## Alternatives considered
1. **Require connectivity for every action (status quo)** — this is the
   exact bug reported on the call; rejected.
2. **Native app with OS-level background sync** — stronger offline
   guarantees, but conflicts with the Plan-phase decision to build one
   shared web app rather than per-role native apps. Worth revisiting after
   launch only if the PWA queue proves insufficient in practice.
3. **Chosen: PWA offline queue + idempotent background sync.**

## Consequences
- Riders can confidently mark deliveries regardless of connectivity.
- Requires deliberate idempotency design (small but important correctness
  detail — a retried sync must not create a duplicate delivery record).
- The "pending sync" UI state needs to be genuinely clear, since this is
  exactly the confusion the client described wanting to eliminate.

## Approval
- Proposed by: Claude (FDE partner)
- Approved by (client/user): chetan-coditas
- Date approved: 2026-12-17
