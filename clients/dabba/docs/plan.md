# Plan — Dabba

> Based on `requirements-brief.md` (confirmed: 15 cooks / ~2,000 subscribers,
> launch target 2027-01-28). 10 business-logic questions remain pending
> client confirmation — handled below via configurable placeholders, not
> guesses baked in as final.

## Recommended approach
One responsive web application (installable as a PWA — add-to-homescreen,
works like an app without an app-store release), with **four role-based
views** behind login: Customer, Cook, Rider, Ops — instead of four separate
native mobile apps.

A walking-skeleton delivery style: get one real end-to-end flow working for
real before widening to all 15 cooks / 2,000 subscribers worth of features.

## Key trade-off needing your approval: one web app vs. four native apps

| Option | Pros | Cons |
|---|---|---|
| **One responsive web app, 4 role-based views (recommended)** | No app-store review delay (critical with a 6-week clock); one codebase instead of four; faster to patch mid-build as answers to open questions come in; works on any phone the cooks/riders/customers already have | Rider app needs to work in network dead-zones (IT park basement) — a web app's offline support is weaker than a native app's; push notifications are more limited (though still workable via web push) |
| **Four native apps (iOS + Android ×4 roles)** | Best offline handling for the rider app; stronger push notifications; more "polished" feel for customer-facing app | Realistically not buildable to a usable state for 4 roles in 6 weeks; iOS App Store review alone can take days and risks the deadline; 4x the surface area to test |
| **Hybrid: native for rider only, web for the rest** | Solves the worst offline case (rider in dead zones) without 4x the build cost | Still a second platform/toolchain to stand up and ship inside 6 weeks; only reduces risk, doesn't eliminate the timeline problem |

**Recommendation:** one web app (PWA), with the rider view built offline-first
(queue actions locally, sync when connectivity returns) to directly address
the IT-park-basement problem without needing a native app. Revisit "native
rider app" after launch if web offline-handling proves insufficient in
practice.

**This needs your explicit sign-off before Design starts**, since it
determines the tech stack and the whole build approach.

## Build sequence / phasing

### Phase 1 — Walking skeleton (target: end of week 2)
The smallest real slice that proves the core promise end-to-end:
- One cook can list a weekly menu + daily capacity.
- One customer can discover that cook, subscribe, and pay in advance.
- A daily order is generated, a rider is assigned, delivery is marked
  complete.
- Weekly payout and per-meal commission are calculated (commission rate as
  a placeholder config value, not yet the real negotiated rate).
- Cook capacity is hard-enforced — the platform cannot schedule more meals
  than the cook declared. (This is the rule the client lost two pilot cooks
  over — it is non-negotiable from day one, not a Phase 2 nice-to-have.)
- Verified against a real run-through before Phase 2 starts, same as a
  skeleton checkpoint — a demo, not just "the code compiles."

### Phase 2 — Scale to real operating conditions (weeks 3–4)
- Skip / pause / reroute-to-another-address, with a configurable cutoff
  window (placeholder: 6pm the evening before — **not final**, pending
  Q1 from the open list).
- Charging only for meals actually received (billing logic follows the
  skip/pause state, not a flat monthly charge).
- Dietary tagging: allergies + diet type (e.g. Jain) as filterable
  attributes on both cook menus and customer profiles.
- Group/shared subscriptions (flatmates, family on one subscription).
- Cook-unavailable reassignment: default rule = nearest cook with matching
  cuisine and spare capacity, first to accept (placeholder — pending Q3).
- Ops dashboard: live view of today's orders, in-flight deliveries, and
  automatic flags for anything stuck (replaces the WhatsApp-group
  firefighting model; directly answers "know about a problem before the
  customer calls").

### Phase 3 — Money, trust, and growth features (weeks 5–6)
- Commission charged per meal at the real agreed rate once provided
  (pending Q7).
- Free trial with an abuse gate: default = one trial per unique phone
  number + payment method (pending Q6 — the pilot's 4x-reuse case is
  exactly what this is meant to stop).
- Compensation workflow: a structured incident log tagging which party
  (kitchen vs. rider) was at fault, feeding a manual-approve-first
  compensation flow — automate the payout calculation once "fairly" is
  defined (pending Q2).
- Automated reconciliation report: advance payments, refunds, and cook
  payouts tied out automatically — this directly targets Shatakshi's
  month-end problem and does not need the compensation/commission
  questions answered first.
- Ratings (1–5 stars) with a floor-guarantee for new cooks in their first
  few weeks so ranking doesn't starve them of orders (default placeholder
  rule, pending Q4).
- Referral program — only if Q5 (reward mechanics) is answered in time;
  otherwise pushed to "explicitly deferred" below without blocking launch.

## Explicitly deferred past the 6-week window
- Steel box deposit/loss-prevention system (Q8) — real inventory tracking
  needs its own design pass; a manual box-count spreadsheet is a fine
  stopgap for launch.
- Hard offline-mode guarantees beyond "queue and retry" for the rider app
  (Q9) — revisit if the queue-and-sync approach proves insufficient.
- Advanced rating/ranking algorithm tuning beyond the Phase 3 floor rule.
- Referral program, if Q5 isn't answered in time.

## How the 10 pending questions are handled
None of them block Phase 1. Each lands in a specific later phase (noted
above) as a **configurable placeholder clearly marked not-final** — so the
system is structurally correct and the real value can be dropped in without
re-architecting, once you or the client confirm it. Nothing here is treated
as a confirmed requirement.

## Risks
- **Timeline is tight.** 6 weeks across 3 phases for a 4-role platform is
  realistic only if Phase 1 stays genuinely minimal — any scope creep into
  Phase 1 (e.g. trying to add dietary filters before the skeleton works)
  risks the whole schedule.
- **10 open questions could still change core flows**, not just config
  values — e.g. if the compensation model turns out to require a totally
  different data model than "tag fault + manual approve," Phase 3 work
  could need rework. Flagging this now rather than discovering it in week 5.
- **Web vs. native is foundational** — if you or the client later insist on
  native apps, that's not a tweak, it's a different plan from week 1.

## What I need from you to approve this plan
1. Sign off on **one web app (PWA), 4 role-based views** — or tell me the
   client needs native apps instead.
2. Sign off on the **3-phase sequencing** above, or reprioritize (e.g. if
   referrals or ratings matter more at launch than I've assumed).
3. Confirm it's fine to build with **placeholder defaults** for the 10
   pending questions (each clearly flagged, not final) rather than waiting
   on client answers before starting.
