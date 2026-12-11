---
format: https://specscore.md/feature-specification
status: Draft
---

# Feature: Sneat Work plans: Free, personal Pro and Business

> [SpecsCore.**Studio**](https://specscore.studio): | [Explore](https://specscore.studio/app/github.com/sneat-co/sneat-specs/spec/features/sneat-work-plans?op=explore) | [Edit](https://specscore.studio/app/github.com/sneat-co/sneat-specs/spec/features/sneat-work-plans?op=edit) | [Ask question](https://specscore.studio/app/github.com/sneat-co/sneat-specs/spec/features/sneat-work-plans?op=ask) | [Request change](https://specscore.studio/app/github.com/sneat-co/sneat-specs/spec/features/sneat-work-plans?op=request-change) |
**Status:** Draft
**Source Ideas:** —

## Summary

Sneat Work has three plans: Free, personal Pro and per-active-space Business.
They are priced on **billable actions** (teamwork), not on membership or seats.

- **Free.** Billable actions in 1 work space per calendar month. Joining any
  number of spaces is free.
- **Personal Pro.** €11/month or €99/year, VAT included, owned and paid by the
  person. Billable actions in any number of work spaces and organisations.
- **Business (phase 2).** €33 per active space per month, or €330 per space per
  year, paid by the company. Everyone in a covered space acts freely.

This feature specifies:

- what a work space and a billable action are;
- the Free window and the 9-Free-member cap;
- the server-side, concurrency-safe gate that runs inside every billable write;
- the audit and the monthly counters;
- the upgrade experience and the subscription lifecycle;
- the pricing page and the one canonical pricing source.

Paymentus does all money movement. The rulings and rationale are in
[decision 0008](../../decisions/0008-sneat-work-pricing.md). Umbrella issue:
[sneat-co/backstage#898](https://github.com/sneat-co/backstage/issues/898).

## Problem

The current Sneat Work ladder contradicts the product's proposition, "No
per-seat tax on teamwork":

- per-seat Company pricing;
- 5- and 10-member caps;
- a lifetime deal;
- a USD numeral reused for EUR and GBP;
- no VAT wording.

There is no plan or entitlement record and no server-side limit. Nothing stops
a Free user from doing anything, so there is nothing to upgrade to. The
founder's rulings of 2026-12-11 replace the ladder with plans priced on
billable actions. This feature turns those rulings into checkable requirements,
without adding commercial restrictions the founder did not rule.

## Behavior

### User journeys

The journeys come first (backstage rule `plan-journey-first`). Each step names
its **observable good result**: what must now be true.

#### Journey 1: Ana joins her first team

1. "My manager invited me to Backend. I tapped the link and I'm in."
   *Good result:* Ana is a direct member of Backend. Nothing was asked about
   plans, and nothing was billed.
2. "I posted my standup update."
   *Good result:* the update is saved. Backend is now Ana's free space for this
   calendar month, as her home page shows ("Free: Backend this month").
3. "I can also see what's going on at Acme and in Engineering."
   *Good result:* Ana reads the parent spaces through inherited upward access.
   Reading is unbillable, and her free space is still Backend.
4. Nobody does anything for the rest of the month; Ana keeps posting standups.
   *Good result:* no prompt and no charge. Every update is saved and audited
   with basis `free`.

#### Journey 2: Ana is invited to a second team, then upgrades or waits

1. "Frontend invited me too. I accepted."
   *Good result:* Ana is a direct member of Frontend. The invitation and the
   acceptance were never blocked.
2. "I tried to add a retro item in Frontend."
   *Good result:* the item is not saved. A calm sheet says: "You already work
   in Backend for free this month. Pro lets you work in every team." It
   offers €11/month or €99/year ("save 25%") and "Not now". Ana's typed item
   is still in the box.
3. **Upgrade path.** "I chose yearly and paid."
   *Good result:* Ana returns to the Frontend retro and her item is posted
   without retyping. Her home page shows Pro.
4. **Wait path.** "I chose Not now."
   *Good result:* the sheet closes and Ana's item stays as an unsent draft. She
   can still read Frontend, comment nowhere billable, and act in Backend. On the
   first day of next month, her first billable action decides her free space
   again.

#### Journey 3: a space with more than 9 Free members

1. "We're 9 on Backend, all on Free, and we invited Chloe. She joined."
   *Good result:* Chloe is a member. Joining is never limited.
2. "Chloe posted her first standup of the month."
   *Good result:* it is refused. The sheet explains that a space where people
   collaborate can have 9 Free members, and offers Chloe Pro. Her admins are
   offered Business ("coming soon" in phase 1). The other 9 members, who
   already work here this month, are unaffected.
3. "Dan went Pro, so we're 8 Free plus Dan plus Chloe. Chloe tried again."
   *Good result:* Chloe's standup is saved, because Pro members don't count
   toward the 9.

The same rule at company level: Acme has 300 members and nobody does anything
billable there. *Good result:* nothing is refused and nothing is billed. When a
Free member starts a retro at Acme level, it is refused with the Pro and
Business offer.

#### Journey 4: Ben goes Pro across two organisations

1. "I work in Acme's Platform team and I advise Globex's Data team."
   *Good result:* Ben, on Free, is refused at his first billable action in the
   second organisation this month.
2. "I bought Pro monthly from that prompt."
   *Good result:* the Pro subscription is Ben's, paid by Ben, and sits on his
   Personal Space. Neither Acme nor Globex is billed or even told.
3. "Now I do standups in both, every day."
   *Good result:* every action is allowed with basis `pro`. Ben counts toward
   neither space's 9-Free-member cap.

#### Journey 5: Pro lapses and the user goes back to Free

1. "My card expired and the renewal failed."
   *Good result:* Ben keeps Pro through Stripe's retry window and sees a banner
   with "Update card". Nothing is paused yet.
2. "I didn't fix it." Then nothing happens for the rest of the window.
   *Good result:* when Paymentus reports the subscription ended, Ben is Free.
   He is still a member of every space, and all his data and history are
   intact.
3. "I posted a standup in Platform."
   *Good result:* saved. Platform is now Ben's free space this month. In Data,
   his billable actions are paused: he can read everything, and the prompt
   offers Pro again.

#### Journey 6: a company buys Business (phase 2)

1. "As Acme's owner I bought Business yearly for 5 spaces."
   *Good result:* Paymentus invoices €1,650 (5 × €330) to Acme's business
   details and VAT number. Every space under Acme is covered.
2. "This month standups ran in Backend, Frontend, Data, Platform, Mobile and
   Design, and we held a retro at Acme level."
   *Good result:* 7 active units. 5 are prepaid, and 2 are billed as monthly
   overage at €33 each.
3. "We have 40 Free people in Backend."
   *Good result:* the 9-Free-member cap does not apply in covered spaces, and
   nobody's free space is used up there.

### Terms

- **Space.** A sneat-core-modules Space (`spaces/{spaceID}`).
- **Direct member.** A user whose ID is in the space's own `userIDs`. Inherited
  upward read access does not make anyone a direct member.
- **Work space.** See REQ work-space.
- **Billable action.** See REQ billable-actions.
- **Month.** A calendar month in UTC, written `YYYY-MM` (OQ-3).
- **Free member.** A direct member of a space who, at the moment of the check,
  holds no active Pro.
- **Basis.** Why an allowed billable action was allowed: `free`, `pro` or
  `business`.

### Rulings applied

The rulings are numbered as in
[decision 0008](../../decisions/0008-sneat-work-pricing.md) § Founder rulings
(R1–R20). Superseded ones are not repeated here.

### Work spaces

#### REQ: work-space

A space is a **work space** when its server-side Space record (never a client
brief) satisfies both conditions:

1. its canonical type is `company` or `team`;
2. its `modules` contain the Sneat Work marker.

The marker is PROPOSED as `work` (OQ-1). Sneat Work stamps it server-side when
it creates a space, and `CreateChildSpace` already copies a parent's modules
onto a child, so the marker reaches every department and team.

These never count:

- Sneat Club squads (type `team` with the `sneatclub` marker);
- family, personal, group, club, spot and system spaces;
- a school, venue or community centre registered as `company` by another product
  without the Sneat Work marker.

*Justification.* `team` is shared with Sneat Club squads, and `company` is what
every venue product registers (decision 0006). A type-only rule would bill a
sports coach or a teacher. The client's `work-spaces.ts` grouping is display
logic and must not be the billing rule. A positive marker cannot misfire when a
new product registers a company. Spaces created by sneat.work before the marker
exists are backfilled. Under the rulings there are no existing customers.

### Billable actions

#### REQ: billable-actions

A billable action is one of the following writes, made by a direct member in a
work space. Rulings: R16, plus "Billable" for list and task edits under R18.

| Kind | Endpoints (current routes, re-verified at plan time) |
|---|---|
| `standup` | meetingus scrumus `/v0/scrum/add_task`, `set_task_completion`, `set_metric`, `add_comment` |
| `retro` | meetingus retrospectus `/v0/retrospective/add_retro_item`, `vote_item` |
| `list` | listus list and list-item create, update and delete |
| `task` | task create, update and delete (scrumus tasks are `standup`; any other task module joins this kind) |

Everything else is unbillable (R16):

- join, leave and invitation acceptance;
- admin actions (create, rename, archive, settings, members, roles);
- facilitation (`start_retrospective`, `start_retro_review`, timers,
  `fix_counts`);
- reordering, deleting or moving one's own retro items;
- reactions (`thumb_up_task`);
- every read.

The exact endpoint list is PROPOSED (OQ-2). It lives in the canonical pricing
source (REQ canonical-pricing-source), never scattered in handlers.

A billable action is defined **once**, as the event
`BillableAction{actionID, spaceID, userID, kind, endpoint, at, basis}`. The same
event drives the Free check, the cap, the audit, the counters and, in phase 2,
Business usage. There is no second definition.

#### REQ: joining-never-limited

Joining, creating, leaving and accepting invitations are never refused, delayed
or prompted on plan grounds, at any level and in any number:

- invitations are never blocked;
- the membership-grant paths carry no plan check;
- no plan check runs at invitation acceptance (R16 supersedes the earlier
  "check at acceptance").

Every plan check runs at a billable action.

### The Free plan

#### REQ: free-window

A Free user's **free space** for a month is the first work space where they do
a billable action in that month (R18, "Per calendar month"):

- billable actions in the free space are allowed all month;
- a billable action in any other work space in the same month is refused with
  `pro_required`, unless that space is Business-covered;
- the window resets at the start of every month.

Before any billable action in a month the user has no free space, and their
first billable action sets it. Ruling R14 is honoured: Ana can be a member of
Acme and Backend and stay Free while she only acts in Backend.

#### REQ: free-member-cap

A Free user's **claiming** billable action is refused with `free_member_cap`
when the space has more than 9 Free members (R7, R8, R18 "All Free members",
R19 "Any space with activity"). The claiming action is the one that would make
a space their free space for the month. The rule:

- it applies to every work space at every level, team, department and company,
  when a billable action is attempted;
- it is never checked at join;
- Pro members are not counted (R8);
- Business-covered spaces have no cap.

How the check counts:

- **The count includes the actor.** A Free actor who would be the 10th Free
  member is refused.
- **It is evaluated at the claim only.** A user who already works in the space
  this month is not re-checked when more Free members join later in the month
  (PROPOSED, OQ-4).
- **A Pro actor is never refused by the cap.** Their action is paid for, so a
  Pro actor in a 300-Free-member space is allowed (PROPOSED, OQ-5).

### Pro

#### REQ: pro-entitlement

Personal Pro is a Paymentus G7 `stripesubs` subscription:

- **Price.** €11/month or €99/year, VAT included. Annual is 25% cheaper than
  12 × €11 (€132).
- **Shape.** Quantity 1, owned and paid by the person. `Start.Space` and the
  entitlement space are the user's Personal Space (the DataTug Pro precedent,
  datatug/backend `checkout4datatug/pro_product.go`).
- **Coverage.** Pro is valid in any number of work spaces and organisations.
  It never belongs to an organisation and never changes a space.
- **No Personal Space.** A user whose `GetPersonalSpaceID` returns "" is given
  their Personal Space before checkout starts (PROPOSED, OQ-6).

Pro **holds** while the latest Paymentus fact shows the subscription `active`,
or `past_due` within Stripe's retry window. It also holds while it is
cancel-at-period-end, until `ended`.

#### REQ: sponsored-pro-later

The brief's "organisations sponsor Pro for individual members" is out of scope
for both phases. It is recorded so the entitlement record does not preclude it:
a future `sponsoredBy` field (OQ-14).

### Business (phase 2)

#### REQ: business-coverage

A company buys Business on its company space:

- **Coverage.** It covers that space and every descendant space (department,
  team).
- **Unit.** The unit is any covered work space, at any level, where at least
  one billable action happened in the month (R9, R12, R13, R17).
- **Price.** €33 per active space per month. Yearly is €330 per prepaid space
  place (R10), and active spaces beyond the prepaid places in a month are billed
  that month at €33 each.
- **Inside covered spaces.** Billable actions are allowed with basis
  `business`. They neither set nor use anyone's free space, and the
  Free-member cap does not apply.
- **Money.** Metering, prepaid capacity, overage, invoices and buyer VAT numbers
  are Paymentus's job (`metered-billing`, `buyer-business-billing`). Sneat Work
  only reports "space S was active in month M".
- **Not launched before Paymentus is ready.** Business does not launch before
  both Paymentus features are Stable (R11).

#### REQ: business-usage-report

The first billable action in a covered space in a month creates that space's
month record (REQ billable-action-audit). In the same transaction it enqueues a
Cloud Task named `{spaceID}-{YYYY-MM}`, which reports the unit as active to
Paymentus `metered-billing`. Paymentus ignores a repeated report by itself
(backstage rule `generic-message-dedup`), so Sneat Work keeps no "reported"
store of its own.

### Enforcement

#### REQ: billable-gate-server-side

Every billable action passes one **billable gate** inside the same Firestore
transaction as the write it guards:

- it runs server-side, in the endpoint's sneat-go-mounted backend (backstage
  rule `writes-go-through-sneat-go-endpoints`);
