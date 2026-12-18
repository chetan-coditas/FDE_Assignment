# ADR-003: Core data model

**Status:** Accepted
**Date:** 2026-12-17

## Context
Need a data model that supports: subscriptions with skip/pause/reroute,
shared (flatmate/family) subscriptions, daily order generation respecting
cook capacity, delivery tracking, per-meal billing, fault-tagged incidents,
and ratings — all queryable for the ops dashboard and month-end
reconciliation (Shatakshi's stated pain point).

## Decision
A relational schema centered on **DailyOrder** as the core fact table,
since billing, delivery, incidents, and ratings all hang off a specific
day's order:

- `User` (id, name, phone, email?, role, created_at)
- `CookProfile` (user_id, cuisine_tags, price_per_meal, max_daily_capacity,
  rating_avg, is_new_cook)
- `WeeklyMenu` (cook_id, week_start_date, items[])
- `Subscription` (id, customer_id, cook_id, plan_type, status,
  billing_cycle, start_date)
- `SubscriptionMember` (subscription_id, member_user_id) — flatmate/family
  sharing
- `DailyOrder` (id, subscription_id, date, status: scheduled | skipped |
  paused | rerouted | delivered | failed, delivery_address_override)
- `Delivery` (id, daily_order_id, rider_id, picked_up_at, delivered_at,
  status)
- `Payment` (id, customer_id, type: subscription_charge | refund | trial,
  amount, status, date)
- `CookPayout` (id, cook_id, week_start_date, amount, status)
- `Incident` (id, daily_order_id, type: late | wrong | missing, at_fault:
  kitchen | rider | unresolved, resolution, compensation_amount)
- `Rating` (id, daily_order_id, cook_id, score, comment)
- `DietaryProfile` (customer_id, allergies[], diet_type)

```mermaid
erDiagram
    USER ||--o{ SUBSCRIPTION : "subscribes as customer"
    USER ||--o| COOKPROFILE : "is a cook"
    COOKPROFILE ||--o{ WEEKLYMENU : publishes
    SUBSCRIPTION ||--o{ SUBSCRIPTIONMEMBER : includes
    SUBSCRIPTION ||--o{ DAILYORDER : generates
    DAILYORDER ||--o| DELIVERY : "fulfilled by"
    DAILYORDER ||--o| INCIDENT : "may raise"
    DAILYORDER ||--o| RATING : "may receive"
    USER ||--o{ PAYMENT : makes
    COOKPROFILE ||--o{ COOKPAYOUT : receives
    USER ||--o| DIETARYPROFILE : has
```

**Text fallback (if the diagram doesn't render):** A User can be a customer
(who has Subscriptions, Payments, and a DietaryProfile) or a Cook (who has
a CookProfile, publishes WeeklyMenus, and receives CookPayouts). Each
Subscription can include multiple SubscriptionMembers (shared plans) and
generates many DailyOrders over time. Each DailyOrder may have one
Delivery, may raise one Incident, and may receive one Rating.

## Alternatives considered
1. **Event-sourced model** (store every state change as an event, derive
   current state from the log) — strong audit trail, good fit for
   reconciliation long-term. Rejected for now: materially more complex to
   build correctly in 6 weeks. Worth revisiting post-launch if the
   relational reconciliation reports prove insufficient.
2. **Chosen: normalized relational schema as above.**

## Consequences
- Straightforward relational queries power the ops dashboard and month-end
  reconciliation report directly — no event-replay logic needed.
- "Charge only for what's received" falls out naturally: billing reads
  `DailyOrder.status`, so a skipped/paused day is simply excluded.
- The Incident table gives a structured home for fault-tagging even before
  the exact compensation formula (pending question) is finalized.

## Approval
- Proposed by: Claude (FDE partner)
- Approved by (client/user): chetan-coditas
- Date approved: 2026-12-17
