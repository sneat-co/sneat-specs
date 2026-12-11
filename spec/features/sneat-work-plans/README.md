---
format: https://specscore.md/feature-specification
status: Draft
---

# Feature: Sneat Work plans: Free, personal Pro and Business

> [SpecsCore.**Studio**](https://specscore.studio): | [Explore](https://specscore.studio/app/github.com/sneat-co/sneat-specs/spec/features/sneat-work-plans?op=explore) | [Edit](https://specscore.studio/app/github.com/sneat-co/sneat-specs/spec/features/sneat-work-plans?op=edit) | [Ask question](https://specscore.studio/app/github.com/sneat-co/sneat-specs/spec/features/sneat-work-plans?op=ask) | [Request change](https://specscore.studio/app/github.com/sneat-co/sneat-specs/spec/features/sneat-work-plans?op=request-change) |
**Status:** Draft
**Source Ideas:** —

## Summary

A Free user is a member of one team. Membership propagates upward
automatically to the team's parent spaces, and those parents never count.
Joining a second team needs personal Pro: €11/month or €99/year, VAT included.
A company can instead buy Business (phase 2): €33 per active space per month,
or €330 per space place per year.

**Billable actions** (standup updates, retro participation, and list and task
edits) drive three things:

- the Business unit;
- the cap of 9 Free members in any space with activity;
- an audit with monthly counters.

This feature specifies:

- what a work space is, and how memberships are counted;
- the admission policy, which runs when a membership is granted;
- the billable-action gate;
- the storage proposal;
- the upgrade experience and the subscription lifecycle;
- the pricing page and its single price source.

Paymentus does all the money. The rulings are in
[decision 0008](../../decisions/0008-sneat-work-pricing.md). Umbrella:
[sneat-co/backstage#898](https://github.com/sneat-co/backstage/issues/898).

## Problem

The current Sneat Work ladder contradicts "No per-seat tax on teamwork":

- per-seat Company pricing;
- 5- and 10-member caps;
- a lifetime deal;
- one numeral for USD, EUR and GBP;
- no VAT wording.

Nothing records a plan, nothing limits a Free user, and nothing marks a team
as active. The founder's rulings of 2026-12-11 replace the ladder. This
feature turns them into checkable requirements, without adding any commercial
restriction he did not rule.

## Behavior

### User journeys

The journeys come first (backstage rule `plan-journey-first`). Each step names
its **observable good result**.

#### Journey 1: Ana joins her first team

1. "My manager invited me to Backend. I tapped Accept."
   *Good result:* Ana is a direct member of Backend. She is automatically a
   member of Engineering and Acme Ltd as well. No plan question appeared.
2. "I posted my standup update."
   *Good result:* it is saved and audited with basis `free`.
3. "I see Acme's and Engineering's pages too."
   *Good result:* she reads them as an inherited member. Her home page still
   shows one team, Backend, on Free.

#### Journey 2: Ana is invited to a second team

1. "Frontend invited me. The invitation arrived like any other."
   *Good result:* the invitation was created and delivered, never blocked.
2. "I tapped Accept."
   *Good result:* she is not added yet. A calm sheet says: "Free covers one
   team: you're in Backend. Pro lets you join every team." It offers:
   - €11/month or €99/year ("save 25%");
   - "Leave Backend and join Frontend instead";
   - "Not now".

   The invitation stays open.
3. **Upgrade.** "I chose yearly and paid."
   *Good result:* she lands back in Frontend, already a member, without
   tapping Accept again. Her home page shows Pro.
4. **Switch.** "I chose to leave Backend instead."
   *Good result:* she leaves Backend and joins Frontend in one step. Her data
   in Backend stays with Backend.
5. **Not now.**
   *Good result:* nothing changes. She can accept later from the invitation.

#### Journey 3: a space with more than 9 Free members

1. "Backend has 9 Free members. We invited Chloe, a Free user who isn't in any
   other team, and she accepted."
   *Good result:* Chloe is a member. Because Backend has activity this month,
   the inviter and Chloe are told: "Backend now has 10 Free members; teamwork
   here needs Pro members or Business."
2. "Someone posted a standup."
   *Good result:* if they are on Free, it is refused with `free_member_cap`.
   The sheet offers them Pro, and offers the company Business ("coming soon" in
   phase 1).
3. "Dan went Pro."
   *Good result:* Backend has 9 Free members again, and Free members' standups
   are saved.

The same rule at company level: Acme Ltd has 300 members, mostly inherited.
While nobody does anything billable at Acme level, nothing is refused and
nothing is billed. A Free member's retro at Acme level is refused with the Pro
and Business offer.

#### Journey 4: Ben goes Pro across two organisations

1. "I'm in Acme's Platform team. Globex invited me to their Data team; I
   accepted."
   *Good result:* the Pro sheet appears, and the invitation stays open.
2. "I bought Pro monthly."
   *Good result:* the acceptance completes. The subscription is Ben's, on his
   Personal Space, and neither company is billed or told.
3. "I work in both teams every day."
   *Good result:* every action is allowed with basis `pro`. Ben counts toward
   neither space's 9-Free-member cap.

#### Journey 5: Pro lapses

1. "My renewal failed."
   *Good result:* Pro holds through Stripe's retry window, with an "Update
   card" banner.
2. "I didn't fix it."
   *Good result:* when Paymentus reports the subscription ended, Ben is Free. He
   is still a member of Platform and Data, with all data and history intact.
3. "I posted a standup in Platform."
   *Good result:* saved. Platform becomes his active team. Data is
   **suspended** for him: he can read it and leave it, but his billable actions
   there are refused with the Pro offer.

#### Journey 6: a company buys Business (phase 2)

1. "As Acme's owner I bought Business yearly for 5 spaces."
   *Good result:* Paymentus invoices €1,650 to Acme's business details and VAT
   number. Every space under Acme is covered.
2. "This month standups ran in 6 teams, and we held a retro at Acme level."
   *Good result:* 7 active units: 5 prepaid, and 2 billed as monthly overage at
   €33 each.
3. "Our designers on Free are in Backend and in Design."
   *Good result:* memberships of covered spaces don't count toward the Free
   limit, and the cap does not apply in covered spaces.

### Terms

- **Direct member.** A user whose ID is in the space's own `userIDs`.
- **Inherited member.** A direct member of a descendant space. Membership
  propagates upward automatically and is derived, never written into the
  ancestor's `userIDs`. See sneat-core-modules `space-hierarchy-and-admission`.
- **Work space.** See REQ work-space.
- **Counted memberships.** See REQ counted-memberships.
- **Billable action.** See REQ billable-actions.
- **Free member** of a space. A direct or inherited member who holds no active
  Pro.
- **Basis.** Why an allowed billable action was allowed: `free`, `pro` or
  `business`.
- **Month.** A calendar month in UTC, written `YYYY-MM` (OQ-3).

Rulings R1 to R21 are numbered as in decision 0008. R21 is the founder's
correction of 2026-12-11, which reinstates the one-leaf-team Free limit at join.

### Work spaces

#### REQ: work-space

A space is a work space when its server-side record satisfies both:

1. its canonical type is `company` or `team`;
2. its `modules` contain the Sneat Work marker, PROPOSED as `work` (OQ-1).

Sneat Work stamps the marker when it creates a space, and child spaces inherit
modules, so the marker reaches every department and team.

These never count and are never billable:

- Sneat Club squads (`team` with `sneatclub`);
- family, personal, group, club, spot and system spaces;
- companies registered by other products without the marker (schools, venues,
  community centres).

*Why a positive marker.* `team` is shared with Sneat Club, and `company` is what
every venue product registers (decision 0006). The client's grouping in
`work-spaces.ts` is display logic only. Under the rulings there are no existing
customers, so spaces made by sneat.work before the marker exists are
backfilled.

### Free plan

#### REQ: counted-memberships

A user's **counted memberships** are the work spaces where they are a direct
member, with two exclusions (R21):

- **Upward propagation.** Any space that is an ancestor of another of their
  direct work-space memberships is excluded. "If user added to backend and
  automatically propagated upwards the parent spaces does not count."
- **Business (phase 2).** Any space covered by Business is excluded.

In other words, the leaves of the user's own membership tree count. This is the
precise form of "User can have only 1 team (leaf team)", and it is PROPOSED as
the interpretation (OQ-4). The unclear cases resolve as follows (PROPOSED,
OQ-4):

| Case | Counted | Why |
|---|---|---|
| Direct member of Backend only | 1 (Backend) | Acme and Engineering are reached by propagation |
| Direct member of Acme (created it) and Backend under it | 1 (Backend) | Acme is an ancestor of Backend (R14) |
| A direct member of a non-leaf space only, e.g. an executive in Engineering | 1 (Engineering) | it is the leaf of *their* tree |
| An executive directly in Engineering and in Backend under it | 1 (Backend) | Engineering is on Backend's upward path |
| Direct in Engineering and in Marketing (siblings) | 2 → Pro | two separate leaves |
| A company with no teams | 1 (the company) | the company is the leaf |
| A solo company created by the user, and a team in another organisation | 2 → Pro | a solo space still counts (OQ-5 offers the alternative) |
| Backend gets a sub-team the user is not in | 1 (Backend) | the user's tree did not change |

The rule depends only on the user's own direct memberships and the immutable
`ancestorSpaceIDs` on their briefs. Restructuring other people's spaces never
changes it.

#### REQ: free-limit-at-admission

A Free user may have at most **1** counted membership. A membership grant that
would give them a second is refused with `pro_required` (R1, R21).

The grants covered are:

- creating a space;
- accepting an invitation;
- an admin or product adding a member (`EnsureSpaceMember`, SSO membership).

The check runs in the grant's own transaction through the core admission port
(REQ admission-policy). It reads only `users/{uid}`, which every grant path
already reads, and uses these fields of each of the user's space briefs
(`users/{uid}.spaces[*]`):

- `type` and `modules`, to tell work spaces apart;
- `status`, to drop archived spaces (OQ-16);
- `ancestorSpaceIDs`, to drop spaces on another membership's upward path. This
  field is added by core `space-hierarchy-and-admission`.

Brief `status` can lag behind the space by up to one Cloud Task batch (core
REQ brief-status-sync). During that lag, a just-archived space may still count
for a few seconds, which refuses a grant that a retry moments later would
allow. This is accepted.

These grants are always allowed:

- joining or creating a space below or above one's current team, since it does
  not add a counted membership;
- leaving.

#### REQ: invitations-never-blocked

Creating, sending and receiving an invitation is never refused, delayed or
prompted on plan grounds. The check runs only when the invitation is accepted,
and a refused acceptance leaves the invitation open and unconsumed.

#### REQ: switch-team

A Free user who is refused can choose "leave {current team} and join
{new team} instead". The leave and the join run as one operation, in which the
leave runs first and frees the slot. Leaving keeps all of the user's
contributions in the old team. Switching has no limit, because a Free user is
only ever in one counted team at a time.

The last direct member of a space cannot leave it: contactus
`remove_member.go` refuses with "the last member cannot leave the space; delete
the space instead". When the user is the only direct member of their current
team, the switch option is not offered, and the sheet offers Pro only. OQ-23
covers the case where this blocks a Free founder's onboarding.

### Pro

#### REQ: pro-entitlement

Personal Pro is a Paymentus G7 `stripesubs` subscription:

- **Price.** €11/month or €99/year, VAT included. Yearly saves 25% on 12 ×
  €11 (€132).
- **Shape.** Quantity 1, owned and paid by the person. `Start.Space` and the
  entitlement space are the user's Personal Space (the DataTug Pro precedent,
  datatug/backend `checkout4datatug/pro_product.go`).
- **Coverage.** Pro allows any number of counted memberships, in any number of
  organisations, and it never belongs to an organisation.
- **No Personal Space.** A user without one (`GetPersonalSpaceID` returns "")
  is given one before checkout (PROPOSED, OQ-6).

Pro **holds** while the latest Paymentus fact shows the subscription `active`,
or `past_due` within Stripe's retry window. It also holds while it is
cancel-at-period-end, until `ended`.

#### REQ: sponsored-pro-later

Organisation-sponsored Pro (brief §1) is out of scope for both phases. R-A
keeps room for a later `sponsoredBy` field (OQ-14).

### Billable actions

#### REQ: billable-actions

A billable action is one of these writes in a work space, by a direct member or,
PROPOSED (OQ-24), an inherited member (R16, and R18: list and task edits
"Billable"):

| Kind | Endpoints (current routes, re-verified at plan time) |
|---|---|
| `standup` | meetingus scrumus `/v0/scrum/add_task`, `set_task_completion`, `set_metric`, `add_comment` |
| `retro` | meetingus retrospectus `/v0/retrospective/add_retro_item`, `vote_item` |
| `list` | listus list and list-item create, update and delete |
| `task` | task create, update and delete in any other task module |

These are unbillable (R16):

- join and leave;
- admin actions (accept, invite, create, rename, archive, settings, roles);
- facilitation (starting retros, timers, `fix_counts`);
- reactions;
- reorders and moves;
- every read.

The exact endpoint list is PROPOSED (OQ-2), and it lives in the canonical
pricing source.

A billable action is defined once, as the event
`BillableAction{actionID, spaceID, userID, kind, endpoint, at, basis}`. That one
event feeds:

- the cap;
- the audit and counters;
- Business usage.

#### REQ: free-member-cap

A billable action by a **Free** actor in a space is refused with
`free_member_cap` while the space has more than **9 Free members** (R7, R8,
R18 "All Free members", R19 "Any space with activity").

- **Who counts.** Direct members, plus inherited members (PROPOSED, OQ-25), each
  counted once. Pro members are not counted. Counting inherited members is an
  interpretation of R18 "All Free members" and R19 "Any space with activity":
  the founder's example of hundreds of members in a company space only works
  that way, since those members are inherited.
- **Where it applies.** Every work space at every level. Business-covered
  spaces have no cap.
- **When it is checked.** At the billable action, never at join. A company
  with 300 members is fine while nobody acts there.
- **Pro actors.** A Pro actor is not refused (PROPOSED, OQ-7): their action is
  paid.
- **Every Free member is refused, not only the newest.** While the space is
  over the cap, every Free member's billable actions are refused (PROPOSED,
  OQ-8).
