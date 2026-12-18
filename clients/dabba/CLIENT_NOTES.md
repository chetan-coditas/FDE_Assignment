# Client Notes — Dabba

## What they do (as described)
A marketplace connecting home cooks ("aunties", retired people who cook well
but have no sales channel) with subscribers (office workers, students) who
want home-style daily lunch ("ghar ka khana") without daily ordering effort.

## People on the discovery call (roles inferred from transcript — NOT confirmed)
| Name | Apparent role | Notes |
|---|---|---|
| Aniruddha | Founder / product vision | Speaks for overall vision, pricing, promise to customers |
| Rahul | Operations lead | Owns cook relationships, day-to-day ops, "me and two more" run ops |
| Mitul | Delivery / logistics | Speaks to rider/delivery operations |
| Shatakshi | Finance | Owns reconciliation, joined late, flagged free-trial abuse |
| Vandith | Interviewer (consultant side?) | Asks the discovery questions — role on our side unconfirmed |

**Action:** confirm these roles and who the primary decision-maker/approver
is before relying on this table for sign-off purposes.

## Source material
- `intake/dabba-discovery-call.docx` — original transcript file as received
- `intake/dabba-discovery-call-transcript.txt` — extracted plain text

## Constraints / restrictions for this engagement
- None recorded yet beyond standing workspace rule: use the `chetan-coditas`
  identity only; this repo's git config is set locally (not global) to
  `chetan-coditas <chetan.girase@coditas.com>` to avoid the machine's global
  git identity (`chetan-allhealth`), which belongs to a different account.

## Known issues (tracked, not silently ignored)
- **Dev-environment quirk, not a code bug:** this machine's npm hits a known
  optional-dependency resolution bug (npm/cli#4828) after installing new
  packages — `vitest` fails with "Cannot find native binding" (rolldown).
  Fix each time it recurs: `rm -rf node_modules package-lock.json && npm
  install && npx prisma generate`.
- `npm audit` flags a high-severity ReDoS advisory (GHSA-7589-6fvf-x4pw) in
  `effect`, pulled in transitively by `@prisma/config` → `prisma` CLI. As of
  2026-12-17, this affects every current Prisma release (7.10.1 stable
  through the 8.0.0 release candidates) — there is no fixed version to
  upgrade to yet. It's a **devDependency only** (Prisma CLI tooling used at
  `generate`/`migrate` time), not shipped in the deployed app runtime, and
  the vector requires attacker-controlled template-literal schema input we
  don't expose. `npm audit fix --force` "fixes" it only by downgrading to
  Prisma 6.12.0, which is a real regression, not a real fix — rejected.
  Re-check `npm audit` when Prisma cuts a new release.

## Status
- Phase: **Build** — Phase 1 (walking skeleton), per `docs/plan.md`
- Increment 1 done (commit `d20bde3`): Next.js/Prisma scaffold, Phase 1 DB
  schema + migration, and the cook-capacity-enforcement logic (ADR-004),
  with a passing test suite including a concurrent-signup race-condition
  test. Build/lint/tests all green.
