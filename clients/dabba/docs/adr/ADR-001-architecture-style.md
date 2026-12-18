# ADR-001: Modular monolith, not microservices or per-route serverless

**Status:** Accepted
**Date:** 2026-12-17

## Context
Plan phase settled on one PWA with four role-based views (customer, cook,
rider, ops) sharing one backend. We still need to decide the backend's
internal architecture, under a 6-week deadline with a small team and at a
modest launch scale (15 cooks, ~2,000 subscribers).

## Decision
Build a **modular monolith**: one deployable backend service, internally
organized into clearly separated modules (subscriptions, daily orders,
delivery, payments, incidents, ops reporting) sharing one PostgreSQL
database. Modules communicate via function calls within the same process,
not network calls between services.

## Alternatives considered
1. **Microservices** (separate deployable service per domain) — pros:
   independent scaling and deployment per domain. Cons: massive operational
   overhead (service discovery, inter-service auth, distributed
   transactions for things like "charge payment + generate order") for a
   6-week build with a small team; not justified at this launch scale.
2. **Serverless function-per-endpoint** (e.g. one Lambda per API route) —
   pros: pay-per-use, auto-scales. Cons: cold starts hurt the ops
   dashboard's need for responsiveness; harder to iterate quickly as the
   10 pending business-logic questions get answered and change flows
   mid-build; more complex local development under time pressure.
3. **Modular monolith (chosen)** — pros: single deploy unit, fast
   iteration, still organized so it doesn't become unmaintainable. Cons:
   all roles share fate on deploy (mitigated with a solid test suite per
   `_fde-config/checklists/definition-of-done.md` before each deploy); a
   true scaling ceiling exists beyond this, but well past the launch target.

## Consequences
- Faster development velocity across all 3 build phases.
- Easy to extract a module into its own service later (e.g. payments) if
  it ever needs to scale or be secured independently — the module
  boundaries are designed to make that extraction straightforward, not to
  force it now.
- Scaling ceiling is a non-issue at 15 cooks / ~2,000 subscribers; revisit
  only if Dabba's volume grows an order of magnitude past launch.

## Approval
- Proposed by: Claude (FDE partner)
- Approved by (client/user): chetan-coditas
- Date approved: 2026-12-17