- **A warning, not a block.** When a grant pushes a space that had activity
  this month or last month over 9 Free members, the grant still succeeds, and
  the inviter and the joiner see a warning.

#### REQ: billable-gate

Every billable action passes one **billable gate**, inside the same Firestore
transaction as the write it guards:

- it runs server-side, in the endpoint's sneat-go-mounted backend;
- no client value decides the outcome;
- all of its reads are get-by-ID.

The evaluation, in order:

1. The space is not a work space: not billable. No gate and no audit.
2. Read `users/{uid}` and the space's work record (R-D).
3. Pro holds: allow, basis `pro`.
4. (Phase 2) The space or an ancestor has Business: allow, basis `business`.
5. The space is suspended for this user (REQ lifecycle-downgrade): refuse with
   `pro_required`.
6. The space has more than 9 Free members: refuse with `free_member_cap`.
7. Otherwise: allow, basis `free`.

On an allowed action the gate writes the audit and counters (REQ
billable-action-audit) in the same transaction.

The gate is defined once, in the Sneat Work backend (home: OQ-9), and offered as
a port to meetingus and listus. sneat-go only wires it (backstage rule
`sneat-go-wire-and-configure-only`).

### Admission

#### REQ: admission-policy

Sneat Work supplies the policy for the core admission port (sneat-core-modules
`space-hierarchy-and-admission` REQ admission-port). sneat-go wires it. Inside
each grant transaction, for a work space, the policy:

1. refuses a Free user's grant that would add a second counted membership
   (REQ free-limit-at-admission);
2. on success, updates the member counts (R-D) of the space and of each
   ancestor that the user newly reaches. A space the user already reached
   through another membership is not counted twice;
3. on removal (leave, removal by an admin, deletion of a space), applies the
   reverse update.

The policy does nothing for spaces that are not work spaces.

#### REQ: concurrency-safe

The admission check and the counter updates join the grant's transaction, and
the gate joins the billable write's transaction. Firestore's optimistic
concurrency therefore guarantees that:

- two concurrent acceptances by one Free user cannot both succeed;
- a grant racing a billable action is decided against committed counts;
- a retried transaction re-reads and re-decides.

### Refusal and upgrade

#### REQ: refusal-response

A refusal is HTTP 403 with a code, `pro_required` or `free_member_cap`, plus:

- the space;
- the user's counted team;
- the prices from the canonical source;
- whether Business is on sale.

Nothing guarded is written.

#### REQ: upgrade-keeps-intent

The client keeps the refused operation, such as accepting invitation X or
posting a standup draft. It then:

1. shows the sheet with monthly, yearly, the annual saving, "Not now" and,
   for acceptances, "switch" (REQ switch-team);
2. sends the user through checkout on the Paymentus G7 card page, which
   returns to the same screen;
3. when the user record's live listener shows Pro, resubmits the operation
   once, with the same request ID.

Nothing about intent is stored server-side. A failed or abandoned checkout
leaves the invitation open and the draft intact.

#### REQ: no-aggressive-upselling

- The sheet appears only in response to an operation the user just attempted.
- Never on reading, receiving an invitation, by email, by push or on a timer.
- After "Not now", repeated refusals of the same kind in the same space that
  month show a one-line notice with an Upgrade link instead of the sheet.
- No countdowns, no fake scarcity, and no pre-selected paid option.

### Audit and counters

#### REQ: billable-action-audit

Each allowed billable action writes, in its own transaction (R20):

1. **An append-only audit record.** It holds the action ID, user, kind,
   endpoint, space, time, month and basis. The action ID is the request's ID
   when the endpoint has one, and in that case a replay changes nothing.
   Otherwise it is server-generated.
2. **A member month counter**, one per user per space per month, with counts by
   kind and the first and last times.
3. **The space month record**, on the space's first billable action of the
   month: it marks the space active that month, which is the Business unit
   (R12, R13, R17).

Reports read these records as follows:

- **Per space per month:** the month record, plus a count over its member
  counters.
- **Per user per month:** a collection-group query over member counters.

A refused action writes nothing.

#### REQ: business-usage-report

In phase 2, creating a covered space's month record enqueues, in the same
transaction, a Cloud Task named `{spaceID}-{YYYY-MM}`. The task calls Paymentus
`metered-billing` ReportActiveUnit. Paymentus ignores a repeated report itself,
and Sneat Work keeps no store of what it reported.

### Business (phase 2)

#### REQ: business-coverage

A company buys Business on its company space, and it covers that space and
every descendant.

- **Unit.** Any covered work space, at any level, with at least one billable
  action in the month. Standups in Backend and a retro at Acme level bill as 2
  units (R17).
- **Price.** €33 per active space per month. Yearly is €330 per prepaid place
  (R10), with monthly overage at €33.