- no client value decides the outcome;
- all of its reads are get-by-ID.

Order of evaluation, stopping at the first that applies:

1. The space is not a work space: not billable. No gate and no audit.
2. Read `users/{uid}`. If Pro holds: allow, basis `pro`.
3. The user's `workPlan.month` is this month and its `freeSpaceID` is this
   space: allow, basis `free`.
4. (Phase 2) The space or an ancestor has Business: allow, basis `business`.
5. The month record shows a free space other than this one: refuse with
   `pro_required`.
6. No free space yet this month: run the cap check (REQ free-member-cap). If it
   passes, claim this space as the free space and allow, basis `free`.
   Otherwise refuse with `free_member_cap`.

The gate is defined once, in Sneat Work's backend, and published to the action
modules (meetingus, listus) as a port that they call with their transaction.
sneat-go only wires it, under backstage rule `sneat-go-wire-and-configure-only`.
A module running in a non-work space gets "not billable" back and pays no extra
read. Where the Sneat Work backend lives is OQ-7.

#### REQ: concurrency-safe

The gate's reads and writes join the billable write's transaction, so Firestore
optimistic concurrency serialises conflicting attempts:

- two concurrent first actions of one Free user in two spaces cannot both
  claim;
- a join that pushes a space past 9 Free members, racing a claim, cannot slip
  past the cap;
