---
format: https://specscore.md/feature-specification
status: Draft
---

# Feature: Sneat Work plans: Free, personal Pro and Business

> [SpecsCore.**Studio**](https://specscore.studio): | [Explore](https://specscore.studio/app/github.com/sneat-co/sneat-specs/spec/features/sneat-work-plans?op=explore) | [Edit](https://specscore.studio/app/github.com/sneat-co/sneat-specs/spec/features/sneat-work-plans?op=edit) | [Ask question](https://specscore.studio/app/github.com/sneat-co/sneat-specs/spec/features/sneat-work-plans?op=ask) | [Request change](https://specscore.studio/app/github.com/sneat-co/sneat-specs/spec/features/sneat-work-plans?op=request-change) |
**Status:** Draft
**Source Ideas:** —

## Summary

A Free user collaborates in **one team**, their **active space**:

- Their team's parent spaces are included: they can read them, and they never
  count.
- Spaces where they are the only member (setup spaces) don't count either.
- Joining a second team that has other members needs personal Pro: €11/month
  or €99/year, VAT included.
- Free billable work (standups, retros, lists, tasks) happens only in the
  active space.
- A space keeps working for its first 9 Free members by join order. Pro members
  are never counted or refused.

A company can instead buy Business (phase 2):

- €33 per active space per month, or €330 per space place per year;
- covered spaces have no Free limit and no cap.

This feature specifies:

- what a work space is, and one decision table for counting, admission,
  billable work, downgrade and the home page;
- the admission policy that runs at every membership grant, removal and status
  change;
- the billable-action gate at the common module write point, with its audit and
  monthly counters;
- the Pro lifecycle bound to the subscription, its period and its payments;
- TEST and LIVE isolation;
- the cutover of existing spaces, the storage proposal, the pricing page and
  its price contract.

Paymentus does all the money. The rulings are in
[decision 0008](../../decisions/0008-sneat-work-pricing.md) (R1 to R27). The
platform prerequisite is sneat-core-modules `space-hierarchy-and-admission`.
Umbrella: [sneat-co/backstage#898](https://github.com/sneat-co/backstage/issues/898).

## Problem

The current Sneat Work ladder contradicts "No per-seat tax on teamwork":

- per-seat Company pricing;
- 5- and 10-member caps;
- a lifetime deal;
- one numeral for USD, EUR and GBP;
- no VAT wording.

Nothing records a plan, nothing limits a Free user, and nothing marks a team as
active. The founder's rulings of 2026-12-11 replace the ladder. This feature
turns them into checkable requirements, without adding any commercial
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
   *Good result:* saved and audited with basis `free`. Backend is her active
   space.
3. "I opened Acme's page."
   *Good result:* she reads Acme's and Engineering's pages. Her home page shows
   one team, "Backend · Engineering · Acme", on Free.

#### Journey 2: Ana is invited to a second team

1. "Frontend invited me."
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
   tapping Accept again.
4. **Switch.** "I chose to leave Backend instead."
   *Good result:* one server operation leaves Backend and joins Frontend. If the
   invitation has just expired, she stays in Backend. Her contributions in
   Backend stay with Backend.
5. **Not now.**
   *Good result:* nothing changes.

#### Journey 3: Ana sets up her company (R22)

1. "I created Acme, then Backend and Frontend under it."
   *Good result:* all three are created on Free. Spaces where she is the only
   member don't count.
2. "I invited Chloe and Dan to Backend; they accepted."
   *Good result:* Backend is now Ana's one team, and her active space.
3. "I invited Erin to Frontend; she accepted."
   *Good result:* Erin is admitted, because her own plan decides that.
   Ana is told: "Frontend now has other members. On Free you work in one team:
   Backend. Frontend is paused for you until you go Pro." She can still
   invite, rename and manage Frontend; her own standups there need Pro.

#### Journey 4: more than 9 Free members (R23)

1. "Backend has 9 Free members. Chloe's colleague Gus, on Free, accepted an
   invitation."
   *Good result:* Gus is a member. He and the inviter are told: "Backend has
   10 Free members. The first 9 to join keep working on Free; Gus needs Pro to
   post here."
2. "Gus posted a standup."
   *Good result:* refused with `free_member_cap`. The sheet offers Gus Pro, and
   offers the company Business ("coming soon" in phase 1). The first nine are
   never interrupted.
3. "Hana, one of the first nine, went Pro."
   *Good result:* the 10th Free member by join order, Gus, can now post.

#### Journey 5: a company-level retro (R24, R26)

1. "Acme runs a company-wide retro. Ana, on Free, adds an item."
   *Good result:* refused with `pro_required`. "On Free you collaborate in one
   team, Backend. Company-level retros need Pro, or Business for Acme."
2. "Ben, who has Pro, adds an item."
   *Good result:* saved. Acme becomes an active space this month (a Business
   unit if Acme has Business).

#### Journey 6: Ben goes Pro across two organisations

1. "I'm in Acme's Platform team. Globex invited me to Data; I accepted."
   *Good result:* the Pro sheet appears, and the invitation stays open.
2. "I bought Pro monthly."
   *Good result:* the acceptance completes. The subscription is Ben's, on his
   Personal Space, and neither company is billed or told.
3. "I work in both teams and post in both companies' retros."
   *Good result:* every action is allowed with basis `pro`. Ben counts toward no
   space's Free-member cap.

#### Journey 7: Pro lapses

1. "My renewal failed."
   *Good result:* Pro holds through the retry window, with an "Update card"
   banner.
2. "I didn't fix it."
   *Good result:* when Paymentus reports the subscription ended, Ben is Free. He
   is still a member of Platform and Data, with all data intact.
3. "I posted a standup in Platform."
   *Good result:* saved. Platform becomes his active space; Data is paused for
   him. If Platform already has 9 Free members who joined after him, he takes
   his join-order place and the newest Free member is told they are now
   beyond the first 9.

#### Journey 8: a company buys Business (phase 2)

1. "As Acme's owner I bought Business yearly for 5 places."
   *Good result:* Paymentus invoices €1,650 (VAT included) to Acme's business
   details. Every space under Acme is covered from that moment.
2. "This month standups ran in 6 teams, and we held a retro at Acme level."
   *Good result:* 7 active units: 5 prepaid, and 2 billed as overage at €33
   each, €66 in total.
3. "Our designers on Free are in Backend and in Design."
   *Good result:* covered memberships don't count toward the Free limit, and
   covered spaces have no cap.

### Terms

- **Direct member.** A user whose ID is in the space's own `userIDs`.
- **Inherited member.** A direct member of a descendant, in a tree with
  `inheritUpward` (core `space-hierarchy-and-admission`). Derived, never
  written into the ancestor.
- **Work space.** See REQ work-space.
- **Solo space.** A work space whose only direct member is the user (R22).
- **Lowest membership.** A direct membership of a space that is not an
  ancestor of another of the user's direct work-space memberships (R27).
- **Counted memberships.** See REQ counted-memberships.
- **Active space.** See REQ active-space.
- **Billable action.** See REQ billable-actions.
- **Basis.** Why an allowed billable action was allowed: `free`, `pro` or
  `business`.
- **Mode.** `live` or `test`: the payment mode of the serving host (REQ
  test-live-isolation).
- **Month.** A calendar month in UTC, written `YYYY-MM`.

### Decision table

One table drives creation, admission, the billable gate, downgrade and the home
page. It applies to a user on Free in the request's mode. Pro users are never
limited, and Business-covered spaces never count.

| The user's relation to work space S | Counts toward the 1 Free team? | Free billable work in S? | Home page shows |
|---|---|---|---|
| Lowest direct membership; S has another direct member | **yes** | yes, if S is the active space and the user is within S's first 9 Free members (R23) | "Your team" |
| Solo space (R22) | no | only while the user has **no** counted membership, and only in one solo space (the active one) | "Setting up" |
| Direct member of an ancestor of another of their spaces (R27) | no | no, as for inherited (R26) | as parent of their team |
| Inherited member (R5, R26) | no | no: Pro or Business only | as parent of their team |
| Covered by Business (phase 2) | no | yes, basis `business`, no cap | "Covered by {company}" |
| S archived | no | no writes at all | "Archived" |
| Counted, but not the active space (after a downgrade, a restore, or a solo space getting members) | yes | no: **paused** until Pro, or until the user leaves their other teams | "Paused" |

- **Creation.** A new space is solo, so creating one is never refused on plan
  grounds (R22).
- **Admission.** A grant is refused when it would raise the user's counted
  memberships above 1 (R2, R21).
- **Downgrade.** It keeps every membership; counted spaces other than the
  active one are paused.

### Work spaces

#### REQ: work-space

A space is a work space when its server-side record satisfies both:

1. its canonical type is `company` or `team`;
2. its `modules` contain `work`, which Sneat Work stamps at creation (core REQ
   one-transaction-registration) and children inherit.

These never count and are never billable:

- Sneat Club squads;
- family, personal, group, club, spot and system spaces;
- companies registered by other products.

Sneat Work roots also get `inheritUpward: true`. The `work` marker cannot be
added to an existing space except by the cutover (REQ cutover).

### Counting and admission

#### REQ: counted-memberships

A user's **counted memberships** (per mode) are their direct work-space
memberships, excluding:

- solo spaces (R22: "Solo spaces don't count");
- direct memberships of an ancestor of another of their direct work-space
  memberships (R27: "One");
- archived spaces;
- Business-covered spaces (phase 2).

They are stored on the user record as `workPlan.{mode}.countedSpaceIDs` (R-C).
The policy maintains them at every grant, removal, status change, solo↔shared
transition and coverage change. Admission therefore reads only `users/{uid}`
for the user's own state, and never relies on brief `status`, which can lag.

#### REQ: free-limit-at-admission

A grant that would raise a Free user's counted memberships above **1** is
refused with `pro_required` (R1, R2, R21). The grants checked are:

- accepting an invitation;
- an admin or product adding a member (`EnsureSpaceMember`, SSO membership);
- a switch.

**Creating a space never adds a counted membership** (it is solo), so it is
never refused on plan grounds (R22).

These grants are always allowed:

- joining a descendant of a counted team: the descendant replaces it (R27);
- joining an ancestor of a counted team;
- leaving.

**SSO.** A refused SSO membership grant logs the user in without that
membership. It shows "Your organisation added you to {space}; Free covers one
team", with the Pro sheet.

#### REQ: setup-spaces

When a second direct member joins a solo space S, S starts to count for its
existing member, the creator C (R22). In the joiner's grant transaction the
policy:

1. checks the **joiner** as usual (REQ free-limit-at-admission);
2. never refuses because of C. If C is Free and now has more than one counted
   membership, C's active space stays where it is, and S is paused for C;
3. writes C's user record (`countedSpaceIDs`), C's R-W `counted` flag and S's
   R-D counts, and notifies C.

When members leave and S has only one direct member again, S stops counting for
that member, in the leaver's removal transaction. The prepare phase reads C's
user record by ID; the space's `userIDs` names C.

#### REQ: active-space

A Free user's **active space** (per mode) is the one space where they may do
billable work (R26: "Free = one active space"):

- **Exactly 1 counted membership:** that space. It is set as `activeSpaceID`
  whenever the counted set goes from 0 to 1.
- **0 counted memberships:** the first lowest solo space where they perform a
  billable action. A solo space that has someone else's activity is not solo,
  so this covers only setting up alone.
- **More than 1 counted membership:** `activeSpaceID` if it is among them.
  Otherwise, the first counted space where they perform a billable action.

The user can change their active space in settings, at most once per calendar
month (PROPOSED, OQ-13). Pro users and covered spaces ignore it.

#### REQ: invitations-never-blocked

Creating, sending and receiving an invitation is never refused, delayed or
prompted on plan grounds. The check runs only at acceptance, and a refused
acceptance leaves the invitation open and unconsumed (core REQ
refused-invite-stays-open).

#### REQ: switch-team

"Leave {current team} and join {new team} instead" is one server call to core
`SwitchTeam{inviteID, leaveSpaceID}`. It is atomic: if the invitation expired
or was revoked, or the user is the last member of the current team, nothing
changes and the user keeps their team.

When the current team is solo (it doesn't count), the sheet never offers a
switch, because acceptance is not refused.

#### REQ: admission-policy

Sneat Work registers the core admission policy for the `work` marker, wired by
sneat-go. A host that serves Sneat Work without it fails at startup (core REQ
policy-required-for-marked-spaces).

- **`Admit` (prepare phase, reads only).** It reads `users/{uid}`, the space,
  S's R-D, the user's R-W in S, and for a solo space the creator's user record.
  It decides per REQ free-limit-at-admission, then returns updates for:
  - the user's `countedSpaceIDs`;
  - `activeSpaceID` when it goes from 0 to 1;
  - the R-W document (`joinedAt` = now; `counted`; basis per mode);
  - R-D counts and `firstFree` (REQ free-member-cap);
  - the user's direct ancestor memberships that stop counting (R27);
  - the setup transition (REQ setup-spaces).
- **`Removed`.** It applies the reverse, using the recorded R-W basis, never
  the current plan. The removal and its counter update therefore agree even
  while a plan change is still fanning out.
- **`StatusChanged`.**
  - Archive: S leaves every member's counted set.
  - Restore: S re-enters; a Free member with more than one counted membership
    has S paused (REQ active-space).

  It never refuses.

Inherited members are never written to R-W or R-D. Under R26 they cannot do
Free billable work in an ancestor, so no count of theirs is needed there.

#### REQ: concurrency-and-convergence

- **Grants and removals for one user** read and write `users/{uid}` in their
  transactions, so they serialize. Two concurrent acceptances by one Free user
  cannot both succeed.
- **A plan change** is written once to R-A and R-C by the Facts hook.
  `WorkPlanSync` tasks then apply it to every counted space, in batches of at
  most 200 spaces per transaction. Each batch:
  - re-reads the user's current plan, and that space's R-W and R-D;
  - changes only spaces whose recorded basis differs from the current plan.

  The sync is therefore idempotent under task retries. It converges to the
  latest plan whatever order the tasks arrive in, and a task for an old fact
  does nothing.
- **Lazy convergence at the actor.** The billable gate reads the actor's user
  record and R-W, and applies the same correction in its own transaction. A
  user's own action is always decided on their current plan.
- **Accepted lag.** Until the sync reaches space S, other members' cap
  decisions in S use the previous count. This is bounded by the task time
  (seconds). It errs toward allowing after a lapse, and toward refusing for a
  few seconds after someone goes Pro. Nothing is written on a stale decision
  that a later correct decision cannot undo.

### Pro

#### REQ: pro-entitlement

Personal Pro is a Paymentus G7 `stripesubs` subscription:

- **Price.** €11/month or €99/year, VAT included.
- **Shape.** Quantity 1, owned and paid by the person. `Start.Space` and the
  entitlement space are the user's Personal Space (the DataTug Pro precedent).
  A user without one gets it before checkout (OQ-6).
- **Coverage.** Pro allows any number of counted memberships, and billable work
  in every space the user is a direct or inherited member of (R24). It never
  belongs to an organisation.

Pro **holds** in a mode when all of these are true for the user's **current
subscription** (R-A `subscriptionId`; a fact about any other subscription
applies only if that subscription was created later, and then replaces it):

1. the status is `active`; or `past_due` within the retry window; or
   cancel-at-period-end before `current_period_end`;
2. the payment for the current service period has not been fully refunded or
   lost in a dispute.

A refund or dispute of an earlier period's payment does not change access.
Server decisions test this rule, never `until > now`, so renewal webhook lag
never removes Pro.

#### REQ: test-live-isolation

Every entitlement projection and count carries its mode:

- R-A and R-H are per-mode documents;
- R-C is `workPlan.live` and `workPlan.test`;
- R-D counts, `firstFree`, coverage and reports are per mode;
- R-W basis is per mode.

A host serves exactly one mode: production `live`; staging and the emulator
`test`. It reads and writes only that mode. A TEST fact never changes a LIVE
projection, and the reverse holds too. The production home page reads only
`users/{uid}` and uses `workPlan.live`.

#### REQ: sponsored-pro-later

Organisation-sponsored Pro (brief §1) is out of scope for both phases (OQ-14).

### Billable actions and the gate

#### REQ: billable-actions

A billable action is a persisted content change in a work space, by a domain
operation (R16, R18). The classification is PROPOSED (OQ-2):

| Domain | Billable operations (current meetingus and listus routes, re-verified at plan time) |
|---|---|
| Standup | scrumus add_task, set_task_completion, set_metric, add_comment, thumb_up_task, reorder_task, delete_task |
| Retro | retrospectus add_retro_item, vote_item, move_retro_item, delete_retro_item |
| Lists | listus list and list-item create, update, delete, reorder, move |
| Tasks | every task create, update, delete, reorder and move in any other module, found by the classification guard |

These are unbillable:

- join and leave;
- admin: accept, invite, create, rename, archive, settings, roles;
- facilitation: start_retrospective, start_retro_review, timers, fix_counts;
- every read.

The table lives in the canonical limits file. It defines one event,
`BillableAction{mutationID, spaceID, actorID, operation, kind, at, basis}`, which
feeds the cap, the audit and counters, and Business usage.

**Shared resources.** A user who is not a member and edits a list shared into a
work space performs a billable action in that space. It is allowed only with
Pro, or when the space is covered by Business; otherwise it is refused with
`pro_required` (PROPOSED, OQ-15). This prevents shared lists from bypassing the
one-team limit.

#### REQ: gate-at-common-write-point

The gate runs at the one place every module write in a space passes: the
`dal4spaceus` module space worker, through a core `WriteClassifier` port:

- Each module registers every write operation it exposes with its kind:
  billable `standup`, `retro`, `list` or `task`; or `unbillable`.
- In a work space, an unregistered operation is refused with
  `operation_unclassified` (fail closed).
- A guard test enumerates every HTTP route of every module mounted on the
  Sneat Work host. It fails when a write route has no classification.

So a new endpoint cannot bypass the cap, the audit or Business usage.

#### REQ: billable-gate

Every billable action in a work space passes the gate, inside the write's own
transaction, server-side, with no client value deciding the outcome.

**Reads first.** One `GetMulti`, before any write:

- `users/{actor}`;
- R-D of S;
- R-W of S for the actor;
- R-G for the mutation;
- R-F for the actor and month.

The module worker has already read the space.

**Then, in order:**

1. **Not a work space:** no gate, no audit.
2. **State not initialized** (R-D missing): refused with
   `work_state_uninitialized` (REQ cutover).
3. **Replay.** R-G exists with the same payload hash: return the original
   result, with no write. It exists with a different hash: 409
   `mutation_id_conflict`.
4. **Billing scope**, independent of the actor's plan. If R-D shows Business
   coverage in this mode, the action is reported (REQ business-usage-report).
5. **Pro holds** for the actor: allow, basis `pro`.
6. **Covered by Business:** allow, basis `business`.
7. **Free actor, and S is not their active space** (an ancestor, a paused team,
   or a solo space while they have a counted team): refuse `pro_required`.
   The offer is Pro, plus Business when S is a company or an ancestor.
8. **Free actor beyond S's first 9 Free members** (REQ free-member-cap):
   refuse `free_member_cap`.
9. **Otherwise:** allow, basis `free`.

On allow, the gate writes the audit and counters (REQ billable-action-audit),
plus any lazy-convergence correction, in the same transaction. A refusal writes
nothing.

The gate's home is the Sneat Work backend (OQ-9). It is offered as a port, and
sneat-go only wires it.

#### REQ: free-member-cap

In a work space, a Free member's billable actions are refused once **more than
9** Free members count S, and they are not among the **first 9 by join order**
(R7, R8, R18, R23: "Only the newest").

- **Who is counted.** Users for whom S is a counted membership, active or
  paused (PROPOSED, OQ-25). Inherited members are never counted, because they
  cannot do Free billable work in S (R26). Pro members are not counted.
- **Join order.** The time the user's direct membership of S was granted (R-W
  `joinedAt`). For a solo space's creator, it is the creation time.
- **Pro actors** are never refused. The cap blocks only the Free members beyond
  the first 9, whoever triggers the activity.
- **Covered spaces** have no cap.
- **First 9.** R-D keeps `firstFree.{mode}`, at most 9 `{uid: joinedAt}`
  entries, maintained in the same transactions as the counts:
  - **A counted Free member is added** (grant, setup transition, Pro lapse,
    restore): they enter if `firstFree` has fewer than 9 entries, or if they
    joined before its newest entry, which is then evicted.
  - **A member of `firstFree` leaves, goes Pro or stops counting:** they are
    removed. A `PromoteFree` task named `{spaceID}-{mode}-{n}` queries R-W for
    counted Free members ordered by `joinedAt`, limit 9, outside any
    transaction, then rewrites `firstFree` in a transaction that re-reads those
    documents by ID.

    Until it runs (seconds), the next member in join order is refused. This
    errs toward refusing.
- **Warning, not block.** A grant that makes a space's count of Free members
  exceed 9 succeeds. The inviter and the new member are told that the new
  member's billable work needs Pro.

#### REQ: ancestor-posting

An inherited member, or a direct member of an ancestor (R27), may do
member-level billable work in an ancestor only with Pro, or when the ancestor
is covered by Business (R24 as narrowed by R26: "Free = one active space"). The
action makes the ancestor an active space this month. A Free actor's attempt is
refused with `pro_required`, with the Pro and Business offer.

Admin actions in an ancestor need direct membership with the role (core REQ
inherited-rights-allowlist).

### Refusal and upgrade

#### REQ: refusal-response

A refusal is HTTP 403 with a code (`pro_required`, `free_member_cap`), plus:

- the space;
- the user's active space;
- the prices from the canonical source;
- whether Business is on sale.

Nothing guarded is written.

#### REQ: upgrade-keeps-intent

The client keeps the refused operation, such as accepting invitation X or a
standup draft, with its mutation ID. It then:

1. shows the sheet: monthly, yearly, the annual saving, "Not now", and for
   acceptances "switch";
2. sends the user through the G7 card page, which returns to the same screen;
3. when `workPlan.{mode}.pro` appears on the user record's live listener,
   resubmits the operation once, with the same mutation ID.

A failed, abandoned or 3DS-declined checkout leaves the invitation open and the
draft intact.

#### REQ: no-aggressive-upselling

- The sheet appears only in response to an operation the user just attempted,
  or once when a space is paused for them (REQ setup-spaces).
- Never on reading, on receiving an invitation, by email, by push or on a
  timer.
- After "Not now", repeated refusals of the same kind in the same space that
  month show a one-line notice with an Upgrade link instead of the sheet.
- No countdowns, no fake scarcity, and no pre-selected paid option.

### Audit and counters

#### REQ: billable-action-audit

Each billable operation carries a client-generated **mutation ID**:

- generated once per user intent, and reused on every retry of it;
- refused with 400 when missing.

The audit key is `sha256(actorID | operation | mutationID)`. It is scoped to
the actor and the operation, so two users can never collide. It is bound to a
hash of the payload (REQ billable-gate, step 3). Domain request identity is
allowed by backstage rule `generic-message-dedup`.

Each allowed action writes, in its own transaction (R20):

1. **R-G**, an append-only audit record, created once;
2. **R-F**, the actor's counter for the month. It was read first, so
   `firstAt` is kept and `counts.{kind}` and `lastAt` are set;
3. on the space's first billable action of the month, **R-E** is created and
   R-D's `lastActiveMonth` is set. This is what makes S an active space that
   month (R12, R13, R17).

Monthly totals per space are computed outside transactions, for reports only:

- **participants** = the number of R-F documents;
- **actions** = the sum of their `counts`, by aggregation query.

Per user: a collection-group query on `workMemberMonths` by `(userID, month)`.
Active spaces in a month: a collection-group query on `workSpaceMonths` by
`month`.

### Business (phase 2)

#### REQ: business-coverage

A company buys Business on its company space. It covers that space and every
descendant from the purchase time until the subscription ends.

- **Unit.** Any covered work space with at least one billable action in the
  month. Standups in Backend and a retro at Acme level bill as 2 units (R17).
- **Price.** €33 per active space per month. Yearly is €330 per prepaid place
  (R10), with overage at €33.
- **Inside covered spaces.** Every member's billable action is allowed with
  basis `business`, there is no cap, and covered memberships don't count
  toward anyone's Free limit.
- **Mirrors.** A `CoverageSync` task writes coverage into each covered space's
  R-D. It lists descendants by an `ancestorSpaceIDs array-contains` query
  outside any transaction, and updates each space in its own transaction.
  Members' `countedSpaceIDs` and `coveredSpaceIDs` are recomputed by
  `WorkPlanSync`.
- **Money.** Prepaid capacity, metering, overage, invoices and VAT numbers
  belong only to Paymentus (`metered-billing`, `buyer-business-billing`). R-H
  holds only the entitlement fields the gate needs.
- **Launch.** Business does not launch before both Paymentus features are
  Stable (R11).

#### REQ: business-usage-report

Billing scope is decided by the gate's step 4, before the actor's plan is
considered, so a covered space with only Pro activity is billed.

On a covered space's first billable action in a month, for the current
subscription generation (R-D `reported.{mode}` ≠ `{month, generation}`), the
gate:

1. **before commit**, enqueues a `ReportActiveUnit` Cloud Task. Its name is a
   hash of `(mode, spaceID, month, generation)`, it carries `occurredAt`, and
   it has a 60-second delay;
2. sets `reported.{mode}` in its transaction.

When the task runs, it re-reads R-E and R-D and reports to Paymentus only if
the transaction committed. Otherwise it does nothing. Nothing is lost if the
dispatch or the commit fails: a failed enqueue fails the transaction, and the
user retries.

The first covered action after a mid-month purchase reports the space, even if
the space was already active earlier that month. Activity before coverage
started is not billed. Paymentus de-duplicates reports itself; Sneat Work keeps
no store of what it reported beyond R-D's marker.

### Lifecycle

#### REQ: lifecycle-monthly-yearly

Pro is sold monthly at €11 and yearly at €99. The checkout shows the period, the
price, "includes VAT" and the renewal date.

#### REQ: lifecycle-period-change

A switch between monthly and yearly, in either direction, takes effect at the
next renewal, with no proration. It uses Paymentus REQ scheduled-price-change
(`card-subscription-changes` on paymentus `feature/sneat-app-checkout`). That
is a **prerequisite**: Paymentus `ChangePrice` refuses interval changes today
(`interval_change`). An immediate switch is not offered (OQ-10).

#### REQ: lifecycle-cancel

Cancelling sets cancel-at-period-end (G7 `Cancel` with `atPeriodEnd`):

- Pro holds until the period ends, and the home page shows "Pro until {date}";
- at the end, `ended` makes the user Free (REQ lifecycle-downgrade).

Undoing the cancellation before the end keeps Pro. G7 has no uncancel today:
`Cancel(atPeriodEnd=false)` deletes the subscription at once. A G7 `Uncancel`
command, ordered against `Cancel`, is a **Paymentus prerequisite**. Until it
exists, the "Keep Pro" button is not shown.

#### REQ: lifecycle-failed-payment

- **First payment** declined or needing 3DS: the subscription is `incomplete`,
  and there is no Pro. The card page handles 3DS, and the refused operation
  stays kept.
- **Renewal fails:** `past_due`. Pro holds through the merchant's Stripe retry
  window (paymentus `stripe-settings` §2). The home summary carries
  `paymentAction` (`update_card` or `pay_invoice` with the invoice ID), for
  the banner.
- **Recovery:** `active`, and the banner clears.
- **Stripe gives up:** `ended`.

Sneat Work keeps no timer of its own.

#### REQ: lifecycle-refunds-disputes

Refunds and disputes go through Paymentus, which owns the financial outcome
(moneymodule refund policy, `refund-lifecycle`). Paymentus delivers a reversal
fact to Sneat Work's G7 hook, carrying the payment, the invoice and its service
period. Then:

- **Full refund or lost dispute of the current period's payment.** Paymentus
  cancels the subscription at once, and Pro ends.
- **Partial refund, or any reversal of an earlier period's payment.** Access is
  unchanged.
- **Dispute won after the subscription was cancelled.** Pro is not restored
  automatically. Support re-grants through a new subscription (OQ-12).

The commercial terms are PROPOSED (OQ-12): no pro-rata refunds when a user
cancels; refunds where the law requires them, or by support decision.

#### REQ: lifecycle-downgrade

When Pro stops holding:

- **Nothing is removed.** No membership, data, role, audit record or counter.
- **The active space** is the first counted space where the user performs a
  billable action after the lapse. The others are paused (decision table).
- **Counts.** `WorkPlanSync` moves the user from Pro to Free in every counted
  space, placing them by their original `joinedAt` (REQ free-member-cap).

### Archive and restore

#### REQ: archive-and-restore

- **Archive.** The space leaves every member's counted set (core REQ
  status-hook). An archived space accepts no billable writes.
- **Restore.** The space re-enters the counted set of each member for whom it
  is a lowest, non-solo membership. A Free member who now has more than one
  counted membership keeps their active space, and the restored space is paused
  for them. Restoring is never refused.

  Archive, join another team, restore therefore gives a paused team, never two
  active ones.
- **Last member.** The last member of a solo team can delete it or archive it
  (core REQ last-member-can-close). Sneat Work registers a `work` cleanup
  participant that deletes R-D, R-W, R-E, R-F and R-G for the space.

### The brief's edge cases (§2)

#### REQ: edge-cases

| Case | Rule |
|---|---|
| Direct membership in a non-leaf unit | It counts unless it is an ancestor of another of the user's direct spaces (R27). |
| Executives and department managers | Placed directly in Engineering only, Engineering is their team. Placed in Engineering and Backend, Backend is (R27). |
| Team owners and administrators | Setting up spaces alone is free (R22). Admin actions are unbillable, and work even in paused spaces. |
| Guests and resource sharing | No guest role. Shared-list edits by non-members need Pro or Business (REQ billable-actions, OQ-15). |
| A team becomes a parent | Nothing changes for its members unless they join the sub-team. Then the sub-team becomes their counted team, and the parent stops counting (R27). |
| Restructuring, merging, moving | Not supported in core. If added, counted sets are recomputed by the status hook. |
| Pending invitations | Never blocked and never counted. |
| Switching teams on Free | REQ switch-team. |
| Archived spaces and inactive memberships | REQ archive-and-restore. Archiving a member's contact removes the membership (core REQ removal-hook). |
| Expiry, cancellation, payment failure | REQ lifecycle-*. |

### Home page

#### REQ: home-page-one-read

The sneat.work home page renders from `users/{uid}` alone: exactly one
Firestore document read, including rules reads. It needs:

- **its spaces:** the user's briefs, with `ancestors` titles (core);
- **plan and banners:** `workPlan.{mode}.pro`, with `status`, `until`,
  `period`, `cancelAtPeriodEnd` and `paymentAction`;
- **team states:** `activeSpaceID`, `countedSpaceIDs` and (phase 2)
  `coveredSpaceIDs`. These give "Your team", "Paused", "Setting up" and
  "Covered by …".

The size bound is core REQ user-record-size. The plan summary adds about
30 bytes per counted or covered space. No feature in this spec may add a read
to the home page.

### Pricing page and price source

#### REQ: pricing-page

sneat.work gets a standalone `/en/pricing/` page, and the team page's
`#pricing` section links to it. It shows:

- **Plans.** Free and Pro side by side. In phase 1, Business appears as one
  line, "Business for companies: coming soon", with a contact link (OQ-17).
- **Periods.** A monthly and yearly toggle, with "save 25%" on yearly.
- **VAT.** "Prices include VAT" next to every price. EUR only.
- **Messages:**
  - "No per-seat pricing";
  - "Your team's parent departments and company are included";
  - "Set up your company's spaces for free".
- **Worked examples:** Ana with one team on Free; Ben with two organisations on
  Pro; the 10th Free member; a company-level retro.
- **An FAQ** on hierarchies, multiple organisations, the first-9 rule,
  cancellation, downgrade and VAT.

It never promises unlimited team size on Free. The headline is PROPOSED (OQ-18).
The old ladder (`landings/src/data/pricing.ts` and its `@sneat/astro`
original) is removed.

#### REQ: canonical-pricing-source

- **Money values** come from Paymentus catalogue rows. New EUR rows are added
  only after paymentus `automatic-tax-on` has landed and been tagged. The
  proposed names are `swork_pro_monthly_eur_v2` (1100) and
  `swork_pro_yearly_eur_v2` (9900). All three old rows
  (`swork_pro_monthly_v1`, `swork_team_monthly_v1` and
  `swork_company_seat_monthly_v1`) are marked `Historical: true`, never
  deleted. chatwright.dev's `SiteSpec` moves off `workSuitePlans()` in the same
  change.
- **Limits** live in one file in the Sneat Work backend: 1 counted membership,
  the first 9 Free members, and the billable classification.
- **Contract.** A generated `pricing.contract.json` in sneat-work holds the
  prices and limits. A CI test in the Sneat Work backend regenerates it from
  the Paymentus catalogue package and the limits file, and fails on any
  difference. The Astro build reads the JSON offline and makes no live fetch.

No price or limit numeral is typed into copy or code.

### Cutover

#### REQ: cutover

Existing sneat.work spaces carry no `work` marker. The founder ruled there are
no existing customers.

1. **Identify.** An operator command lists candidates: `company` and `team`
   spaces with no `sneatclub` module and no other product's module. The founder
   reviews the list.
2. **Backfill**, per approved root, in Cloud Task batches. It:
   - sets `work` on the tree and `inheritUpward` on the root;
   - writes `ancestorSpaceIDs` and `ancestors` (core);
   - creates R-W for each direct member, with `joinedAt` from the brief's
     creation time;
   - computes each member's `countedSpaceIDs` and `activeSpaceID`, pausing
     extras;
   - writes R-D with `firstFree`, and sets `initializedAt` last.
3. **Enforcement.** The gate refuses billable writes with
   `work_state_uninitialized` in any marked space without an initialized R-D.
   It becomes authoritative for a tree when its backfill completes. The gate is
   deployed after the backfill.

Sneat Club squads and every other unmarked tree are untouched: no marker and no
`inheritUpward`.

### Money references

#### REQ: money-references

Sneat Work states only its commercial terms. Everything else is a reference:

- **Pro:** G7 `backend/stripesubs`: Start, Terms, Facts, Cancel, card update,
  hosted invoice, plus the prerequisites Uncancel and reversal facts.
- **Period change:** `card-subscription-changes` REQ scheduled-price-change.
- **Business:** paymentus `metered-billing` and `buyer-business-billing`.
- **Money movement:** paymentus `wallet-money-movements`.
- **VAT:** paymentus `vat` REQ automatic-tax-everywhere, pending
  `automatic-tax-on`. A reverse-charged EU business pays the full €11 with €0
  VAT (R25).
- **Event dedup:** Paymentus `processedMessages` and the G7 stale-snapshot
  guard. The Sneat Work hooks add no dedup of their own.

Sneat Work keeps no balance, ledger, invoice, prepaid capacity or refund state.

## Storage layout

**PROPOSAL, not approved.** Every record below needs the founder's explicit
approval before it is built (backstage rule
`storage-layout-needs-human-approval`). The `work` extension ID is itself a
proposal: the `sneat-go-core/firestorepolicy` registry has `team` but no `work`.

**Reuse considered.**

- `users/{uid}` is the only record the home page reads, so the plan summary is
  embedded there (1 read).
- Membership stays in core.
- The DataTug `proSubscription` and `proStarts` shapes are reused.
- Paymentus records hold money, not entitlement.

Collection names are prefixed with `work`, so collection-group queries never
match another product's subcollections.

| ID | Path | Fields (example) | Written by | Read by |
|---|---|---|---|---|
| R-A | `spaces/{personalSpaceID}/ext/work/proSubscription/{live\|test}` | DataTug `ProSubscription` fields: `subscriptionId`, `subscriptionCreatedAt`, `stripeStatus`, `currentPeriodStart`, `currentPeriodEnd`, `cancelAtPeriodEnd`, `openInvoiceId`, `reversedPayments{}`, `stripeObservedAt` | G7 Facts hook, once per fact | Facts hook |
| R-B | `spaces/{personalSpaceID}/ext/work/proStarts/{ref}` | DataTug `ProStart` fields | start endpoint | G7 Ready, Terms and Facts |
| R-C | `users/{uid}.workPlan.{live\|test}` | `{pro:{status:"active", until:2027-12-11T09:00Z, period:"year", cancelAtPeriodEnd:false, paymentAction:null}, activeSpaceID:"s_backend", countedSpaceIDs:["s_backend"], coveredSpaceIDs:[]}` | `pro`: Facts hook; the rest: admission policy, gate, `WorkPlanSync`, settings | home page, policy, gate |
| R-D | `spaces/{S}/ext/work` | `{counts:{live:{free:10, pro:3}}, firstFree:{live:{u_ana:t1, …9}}, lastActiveMonth:"2026-12", coverage:{live:{companyID, generation, since}}, reported:{live:{month, generation}}, initializedAt}` | policy, gate, `WorkPlanSync`, `PromoteFree`, `CoverageSync`, cutover | gate, policy |
| R-W | `spaces/{S}/ext/work/workMembers/{uid}` | `{joinedAt, counted:true, basis:{live:"free", test:"free"}}` | policy, `WorkPlanSync`, gate (lazy convergence) | gate, policy, `PromoteFree` query |
| R-E | `spaces/{S}/ext/work/workSpaceMonths/{YYYY-MM}` | `{spaceID, rootSpaceID, month, firstActionAt, firstActionBy, firstKind}` | gate, once per space per month | reports |
| R-F | `spaces/{S}/ext/work/workSpaceMonths/{YYYY-MM}/workMemberMonths/{uid}` | `{userID, month, counts:{standup:19, retro:4, list:31, task:0}, firstAt, lastAt}` | gate (read, then set) | reports |
| R-G | `spaces/{S}/ext/work/workBillableActions/{sha256}` | `{actorID, operation, kind, at, month, basis, payloadHash, mode, expireAt}` | gate, created once | gate (replay check) |
| R-H (phase 2) | `spaces/{companyID}/ext/work/business/{live\|test}` | `{status, cancelAtPeriodEnd, generation, since, until}`: entitlement only, no places | Business Facts hook | `CoverageSync` |

**Indexes and exemptions:**

- **R-W:** composite `(counted, basis.live, joinedAt)` and
  `(counted, basis.test, joinedAt)`, collection scope.
- **R-E:** collection-group on `workSpaceMonths.month`.
- **R-F:** collection-group composite `(userID, month)`.
- **Exemptions:** every other field of R-F and R-G is exempted from single-field
  indexes. A TTL policy on R-G `expireAt` keeps 24 months (OQ-21).
- **Core:** `parentSpaceID` and `ancestorSpaceIDs` array-contains.

### Reads and writes per operation (honest counts)

| Operation | Reads | Writes |
|---|---|---|
| Home page | 1 | 0 |
| Grant into a work space (accept, add, SSO) | user and space (read today) + R-D + R-W = **+2**; +1 (creator's user) when S was solo | user + space (today) + R-W + R-D = **+2**; +1 creator's user and +1 creator's R-W on a setup transition; +1 per direct ancestor membership of the user that stops counting (R27) |
| Create a space | + parent, by core | R-D + R-W for the creator (**+2**) |
| Refused grant | as above, up to the refusal | 0 |
| Removal | **+2** (R-D, R-W); +1 if one member remains | **+2** (R-D, R-W delete); +1 for the remaining member's user on a shared→solo transition; +1 `PromoteFree` task when the leaver was in `firstFree` |
| Billable action, allowed | **+4**: R-D, R-W, R-G, R-F (+1 `users/{actor}` if the module did not read it) | **+2**: R-G, R-F; **+2** on the space's first action of the month (R-E, R-D); +1 R-D and 1 Cloud Task when a covered space is first reported in a month; +2 (R-W, R-D) on a lazy correction |
| Billable action, refused | same reads, up to the refusal | 0 |
| Pro fact | 2 (R-A, user) | 2 (R-A, R-C) + 1 `WorkPlanSync` task, which then does 2 reads and 2 writes per counted space, in batches of 200 |
| `PromoteFree` | 1 query (≤ 9 documents) outside the transaction; 10 by ID inside | 1 (R-D) |
| Archive or restore | per member: user, R-W, R-D (in batches) | per member: user, R-W, and 1 R-D per batch |

**Large cases:**

- **A company retro with 300 Pro posters.** Each writes only their own R-F and
  R-G. R-E is created once. R-D is read by everyone and written once.
- **Bulk SSO onboarding into one team.** Every grant writes that team's R-D,
  and Firestore sustains about 1 write per second per document. Measure before
  sharding (OQ-20).
- **A Pro user in 200 counted spaces** lapses: 1 sync task of 200 spaces,
  400 reads and 400 writes.

**Approved by:** pending

## Acceptance Criteria

Phase and plan task for each AC are in § Rehearse Integration.

### AC: first-team-free (verifies REQ:free-limit-at-admission)

**Scenario:** Ana joins her first team
**Given** Ana is Free with no work-space memberships, and is invited to Backend under Engineering under Acme, where others are members
**When** she accepts
**Then** she is a direct member of Backend, `countedSpaceIDs` = [Backend], `activeSpaceID` = Backend, and nothing was refused

### AC: second-team-needs-pro (verifies REQ:free-limit-at-admission)

**Scenario:** accepting a second shared team
**Given** Ana is Free with counted [Backend]
**When** she accepts an invitation to Frontend, a sibling with other members
**Then** the response is 403 `pro_required`, she is not added, and the invitation stays open

### AC: setup-spaces-free (verifies REQ:setup-spaces)

**Scenario:** ruling R22
**Given** Ana is Free with counted [Backend]
**When** she creates the root company Globex and a team under it
**Then** both creations succeed, and her counted memberships stay [Backend]

### AC: setup-space-gets-members (verifies REQ:setup-spaces)

**Scenario:** a solo space starts to count
**Given** Ana is Free with counted [Backend] and is the only member of Frontend
**When** Erin (Free, no teams) accepts an invitation to Frontend
**Then** Erin is admitted; Ana's counted becomes [Backend, Frontend] with `activeSpaceID` Backend; Ana's standup in Frontend is refused with `pro_required`; and she can still invite to Frontend

### AC: setup-space-solo-again (verifies REQ:setup-spaces)

**Scenario:** back to solo
**Given** Ana's counted is [Backend, Frontend], and Erin is Frontend's only other member
**When** Erin leaves Frontend
**Then** Ana's counted becomes [Backend], in Erin's removal transaction

### AC: direct-parent-counts-once (verifies REQ:counted-memberships)

**Scenario:** ruling R27
**Given** Ana is Free and is invited to Engineering, then to Backend inside it, both with other members
**When** she accepts both
**Then** both succeed, her counted memberships are [Backend], and her retro item in Engineering is refused with `pro_required`

### AC: siblings-count-twice (verifies REQ:counted-memberships)

**Scenario:** two departments
**Given** a Free executive who is a direct member of Engineering, which has other members
**When** they accept an invitation to Marketing, Engineering's sibling
**Then** the response is 403 `pro_required`

### AC: sub-team-replaces-parent (verifies REQ:counted-memberships)

**Scenario:** restructuring (brief §9)
**Given** Backend's 5 Free members each have counted [Backend]
**When** an admin creates Backend-API under Backend, and two of them accept invitations to it
**Then** the other three keep counted [Backend], the two have counted [Backend-API], and no grant was refused

### AC: invitation-never-blocked (verifies REQ:invitations-never-blocked)

**Scenario:** inviting a Free user who already has a team
**Given** Ana is Free with counted [Backend]
**When** an admin of Frontend invites her
**Then** the invitation is created and delivered without any plan check

### AC: switch-team (verifies REQ:switch-team)

**Scenario:** leave and join instead of upgrading
**Given** Ana's acceptance of Frontend was refused with `pro_required`
**When** she chooses "Leave Backend and join Frontend instead"
**Then** in one server call she leaves Backend and joins Frontend, with counted [Frontend], and her Backend contributions remain

### AC: switch-team-rolls-back (verifies REQ:switch-team)

**Scenario:** the invitation expired
**Given** Ana's invitation to Frontend expired a moment ago
**When** she chooses the switch
**Then** it is refused, and she is still in Backend with counted [Backend]

### AC: active-space-only (verifies REQ:active-space)

**Scenario:** ruling R26
**Given** 9 Free colleagues in Backend, under Engineering under Acme
**When** they post standups in Backend, a retro item in Engineering and a list item in Acme
**Then** the standups are saved, and the retro and list items are refused with `pro_required`, offering Pro and Business

### AC: pro-posts-in-parent (verifies REQ:ancestor-posting)

**Scenario:** R24 with Pro
**Given** Ben holds Pro and is a direct member of Platform under Acme
**When** he adds a retro item at Acme level
**Then** it is saved with basis `pro`, and Acme has a month record for this month

### AC: pro-across-organisations (verifies REQ:pro-entitlement)

**Scenario:** Ben, Pro in two organisations
**Given** Ben holds Pro and is a direct member of Platform (Acme)
**When** he accepts Data (Globex) and posts standups in both
**Then** everything is allowed with basis `pro`, and neither organisation's records reference his subscription

### AC: non-work-space-not-counted (verifies REQ:work-space)

**Scenario:** squads and families don't count
**Given** Ana is Free with counted [Backend]
**When** she joins a Sneat Club squad and a family space and edits lists in both
**Then** both joins succeed, and the edits are saved with no gate, audit or counter

### AC: admin-actions-unbillable (verifies REQ:billable-actions)

**Scenario:** admin work
**Given** a Free owner of Backend
**When** they rename it, invite to it and change its settings
**Then** nothing is audited or counted

### AC: shared-list-non-member (verifies REQ:billable-actions)

**Scenario:** shared resources
**Given** a list in Backend shared with Zoe, a Free user who is not a member
**When** Zoe edits it
**Then** the edit is refused with `pro_required`; after Zoe goes Pro it is saved with basis `pro` and audited in Backend

### AC: unclassified-route-refused (verifies REQ:gate-at-common-write-point)

**Scenario:** the classification guard
**Given** a module that adds a new write route in a work space without a classification
**When** the guard test runs, and when the route is called
**Then** the test fails, and the call is refused with `operation_unclassified` and writes nothing

### AC: tenth-free-member-cap (verifies REQ:free-member-cap)

**Scenario:** ruling R23
**Given** Backend has 9 Free members, and Gus (Free, no other team) accepts an invitation
**When** Gus posts a standup, and Chloe (one of the first 9) posts one
**Then** the acceptance has succeeded with a warning; Gus is refused with `free_member_cap`; Chloe's standup is saved

### AC: pro-actor-never-capped (verifies REQ:free-member-cap)

**Scenario:** a Pro member in a space over the cap
**Given** Backend has 10 Free members and Pro member Ben
**When** Ben starts a retro item, and the 10th Free member adds one
**Then** Ben's is saved with basis `pro`, and the 10th Free member's is refused

### AC: pro-members-not-counted (verifies REQ:free-member-cap)

**Scenario:** ruling R8, 10 Pro and 9 Free
**Given** a work space with 10 Pro and 9 Free members
**When** a Free member posts a standup
**Then** it is allowed with basis `free`

### AC: next-in-line-promoted (verifies REQ:free-member-cap)

**Scenario:** a first-9 member goes Pro
**Given** Backend has 10 Free members, and Gus is the 10th by join order
**When** Hana, one of the first 9, goes Pro and `PromoteFree` has run
**Then** Gus's standup is saved

### AC: lapse-takes-join-order-place (verifies REQ:free-member-cap)

**Scenario:** a Pro lapse pushes a space over 9
**Given** Backend has 9 Free members and Pro member Ben, who joined first
**When** Ben's Pro ends and `WorkPlanSync` has run
**Then** Ben is in `firstFree`, and the newest of the other 9 Free members is refused with `free_member_cap`

### AC: grant-races-lapse (verifies REQ:concurrency-and-convergence)

**Scenario:** a grant racing a Pro lapse
**Given** Ben is Pro with counted [Platform], and his Pro-ended fact is being processed
**When** he accepts an invitation to Data concurrently
**Then** exactly one ordering is committed: either he was Pro at the grant and Data is admitted and later paused, or he was Free at the grant and it is refused with `pro_required`

### AC: plan-sync-idempotent (verifies REQ:concurrency-and-convergence)

**Scenario:** retries and out-of-order tasks
**Given** a user in 450 counted spaces, whose Pro lapses and then resumes
**When** the `WorkPlanSync` tasks for both facts run twice each, in reverse order
**Then** every space's counts and R-W basis match the current plan, and no count is negative

### AC: concurrent-acceptances (verifies REQ:concurrency-and-convergence)

**Scenario:** two acceptances at once
**Given** a Free user with no team and open invitations to two sibling teams with members
**When** both acceptances run concurrently
**Then** exactly one succeeds, and the other is refused with `pro_required` after its transaction retries

### AC: concurrent-first-actions-after-downgrade (verifies REQ:lifecycle-downgrade)

**Scenario:** choosing the active space twice at once
**Given** Ben, now Free, with counted [Platform, Data] and no active space
**When** he posts in Platform and Data concurrently
**Then** exactly one becomes `activeSpaceID` and is saved, and the other is refused with `pro_required`

### AC: archive-join-restore (verifies REQ:archive-and-restore)

**Scenario:** restore is admission-relevant
**Given** Ana (Free) has counted [TeamA]; TeamA is archived, then she joins TeamB
**When** TeamA is restored
**Then** her counted is [TeamB, TeamA], TeamB is active, and her standup in TeamA is refused with `pro_required`

### AC: solo-team-delete (verifies REQ:archive-and-restore)

**Scenario:** no dead end for a solo space
**Given** Ana is the only member of the team Frontend
**When** she deletes it
**Then** it is deleted, with its work records

### AC: upgrade-resumes-acceptance (verifies REQ:upgrade-keeps-intent)

**Scenario:** a successful upgrade
**Given** Ana's acceptance of Frontend was refused
**When** she completes the Pro checkout
**Then** she is a member of Frontend without tapping Accept again, and the acceptance ran once

### AC: upgrade-resumes-draft (verifies REQ:upgrade-keeps-intent)

**Scenario:** a refused standup draft
**Given** Gus's standup was refused with `free_member_cap`
**When** he completes the Pro checkout
**Then** the draft is posted once, with its original mutation ID

### AC: abandoned-upgrade-keeps-invitation (verifies REQ:upgrade-keeps-intent)

**Scenario:** an unsuccessful upgrade
**Given** Ana's acceptance was refused
**When** her card is declined, 3DS fails, or she closes the card page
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
**Then** on commit, R-G, R-F and (if first) R-E all exist; on failure, none does

### AC: lost-response-retry (verifies REQ:billable-action-audit)

**Scenario:** a retry after a lost response
**Given** a list edit with mutation ID m1 committed, but the response was lost
**When** the client retries with m1 and the same payload
**Then** the original result is returned, and nothing is applied or counted again

### AC: conflicting-mutation-id (verifies REQ:billable-action-audit)

**Scenario:** a reused ID with a different payload
**Given** mutation ID m1 was applied by Ana
**When** Ana sends m1 with a different payload, and Ben sends m1 with any payload
**Then** Ana's is refused with 409 `mutation_id_conflict`, and Ben's is applied as a new action

### AC: monthly-totals (verifies REQ:billable-action-audit)

**Scenario:** reports
**Given** in December Ana made 3 edits and Ben 2 in Backend
**When** an operator asks for Backend's December totals and the active spaces in December
**Then** participants = 2 and actions = 5, Backend is listed, and no R-G was read

### AC: test-live-isolated (verifies REQ:test-live-isolation)

**Scenario:** opposite states
**Given** Ana holds LIVE Pro, and a TEST cancellation fact for her arrives, in both delivery orders with a LIVE renewal fact
**When** the production host decides her next grant and renders her home page
**Then** she is Pro in LIVE, the TEST projection alone shows the cancellation, and the home page read one document

### AC: pro-checkout-prices (verifies REQ:lifecycle-monthly-yearly)

**Scenario:** checkout
**Given** the upgrade sheet
**When** the user chooses monthly, or yearly
**Then** the first invoice totals €11.00, or €99.00, stating that VAT is included, on a quantity-1 G7 subscription on their Personal Space

### AC: period-change-at-renewal (verifies REQ:lifecycle-period-change)

**Scenario:** both directions
**Given** Ben holds monthly Pro, and Cara holds yearly Pro
**When** Ben switches to yearly and Cara to monthly
**Then** both changes take effect at renewal, Pro is uninterrupted, and the renewals charge €99.00 and €11.00 with no proration

### AC: cancel-keeps-pro-until-period-end (verifies REQ:lifecycle-cancel)

**Scenario:** cancel at period end
**Given** Ben holds Pro paid until 2027-01-11
**When** he cancels on 2026-12-20
**Then** he holds Pro until 2027-01-11, the home page shows "Pro until 11 Jan 2027", and he is Free afterwards

### AC: undo-cancel (verifies REQ:lifecycle-cancel)

**Scenario:** keep Pro
**Given** Ben cancelled at period end, and G7 `Uncancel` exists
**When** he taps "Keep Pro" before the period ends
**Then** the subscription renews, and Pro never stops holding

### AC: failed-payment-grace (verifies REQ:lifecycle-failed-payment)

**Scenario:** a failed renewal
**Given** Ben's renewal fails
**When** Paymentus reports `past_due`, and later `active` after he updates his card
**Then** Pro holds throughout, the banner offers "Update card" while `past_due` and disappears on `active`

### AC: refund-binds-to-period (verifies REQ:lifecycle-refunds-disputes)

**Scenario:** which payment was reversed
**Given** Ben paid November and December, and December is current
**When** November's payment is fully refunded, and later December's payment is lost in a dispute
**Then** the first changes nothing, and the second makes Paymentus cancel the subscription so that Pro ends

### AC: stale-fact-for-old-subscription (verifies REQ:pro-entitlement)

**Scenario:** a replaced subscription
**Given** Ben's first subscription ended and he bought a new one
**When** a delayed fact for the old subscription arrives
**Then** R-A and R-C still describe the new subscription, and Pro holds

### AC: fact-replay-no-double-effect (verifies REQ:money-references)

**Scenario:** webhook idempotency
**Given** a Stripe event for Ben's subscription was processed
**When** it is redelivered, or an older snapshot arrives late
**Then** Paymentus ignores the resend, the stale guard drops the old fact, and R-A, R-C, R-D and R-W are unchanged

### AC: home-page-one-read (verifies REQ:home-page-one-read)

**Scenario:** the plan on the home page
**Given** a signed-in user with a counted team, a paused team, a solo space and a cancel-at-period-end subscription
**When** the sneat.work home page renders cold
**Then** exactly one Firestore document was read, including rules reads, and the page shows "Your team", "Paused", "Setting up", parent names and "Pro until {date}"

### AC: pricing-page-content (verifies REQ:pricing-page)

**Scenario:** the pricing page
**Given** a visitor opens `/en/pricing/`
**When** it renders
**Then** it shows Free and Pro, €11/month and €99/year, a "save 25%" toggle, "Prices include VAT", the examples and the FAQ, and no per-seat price

### AC: price-contract-verified (verifies REQ:canonical-pricing-source)

**Scenario:** one source
**Given** the Paymentus catalogue amount for Pro monthly changes
**When** CI runs on sneat-work
**Then** the contract test fails until `pricing.contract.json` is regenerated, and the Astro build makes no network fetch

### AC: uninitialized-space-refused (verifies REQ:cutover)

**Scenario:** before backfill
**Given** a space with the `work` marker but no initialized R-D
**When** a member posts a standup
**Then** it is refused with `work_state_uninitialized`, and nothing is written

### AC: cutover-leaves-club-untouched (verifies REQ:cutover)

**Scenario:** backfill scope
**Given** a Sneat Club squad and an approved Sneat Work tree
**When** the backfill runs
**Then** only the Work tree gains `work`, `inheritUpward`, R-W and R-D, and the squad's members' access is unchanged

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

### AC: mid-month-business-purchase (verifies REQ:business-usage-report)

**Scenario:** a space active before coverage (phase 2)
**Given** Backend had Free standups on 3 December, and Acme buys Business on 10 December
**When** Backend's next standup happens on 11 December
**Then** Backend is reported once for December, under the new subscription

### AC: pro-only-activity-billed (verifies REQ:business-usage-report)

**Scenario:** billing scope is independent of the actor (phase 2)
**Given** Acme holds Business, and only Pro members act in Platform this month
**When** the month closes
**Then** Platform is one of Acme's active units

## Rehearse Integration

Brief §9, mapped to ACs with phase and plan task. ✱ marks a Rehearse scenario.
Emulator ACs run on the Firestore emulator; Stripe ACs in Stripe TEST.

| Brief §9 test | ACs | Phase | Task |
|---|---|---|---|
| Free user joining their first team | first-team-free ✱ | 1 | 6 |
| Free user attempting a second team | second-team-needs-pro ✱, invitation-never-blocked ✱, switch-team ✱, switch-team-rolls-back ✱ | 1 | 6, 12 |
| Setup spaces (R22) | setup-spaces-free ✱, setup-space-gets-members ✱, setup-space-solo-again, solo-team-delete | 1 | 6 |
| Inherited organisational memberships | direct-parent-counts-once ✱, siblings-count-twice, active-space-only ✱, pro-posts-in-parent ✱ | 1 | 6 |
| Pro user joining multiple teams | pro-across-organisations ✱ | 1 | 9 |
| Pro user across multiple organisations | pro-across-organisations ✱ | 1 | 9 |
| Concurrent membership requests | concurrent-acceptances ✱, grant-races-lapse ✱, concurrent-first-actions-after-downgrade ✱, plan-sync-idempotent | 1 | 6, 9 |
| The 9-Free-member cap (R23) | tenth-free-member-cap ✱, pro-actor-never-capped ✱, pro-members-not-counted, next-in-line-promoted, lapse-takes-join-order-place ✱ | 1 | 6 |
| Successful and unsuccessful upgrades | upgrade-resumes-acceptance ✱, upgrade-resumes-draft ✱, abandoned-upgrade-keeps-invitation ✱, sheet-not-repeated | 1 | 12 |
| Subscription expiration and downgrade | concurrent-first-actions-after-downgrade ✱, cancel-keeps-pro-until-period-end, undo-cancel, failed-payment-grace, refund-binds-to-period ✱, stale-fact-for-old-subscription | 1 | 9 (undo-cancel after Paymentus Uncancel) |
| Team hierarchy restructuring | sub-team-replaces-parent ✱, archive-join-restore ✱; core ACs | 1 | 2, 6 |
| Monthly and annual pricing | pro-checkout-prices ✱, period-change-at-renewal | 1 | 9 (after scheduled-price-change) |
| VAT-inclusive checkout | pro-checkout-prices ✱; paymentus `vat` and `buyer-business-billing` exempt and reverse-charge totals | 1 | 9, 14 |
| Business VAT registration and reverse charge | paymentus `buyer-business-billing` ACs | 2 | 16 |
| Payment webhook idempotency | fact-replay-no-double-effect ✱, stale-fact-for-old-subscription ✱, test-live-isolated ✱ | 1 | 9 |
| Server-side entitlement enforcement | unclassified-route-refused ✱, shared-list-non-member ✱, audit-and-counters-atomic ✱, lost-response-retry ✱, conflicting-mutation-id ✱, monthly-totals, uninitialized-space-refused ✱, cutover-leaves-club-untouched | 1 | 6, 7, 8 |
| Home page and pricing | home-page-one-read ✱, pricing-page-content, price-contract-verified | 1 | 11, 12, 13 |
| Business units and usage | business-two-units ✱, business-covered-not-counted ✱, mid-month-business-purchase ✱, pro-only-activity-billed ✱ | 2 | 16 |

A whole-journey browser test walks journeys 1 and 2 in Stripe TEST with no
reload between steps (plan task 15).

## Plan (phases and dependencies)

The ordered tasks are in the plan
[`sneat-work-pricing`](../../plans/sneat-work-pricing/README.md):

- **Phase 1:** Free and Personal Pro.
- **Phase 2:** Business. It starts when paymentus `metered-billing` and
  `buyer-business-billing` are Stable (R11).

## Open Questions

Every item is PROPOSED, with a recommendation. Items marked "blocks" are listed
in the plan.

- **OQ-1, the work-space marker (blocks phase 1).** Recommendation: a `work`
  extension module, stamped at creation and inherited by children.
- **OQ-2, the billable classification.** Recommendation: every persisted
  content change, including votes, reactions, moves and reorders; facilitation
  and admin are unbillable.
- **OQ-6, a buyer with no Personal Space.** Recommendation: create it before
  checkout.
- **OQ-9, the home of the Sneat Work backend (blocks phase 1).**
  Recommendation: a new `sneat-work/backend` Go module, like `datatug/backend`,
  wired by sneat-go.
- **OQ-10, an immediate prorated period switch.** Recommendation: not offered.
- **OQ-12, refund terms.** Recommendation: no pro-rata refunds; refunds as the
  law requires, or by support decision; no automatic restore after a dispute
  win.
- **OQ-13, changing the active space.** Recommendation: at most once per
  calendar month. Example: Ben, paused in Data, makes Data active on 3 March;
  he can change again from 1 April.
- **OQ-14, organisation-sponsored Pro.** Recommendation: later.
- **OQ-15, shared-list edits by non-members.** Recommendation: they need Pro
  or Business. Example: Zoe, Free and not a member, edits Backend's shared
  shopping list and sees the Pro sheet.
- **OQ-17, Business on the phase 1 page.** Recommendation: "coming soon" with a
  contact link.
- **OQ-18, the headline.** Recommendation: "One team. Free forever." with
  "Every team. One Pro subscription."
- **OQ-20, counter contention on R-D under bulk SSO onboarding.**
  Recommendation: measure concurrent joins together with a retro before
  sharding.
- **OQ-21, audit retention.** Recommendation: 24 months by TTL, keeping the
  counters. Cost example: 50 actions a day in 1,000 spaces is about 18 million
  R-G documents a year, at about 0.2 KB each.
- **OQ-22, phase 1 large spaces.** Until Business launches, only a space's
  first 9 Free members can do billable work. Recommendation: accept, and say so
  in the FAQ.
- **OQ-25, which Free members a space's cap counts.** Recommendation: users for
  whom it is a counted membership, active or paused. Example: Ana, paused in
  Frontend, still holds a first-9 place there by join order. Alternative:
  count only users whose active space it is. That frees her place, but a
  member's change of active space would then reshuffle who may post.

Resolved by rulings and removed: OQ-3 (UTC month), OQ-4 (R27), OQ-5 and OQ-23
(R22), OQ-7 (Pro actors are never refused, R23), OQ-8 (R23), OQ-11 (the retry
window in `stripe-settings`), OQ-16 (archived spaces never count), OQ-19 (the
price contract), OQ-24 (R24 and R26), OQ-26 (R26).

---
*This document follows the https://specscore.md/feature-specification*