- Increment 2 done (commit `6567131`): daily order generation, rider
  assignment (load-balanced), delivery pickup/deliver lifecycle, and
  weekly payout calculation (commission rate isolated as a named
  placeholder constant, pending open question #7). 23 tests passing.
  Along the way, fixed a real test-isolation bug (parallel test files
  racing against the shared dabba_test database) — see the commit message
  for detail.
- Increment 3 done (commit `6026457`): minimal UI (home, customer, cook,
  rider pages) built and **manually verified end-to-end in a real browser**,
  not just unit tests — subscribe → nightly job → pickup → deliver →
  payout → capacity cap all confirmed working together.
- Two real bugs found and fixed during that walkthrough (not caught by
  unit tests, since they only exercised lib functions directly, not the
  UI layer around them): a `redirect()`-inside-`try/catch` bug, and a
  wrong-Prisma-relation bug that silently showed every cook as having 0
  subscribers. Full detail in the commit message.
- **Phase 1 walking skeleton is now demoable end-to-end**: a person can
  click through subscribe → order generation → delivery → payout, and see
  the capacity cap actually block a 3rd signup at 2/2.
- Increment 4 done (commit `a3ad91c`): phone/OTP login (ADR-02) with
  database sessions. `/`, `/cook/[id]`, `/customer/[id]`, `/rider/[id]`
  all require the matching logged-in user now — manually verified that a
  cook's session can't view a customer's dashboard, and that logging out
  blocks the dashboard URL directly. Every mutating action (subscribe, set
  menu, payout, pickup/deliver) now checks the session too, not just the
  pages linking to them.
- **Decision made without a prior approval round, flagged here for
  visibility:** no SMS provider is integrated (none was ever chosen —
  that's a real open item, see Status below). Login uses a fixed, clearly
  labeled demo code (`123456`) shown on screen instead of a real
  per-request random one, so the two-step phone → code flow is still real
  and testable without inventing SMS infrastructure. Swapping in a real
  provider later only touches one constant (`DEMO_OTP_CODE` in
  `src/lib/session.ts`) — **must happen before any real deployment**, or
  anyone can log in as anyone.
- The old home page (open directory of every user + the nightly-job
  trigger) is now the real login page. That directory and the nightly-job
  trigger (itself a stand-in for a real scheduled job, per ADR-02) moved
  to an unauthenticated `/dev` utility page — clearly bannered, but with
  **no real access control**. Must be removed or gated behind a real ops
  role before any real deployment.
- Increment 5 done (uncommitted at time of writing — see commit after
  this entry): Phase 2's **skip / pause / reroute**, the first of the 5
  Phase 2 features, built in the user's chosen order (skip/pause/reroute →
  dietary tagging → ops dashboard → cook reassignment → group
  subscriptions last). Customers can skip or reroute tomorrow's delivery,
  or pause/resume their subscription indefinitely or until a given date,
  from the customer dashboard — all gated by a cutoff (placeholder: 6pm
  IST the evening before, **not final, pending open question #1**).
  - New `OrderRequest` model records a skip/reroute *intent* for a future
    date, since the cutoff necessarily falls before that date's
    `DailyOrder` row exists (nightly generation happens after the cutoff).
  - **Flagged assumption, not a confirmed business requirement:** a
    `PAUSED` subscription still counts against the cook's daily capacity
    (doesn't free the roster slot for a new signup) — the more
    conservative reading, chosen because nothing in the discovery
    transcript or `requirements-brief.md` answers this specifically.
    Revisit if the client disagrees.
  - **Deliberate design note:** `DailyOrderStatus.REROUTED` is defined in
    the schema but intentionally unused — a rerouted order stays
    `SCHEDULED` with `deliveryAddressOverride` set, because rider
    assignment filters on `status: "SCHEDULED"`; giving reroute its own
    status would have silently excluded those orders from rider
    assignment. See the comment above the enum in `prisma/schema.prisma`.
  - **Real bug found and fixed during manual browser testing** (not
    caught by unit tests, which hadn't covered this exact sequence): the
    cutoff/ownership check originally treated *any* non-`SCHEDULED`
    `DailyOrder` status as "already in progress and locked," which
    incorrectly blocked undoing a skip (or rerouting) once that day's
    order had actually been generated as `SKIPPED` — the normal case once
    the nightly job runs. Fixed to lock only on truly terminal statuses
    (`DELIVERED`, `FAILED`); skip/reroute/cancel now force the order to
    the correct target status regardless of its prior state. Regression
    tests added in `order-requests.test.ts`.
  - Manually verified end-to-end in the browser against the real `dabba_dev`
    database: skip → nightly job generates a `SKIPPED` order (no rider
    assigned) → undo reverts it to `SCHEDULED`; reroute → nightly job
    assigns a rider whose delivery carries the overridden address; pause →
    nightly job generates a `PAUSED`-status order (not `SKIPPED` — kept as
    its own status for UI clarity) → resume restores normal scheduling.
    The cutoff-rejection path itself is covered by unit tests with fake
    timers (`cutoff.test.ts`, `order-requests.test.ts`) rather than by
    forcing the real system clock on a live dev server.
  - Extended the `/dev` utility page's nightly-job trigger with an
    optional date field (defaults to today) so Phase 2's cutoff/next-day
    behavior can be exercised without waiting a real day — a generally
    useful dev tool, not just a one-off test aid.
- Next increment, per the user's confirmed Phase 2 order: **dietary
  tagging**.
- Plan approved 2026-12-17: single PWA (4 role views), 3-phase build.
- All 6 ADRs Accepted 2026-12-17 (see `docs/adr/`).
- **Confirmed: Dabba operates in India** — drives ADR-006 (Razorpay) and
  ADR-002 (phone/OTP auth).
- Tooling note: AWS MCP tools (pricing/IaC) configured but not connected —
  missing `uvx` on this machine; Infrastructure Design will need this fixed
  or will proceed on general AWS knowledge.
- 10 business-logic questions from `docs/requirements-brief.md` remain
  open, handled as flagged placeholders per `docs/plan.md` — not blocking
  Build.