- two first actions in a space cannot create its month record twice.

A retried transaction re-reads and re-decides.

### Refusal and upgrade

#### REQ: refusal-response

A refusal is HTTP 403 with a machine code, `pro_required` or `free_member_cap`,
plus the context the client needs:

- the space;
- the user's current free space and month;
- the prices from the canonical source;
- whether Business is on sale (phase 2).

The guarded write is not applied, and no audit or counter is written.

#### REQ: upgrade-keeps-intent

The client keeps the refused action's payload as a local draft:

1. It shows the upgrade sheet: monthly or yearly, the annual saving, and "Not
   now".
2. Checkout goes through the Paymentus G7 card page and returns to the same
   screen.
3. When the user record's live listener shows Pro (the page already listens),
   the client resubmits the action automatically with the same request ID.

Nothing about intent is stored server-side. A failed or abandoned checkout
returns to the screen with the draft intact and no Pro.

#### REQ: switch-free-space

A Free user cannot move their free space within a month. "Switch" means: next
month, the first billable action chooses again. The refusal sheet says so,
with the date the window resets. PROPOSED (OQ-8): a mid-month switch would let a
user collaborate in two spaces in one month for free.

#### REQ: no-aggressive-upselling

- The upgrade sheet appears only in response to a refused billable action the
  user just attempted.
- Never on join, on invitation, on read, by email, by push or on a timer.
- After "Not now", further refusals in the same space in the same month show a
  one-line inline notice with an "Upgrade" link, not the sheet.
- No countdowns, no fake scarcity, and no pre-selected paid option.

### Audit and counters

#### REQ: billable-action-audit

Each allowed billable action writes, in the same transaction as the action
(R20):

1. **An audit record**, append-only. It holds the action ID, user, kind,
   endpoint, space, time, basis and month. The action ID is the request's own
   ID when the endpoint carries one, otherwise a server-generated ID. When the
   request carries an ID, a replayed request finds the record and changes
   nothing.
2. **A per-user-per-space monthly counter**: counts by kind, the first and last
   action time, and the basis.
3. **The space's month record**, on the space's first billable action of the
   month only: first action time and actor. Its existence means "this space was
   active in this month".
4. **The user's current-month summary** on the user record, on the user's first
   action in a space in the month only: the month, the free space and the list
   of spaces acted in.

Reports read these as follows:

- per space per month: the month record, plus a count query over its member
  counters;
- per user per month: the summary (current month) or a collection-group query
  over member counters (history).

The audit and counters are written atomically with the action. A refused action
writes neither.

### Lifecycle

#### REQ: lifecycle-monthly-yearly

Pro is sold monthly at €11 and yearly at €99, both VAT included. The checkout
shows the period, the price, "includes VAT" and the renewal date.