- **Inside covered spaces:** billable actions are allowed with basis
  `business`, the cap does not apply, and memberships don't count toward anyone's
  Free limit.
- **Money.** Metering, capacity, overage, invoices and VAT numbers are
  Paymentus's (`metered-billing`, `buyer-business-billing`).
- **Launch.** Business does not launch before both Paymentus features are
  Stable (R11).

### Lifecycle

#### REQ: lifecycle-monthly-yearly

Pro is sold monthly at €11 and yearly at €99. The checkout shows the period,
the price, "includes VAT" and the renewal date.

#### REQ: lifecycle-period-change

A switch between monthly and yearly takes effect at the next renewal, with no
proration. It uses Paymentus REQ scheduled-price-change, specified in
`card-subscription-changes` on the paymentus `feature/sneat-app-checkout`
branch (82029ada) and not yet on main. An immediate switch is not offered in
phase 1 (OQ-10).

#### REQ: lifecycle-cancel

Cancelling sets cancel-at-period-end (G7 `Cancel`):

- Pro holds until the period ends, shown as "Pro until {date}";
- undoing the cancellation before the end keeps Pro;
- at the end, `ended` makes the user Free (REQ lifecycle-downgrade).

#### REQ: lifecycle-failed-payment

A failed renewal keeps Pro through the merchant's Stripe retry window (paymentus
`stripe-settings` §2), with an "Update card" banner that uses the G7
card-update and hosted-invoice commands. When Stripe gives up, Paymentus
reports `ended`. Sneat Work keeps no timer of its own (OQ-11).

#### REQ: lifecycle-refunds

Refund mechanics are Paymentus's: the moneymodule refund policy hooks and
`refund-lifecycle`. The commercial terms are PROPOSED (OQ-12):

- no pro-rata refunds when a user cancels;
- refunds where the law requires them, or by support decision;
- a full refund or a lost dispute ends Pro at once, and a reversal restores it,
  as DataTug's `ReversedPayments` does.

#### REQ: lifecycle-downgrade

When Pro ends:

- **Nothing is removed.** No membership, data, role, audit record or counter
  is removed.
- **One active team.** If the user has more than one counted membership, one
  stays **active** and the others become **suspended** for them.
- **Which stays active.** The first counted space where they perform a billable
  action after Pro ends, stored as `workPlan.activeSpaceID`. They can change it
  in settings (PROPOSED, OQ-13: at most once per calendar month).
- **Suspended.** The user can read the space, leave it and do admin actions
  there. Billable actions there are refused with `pro_required`, and so are
  new grants that would add counted memberships.
- **Recovery.** Leaving the extra teams, or Pro returning, clears the
  suspension. It is derived from the plan, the counted memberships and
  `activeSpaceID`, never stored per space.
- **Counts.** The member counts move the user from Pro to Free in every space
  they reach (REQ admission-policy fan-out). This may put a space over the cap,
  which is reported as in REQ free-member-cap.

### The brief's edge cases (§2)

#### REQ: edge-cases

| Case | Rule |
|---|---|
| Direct membership in a non-leaf unit | REQ counted-memberships: it counts unless it is an ancestor of another direct membership of the user. |
| Executives and department managers | No special role: placed directly in Engineering, they count it as their team. As inherited members of Acme, they pay nothing for Acme. |
| Team owners and administrators | Admin actions are unbillable. Creating a second unrelated team adds a counted membership, so it needs Pro (R1). Leaving frees the slot only if another direct member remains, because the last member cannot leave; setting up several sibling teams on Free is OQ-23. |
| Guests and resource sharing | Core has no guest role. A non-member editing an explicitly shared list does not become a member, so nothing is counted. Their edit is billable for that space (OQ-15). |
| A team becomes a parent | The user's counted set changes only if the user joins the sub-team, and then the parent stops counting. |
| Restructuring, merging, moving | Re-parenting and merging are not supported in core. If added, counted sets are recomputed from the new ancestors. |
| Pending invitations | Never blocked and never counted; the check runs at acceptance. |
| Switching teams on Free | REQ switch-team. |
| Archived spaces and inactive memberships | An archived space is excluded from counted memberships (PROPOSED, OQ-16) and accepts no billable writes. `ex-member` and `excluded` contacts are not members. |
| Expiry, cancellation, payment failure | REQ lifecycle-*. |

### Pricing page and price source

#### REQ: pricing-page

sneat.work gets a standalone `/en/pricing/` page, and the team page's
`#pricing` section links to it. The page shows:

- **Plans.** Free and Pro side by side. In phase 1, Business appears as one
  line, "Business for companies: coming soon", with a contact link (OQ-17).
- **Periods.** A monthly and yearly toggle, with "save 25%" on yearly.
- **VAT.** "Prices include VAT" next to every price. EUR only.
- **Messages:**
  - "No per-seat pricing";
  - "No minimum number of paid users";
  - "No organisation-wide upgrade required";
  - "Your team's parent departments and company are included". Upward
    propagation never counts.
- **Worked examples:**
  - Ana: one team, Free;
  - Ben: two organisations, Pro;
  - a 10th Free member;
  - a company-level retro.
- **An FAQ** on hierarchies, multiple organisations, the 9-Free-member rule,
  cancellation and downgrade, and VAT.
- **Calls to action.** "Start free" and "Go Pro".

The page never promises unlimited team size on Free. The headline is PROPOSED
(OQ-18): "One team. Free forever." and "Every team. One Pro subscription." This
is the brief's own wording, which matches R21.

Keep the page simple: no feature matrix, no enterprise tier, no seat calculator.
The old ladder (`landings/src/data/pricing.ts` and its `@sneat/astro` original)
is removed.

#### REQ: home-page-one-read

The sneat.work home page shows the user's plan, their counted team and their
spaces from `users/{uid}` alone: exactly one Firestore document read (founder
rule). Every plan field it needs is embedded in that record (R-C). No feature
in this spec may add a read to the home page.

#### REQ: canonical-pricing-source

Each value has one source (PROPOSED, OQ-19):

- **Money values:** Paymentus catalogue rows.
  - New rows: `swork_pro_monthly_eur_v2` (1100) and `swork_pro_yearly_eur_v2`
    (9900), EUR, VAT included.
  - Retired: `swork_pro_monthly_v1` and the manual lifetime price.
  - Sneat Work is separated from `workSuitePlans()`, which it shares with
    chatwright.dev today.
