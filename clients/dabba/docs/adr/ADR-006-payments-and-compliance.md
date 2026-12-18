# ADR-006: Payments provider & compliance approach

**Status:** Accepted
**Date:** 2026-12-17

## Context
Dabba needs recurring subscription billing (charged in advance, but only
for meals actually received — per the requirements brief), refunds for
compensation cases, and weekly cook payouts. **Confirmed 2026-12-17: Dabba
operates in India.**

## Decision
Use a third-party payment processor with strong UPI AutoPay / recurring
mandate support — Razorpay — rather than building card/UPI handling
in-house. Dabba's own systems never store raw card numbers or UPI
credentials — only tokenized references returned by Razorpay's SDK.
Refunds and compensation payouts route through Razorpay's refund APIs
rather than manual bank transfers.

## Alternatives considered
1. **Stripe** — excellent globally, but historically weaker UPI/India-
   specific recurring-payment support than India-focused processors.
   Rejected given the confirmed India market.
2. **Build custom payment/card handling** — rejected outright: unnecessary
   PCI-DSS compliance burden and security risk for a 6-week MVP with no
   clear benefit over a processor's SDK.
3. **Chosen: Razorpay, with UPI AutoPay for recurring subscriptions.**

## Consequences
- Faster, safer payment integration; Dabba stays out of PCI-DSS scope for
  card data by never touching raw card numbers.
- Compensation/refund flows (ADR-003's Incident model) can call Razorpay's
  refund API directly rather than needing a manual bank-transfer process.
- Razorpay account/API-key setup becomes a real prerequisite for the
  Phase 3 payments work in `plan.md` — needs a Razorpay business account
  before that phase starts (client-side action, not something I can do for
  them).

## Approval
- Proposed by: Claude (FDE partner)
- Approved by (client/user): chetan-coditas
- Date approved: 2026-12-17