#### REQ: lifecycle-period-change

Monthly to yearly, or yearly to monthly, takes effect **at the next renewal**,
with no proration. It uses Paymentus REQ scheduled-price-change, specified in
`card-subscription-changes` on the paymentus `feature/sneat-app-checkout`
branch (82029ada) and not yet on main. An immediate prorated switch is not
offered (OQ-9). G7 `ChangePrice` refuses an interval change today.

#### REQ: lifecycle-cancel

Cancelling sets cancel-at-period-end (G7 `Cancel`, at period end):

- Pro holds until the period ends, and the user sees "Pro until {date}";
- undoing the cancellation before the end keeps Pro without a new checkout;
- at the end, Paymentus reports `ended` and the user is Free (REQ
  lifecycle-downgrade).

#### REQ: lifecycle-failed-payment

A failed renewal keeps Pro through Stripe's automatic retry window. That window
is configured once for the merchant (paymentus `stripe-settings` §2) and is not
re-implemented here. During it:

- the user sees a banner with "Update card" (G7 `UpdateCard` or
  `HostedInvoiceURL`);
- a successful retry clears the banner;
- when Stripe gives up, Paymentus reports `ended`.

The grace length is whatever `stripe-settings` sets (OQ-10).

#### REQ: lifecycle-refunds

Refund mechanics are Paymentus's: moneymodule `Policy` and `LegSource`, and
`refund-lifecycle`. Sneat Work's commercial terms, PROPOSED (OQ-11):

- no partial refunds for unused time on cancellation;
- refunds where the law requires them (EU consumer withdrawal) or by support
  decision;
- a full refund, or a lost dispute, ends Pro at once, as DataTug's
  `ReversedPayments` does; a reversed refund or a won appeal restores it.

#### REQ: lifecycle-downgrade

When Pro ends, the user becomes Free:

- **Nothing is removed.** No membership, data, history, role, audit record or
  counter is removed or rewritten.
- **The current month's free space.** If the user already acted in exactly one
  work space this month, that space is their free space. Otherwise none is set,
  and their next billable action chooses it (REQ free-window).
- **Paused participation.** In every other work space their billable actions
  are **paused**: reading, joining, leaving and admin still work, and a billable
  action is refused with `pro_required`.

The paused state is derived from the plan and the month summary, never stored
per space, so there is nothing to clean up when Pro returns. PROPOSED (OQ-12):
the state is named "participation paused" in the UI, and it changes nothing on
any membership.

### Hierarchy and the brief's edge cases (§2)

#### REQ: edge-cases

| Case | Rule |
|---|---|
| Direct membership in a non-leaf unit (company, department) | Counts like a team. Billable actions there are billable (R2 "regardless of level", R17, R19). |
| Executives and department managers | No special role. Reading descendants is not possible (access flows upward only, R5). Acting in a parent space needs direct membership there and is billable. |
| Team owners and administrators | Admin actions are unbillable, so an admin who only administers many spaces stays Free. |
| Guests and resource sharing | Core has no guest role. A non-member editing an explicitly shared list in a work space: PROPOSED billable for that person in that space (OQ-13). |
| A team becomes a parent when a sub-team is created | No effect: billing is per space, at any level. |
| Restructuring, merging, moving | Re-parenting and merging are not supported in core today. When added, history stays with the space ID, and Business coverage follows the new ancestors from the next action. |
| Pending invitations | Never blocked, never counted. |
| Switching teams on Free | Monthly window (REQ switch-free-space). |
| Archived spaces and inactive memberships | An archived space accepts no billable writes, so it never bills. An `ex-member` or `excluded` contact is not a direct member and cannot act. |
| Expiry, cancellation, payment failure | REQ lifecycle-*. |
| Upward read access | Reading a parent through upward access is unbillable and never sets a free space (R5, R16). |

### Pricing page and price source

#### REQ: pricing-page

sneat.work gets a standalone pricing page at `/en/pricing/`, and the team
page's `#pricing` section links to it. The page shows:

- **Plans.** Free and Pro side by side. In phase 1, Business appears as one
  line, "Business for companies: coming soon", with a contact link (OQ-15).
- **Periods.** A monthly and yearly toggle, with "save 25%" on yearly.
- **VAT.** "Prices include VAT" next to every price. EUR only.
- **Messages.** "No per-seat pricing", "No minimum number of paid users", "No
  organisation-wide upgrade required" and "Join any number of teams". The page
  never says "unlimited team size" on Free: the 9-Free-member cap applies where
  people collaborate.
- **Worked examples.** Ana (one team, Free), Ben (two organisations, Pro), a
  10th Free member, and a company retro.
- **An FAQ** covering:
  - organisational hierarchies;
  - multiple organisations;
  - what is billable;
  - cancellation and downgrade;
  - VAT.
- **Calls to action.** "Start free" (opens the app) and "Go Pro" (opens the app
  at the upgrade sheet).

The headline is PROPOSED (OQ-16): "Join every team. Work in one free each
month." with "Pro: every team, one subscription." The brief's "One team. Free
forever." is kept only if the founder accepts that it means one *working* space
a month.

Keep it simple: no feature matrix, no enterprise tier, no seat calculator. The
old ladder (`landings/src/data/pricing.ts` and its `@sneat/astro` original) is
removed, not hidden.

#### REQ: canonical-pricing-source

Each value has one source (PROPOSED, OQ-17):

- **Money values** (amount, currency, interval, tax behaviour inclusive):
  Paymentus catalogue rows, retiring `swork_pro_monthly_v1` and the manual
  lifetime price. Two new rows:
  - `swork_pro_monthly_eur_v2`: 1100, EUR, monthly;
  - `swork_pro_yearly_eur_v2`: 9900, EUR, yearly.

  Both are VAT included. Sneat Work's rows are separated from `workSuitePlans()`
  so that chatwright.dev no longer shares its SKU set.
- **Commercial limits** (free spaces per month = 1, Free-member cap = 9, the
  billable endpoint list): one Go file in Sneat Work's backend, read by the gate.
- **The pricing page** reads both at build time: prices from Paymentus `GET
  /config`, limits from a Sneat Work config endpoint.