- **Limits:** one file in the Sneat Work backend, read by the admission policy
  and the gate:
  - 1 counted membership on Free;
  - a cap of 9 Free members;
  - the billable endpoint list.
- **The pricing page** reads both at build time: prices from Paymentus `GET
  /config`, limits from a Sneat Work config endpoint.

No price or limit numeral is typed into copy or code.

### Money references

#### REQ: money-references

Sneat Work states only its commercial terms. Everything else is a reference:

- **Pro:** G7 `backend/stripesubs` (Start, Terms, Facts, Cancel, card update,
  hosted invoice). The G7 funding APIs are being renamed on the unpushed
  `automatic-tax-on` work, so they are not cited by name.
- **Period change:** `card-subscription-changes` REQ scheduled-price-change
  (peer branch).
- **Business:** [`metered-billing`](https://github.com/sneat-co/paymentus/tree/main/spec/features/metered-billing)
  and [`buyer-business-billing`](https://github.com/sneat-co/paymentus/tree/main/spec/features/buyer-business-billing).
- **Money movement:** [`wallet-money-movements`](https://github.com/sneat-co/paymentus/tree/main/spec/features/wallet-money-movements).
- **VAT:** [`vat`](https://github.com/sneat-co/paymentus/tree/main/spec/features/vat)
  REQ automatic-tax-everywhere, pending the paymentus `automatic-tax-on`
  branch. Irish VAT applies to Irish buyers and to EU consumers under the €10k
  threshold, and only places outside every registration get 0%.
- **Event dedup:** Paymentus `processedMessages` and the G7 stale-snapshot
  guard. The Sneat Work Facts hook adds no dedup of its own.

Sneat Work keeps no balance, ledger, invoice or refund state.

## Storage layout

**PROPOSAL, not approved.** Every record below needs the founder's explicit
approval before it is built (backstage rule
`storage-layout-needs-human-approval`). The `work` extension ID is itself a
proposal: the `sneat-go-core/firestorepolicy` registry has `team` but no `work`.

**Reuse considered:**

- **`users/{uid}`.** It is the only record the sneat.work home page reads, so
  the plan summary is embedded there (the 1-read rule).
- **Membership** stays in core (`userIDs`, user briefs). Inherited membership is
  derived (core feature).
- **The DataTug `proSubscription` and `proStarts` shapes** are reused for Pro.
- **Paymentus records** hold money, not entitlement, and products never read
  them.

### Records (phase 1)

**R-A. Pro subscription state.**
`spaces/{personalSpaceID}/ext/work/proSubscription/{live|test}`, with DataTug
`ProSubscription` fields:

```
{ v: 1, spaceId: "p_ana", live: true, ref: "st_7Qk", buyerId: "u_ana",
  planId: "pro", period: "year", subscriptionId: "sub_1Q…",
  stripeStatus: "active", paidUntil: 2027-12-11T09:00Z, endsAt: null,
  lastPaymentFailed: false, stripeObservedAt: 2026-12-11T09:00:02Z,
  reversedPayments: {}, updatedAt: 2026-12-11T09:00:02Z }
```

- **Written by:** the Sneat Work Facts hook, once per fact.
- **Read by:** the Facts hook only.

**R-B. Pro start terms.** `spaces/{personalSpaceID}/ext/work/proStarts/{ref}`,
with DataTug `ProStart` fields.

- **Written by:** the start endpoint, once per checkout.
- **Read by:** the G7 Ready, Terms and Facts hooks.

**R-C. Plan summary on the user record.** A map field `workPlan` on
`users/{uid}`:

```
workPlan: {
  pro: { until: 2027-12-11T09:00Z, period: "year", status: "active" },  // absent when not Pro
  activeSpaceID: "s_platform"                                           // only after a downgrade
}
```

- **Written by:**
  - `pro`: the Facts hook, in R-A's transaction;
  - `activeSpaceID`: the gate, or the user's settings.
- **Read by:**
  - the home page (still exactly 1 read);
  - the admission policy and the gate, which read `users/{uid}` anyway.
- **Placement exception:** this is an extension's data on the userus record,
  embedded rather than placed at `users/{uid}/ext/work`, so that the home page
  stays at 1 read.

**R-D. Space work record.** `spaces/{spaceID}/ext/work` (one document per work
space, deterministic):

```
{ memberCounts: { free: 9, pro: 3 }, lastActiveMonth: "2026-12" }
```

- **Written by:**
  - the admission policy: increments on grants and removals for the space and
    newly reached ancestors;
  - the Pro fan-out (the Facts hook moves 1 between `free` and `pro` in each
    space the user reaches);
  - the gate: `lastActiveMonth` on the space's first billable action of the
    month.
- **Read by:** the gate, 1 get-by-ID per billable action.
- **Contention:** every join anywhere under a company increments the company's
  record. Joins are human-paced, but a bulk onboarding of hundreds per minute
  could exceed Firestore's sustained 1 write/second per document. OQ-20
  proposes sharding the counter if measured.

**R-E. Space month record.**
`spaces/{spaceID}/ext/work/months/{YYYY-MM}`:

```
{ month: "2026-12", firstActionAt: 2026-12-01T08:58Z, firstActionBy: "u_ana", firstKind: "standup" }
```

- **Written by:** the gate, once per space per month, created when R-D's
  `lastActiveMonth` is older.
- **Meaning:** its existence makes the space active that month.

**R-F. Member month counter.**
`spaces/{spaceID}/ext/work/months/{YYYY-MM}/members/{uid}`:

```
{ userID: "u_ana", month: "2026-12", basis: "free",
  counts: { standup: 19, retro: 4, list: 31, task: 0 },
  firstAt: 2026-12-01T08:58Z, lastAt: 2026-12-11T17:40Z }
```

- **Written by:** the gate, as an atomic increment per allowed action, with no
  read.
- **One document per person**, so it never contends.
- **Needs** a collection-group index on (`userID`, `month`).

**R-G. Billable action audit.**
`spaces/{spaceID}/ext/work/billableActions/{actionID}`:

```
{ userID: "u_ana", kind: "retro", endpoint: "retrospective/add_retro_item",
  at: 2026-12-11T10:02Z, month: "2026-12", basis: "free", expireAt: 2028-12-11T10:02Z }
```

- **Written by:** the gate, created once per allowed action. Append-only.
- **Why a separate collection:** it grows without limit.
- **Retention:** PROPOSED, 24 months through a Firestore TTL policy on
  `expireAt` (OQ-21).

### Records (phase 2, sketched)

**R-H. Business subscription.**
`spaces/{companySpaceID}/ext/work/business/{live|test}`. It holds the
subscription state and the prepaid places. Coverage is checked by ID on the
space and its ancestors (depth + 1 reads), only for a non-Pro actor and for
membership counting.

### Reads and writes per action

| Action | Reads | Writes |
|---|---|---|
| Home page | 1 (`users/{uid}`) | 0 |
| A grant into a work space (create, accept, add) | +0 (`users/{uid}` and the space are read already) | +1 R-D increment per newly reached space (≤ depth + 1) |
| A refused grant | +0 | 0 |
| Removal (leave, removal by an admin) | +0 | +1 R-D decrement per space no longer reached |
| Billable action in a non-work space | +0 | +0 |
| Billable action | +1 (R-D), plus `users/{uid}` if the endpoint does not read it | +2 (R-G, R-F), +2 on the space's first action of the month (R-E, R-D) |
| Refused billable action | as above, up to the refusal | 0 |
| A Pro fact | 2 (R-A, `users/{uid}`) | 2 (R-A, R-C), plus a fan-out of 1 R-D write per reached space, in Cloud Task batches beyond 400 |

**Large case.** A 1,000-member company holds a retro with 300 people posting
at once:

- each person writes only their own R-F and R-G documents;
- R-E is created once;
- R-D is read by everyone but written once.

A user in 50 teams under 10 organisations has about 70 reached spaces, so a Pro
start or lapse costs about 70 R-D writes.

**Approved by:** pending

## Acceptance Criteria

### AC: first-team-free (verifies REQ:free-limit-at-admission)

**Scenario:** Ana joins her first team
**Given** Ana is Free with no work-space memberships, and is invited to Backend under Engineering under Acme
**When** she accepts
**Then** she is a direct member of Backend and an inherited member of Engineering and Acme, and no plan check refuses her

### AC: second-team-needs-pro (verifies REQ:free-limit-at-admission)

**Scenario:** acceptance of a second team
**Given** Ana is Free and a direct member of Backend
**When** she accepts an invitation to Frontend, a sibling of Backend
**Then** the response is 403 `pro_required`, she is not added, and the invitation stays open

### AC: second-team-created-needs-pro (verifies REQ:free-limit-at-admission)

**Scenario:** ruling R1, creating a second team
**Given** Ana is Free and a direct member of Backend
**When** she creates a new root company Globex
**Then** creation is refused with `pro_required`

### AC: propagation-never-counts (verifies REQ:counted-memberships)

**Scenario:** parent spaces don't count
**Given** Ana is Free and a direct member of Backend
**When** she is also added directly to Engineering, Backend's parent
**Then** the grant succeeds, and her counted memberships stay [Backend]

### AC: company-and-team-free (verifies REQ:counted-memberships)

**Scenario:** ruling R14, a solo company and its team
**Given** Ana is Free
**When** she creates Acme and then Backend under it, and invites her team to Backend
**Then** both creations succeed, and her counted memberships are [Backend]

### AC: siblings-count-twice (verifies REQ:counted-memberships)

**Scenario:** an executive in two departments
**Given** a Free executive who is a direct member of Engineering
**When** they accept an invitation to Marketing, Engineering's sibling
**Then** the response is 403 `pro_required`

### AC: invitation-never-blocked (verifies REQ:invitations-never-blocked)

**Scenario:** inviting a Free user who is already in a team
**Given** Ana is Free and in Backend
**When** an admin of Frontend invites her
**Then** the invitation is created and delivered without any plan check

### AC: switch-team (verifies REQ:switch-team)

**Scenario:** leave and join instead of upgrading
**Given** Ana's acceptance of Frontend was refused with `pro_required`
**When** she chooses "Leave Backend and join Frontend instead"
**Then** she is no longer a direct member of Backend, she is a direct member of Frontend, her Backend contributions remain, and no step is refused

### AC: pro-across-organisations (verifies REQ:pro-entitlement)

**Scenario:** Ben, Pro in two organisations
**Given** Ben holds Pro and is a direct member of Platform (Acme)
**When** he accepts Data (Globex) and posts standups in both
**Then** everything is allowed with basis `pro`, and neither organisation's records reference his subscription

### AC: non-work-space-not-counted (verifies REQ:work-space)

**Scenario:** squads and families don't count
**Given** Ana is Free and in Backend
**When** she joins a Sneat Club squad and a family space and edits lists in both
**Then** both joins succeed, and the edits are saved with no gate, audit or counter

### AC: admin-actions-unbillable (verifies REQ:billable-actions)

**Scenario:** admin work
**Given** a Free owner of Backend
**When** they rename it, invite to it and change its settings
**Then** nothing is audited or counted

### AC: tenth-free-member-cap (verifies REQ:free-member-cap)

**Scenario:** the 10th Free member
**Given** Backend has 9 Free members and activity this month, and Chloe (Free, in no other team) accepts an invitation
**When** a Free member then posts a standup in Backend
**Then** the acceptance has succeeded with a warning, and the standup is refused with `free_member_cap`, offering Pro and Business

### AC: pro-members-not-counted (verifies REQ:free-member-cap)

**Scenario:** ruling R8, 10 Pro and 9 Free
**Given** a work space with 10 Pro and 9 Free members
**When** a Free member posts a standup
**Then** it is allowed with basis `free`

### AC: large-company-retro-refused (verifies REQ:free-member-cap)

**Scenario:** ruling R19, Acme with 300 members
**Given** the company work space Acme has 300 Free members, mostly inherited, and no Business
**When** a Free member adds a retro item at Acme level
**Then** it is refused with `free_member_cap`, the sheet offers the actor Pro and the company Business, and nothing is saved

### AC: quiet-large-space-is-fine (verifies REQ:free-member-cap)

**Scenario:** members without activity
**Given** Acme has 300 Free members
**When** a month passes with no billable action at Acme level
**Then** nothing is refused, no month record exists for Acme, and Acme is not billable

### AC: concurrent-acceptances (verifies REQ:concurrency-safe)

**Scenario:** two acceptances at once
**Given** a Free user in no team, with open invitations to two sibling teams
**When** both acceptances run concurrently
**Then** exactly one succeeds, and the other is refused with `pro_required` after its transaction retries

### AC: counts-follow-grants (verifies REQ:admission-policy)

**Scenario:** distinct inherited counting
**Given** Ana (Free) is in Backend under Engineering under Acme
**When** she also joins Engineering directly, and later leaves Backend
**Then** Engineering's and Acme's free counts rise by 1 only for her first grant, and after she leaves Backend they keep counting her through Engineering

### AC: upgrade-resumes-acceptance (verifies REQ:upgrade-keeps-intent)

**Scenario:** a successful upgrade
**Given** Ana's acceptance of Frontend was refused
**When** she completes the Pro checkout
**Then** she is a member of Frontend without tapping Accept again, and the acceptance ran once

### AC: abandoned-upgrade-keeps-invitation (verifies REQ:upgrade-keeps-intent)

**Scenario:** an unsuccessful upgrade
**Given** Ana's acceptance was refused
**When** her card is declined, or she closes the card page
**Then** the invitation is still open, and she has no Pro

### AC: sheet-not-repeated (verifies REQ:no-aggressive-upselling)

**Scenario:** "Not now" is respected
**Given** Ana dismissed the sheet in Frontend this month
**When** the same kind of refusal recurs there this month
**Then** she sees a one-line notice, not the sheet, and no email or push is sent

### AC: audit-and-counters-atomic (verifies REQ:billable-action-audit)

**Scenario:** the audit commits with the action
**Given** an allowed billable action
**When** its transaction commits, or fails
**Then** on commit, the audit record, the counter increment and (if first) the month record all exist; on failure, none does

### AC: replayed-action-counted-once (verifies REQ:billable-action-audit)

**Scenario:** a replayed request
**Given** a billable request with request ID r1 was applied
**When** it is replayed with r1
**Then** nothing is applied or counted again

### AC: monthly-counters-report (verifies REQ:billable-action-audit)

**Scenario:** reports
**Given** a month of activity
**When** an operator asks for the active spaces, the participants per space, and one user's spaces and counts
**Then** each answer comes from the month records and member counters, without reading the audit records

### AC: pro-checkout-prices (verifies REQ:lifecycle-monthly-yearly)

**Scenario:** checkout
**Given** the upgrade sheet
**When** the user chooses monthly, or yearly
**Then** the first invoice totals €11.00, or €99.00, stating that VAT is included, on a quantity-1 G7 subscription on their Personal Space

### AC: period-change-at-renewal (verifies REQ:lifecycle-period-change)

**Scenario:** monthly to yearly
**Given** Ben holds monthly Pro
**When** he switches to yearly
**Then** the change is scheduled for renewal, Pro is uninterrupted, and the renewal charges €99.00 with no proration

### AC: cancel-keeps-pro-until-period-end (verifies REQ:lifecycle-cancel)

**Scenario:** cancel at period end
**Given** Ben holds Pro paid until 2027-01-11
**When** he cancels on 2026-12-20
**Then** he holds Pro until 2027-01-11, and is Free afterwards

### AC: failed-payment-grace (verifies REQ:lifecycle-failed-payment)

**Scenario:** a failed renewal
**Given** Ben's renewal fails
**When** Paymentus reports `payment_failed`, then `past_due`
**Then** Pro holds, the banner offers "Update card", and Pro ends only on `ended`

### AC: downgrade-suspends-without-removal (verifies REQ:lifecycle-downgrade)

**Scenario:** Pro ends
**Given** Ben, Pro, is a direct member of Platform and of Data
**When** Paymentus reports `ended`, and he then posts a standup in Platform
**Then** both memberships, and his data, remain; Platform is active; in Data his billable actions are refused with `pro_required` while reading and leaving still work

### AC: full-refund-ends-pro (verifies REQ:lifecycle-refunds)

**Scenario:** refund
**Given** Ben holds yearly Pro
**When** his payment is fully refunded through Paymentus
**Then** Pro stops holding at once, and a reversal of the refund restores it

### AC: fact-replay-no-double-effect (verifies REQ:money-references)

**Scenario:** webhook idempotency
**Given** a Stripe event for Ben's subscription was processed
**When** it is redelivered, or an older snapshot arrives late
**Then** Paymentus ignores the resend, the stale guard drops the old fact, and R-A, R-C and R-D are unchanged

### AC: home-page-one-read (verifies REQ:home-page-one-read)

**Scenario:** the plan on the home page
**Given** a signed-in user
**When** the sneat.work home page renders their plan, their counted team and their spaces
**Then** exactly one Firestore document has been read: `users/{uid}`

### AC: pricing-page-content (verifies REQ:pricing-page)

**Scenario:** the pricing page
**Given** a visitor opens `/en/pricing/`
**When** it renders
**Then** it shows Free and Pro, €11/month and €99/year, a "save 25%" toggle, "Prices include VAT", the examples and the FAQ, and no per-seat price and no promise of unlimited Free team size

### AC: prices-from-canonical-source (verifies REQ:canonical-pricing-source)

**Scenario:** one source
**Given** the Paymentus catalogue amount for Pro monthly changes
**When** the page is rebuilt and the sheet opened
**Then** both show the new amount with no code change in sneat-work

### AC: business-two-units (verifies REQ:business-coverage)

**Scenario:** ruling R17 (phase 2)
**Given** Acme holds Business, and in one month standups happened in Backend and a retro at Acme level
**When** the month closes
**Then** Acme is billed 2 active units

### AC: business-covered-not-counted (verifies REQ:business-coverage)

**Scenario:** covered memberships (phase 2)
**Given** Backend and Design are under Acme's Business, and a Free designer is in Backend
**When** the designer accepts Design and posts in both
**Then** the acceptance succeeds, both posts are allowed with basis `business`, and no cap applies

## Rehearse Integration

Brief §9 maps to the ACs as follows. ✱ marks a Rehearse scenario. Phase 2 rows
run with Business.

| Brief §9 test | ACs |
|---|---|
| Free user joining their first team | first-team-free ✱ |
| Free user attempting a second team | second-team-needs-pro ✱, second-team-created-needs-pro ✱, invitation-never-blocked ✱, switch-team ✱ |
| Inherited organisational memberships | propagation-never-counts ✱, company-and-team-free ✱, counts-follow-grants ✱ |
| Pro user joining multiple teams | pro-across-organisations ✱ |
| Pro user across multiple organisations | pro-across-organisations ✱ |
| Concurrent membership requests | concurrent-acceptances ✱ |
| Successful and unsuccessful upgrades | upgrade-resumes-acceptance ✱, abandoned-upgrade-keeps-invitation ✱ |
| Subscription expiration and downgrade | downgrade-suspends-without-removal ✱, cancel-keeps-pro-until-period-end, failed-payment-grace |
| Team hierarchy restructuring | REQ edge-cases; core `space-hierarchy-and-admission` ACs |
| Monthly and annual pricing | pro-checkout-prices ✱, period-change-at-renewal |
| VAT-inclusive checkout | pro-checkout-prices ✱; paymentus `vat` |
| Business VAT registration and reverse charge | paymentus `buyer-business-billing` ACs (phase 2) |
| Payment webhook idempotency | fact-replay-no-double-effect ✱ |
| Server-side entitlement enforcement | second-team-needs-pro ✱, tenth-free-member-cap ✱, large-company-retro-refused ✱, audit-and-counters-atomic ✱ |

A whole-journey browser end-to-end test walks journeys 1 and 2 with no reload
between steps:

1. accept;
2. post a standup;
3. receive a second invitation;
4. accept, and be refused;
5. upgrade in Stripe TEST;
6. land in Frontend already a member.

**Stubs are not scaffolded yet.** `specscore rehearse new` v0.65.6 reads this
repository's AC headings' "(verifies …)" suffix as part of the AC ID, so it
would write malformed `Verifies:` lines. The stubs follow once the CLI strips
the suffix.

## Plan (phases and dependencies)

The ordered tasks are in the plan
[`sneat-work-pricing`](../../plans/sneat-work-pricing/README.md):

- **Phase 1:** Free and Personal Pro.
- **Phase 2:** Business. It starts when paymentus `metered-billing` and
  `buyer-business-billing` are Stable (R11).

## Open Questions

Every item is PROPOSED, with a recommendation.

- **OQ-1 (blocks phase 1).** The work-space marker. Recommendation: register a
  `work` extension, stamp it when sneat.work creates a space, and let children
  inherit it.
- **OQ-2.** The exact billable endpoint list. Recommendation: as in REQ
  billable-actions.
- **OQ-3.** The month's time zone. Recommendation: UTC, matching Stripe
  metering periods.
- **OQ-4 (blocks phase 1).** Is the counted-memberships rule (the leaves of the
  user's membership tree) the founder's meaning of "1 team (leaf team)",
  including the table of unclear cases? Recommendation: yes. It also closes the
  loophole that a structural-leaf rule leaves open for direct memberships of
  non-leaf spaces.
- **OQ-5.** Should a solo space (the user is its only member) never count, as
  R15 suggested? Recommendation: no. It counts like any other, for one simple
  rule with no third-party effects: someone joining a solo space would
  otherwise push its owner over the limit inside another person's acceptance.
- **OQ-6.** A user with no Personal Space buys Pro. Recommendation: create it
  before checkout.
- **OQ-7.** May a Pro actor act in a space over the cap? Recommendation: yes.
- **OQ-8.** Who is refused when a space goes over the cap? Recommendation:
  every Free actor in it, with a warning at the grant that pushed it over.
  Consequence: one extra Free join, or one member's Pro lapsing, stops every
  Free member of a 9-person team until someone leaves or goes Pro.
  Alternative: refuse only the Free members beyond the 9 earliest, which needs
  join times per member and keeps the existing nine working.
- **OQ-9 (blocks phase 1).** Home of the Sneat Work backend (policy, gate, Pro
  product, limits). sneat-co/sneat-work has none. Recommendation: a new
  `sneat-work/backend` Go module, like `datatug/backend`, wired by sneat-go.
- **OQ-10.** An immediate prorated upgrade from monthly to yearly.
  Recommendation: not in phase 1.
- **OQ-11.** The grace length. Recommendation: the merchant retry window in
  `stripe-settings`.
- **OQ-12.** Refund terms. Recommendation: no pro-rata refunds; refunds as the
  law requires or by support decision.
- **OQ-13.** Changing the active team after a downgrade. Recommendation: at
  most once per calendar month.
- **OQ-14.** Organisation-sponsored Pro. Recommendation: later.
- **OQ-15.** A non-member editing a shared list. Recommendation: billable for
  the space; never counted as a membership.
- **OQ-16.** Should archived spaces count? Recommendation: no.
- **OQ-17.** Business on the phase 1 page. Recommendation: "coming soon" with a
  contact link.
- **OQ-18.** The headline. Recommendation: the brief's "One team. Free forever."
  with "Every team. One Pro subscription."
- **OQ-19.** The canonical pricing source. Recommendation: the Paymentus
  catalogue for money values, and the Sneat Work limits file for limits, both
  read at build time.
- **OQ-20.** R-D counter contention under bulk onboarding. Recommendation: one
  document now, with a sharded counter only if measured.
- **OQ-21.** Audit retention. Recommendation: 24 months by TTL, keeping the
  counters.
- **OQ-22.** Phase 1 consequence: a space with more than 9 Free members cannot
  host Free members' billable actions until Business launches. Recommendation:
  accept, and say so in the FAQ.

- **OQ-23 (blocks phase 1).** A Free founder sets up Acme, then Backend, then
  Frontend. Frontend is refused, because Backend and Frontend are two counted
  memberships. She cannot leave Backend while she is its only member, and the
  sneat.work onboarding path runs into this. Options:
  - (a) A space whose only direct member is the user does not count for them.
    When a second direct member joins, the joiner's grant is checked as usual,
    and the creator is never refused inside someone else's acceptance: if she
    is then over the limit, her extra teams become suspended for her (as after
    a downgrade), and she is told. This needs a direct-member count in R-D,
    read once per direct work space at admission.
  - (b) Free admins may create child teams without joining them. This needs a
    core "create without joining", and admin rights over children without
    membership, which conflicts with R5 (no downward access).
  - (c) Keep the rule: she deletes or hands over Backend, or goes Pro.

  Recommendation: (a), which matches R14 ("as long as user adds other users only
  to a team") and keeps third parties unblocked.
- **OQ-24.** May inherited members perform billable actions in ancestors, such
  as a retro at company level? R5 ruled on access direction; the founder's R17
  example ("retros on company level") implies team members take part at
  company level. Recommendation: yes, member-level writes; never admin.
- **OQ-25.** Does the 9-Free-member cap count inherited members?
  Recommendation: yes. R19's company example needs it, and a company space with
  hundreds of members has almost no direct members.

---
*This document follows the https://specscore.md/feature-specification*
