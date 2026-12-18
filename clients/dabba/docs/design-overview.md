# Design Overview — Dabba

> Ties together `adr/ADR-001` through `ADR-006`. Read those for full
> context/trade-offs on each decision — this is the summary + diagrams.

## System architecture

```mermaid
flowchart TB
    subgraph Client["PWA — 4 role-based views (Next.js)"]
        CustomerUI[Customer view]
        CookUI[Cook view]
        RiderUI["Rider view (offline queue)"]
        OpsUI[Ops dashboard]
    end
    subgraph Server["Modular monolith (Next.js API routes)"]
        SubMod[Subscriptions module]
        OrderMod[Daily orders module]
        DeliveryMod[Delivery module]
        PaymentMod[Payments module]
        IncidentMod[Incidents module]
    end
    Scheduler["Nightly job: generate daily orders + weekly payouts"]
    DB[("PostgreSQL")]
    Storage[("S3 — menu photos")]
    PayProc["Payment processor (ADR-006)"]

    Client --> Server
    Server --> DB
    Server --> Storage
    PaymentMod --> PayProc
    Scheduler --> Server
```

**Text fallback:** The PWA has four role-based views (customer, cook,
rider, ops) all talking to one Next.js backend, organized into modules
(subscriptions, daily orders, delivery, payments, incidents) sharing one
PostgreSQL database. A nightly scheduled job generates each day's orders
(respecting cook capacity — ADR-004) and runs weekly cook payouts. The
payments module talks to an external payment processor; nothing else
touches it directly. Menu photos go to S3. The rider view queues actions
locally and syncs when connectivity returns (ADR-005).

## Data model
See `adr/ADR-003-core-data-model.md` for the full entity list and ER
diagram. In short: everything (billing, delivery, incidents, ratings)
hangs off a `DailyOrder` — one row per subscription per day.

## Decisions at a glance

| ADR | Decision | Status |
|---|---|---|
| 001 | Modular monolith (not microservices/serverless-per-route) | Accepted |
| 002 | Next.js + TypeScript + PostgreSQL/Prisma, hosted on AWS | Accepted |
| 003 | Relational schema centered on `DailyOrder` | Accepted |
| 004 | Capacity enforced transactionally at signup + nightly generation | Accepted |
| 005 | Rider PWA offline queue with idempotent background sync | Accepted |
| 006 | Razorpay (confirmed India market), no in-house card handling | Accepted |

All six ADRs approved 2026-12-17. Dabba's operating market is confirmed as
India.

## Open item carried into Build
AWS MCP tooling (pricing/IaC) is still disconnected on this machine
(missing `uvx`) — Infrastructure Design/Environment Provisioning will work
from general AWS knowledge until that's fixed. Not a blocker for Phase 1
application code.

We now move to Build (Phase 1 walking skeleton, per `plan.md`).