No price or limit numeral is typed into page copy or app code.

### Money is Paymentus's

#### REQ: money-references

Sneat Work states only its commercial terms: prices, periods, what is billable,
and when Pro holds. Everything else is a reference:

- Pro: G7 `backend/stripesubs` (Start, Terms, Facts, Cancel, `UpdateCard`,
  `HostedInvoiceURL`).
- Period change: `card-subscription-changes` REQ scheduled-price-change (peer
  branch).
- Business: [`metered-billing`](https://github.com/sneat-co/paymentus/tree/main/spec/features/metered-billing)
  and [`buyer-business-billing`](https://github.com/sneat-co/paymentus/tree/main/spec/features/buyer-business-billing).
- Money movement: [`wallet-money-movements`](https://github.com/sneat-co/paymentus/tree/main/spec/features/wallet-money-movements).
- VAT: [`vat`](https://github.com/sneat-co/paymentus/tree/main/spec/features/vat).
  REQ automatic-tax-everywhere is coded on the local paymentus branch
  `automatic-tax-on` (0ccd7bb3) and is not on main yet.
- Event dedup: Paymentus `processedMessages`. The Sneat Work Facts hook adds no
  dedup of its own, and the G7 stale-snapshot guard orders facts.

Sneat Work keeps no balance, ledger, invoice or refund state.

## Storage layout

**PROPOSAL, not approved.** Every record below needs the founder's explicit
approval (backstage rule `storage-layout-needs-human-approval`) before it is
built. The `work` extension ID is itself a proposal: it is not in the
`sneat-go-core/firestorepolicy` registry, which today has `team` but no `work`.

**Reuse considered:**

- **users/{uid}.** It is the only record the sneat.work home page reads, so the
  plan summary goes there (the 1-read rule).
- **The DataTug `proSubscription` / `proStarts` shape.** Reused as-is for Pro.
- **Paymentus records.** Not reused: they hold money, not entitlement, and a
  product never reads them.
- **The listus and meetingus records.** Not reused for counters: their
  documents are many-writer, and counters there would contend.

### Records (phase 1)

**R-A. Pro subscription state** (one per user per mode).
`spaces/{personalSpaceID}/ext/work/proSubscription/{live|test}`. It has the same
fields as DataTug's `ProSubscription`:

```
{ v: 1, spaceId: "p_ana", live: true, ref: "st_7Qk", buyerId: "u_ana",
  planId: "pro", period: "year", subscriptionId: "sub_1Q…",
  stripeStatus: "active", paidUntil: 2027-12-11T09:00Z, endsAt: null,
  lastPaymentFailed: false, stripeObservedAt: 2026-12-11T09:00:02Z,
  reversedPayments: {}, updatedAt: 2026-12-11T09:00:02Z }
```

- **Written by:** the Sneat Work G7 Facts hook, one write per fact.
- **Read by:** the Facts hook only. No hot-path reader.

**R-B. Pro start terms.** `spaces/{personalSpaceID}/ext/work/proStarts/{ref}`,
with DataTug's `ProStart` fields (planId, period, currency, priceId, buyerId,
createdAt).

- **Written by:** the start endpoint, once per checkout.
- **Read by:** the G7 Ready, Terms and Facts hooks.

**R-C. Plan summary on the user record.** A new map field `workPlan` on
`users/{uid}`:

```
workPlan: {
  pro:   { until: 2027-12-11T09:00Z, period: "year", status: "active" },  // absent when not Pro
  month: { id: "2026-12", freeSpaceID: "s_backend", spaceIDs: ["s_backend"] }
}
```

- **Written by:**
  - `pro`: the Facts hook, in the same transaction as R-A;
  - `month`: the billable gate, only on a user's first billable action in a
    space in a month (a few writes per user per month).
- **Read by:**
  - the home page (still 1 read);
  - the gate (1 get-by-ID per billable action);
  - the cap check (for other members' Pro).
- **Size:** `spaceIDs` is bounded by the spaces the user acted in this month.
  It is rewritten at month rollover, not appended to forever.
- **Placement exception:** this is an extension's data on another extension's
  record (userus). It is embedded, not placed at `users/{uid}/ext/work`,
  because the home page must stay at 1 read.

**R-D. Space month record.** `spaces/{spaceID}/ext/work/months/{YYYY-MM}`
(deterministic ID):

```
{ month: "2026-12", firstActionAt: 2026-12-01T08:58Z, firstActionBy: "u_ana",
  firstKind: "standup" }
```

- **Written by:** the gate, once per space per month (create-if-absent).
- **Meaning:** its existence means the space was active that month. Phase 2
  reports usage from its creation (REQ business-usage-report).
- **No per-person list and no counter**, so there is no hot document.

**R-E. Member month counter.**
`spaces/{spaceID}/ext/work/months/{YYYY-MM}/members/{uid}` (deterministic ID):

```
{ userID: "u_ana", month: "2026-12", basis: "free",
  counts: { standup: 19, retro: 4, list: 31, task: 0 },
  firstAt: 2026-12-01T08:58Z, lastAt: 2026-12-11T17:40Z }
```

- **Written by:** the gate, on every allowed billable action. It is an atomic
  increment of `counts.{kind}` plus `lastAt`, with no read needed.
- **One document per person per space per month**, so writers never contend.
- **Queried:**
  - a count over a space's `members` gives participants per month;
  - a collection-group query on `members` by `userID` gives per-user history.

  This needs a collection-group index on (`userID`, `month`).

**R-F. Billable action audit.** `spaces/{spaceID}/ext/work/billableActions/{actionID}`:

```
{ userID: "u_ana", kind: "retro", endpoint: "retrospective/add_retro_item",
  at: 2026-12-11T10:02Z, month: "2026-12", basis: "free",
  expireAt: 2028-12-11T10:02Z }
```

- **Written by:** the gate, once per allowed action (create).
- **Append-only:** never updated.
- **Why a separate collection:** it grows without limit (principle 5).
- **Retention:** PROPOSED, `expireAt` = at + 24 months, removed by a Firestore
  TTL policy (OQ-18).

### Records (phase 2, sketched for approval later)

**R-G. Business subscription and coverage.**
`spaces/{companySpaceID}/ext/work/business/{live|test}`. It holds the
subscription state, like R-A, plus the prepaid place count. The gate checks the
space and its ancestors by ID (ancestor IDs come from sneat-core-modules
`space-hierarchy`), which is depth + 1 reads, only for a Free actor outside
their free space and once per space per month for usage.

### Reads and writes per action

| Action | Reads | Writes |
|---|---|---|
| Open the sneat.work home page | 1 (`users/{uid}`) | 0 |
| Billable action, not in a work space | +0 | +0 |
| Billable action, steady state (the user already acted in this space this month) | +1 (`users/{uid}`, if the endpoint does not already read it) | +2 (R-F create, R-E increment) |
| The user's first billable action in a space this month | +1 (R-D get), plus the cap reads below when claiming as Free | +2 above, +1 (R-C `month`), +1 (R-D create, if first in the space) |
| Cap check (Free claim only) | 0 when the space has ≤ 9 direct members; otherwise up to one `users/{m}` get per member, stopping at the 10th Free member | 0 |
| Refused billable action | as above, up to the refusal | 0 |
| A Pro fact from Paymentus | 2 (R-A, `users/{uid}`) | 2 (R-A, R-C `pro`) |

**Large case.** A 1,000-member company holds a retro with 300 people posting
at once:

- each person writes their own R-E and R-F documents;
- R-D is created once;
- the `users/{uid}` documents are separate;
- no document is written by more than one person.

The worst case for the cap check is a space with hundreds of Pro members and a
few Free ones: up to one read per member, once per Free claimant per month.
It is bounded by the space's own `userIDs`. If this proves costly, OQ-19
proposes a Pro-member counter on the space.

**Approved by:** pending

## Acceptance Criteria

### AC: first-billable-action-sets-free-space (verifies REQ:free-window)

**Scenario:** Ana's first standup of the month
**Given** Ana is a Free direct member of the work space Backend, and her `workPlan.month` is absent or a past month
**When** she posts a standup update in Backend
**Then** the update is saved, `workPlan.month` becomes `{id: <this month>, freeSpaceID: Backend, spaceIDs: [Backend]}`, and an audit record with basis `free` exists

### AC: second-space-asks-pro (verifies REQ:free-window)

**Scenario:** a billable action in a second space in the same month
**Given** Ana's free space this month is Backend, and she is a direct member of the work space Frontend, which has no Business coverage
**When** she adds a retro item in Frontend
**Then** the response is 403 `pro_required` naming Backend as her free space, the retro item is not saved, and no audit or counter is written

### AC: window-resets-monthly (verifies REQ:free-window)

**Scenario:** a new month
**Given** Ana's free space in 2026-12 was Backend
**When** her first billable action in 2027-01 is in Frontend
**Then** it is allowed, and Frontend is her free space for 2027-01

### AC: company-and-team-free (verifies REQ:free-window)

**Scenario:** ruling R14, company and one team
**Given** Ana created Acme and its child team Backend, invited her team to Backend only, and works only in Backend
**When** she and her team post standups and edit lists in Backend all month while Acme has no billable actions
**Then** every action is allowed with basis `free`, and Ana is never prompted

### AC: joining-many-spaces-is-free (verifies REQ:joining-never-limited)

**Scenario:** joining is unlimited
**Given** a Free user whose free space this month is Backend
**When** they accept invitations to five more work spaces and create two of their own
**Then** every acceptance and creation succeeds with no plan check, no prompt and no write to `workPlan`

### AC: invitation-never-blocked (verifies REQ:joining-never-limited)

**Scenario:** inviting a Free user who already works elsewhere
**Given** a Free user who already acted in another work space this month
**When** an admin invites them to Frontend and they accept
**Then** the invitation is created and accepted without refusal

### AC: reading-parent-is-unbillable (verifies REQ:edge-cases)

**Scenario:** inherited upward read
**Given** Ana is a direct member of Backend only, under Engineering under Acme
**When** she reads Acme's and Engineering's spaces through inherited access
**Then** nothing is audited or counted, and her free space is unchanged

### AC: admin-actions-unbillable (verifies REQ:billable-actions)

**Scenario:** an admin across many spaces
**Given** a Free owner of eight work spaces
**When** they rename, archive, invite to and change settings in all eight in one month, without any billable action
**Then** nothing is refused, audited or counted

### AC: non-work-space-not-billable (verifies REQ:work-space)

**Scenario:** a Sneat Club squad and a family list
**Given** a Free user whose free space this month is Backend, and who belongs to a squad (type `team` with the `sneatclub` marker) and a family space
**When** they edit a list in the family space and post a standup in the squad
**Then** both are saved with no gate, no audit and no counter

### AC: tenth-free-member-refused-at-action (verifies REQ:free-member-cap)

**Scenario:** the 10th Free member
**Given** Backend has 9 Free direct members, and Chloe, Free and with no free space this month, joined as the 10th (the join succeeded)
**When** Chloe posts her first standup update of the month in Backend
**Then** the response is 403 `free_member_cap` offering Chloe Pro and the company Business, and the update is not saved

### AC: pro-members-not-counted (verifies REQ:free-member-cap)

**Scenario:** ruling R8, 10 Pro and 9 Free
**Given** a work space with 10 Pro and 9 Free direct members
**When** a Free member who has no free space this month posts their first standup there
**Then** it is allowed with basis `free`

### AC: large-company-retro-refused (verifies REQ:free-member-cap)

**Scenario:** ruling R19, Acme with 300 members
**Given** the company work space Acme has 300 direct members, all Free, no Business, and no billable action yet this month
**When** a Free member who has no free space this month adds a retro item at Acme level
**Then** the response is 403 `free_member_cap`, the sheet offers Pro for the actor and Business for the company, and nothing is saved

### AC: quiet-large-space-is-fine (verifies REQ:free-member-cap)

**Scenario:** members without activity
**Given** Acme has 300 Free direct members
**When** a month passes with no billable action at Acme level
**Then** no refusal occurs, no month record exists for Acme, and Acme is not billable

### AC: pro-across-organisations (verifies REQ:pro-entitlement)

**Scenario:** Ben, Pro in two organisations
**Given** Ben holds Pro and is a direct member of Platform (under Acme) and Data (under Globex)
**When** he posts standups in both on the same day
**Then** both are saved with basis `pro`, neither organisation's records reference his subscription, and neither space counts him toward its cap

### AC: pro-checkout-prices (verifies REQ:lifecycle-monthly-yearly)

**Scenario:** monthly and yearly checkout
**Given** a Free user opens the upgrade sheet
**When** they choose monthly, or yearly
**Then** the card page and the first invoice total €11.00, or €99.00, each stating that VAT is included, and the subscription is G7 quantity 1 on their Personal Space

### AC: upgrade-resumes-action (verifies REQ:upgrade-keeps-intent)

**Scenario:** the refused action resumes after payment
**Given** Ana's retro item in Frontend was refused with `pro_required` and kept as a draft
**When** she completes the Pro checkout and returns
**Then** the retro item is posted without retyping, once, with basis `pro`

### AC: abandoned-upgrade-keeps-draft (verifies REQ:upgrade-keeps-intent)

**Scenario:** an unsuccessful upgrade
**Given** Ana's refused retro item is held as a draft
**When** her card is declined, or she closes the card page
**Then** she returns to the retro with the draft intact, no Pro, and nothing posted

### AC: sheet-not-repeated (verifies REQ:no-aggressive-upselling)

**Scenario:** "Not now" is respected
**Given** Ana dismissed the upgrade sheet in Frontend this month
**When** another billable action of hers in Frontend is refused the same month
**Then** she sees a one-line inline notice with an Upgrade link, not the sheet, and no email or push is sent

### AC: concurrent-first-actions-one-claim (verifies REQ:concurrency-safe)

**Scenario:** two first actions at once
**Given** a Free user with no free space this month, in two work spaces
**When** two billable actions, one in each space, run concurrently
**Then** exactly one is allowed and sets the free space; the other is refused `pro_required` after its transaction retries

### AC: concurrent-join-and-claim (verifies REQ:concurrency-safe)

**Scenario:** a join racing a claim
**Given** a work space with 9 Free direct members
**When** a 10th Free user joins while a Free member with no free space this month makes their first billable action there
**Then** the final state never shows an allowed claim that the cap would refuse against the committed member list

### AC: audit-and-counters-atomic (verifies REQ:billable-action-audit)

**Scenario:** the audit and counters commit with the action
**Given** an allowed billable action
**When** its transaction commits
**Then** the audit record, the member counter increment and (if first) the space month record and the `workPlan.month` update all exist; and when the transaction fails, none of them exists

### AC: replayed-action-counted-once (verifies REQ:billable-action-audit)

**Scenario:** a replayed request with a request ID
**Given** a billable request carrying request ID `r1` was applied
**When** the same request with `r1` is replayed
**Then** the action is not applied again, and the counters do not change

### AC: monthly-counters-report (verifies REQ:billable-action-audit)

**Scenario:** per-space and per-user counts
**Given** a month of billable actions in several spaces
**When** an operator asks for active spaces, participants per space, and a user's spaces and counts per month
**Then** each answer comes from the month records and member counters, without reading the audit records

### AC: period-change-at-renewal (verifies REQ:lifecycle-period-change)

**Scenario:** monthly to yearly
**Given** Ben holds monthly Pro
**When** he switches to yearly
**Then** the switch is scheduled for the next renewal, Pro holds without interruption, and the renewal charges €99.00 with no proration

### AC: cancel-keeps-pro-until-period-end (verifies REQ:lifecycle-cancel)

**Scenario:** cancel at period end
**Given** Ben holds Pro paid until 2027-01-11
**When** he cancels on 2026-12-20
**Then** he holds Pro until 2027-01-11 and sees "Pro until 11 January 2027"; the next day he is Free

### AC: failed-payment-grace (verifies REQ:lifecycle-failed-payment)

**Scenario:** a failed renewal
**Given** Ben's renewal payment fails
**When** Paymentus reports `payment_failed`, and then `updated` with status `past_due`
**Then** Pro still holds, a banner offers "Update card", and Pro ends only when Paymentus reports `ended`

### AC: downgrade-pauses-without-removal (verifies REQ:lifecycle-downgrade)

**Scenario:** Pro ends
**Given** Ben, Pro, acted in Platform and Data this month
**When** Paymentus reports `ended`
**Then** Ben remains a direct member of both, with all data and history intact. His next billable action, in Platform, is allowed and sets Platform as his free space. Billable actions in Data are then refused `pro_required`, while reading Data still works.

### AC: full-refund-ends-pro (verifies REQ:lifecycle-refunds)

**Scenario:** a full refund
**Given** Ben holds yearly Pro
**When** his payment is fully refunded through Paymentus
**Then** Pro stops holding at once, and a reversal of that refund restores it

### AC: fact-replay-no-double-effect (verifies REQ:money-references)

**Scenario:** webhook idempotency
**Given** a Stripe event for Ben's subscription was processed
**When** Stripe redelivers the same event, or an older snapshot arrives late
**Then** Paymentus ignores the resend (`processedMessages`), the stale-snapshot guard drops the older fact, and R-A and `workPlan.pro` are unchanged

### AC: home-page-one-read (verifies REQ:pricing-page)

**Scenario:** the plan shown on the home page
**Given** a signed-in user on the sneat.work home page
**When** the page renders their plan, their free space this month and their spaces
**Then** it has read exactly one Firestore document, `users/{uid}`

### AC: pricing-page-content (verifies REQ:pricing-page)

**Scenario:** the pricing page
**Given** a visitor opens sneat.work `/en/pricing/`
**When** the page renders
**Then** it shows Free and Pro with €11/month and €99/year, a "save 25%" yearly toggle, "Prices include VAT", the worked examples and the FAQ, and nowhere promises unlimited Free team size or shows a per-seat price

### AC: prices-from-canonical-source (verifies REQ:canonical-pricing-source)

**Scenario:** one source of truth
**Given** the Paymentus catalogue row for Pro monthly changes its amount
**When** the pricing page is rebuilt and the upgrade sheet is opened
**Then** both show the new amount with no code change in sneat-work

### AC: business-two-units (verifies REQ:business-coverage)

**Scenario:** ruling R17, standups in a team and retros at company level (phase 2)
**Given** Acme holds Business, and in one month standups happened in Backend and a retro happened at Acme level
**When** the month closes
**Then** Acme is billed 2 active units (2 × €33, or 2 of its prepaid places)

### AC: business-covered-space-no-cap (verifies REQ:business-coverage)

**Scenario:** a covered space with 40 Free members (phase 2)
**Given** Backend is under Acme's Business and has 40 Free direct members
**When** a Free member posts a standup there
**Then** it is allowed with basis `business`, and that member's free space for the month is not set

## Rehearse Integration

Brief §9 maps to the ACs as follows. ✱ marks a scenario that becomes a Rehearse
file. Phase 2 rows run when Business is built.

| Brief §9 test | ACs |
|---|---|
| Free user joining their first team | first-billable-action-sets-free-space ✱, joining-many-spaces-is-free ✱ |
| Free user attempting a second team | second-space-asks-pro ✱, invitation-never-blocked ✱ |
| Inherited organisational memberships | reading-parent-is-unbillable ✱, company-and-team-free ✱ |
| Pro user joining multiple teams | pro-across-organisations ✱ |
| Pro user across multiple organisations | pro-across-organisations ✱ |
| Concurrent membership requests | concurrent-first-actions-one-claim ✱, concurrent-join-and-claim ✱ |
| Successful and unsuccessful upgrades | upgrade-resumes-action ✱, abandoned-upgrade-keeps-draft ✱ |
| Subscription expiration and downgrade | downgrade-pauses-without-removal ✱, cancel-keeps-pro-until-period-end, failed-payment-grace |
| Team hierarchy restructuring | edge-cases table; sneat-core-modules `space-hierarchy` ACs |
| Monthly and annual pricing | pro-checkout-prices ✱, period-change-at-renewal |
| VAT-inclusive checkout | pro-checkout-prices ✱; paymentus `vat` |
| Business VAT registration and reverse charge | paymentus `buyer-business-billing` ACs (phase 2) |
| Payment webhook idempotency | fact-replay-no-double-effect ✱ |
| Server-side entitlement enforcement | tenth-free-member-refused-at-action ✱, large-company-retro-refused ✱, audit-and-counters-atomic ✱ |

A whole-journey end-to-end test walks journeys 1 and 2 in the browser, with no
reload between steps: join, standup, invite to a second team, refused retro,
upgrade in Stripe TEST, and the resumed retro. Rehearse stubs live in `_tests/`.

## Plan (phases and dependencies)

The ordered tasks, their dependencies and the AC each verifies are in the plan
[`sneat-work-pricing`](../../plans/sneat-work-pricing/README.md):

- **Phase 1:** Free and Personal Pro.
- **Phase 2:** Business. It starts only when paymentus `metered-billing` and
  `buyer-business-billing` are Stable (ruling R11).

## Open Questions

Each item is PROPOSED with a recommendation, and none blocks writing code
against the rest except where noted.

- **OQ-1 (blocks phase 1).** Work-space marker. Recommendation: register a
  `work` extension and stamp `work` on spaces created by sneat.work, inherited by
  children. Alternative: reuse the registered `team` extension ID.
- **OQ-2.** The exact billable endpoint list (REQ billable-actions).
  Recommendation: as in the table, with facilitation and reactions unbillable.
- **OQ-3.** Month boundary time zone. Recommendation: UTC, for one rule across
  the fleet and Stripe's metering periods.
- **OQ-4.** Re-check the cap mid-month for users who already work in a space?
  Recommendation: no, checked at the monthly claim only.
- **OQ-5.** May a Pro actor act in a space over the Free-member cap?
  Recommendation: yes, their action is paid. Only Free claimants are refused.
- **OQ-6.** A user with no Personal Space buys Pro. Recommendation: create the
  Personal Space before checkout.
- **OQ-7 (blocks phase 1).** Home of the Sneat Work backend (gate, Pro product,
  limits). sneat-co/sneat-work has no backend today. Recommendation: a new
  `sneat-work/backend` Go module, like `datatug/backend`, wired by sneat-go.
- **OQ-8.** Mid-month switch of the free space. Recommendation: none; the
  window resets monthly.
- **OQ-9.** Immediate prorated monthly-to-yearly upgrade. Recommendation: not
  in phase 1; at renewal only.
- **OQ-10.** Grace length for failed payments. Recommendation: whatever
  paymentus `stripe-settings` §2 sets for the merchant; no Sneat Work timer.
- **OQ-11.** Refund terms. Recommendation: no pro-rata refunds on cancel;
  refunds where the law requires them or by support decision.
- **OQ-12.** Name and scope of the downgrade state. Recommendation:
  "participation paused", derived, never stored, with no membership change.
- **OQ-13.** A non-member editing an explicitly shared list in a work space.
  Recommendation: billable for that person in that space.
- **OQ-14.** Organisation-sponsored Pro (brief §1). Recommendation: later; keep
  room for a `sponsoredBy` field on R-A.
- **OQ-15.** Business on the phase 1 pricing page. Recommendation: one line,
  "coming soon", with a contact link.
- **OQ-16.** Headline. Recommendation: "Join every team. Work in one free each
  month." The brief's "One team. Free forever." misstates the monthly window and
  the cap.
- **OQ-17.** Canonical pricing source. Recommendation: the Paymentus catalogue
  for money values, and the Sneat Work limits file for limits, both read by the
  page at build time.
- **OQ-18.** Audit retention. Recommendation: 24 months by Firestore TTL.
  Counters (R-D, R-E) are kept.
- **OQ-19.** Cap-check cost in Pro-heavy large spaces. Recommendation: accept
  per-member reads at the monthly claim. Add a Pro-member counter only if
  measured cost requires it.
- **OQ-20.** Phase 1 consequence: until Business launches, a space with more
  than 9 Free members cannot host Free members' billable actions.
  Recommendation: accept, and say so in the FAQ.

---
*This document follows the https://specscore.md/feature-specification*
