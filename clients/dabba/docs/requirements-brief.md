# Requirements Brief — Dabba (Home-Cook Subscription Marketplace)

> Source: `intake/dabba-discovery-call-transcript.txt` (discovery call,
> auto-generated transcript). Everything below is drawn directly from that
> call. Nothing here has been assumed or filled in beyond what was said —
> gaps are listed under Open Questions, not guessed at.

## Business context
Home cooks (described as "aunties", retired people who cook well) have no
good channel to sell food. Office workers and students want home-style
("ghar ka khana") lunch daily without the effort of ordering each day.
Dabba is the marketplace connecting the two sides, with a subscription
model so money is collected in advance.

## Desired outcome
Four client-facing/internal surfaces were named as needed:
1. Customer app
2. Cook app
3. Rider (delivery) app
4. Internal ops app/dashboard ("for Rahul's team")

Core promise stated explicitly ("it's on the poster"): **a subscriber is
guaranteed lunch every working day.**

No explicit success metric (adoption %, retention, etc.) was stated on the
call — see Open Questions.

## Scope — functional areas raised on the call

### Customer side
- Discover and subscribe to a nearby cook, monthly, paid in advance.
- Skip a day / pause for holidays / redirect a day's delivery to another
  address — must be requested "in time" (cooks shop for ingredients early,
  so late changes can't be accommodated).
- Customer should only be charged for meals actually received (no charge
  for a skipped/paused day).
- Dietary needs: allergies (e.g. peanut) and preferences (e.g. Jain — no
  onion, no garlic) must be filterable/declarable.
- Group subscriptions: flatmates or a family can share one subscription.
- New customers get a free trial.
- Referral program planned ("bring a friend, get something") — mechanics
  not decided yet.
- If food is late, wrong, or missing, the customer is compensated
  ("fairly" — mechanism undefined, see Open Questions).

### Cook side
- Cook sets a weekly menu and a maximum number of meals they can prepare
  per day/week.
- **Hard constraint, called out explicitly as a past failure:** the
  platform must never commit more orders to a cook than their stated
  capacity. Two cooks were lost in the pilot when this was violated.
- Cook sets and can change their own pricing — platform does not control
  cook pricing.
- Cooks are paid weekly.
- If a cook can't cook on a given day (illness, no gas cylinder, festival,
  etc.), the system needs to reassign the order so the customer still gets
  fed — currently done by manually calling other cooks, which the client
  wants replaced by an automated/systematic process.
- Rating system: better-rated cooks should get more order volume, but new
  cooks need a fair chance to build a track record too (explicit tension,
  not yet resolved into a rule).

### Rider / delivery side
- Riders pick up from multiple kitchens and deliver before lunch.
- Reusable steel delivery boxes are used; the client is currently losing a
  significant number of boxes (no stated process for deposits/return
  enforcement).
- Some office buildings don't allow riders past reception — a real
  operational obstacle to delivery.
- Connectivity dead zones exist at some delivery points (named example: an
  IT park basement) — the rider app reportedly hangs there, leaving the
  rider unsure whether a delivery was successfully marked complete.

### Operations
- Currently run by Rahul plus two others.
- Current issue-detection is reactive and informal (WhatsApp groups) — the
  client wants to know about a problem before the customer has to call in.
- When something goes wrong (late/wrong/missing meal), responsibility is
  disputed between rider and kitchen ("rider will say kitchen gave late,
  kitchen will say rider came late") — the client wants whoever caused the
  issue to bear the cost, but no attribution mechanism exists yet.

### Finance
- Month-end reconciliation across advance payments, refunds, and cook
  payouts is currently manual and unreliable ("last month I was off by, I
  don't even want to say").
- Monetization: a commission is taken on every meal (exact rate not
  stated — transcript says "permission on every meal," almost certainly a
  mis-transcription of "commission").

### Explicitly out of scope
Nothing was explicitly ruled out of scope on this call.

## Constraints
- **Timeline — confirmed 2026-12-17:** 6 weeks from kickoff, target
  **2027-01-28**. Aggressive for 4 surfaces (customer, cook, rider, ops
  apps) — to be scoped accordingly in the Plan phase (e.g. walking-skeleton
  slice first, phased rollout of surfaces).
- **Scale at launch — confirmed 2026-12-17:** 15 cooks, ~2,000 subscribers.
  Resolves the 15-vs-50 contradiction from the call in favor of 15.
- Budget/resourcing: not discussed on this call.
- Compliance/data sensitivity (e.g. payment handling, food safety
  disclosures): not discussed on this call.

## Stakeholders
See `CLIENT_NOTES.md` for the full list and role caveats. In short:
Aniruddha (vision/product), Rahul (operations), Mitul (delivery/logistics),
Shatakshi (finance) spoke on the client side. Decision-maker/approver is
not yet confirmed.

## Confirmed answers
| # | Question | Answer | Confirmed |
|---|---|---|---|
| 1 | Cook count at launch | **15 cooks**, ~2,000 subscribers | 2026-12-17 |
| 2 | Launch deadline | **6 weeks out — 2027-01-28** | 2026-12-17 |

## Open questions
These still need answers — from the client, or from you if you already
know — before we move to the Plan phase:

1. **What counts as "in time" for a skip/pause/reroute request?** (e.g. a
   cutoff time the evening before?)
2. **Compensation mechanism:** what does "fairly compensated" mean in
   concrete terms (credit, refund %, cap)? And what's the actual process
   for attributing fault between rider and kitchen, given both sides blame
   each other?
3. **Cook reassignment logic:** when a cook can't cook, how should a
   replacement cook be selected/notified — same cuisine, nearby, who
   accepts first?
4. **Rating vs. new-cook fairness:** what rule balances "better cooks get
   more orders" against "new cooks need a chance"? (e.g. a minimum order
   floor for new cooks, or a ramp period?)
5. **Referral program mechanics:** reward type/value not decided — needed
   before building the feature.
6. **Free trial abuse:** pilot saw one person use the free trial four
   times. What identity signal (phone number, payment method, device)
   should gate eligibility?
7. **Commission rate/structure:** the per-meal commission percentage or
   flat fee was not stated.
8. **Steel box loss:** is there (or should there be) a deposit, charge, or
   other mechanism to reduce box loss?
9. **Delivery obstacles (reception access, dead zones):** are these purely
   operational problems to work around, or is there an app-side
   requirement (e.g. offline mode / queued sync for dead zones)?
10. **Success metric:** how will Dabba know the product is working —
    retention rate, subscriber growth, on-time delivery rate, something
    else?

## Assumptions
None recorded. Nothing proceeds on an assumed basis until you've reviewed
and either answered the open questions above or explicitly told me to treat
a specific one as an assumption.
