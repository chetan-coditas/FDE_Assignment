# ADR-002: Technology stack

**Status:** Accepted
**Date:** 2026-12-17

## Context
Need a concrete, buildable-in-6-weeks stack supporting: a PWA frontend for
4 roles, a backend API, strongly-consistent relational data (money and
capacity enforcement need this — see ADR-004), scheduled jobs (nightly
order generation, weekly payouts), file storage, and push notifications.

## Decision
- **Frontend + backend:** Next.js (TypeScript) — one framework serves both
  the PWA UI and the API routes, minimizing moving parts for a 6-week build.
- **Database:** PostgreSQL, with Prisma as the ORM (type-safe queries,
  migrations tracked in version control).
- **Auth:** Phone-number + OTP login (common and expected for cooks/riders
  who may not reliably use email), role-gated (customer/cook/rider/ops).
- **Scheduled jobs:** nightly daily-order generation and weekly cook
  payouts/reconciliation, run via a scheduled job (e.g. AWS EventBridge +
  Lambda, or a cron process alongside the app if hosted on ECS Fargate).
- **File storage:** AWS S3 (menu photos, etc.).
- **Push notifications:** Web Push API (order/delivery status updates),
  compatible with the PWA approach from the Plan phase.
- **Hosting:** AWS (e.g. ECS Fargate for the app + RDS Postgres + S3).

**Confirmed 2026-12-17:** Dabba operates in India. OTP-based phone auth is
the right call for this market (and for cooks/riders who may not reliably
use email).

**Tooling note:** this session has AWS MCP tools configured (pricing,
infrastructure-as-code, serverless) but they're not currently connected —
the machine is missing the `uvx` launcher they depend on. I can still make
architecture recommendations without them, but can't pull live AWS pricing
or validate IaC templates until that's fixed. Let me know if you want to
resolve that before the Infrastructure Design work in a later phase.

## Alternatives considered
1. **Separate React frontend + Express backend** — more flexible to swap
   frontend later, but more config/wiring to stand up in week 1 with no
   real benefit at this project's size.
2. **Firebase (Auth + Firestore + Functions + Hosting)** — very fast to
   bootstrap, and Firestore's realtime updates suit the ops dashboard. But
   NoSQL is a weaker fit for financial reconciliation and the capacity-
   enforcement rule (both want relational integrity/transactions — see
   ADR-004), and it moves off AWS, which appears to be the org's standard
   platform (per the configured AWS MCP servers).
3. **Chosen: Next.js + PostgreSQL + Prisma on AWS.**

## Consequences
- One language (TypeScript) end-to-end reduces context-switching for a
  small team under a tight deadline.
- Relational DB directly supports the correctness guarantees needed for
  capacity enforcement and financial reconciliation.
- Staying on AWS aligns with the org's existing tooling, once the `uvx`
  connectivity issue is resolved for live pricing/IaC assistance.

## Approval
- Proposed by: Claude (FDE partner)
- Approved by (client/user): chetan-coditas
- Date approved: 2026-12-17
