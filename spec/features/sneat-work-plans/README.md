---
format: https://specscore.org/feature-specification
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
- the billable-action gate at the common module write point, with the
  space's active months on R-D (R46) and an audit row per action in BigQuery
  (R43 to R45, R49);
- the Pro lifecycle bound to the subscription, its period and its payments;
- TEST and LIVE isolation;
- the cutover of existing spaces, the storage proposal, the pricing page and
  its price contract.

Paymentus does all the money. The rulings are in
[decision 0008](../../decisions/0008-sneat-work-pricing.md) (R1 to R53). The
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
   *Good result:* Ana is a member of Backend. Core makes her an ordinary
   member of Engineering and Acme Ltd as well (R35). No plan question appeared.
2. "I posted my standup update."
   *Good result:* saved on Free, and Backend is active this month. Backend is her active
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

- **Member.** A user whose ID is in the space's `userIDs`. Membership,
  including its upward propagation to ancestors, is core's (spaceus and
  contactus, core REQ upward-membership, R35). Sneat Work never needs to know
  whether a membership was propagated.
- **Work space.** See REQ work-space.
- **Solo space.** A work space whose only member is the user (R22).
- **Candidate membership.** A work-space membership that is neither solo nor
  archived.
- **Lowest membership.** A candidate membership of a space that is not an
  ancestor of another of the user's candidate memberships (R27).
- **Shadowed membership.** A candidate membership that is not lowest: an
  ancestor of another candidate (R27).
- **Counted memberships.** See REQ counted-memberships.
- **Active space.** See REQ active-space.
- **Billable action.** See REQ billable-actions.
- **Basis.** Why an allowed billable action was allowed: `free`, `pro` or
  `business`.
- **First nine.** S's 9 counted Free members with the lowest
  `(joinedAt, uid)`, computed on every read from R-D's index of S's counted
  Free members (REQ free-member-cap). Never stored as a list.
- **Plan record.** R-C, the document `users/{uid}/ext/work` (R31). Nothing
  Sneat Work owns is a field of `users/{uid}`.
- **Environment mode.** `live` in production, `test` in staging and the
  emulator. Each Firebase project has exactly one (REQ test-live-isolation).
- **Month.** A calendar month in UTC, written `YYYY-MM` (R48: all times in
  UTC; Storage layout, **All times in UTC**).

### Decision table

One table drives creation, admission, the billable gate, downgrade and the home
page. It applies to a user on Free. Pro users are never limited, and
Business-covered spaces never count.

| The user's relation to work space S | Counts toward the 1 Free team? | Free billable work in S? | Home page shows |
|---|---|---|---|
| Lowest membership; S has another member | **yes** | yes, if S is the active space and the user is within S's first 9 Free members (R23) | "Your team" |
| Solo space (R22) | no | only while the user has **no** counted membership, and only in one solo space (the active one) | "Setting up" |
| Shadowed: member of an ancestor of another of their candidate memberships, including every ancestor a team membership propagated to (R27, R35) | no | no: Pro or Business only (R26) | as parent of their team |
| Covered by Business (phase 2, REQ business-coverage) | no | yes, basis `business`, no cap | "Covered by {company}" |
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

A user's **counted memberships** are their **candidate** memberships (work
spaces that are neither solo nor archived) with **no candidate membership
below them** (R27: "One"; R35). That excludes:

- solo spaces (R22: "Solo spaces don't count");
- archived spaces;
- shadowed memberships: every ancestor of another candidate. Because joining a
  team makes the user a member of its ancestors (core REQ upward-membership),
  a team member's department and company are always shadowed.

Phase 2 also excludes Business-covered spaces (REQ business-coverage).

**Computed, not stored.** Propagation guarantees that every ancestor of a
membership is also a membership, and each brief carries `parentSpaceID`,
`modules` and `status` (R34). So the user's briefs form their tree, and the
counted set is computed from the user record in memory: 1 read, which every
grant, removal and Free billable action reads anyway. The one fact the user
record cannot show is which spaces are **solo** (a brief has no member count),
so the plan record keeps `soloSpaceIDs`.

**Checked cases:**

- **Archived.** An archived space is not a candidate, so its parent can count
  again. Brief `status` lags an archive or restore by the fan-out (core REQ
  brief-status-sync), so admission and the gate check the space records of
  the user's candidates and archived briefs by ID (REQ admission-policy, REQ
  billable-gate).
- **Solo.** A solo space is not a candidate and shadows nothing. An executive
  counted in Engineering who creates a solo sub-team keeps Engineering
  counted, until that sub-team gets another member (PROPOSED, OQ-27).
- **Left a child, kept the parent.** Leaving Backend keeps Engineering and
  Acme (core OQ-7). Engineering then has no candidate below it, so it becomes
  the user's counted team. This is R27 as written: a member of Engineering
  only counts Engineering.

When a membership's counted state changes, its R-W and the space's R-D change
in the same transaction (REQ free-member-cap).

#### REQ: free-limit-at-admission

A grant that would raise a Free user's counted memberships above **1** is
refused with `pro_required` (R1, R2, R21). The grants checked are:

- accepting an invitation;
- an admin or product adding a member (`EnsureSpaceMember`, SSO membership);
- a switch.

**Creating a space never adds a counted membership** (it is solo), so it is
never refused on plan grounds (R22).

`Admit` decides on the user's tree **after the grant and its propagation**:
joining Backend also makes the user a member of Engineering and Acme, and only
Backend can be counted. Each propagated grant (core grant path `propagate`)
adds an ancestor of a candidate, so it is always allowed.

These grants are always allowed:

- joining a descendant of a counted team: the descendant replaces it (R27);
- joining an ancestor of a counted team;
- leaving.

**SSO.** A refused SSO membership grant logs the user in without that
membership. It shows "Your organisation added you to {space}; Free covers one
team", with the Pro sheet.

#### REQ: setup-spaces

When a solo space S gets a second member, S becomes a candidate for its
existing member C (R22). With propagation, this also happens to each solo
ancestor of S that the joiner is propagated into. In the grant's transaction
the policy:

1. checks the **joiner** as usual (REQ free-limit-at-admission);
2. removes S from C's `soloSpaceIDs` and recomputes C's counted set (REQ
   counted-memberships);
3. never refuses because of C. If C is Free and now has more than one counted
   membership, C's active space stays where it is, and S is paused for C;
4. writes C's plan record, C's R-W in S (whose `joinedAt` is the creation
   time) and S's R-D, and the R-W and R-D of any space whose counted state
   changes for C. It notifies C.

When members leave and S has only one member R again, S is added to R's
`soloSpaceIDs` in the leaver's removal transaction, by the same rule.

#### REQ: active-space

A Free user's **active space** is the one space where they may do
billable work (R26: "Free = one active space"):

- **Exactly 1 counted membership:** that space. Any transaction that leaves
  the counted set with exactly one space sets `activeSpaceID` to it, whether
  the set grew from 0 or shrank from more. It writes the plan record anyway, so
  this costs no extra write.
- **0 counted memberships:** the first solo, non-archived space where they
  perform an allowed billable action.
- **More than 1 counted membership:** `activeSpaceID` if it is among them.
  Otherwise, the first counted space where they perform an allowed billable
  action.

`activeSpaceID` is **valid** when it is among the counted memberships, or when
there are none and it is a solo, non-archived space of the user. An invalid or
empty value is treated as no selection.

**The first selection is committed with the first successful action.** With
no valid selection, S is **eligible** when either:

- S is counted for the actor and the actor is in S's first nine; or
- S is solo, the actor is its only member, and the actor has no counted
  membership. A solo space has no Free-member index (nobody counts it), so no
  rank check applies.

The gate allows the action and writes `activeSpaceID = S` to the actor's plan
record in the same transaction. A refused action writes no selection. Two
concurrent first actions both read and write the plan record, so they
serialize; the second sees the selection and is refused if its space differs.

**When a selection is cleared.** When Pro stops holding, the
entitlement-changed hook sets `activeSpaceID` to `""`: it reads only R-C, so
it cannot count the user's memberships. The user's first allowed billable
action after the lapse selects its space as above; with exactly one counted
space, that is the only eligible one. A pre-Pro selection is therefore never
carried into the lapse.

The user can change their active space in settings, at most once per calendar
month, a UTC month (R48) (PROPOSED, OQ-13). A settings change records
`activeSpaceChangedMonth`; an automatic selection does not. Pro users ignore the
active space.

**The settings route** (backend, in one transaction) refuses with
`work_maintenance` while T's tree is in maintenance (REQ cutover). It reads
the user record, R-C, E (skipped when `entitlementSpaceID` is `""`), the
target T's space record, R-D and the user's R-W in T, and the space records
of the user's other candidate or archived work-space briefs (the status
correction, REQ billable-gate), so an archive whose fan-out has not reached
the user is seen. The rank check runs on T's Free-member index corrected in
memory for the user's current plan and status, as the gate's actor
correction does, so a user whose Pro lapsed before `WorkPlanSync` reached T
keeps their place. Then, in order (the gate's unconverged-rank rule applies
only at the first-nine check, answering `work_converging` without using the
month's change):

- T equal to the current valid `activeSpaceID`, or a user whose E holds, is a
  no-op: nothing is written and the monthly change is not used.
- T is refused, writing nothing, unless it is eligible as for a first
  selection (above): `space_archived` if T's space record is not active;
  `pro_required` if T is neither one of the user's counted memberships nor
  a solo, non-archived space of the user while they have no counted
  membership; `free_member_cap` if T is counted and the user is not in its
  first nine (a solo T has no rank check). A refused target does not use the
  monthly change.
- A second change in the same UTC month is refused with
  `active_space_change_used` (403), naming the month the next change is
  allowed.
- Otherwise it writes R-C once: `activeSpaceID = T` and
  `activeSpaceChangedMonth` = the current UTC month.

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

**Leaving the old tree.** In an `inheritUpward` tree, the switch also leaves
each ancestor of the current team that is not the new team, not an ancestor
of it, and not an ancestor of another of the user's memberships (core REQ
switch-team). Otherwise leaving Backend would keep Engineering, which would
then count and refuse the switch to Globex › Data. The sheet names those
spaces ("Leave Backend, Engineering and Acme and join Data").

#### REQ: admission-policy

Sneat Work registers the core admission policy and the core write gate for the
`work` marker, wired by sneat-go. A host that serves Sneat Work without either
fails at startup (core REQ policy-required-for-marked-spaces). Membership
itself, including propagation, is core's (spaceus and contactus); the policy
only decides and returns Work's own record updates.

- **`Admit`.** It reads by ID, before any write, and decides:
  - **Refusals first.** It writes nothing and leaves the invitation open when:
    - Work is in maintenance (REQ cutover): `work_maintenance`;
    - S is archived: `space_archived`;
    - S is an existing marked space with no R-D: `work_state_missing`.

    The cutover job's own grants carry core's maintenance pass (core REQ
    policy-required-for-marked-spaces): for them `Admit` skips these
    refusals and returns no updates, because the cutover's recompute writes
    every Work record afterwards (plan task 8).
  - **Creation** (grant path `create`). S is new. `Admit` prepares S's R-D,
    the creator's R-W and the creator's R-C (S added to `soloSpaceIDs`), and
    they commit with the space.
  - **Reads:** the user record (read by core already) and the user's plan
    record (R-C); the entitlement E, by `entitlementSpaceID`; S's record (read
    by core, with its `ancestorSpaceIDs`), S's R-D and the user's R-W in S;
    the R-D and R-W of every space whose counted state changes. **On a setup
    transition** (REQ setup-spaces), also the existing member C's user record
    (briefs, for C's counted set), C's plan record, C's E (C's basis) and
    C's R-W, and for a Free C the space records of C's candidate and archived
    briefs. **For a Free user**, also the space records of their candidate
    memberships and archived briefs, to correct for an unfinished archive or
    restore (typically 1 to 2 reads).
  - **One view per grant.** A grant and its propagated grants (core REQ
    upward-membership) run in one transaction: core prepares the direct
    grant, then each ancestor upward, each `Admit` reading through the same
    transaction view, so it sees the updates the earlier ones prepared (for
    example S already removed from C's `soloSpaceIDs`). Updates to the same
    document are merged into one write.
  - **Unfinished status transitions.** Where a space record's `status` differs
    from the user's brief, `Admit` decides on the corrected view, in memory.
    Neither a refusal nor an allowed grant persists the brief's `status`:
    only the fan-out writes it. An allowed grant writes the R-W and R-D of
    every space whose **stored** `counted` or `basis` differs from the
    post-grant corrected view, not only those its own decision changes, so
    a later skip by `StatusChanged` can never leave a stale count behind.
  - **Writes on allow:** the plan record (`activeSpaceID`, `soloSpaceIDs`),
    the R-W (`counted`, `basis` from E; `joinedAt` = now only when the R-W
    does not exist yet), and S's R-D (counts and the Free-member index);
    plus the R-W and R-D of each space whose counted state changed. A grant
    for a user who already has an R-W in S (an SSO login, a replayed claim,
    a role change, a propagated grant into an ancestor they are already in)
    keeps the stored `joinedAt`, and by the delta rule writes neither R-W nor
    R-D when `(counted, basis)` is unchanged, so no one loses their place in
    the join order.
- **`Removed`.** It reads by ID, before any write: S's R-D and the leaver's R-W
  and plan record; on shared→solo, the remaining member's user record, plan
  record, E and R-W; the R-D and R-W of every space that becomes counted
  again, and the E of the user for whom it does (its basis). On a space
  deletion (core passes the removal path `delete_space`), `Removed` updates
  only the member's R-C (S out of `soloSpaceIDs` and `activeSpaceID`); the
  `work` cleanup participant deletes S's R-W and R-D (REQ
  archive-and-restore). On every other removal (`leave`, `admin_remove`,
  `archive_contact`), it subtracts the leaver's **recorded** `(counted,
  basis)` from S's R-D, removes their `freeMembers` entry and deletes the
  leaver's R-W, so a later rejoin starts a new join time.
- **`StatusChanged(member)`**, in core's fan-out (core REQ status-hook).
  Archive: S stops being a candidate, and its parent may count again. Restore:
  S is a candidate again, with its basis re-derived; a Free member with more
  than one counted membership has S paused (REQ active-space). A member
  is skipped only when its R-W in S **and** in each of S's ancestors in the
  member's tree already match the corrected state (`counted` and `basis`);
  the brief's `status` alone never decides the skip. Core calls it on every
  fan-out revision, a rename's included, also when the brief already shows
  the space's status, so a chain superseded mid-way is finished by the next
  one. It never refuses.

#### REQ: concurrency-and-convergence

**Invariants.** The exact protocols (batching, cursors, retry and no-op guards,
read-before-write order) are implementation, specified and tested in the plan
(tasks 2, 6 and 9). The spec fixes only these:

- **One user's grants and removals serialize.** Each reads and writes the
  user's plan record, so two concurrent acceptances by one Free user cannot
  both succeed.
- **The basis rule.** `R-W.basis` means something only while the membership
  is counted. A membership that stops counting decreases R-D by its
  **recorded** basis. A membership that starts counting (grant, solo→shared,
  shadowed→counted, restore) takes its basis from the user's **current** plan.
- **One delta rule for every writer** (`Admit`, `Removed`, `StatusChanged`,
  the gate's correction, `WorkPlanSync`). From the stored `(counted, basis)`
  of an R-W to the target: if stored `counted`, subtract the stored basis
  from R-D (and drop the `freeMembers` entry if it was `free`); if target
  `counted`, add the target basis (and set the entry if `free`). Write only
  when the pair differs. So a target equal to the stored state changes
  nothing, and no count is added twice or lost.
- **`WorkPlanSync` changes only `basis`,** never `counted`: it reads the R-W
  of every work-space brief of the user (not only those it computes as
  counted, because briefs can lag) and corrects the basis of each R-W with
  `counted` true.
- **A plan change converges every counted space.** Paymentus changes E and,
  in the same transaction, calls Sneat Work's entitlement-changed hook, which
  raises R-C `sync.rev` (REQ pro-entitlement). `WorkPlanSync`
  then brings each of the user's counted spaces to the current plan in
  bounded batches. It is idempotent, safe under duplicate, late and
  out-of-order tasks, and converges to the latest plan. `syncedRev` equals
  `sync.rev` only once every counted space has been converged for that plan.
- **The actor is always decided on their current plan.** The gate corrects
  the actor's own R-W and R-D in memory before deciding (REQ billable-gate),
  and persists that correction on allow.
- **Catch-up is best effort, and the cap may lag (R28: "Allow brief
  catch-up").** Other members' plan changes reach S when the sync does,
  normally within seconds, and the target is 15 minutes. Until then the cap
  in S is decided on S's R-D as stored. After a Pro lapse, the 10th Free
  member may keep posting during catch-up. Nothing blocks on proving the
  counts fresh. This is product policy: Free posts carry no money in phase 1.
- **Self-healing.** A grant or billable action by a user whose `syncedRev` is
  below `sync.rev` for more than 10 minutes enqueues a replacement sync. The
  queue retries with no attempt limit, and an alert pages the operator when
  its oldest task is older than 10 minutes.
- **Every Sneat Work task** is unnamed, idempotent, enqueued before the commit
  it follows, and acts only on committed state: it waits while that commit is
  not yet visible, and does nothing once a newer state has superseded it.

### Pro

#### REQ: pro-entitlement

Personal Pro is a Paymentus G7 `stripesubs` subscription:

- **Price.** €11/month or €99/year, VAT included.
- **Shape.** Quantity 1, owned and paid by the person. `Start.Space` and the
  entitlement space are the user's Personal Space (the DataTug Pro precedent).
  A user without one gets it before checkout (OQ-6).
- **Coverage.** Pro allows any number of counted memberships, and billable work
  in every space the user is a member of, including every ancestor (R24). It never
  belongs to an organisation.

**The entitlement is Paymentus data, not Work data** (R32). Paymentus keeps one
generic product record per entitlement space and product, written only
from G7 facts (paymentus feature `space-products`, plan task 21):
`spaces/{personalSpaceID}/ext/paymentus/products/{productID}`, called **E**
here. Sneat Work reads E by ID and never writes it. E carries the plan
(`kind`, `status`, `currentPeriodEnd`, `cancelAt`, `switchTo`,
`paymentFailed`, `actionInvoiceID`, `payerUserID`), the subscription
generation, the open checkout and the last checkout's outcome.

Pro **holds** when E holds (paymentus REQ holds): `plan.status` is
`trialing`, `active`, `past_due` or `canceling`. `incomplete` and `ended` do
not hold. Paymentus decides which subscription is current (by generation),
applies reversal outcomes, and never lets a non-holding subscription replace
a holding one. Server decisions test this, never `currentPeriodEnd > now`, so
renewal webhook lag never removes Pro, and a 3DS `incomplete` first payment
never holds.

**Checkout** is Paymentus's generic start (`space-products`): one
checkout at a time per person and product, reusing an open card page,
**Complete payment** through G7's `HostedInvoiceURL` for an `incomplete` first
invoice when E has no `pending` (a `pending` is followed first, in
paymentus's case order), and `already_holds` for a buyer who holds, which Sneat Work turns into
the period-change offer (REQ lifecycle-period-change). E's
`actionInvoiceID` and `lastCheckout` reach the client while the first payment
is unfinished, so the sheet never depends on Pro holding.

**Work's projection.** Paymentus calls Sneat Work's entitlement-changed hook
in every transaction that creates or changes E (a checkout start, `Ready`,
`Refused`, expiry, a Fact and a reversal), with the entitlement space ID, the product ID, and E before and
after (paymentus REQ change-hook). Per snapshot, `payer(r)` is
`r.plan.payerUserID`, else `r.pending.payerUserID`, else `""`. The payer to
update is `payer(after)`, else `payer(before)`. With no payer on either,
the hook returns no updates (defensive: every checkout names its payer,
and the support command creates no space-product subscription until
[sneat-co/backstage#915](https://github.com/sneat-co/backstage/issues/915)
specifies it). When `before`
exists, `holds(before) == holds(after)`, and `payer(after)` is `""` or
equals `payer(before)` (a `Refused`, an expiry, a renewal), the hook returns
no updates without reading R-C: the transaction that first gave E this
payer already set it. A first non-empty payer after a payer-less `before`
is a change, so R-C is set. Only this hook sets `entitlementSpaceID`. It
upserts the payer's plan record (R-C): it sets `entitlementSpaceID` to the entitlement
space, so a user who bought Pro before joining any work space, or who had no
Personal Space when R-C was created, is found. When whether E holds changes,
it also raises `sync.rev`, resets `activeSpaceID` on a lapse (REQ
active-space), and enqueues `WorkPlanSync` (REQ concurrency-and-convergence);
a renewal, a scheduled switch or a cancel-at-period-end changes nothing in
Work. `entitlementSpaceID` is `""` until the hook first resolves a payer for
the user: the gate, `Admit` and the home page then skip the E read,
because no E naming that user can exist before then.

**LIVE checkout opens only after the cutover.** In production, Sneat Work's Pro
start is switched off by configuration until the cutover's verification passes
(REQ cutover). Staging and the emulator are unaffected.

#### REQ: test-live-isolation

**Work records are modeless.** Stripe TEST is used only in non-production
Firebase projects (staging and the emulator). Production sells LIVE only. Each
environment's Work records (R-C, R-D and R-W) and its Paymentus product records
therefore exist once, with no mode
dimension.

**But the production Paymentus host sees TEST traffic** (verified 2026-12-11):

- The production host (`sneat-app`, project `sneat-eur3-1`) is deployed with
  both `STRIPE_SECRET_KEY_TEST` and `STRIPE_SECRET_KEY_LIVE`, and both webhook
  secrets (sneat-go `.github/workflows/deploy-cloudrun.yml:671-672`).
- It mounts `POST /v0/paymentus/webhook/stripe/test` beside `/live` (sneat-go
  `pkg/modules/checkout/module.go:118-119`).
- G7 takes the mode per call (`Start.Live`, event `Live`) and asks the
  product's `Config.Stripe(live)` for a client (paymentus
  `stripesubs/stripesubs.go:354-360`). DataTug's `Stripe(live)` returns either
  client (sneat-go `checkout/runtime.go:474-485`), and DataTug keys its record
  by mode (`proSubscription/{live|test}`, datatug
  `models4datatug/pro_subscription.go:22-26`).
- The dispatcher records events of another deployment's `scope=` as
  "ignored" (paymentus `stripeevents/stripeevents.go:13-14`). G7 rejects a
  subscription whose `product`, `scope` or mode does not match the event
  (`stripesubs/facts.go:108`).

**So Sneat Work guards its G7 boundary:**

- **One mode per host.** The host's Work mode is configuration: `live` only in
  the production project, `test` everywhere else. A host whose mode does not
  match its project, or which has no Stripe key of its Work mode (`sk_live_`
  for `live`, `sk_test_` for `test`), refuses to start.
- **One client.** Sneat Work's G7 `Config.Stripe(live)` returns a client only
  when `live` equals the host's Work mode, and nil otherwise, so G7 fails any
  other-mode call with `ErrNoStripe`.
- **Hooks drop the other mode.** The `Ready`, `Terms`, `Refused` and `Facts`
  hooks refuse any start or fact whose `Live` differs from the host's Work
  mode, writing nothing.
- **Own scope.** Sneat Work's G7 `Config.Scope` differs per project, so a TEST
  subscription created by staging is ignored by production's dispatcher.

Other products on the same host keep their own per-mode handling.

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
feeds the cap, the month's activity and the audit, and in phase 2 Business usage.

**Shared resources.** A user who is not a member and edits a list shared into a
work space performs a billable action in that space. It is allowed only with
Pro (in phase 2, also when the space is covered by Business); otherwise it is
refused with
`pro_required` (PROPOSED, OQ-15). This prevents shared lists from bypassing the
one-team limit.

#### REQ: gate-at-common-write-point

The gate is Sneat Work's `WriteGate`, behind core's write-gate port (core REQ
write-gate-port):

- **Every billable operation runs in a guarded transaction**: a `dal4spaceus`
  runner or `RunGuardedWrite`. `PrepareWrite` does the gate's reads and
  decision before the module's worker runs. `ApplyWrite` records the month
  and publishes the audit row after it.
- **Classification.** Each module registers every write operation it exposes,
  with its kind: billable `standup`, `retro`, `list` or `task`; or
  `unbillable`. In a work space, an unregistered operation is refused with
  `operation_unclassified` (fail closed).
- **Own transactions are not allowed.** Verified at `origin/HEAD`, 2026-12-11:
  - **listus.** List and item writes use `RunListWorker`, which wraps a
    `dal4spaceus` runner, except two that open their own transactions:
    `ReorderListItem` (`listitem_reorder.go:31`) and `item_date_task.go:40`.
  - **meetingus: no write uses a `dal4spaceus` runner today.** Every standup
    write (scrumus `add_task`, `add_comment`, `delete_task`,
    `set_task_completion`, `set_metric`, `thumbup`) runs in meetingus's own
    `RunMeetingWorker` transaction (`facade4meetingus/db_helpers.go:72`). So
    do `toggle_timer` and the retro helper. These run in their own
    `runReadwriteTransaction`:
    - scrumus `reorder_task`, and `get_scrum`, which writes;
    - retrospectus `add_retro_item`, `delete_retro_item`, `move_retro_item`
      and `fix_counts`.

  `RunMeetingWorker` MUST become a guarded runner (through `RunGuardedWrite`),
  and every other listed transaction MUST move onto one. Core's guard test
  fails on any such transaction.
- **Real entry points.** A second guard test calls every classified billable
  route on the Sneat Work host, in a work space, with a gate that refuses.
  It asserts a 403 and **zero writes**. A route that reaches the database
  outside the gate fails it.

- **Gate required.** A host serving Sneat Work refuses to start without the
  gate, as without the policy (core REQ policy-required-for-marked-spaces). If
  the gate cannot be resolved at write time, a content write in a marked space
  is refused with `write_gate_unavailable` and writes nothing.

So a new endpoint cannot bypass the cap or the activity record.

#### REQ: billable-gate

Every billable action in a work space passes the gate, inside the write's own
transaction, server-side, with no client value deciding the outcome. All its
reads happen in `PrepareWrite`, before any write.

**Membership operations** (grants, leaving, admin removal, contact
archive) are governed by core's admission port, not by the gate: the gate
allows them at once, so leaving an archived space and the cutover job's
propagation are never refused here.

**Unbillable operations** (REQ gate-at-common-write-point) pass steps 1 to 3
below, which need only the space record, and are then allowed before any
gate read: no mutation ID is required, and the gate writes and publishes
nothing. A read that writes lazily (scrum `get_scrum`) serves a pure read,
skipping its lazy write, when the space is archived or in maintenance.

**The cutover job** carries core's maintenance pass, which exempts its
guarded writes from step 2 in the named trees.

**Reads.** Steps 1 to 3 below are checked first, on the space the runner has
already loaded, so a refused request there costs no gate read. A billable
request without a mutation ID is then refused with 400, also before any gate
read. The runner
has read the space, including its `status` and `ancestorSpaceIDs`. Each later read depends on the one before, so the gate
reads in up to four rounds, all in `PrepareWrite`, before any write:

1. `GetMulti` of 3 documents: the actor's plan record (R-C), S's R-D and the
   actor's R-W in S;
2. the entitlement E, at R-C's `entitlementSpaceID`, skipped when that is
   `""` (no E naming the user exists yet; REQ pro-entitlement). If E
   holds, reading stops here;
3. **a Free actor only:** the user record (briefs, for the counted set);
4. **a Free actor only:** `GetMulti` of the space records of their
   candidate memberships other than S and of their archived work-space
   briefs, `k` documents.

A Pro actor's action reads 4 documents beyond the space, in 2 rounds; a Free
actor's reads `5 + k`, in 4 rounds, or `4 + k` in up to 3 rounds when E is
skipped (`entitlementSpaceID` empty, a user who never opened checkout); the
cost table has the detail. `k` is the number of those briefs:
typically 1 to 2, more for a user who lapsed from Pro with many teams.

**Then, in order:**

1. **Not a work space:** no gate, no activity record.
2. **Maintenance** (REQ cutover): refused with `work_maintenance`.
3. **Archived.** S's `status` is not `active`: refused with `space_archived`.
   The space record is authoritative, so this holds while the archive's member
   batches are still running.
4. **R-D missing:** refused with `work_state_missing`, and logged.
5. **Retries** need no gate step here: the module's item IDs are derived
   from the mutation ID (REQ monthly-activity). A worker that recognises a
   replay reports it, and the gate's apply then writes nothing (below).
6. **The actor's own view, corrected in memory:**
   - **Plan.** If the actor's R-W in S is counted and its `basis` differs from
     their current plan (whether E holds), the corrected R-W and R-D are computed.
   - **Status (Free actor).** Where a space record's `status` differs from
     the actor's brief, the unfinished archive or restore is applied to the
     actor's sets (REQ counted-memberships): a restored child shadows its
     parent again, an archived one releases it.
   - **Stored state (Free actor).** S's `(counted, basis)` derived from the
     corrected view is compared with the actor's stored R-W in S, whatever
     made them differ (an unfinished transition, or a grant that converged
     the R-W during an archive later reversed by a restore). Where S is
     counted but the stored R-W is not, the actor is added to S's
     `freeMembers` in memory, by the delta rule, before the active-space and
     first-nine steps.
   - **Unconverged rank.** Other members of S may be missing from its
     `freeMembers` (a restore whose fan-out has not reached them), so when S
     has more than nine members, a Free actor's rank is not trusted (a) after
     a status or stored-state addition, or (b) while S's own archive or
     restore fan-out is in progress (core `briefFanout` set with
     `affectsRank` true on the loaded space record, from the transition's
     commit until the chain finishes), even for an actor the chain has
     already converged. A rename's run sets `affectsRank` false (R51), so it
     never triggers this, unless it superseded an unfinished archive or
     restore chain, whose `true` it keeps. Only the first-nine step (10) uses this:
     where the rank would decide, it answers `work_converging` (503, retry
     shortly) until the fan-out finishes. A refusal on other grounds
     (`pro_required`) is not delayed by it. With nine members or fewer, the actor is in
     the first nine whatever the order. A plan correction alone (a lapse)
     needs no such check: its place is the actor's own join time (R28).

   **Known limit (R52).** While a child's archive or restore is converging,
   its parent's `freeMembers` can be partial, so a Free member of the
   parent may briefly rank inside the first nine. The founder accepted it:
   it lasts seconds, is rare, and the worst case is one extra Free post.
   There is no marker on the parent.

   Every later step uses the corrected view.
7. **Pro holds** for the actor (E holds): allow, basis `pro`.
8. **Free actor: resolve the active space** (REQ active-space). With no valid
   selection and S eligible, S is selected for this action.
9. **Free actor, and S is not their active space** (an ancestor, a shadowed
   or paused team, or a solo space while they have a counted team): refused
   with `pro_required`. Exception: with no valid selection and S counted for
   the actor but not eligible only because of its rank (a lapsed user who
   is tenth in their team), the action goes on to step 10, so the refusal
   names the cap. The offer is Pro, plus Business ("coming soon" in
   phase 1) when S is a company or an ancestor.
10. **Free actor outside S's first nine** (REQ free-member-cap): refused with
    `free_member_cap`; while the rank is not trusted (step 6), refused with
    `work_converging` instead, also where the rank would allow.
11. **Otherwise:** allow, basis `free`.

**Errors are typed and carry their HTTP status** through core's port (core REQ
write-gate-port): missing mutation ID 400;
`pro_required`, `free_member_cap`, `space_archived` and
`operation_unclassified` 403; `work_maintenance`, `work_state_missing`,
`work_converging` and `write_gate_unavailable` 503.

**On a replay** (the worker reports that every item it would create already
exists, that the item it would delete is already absent, or that its update
changes no persisted value, core REQ write-gate-port), `ApplyWrite` is
skipped. The replay is recognised only by a retry that passes the gate's
steps as they stand now: a retry refused by the current gate (the space
was archived meanwhile, say) returns that refusal, changes no item, marks
no activity and writes no row. On a replay that passes, `ApplyWrite` is skipped: no `activeMonths`
change, no audit row, no selection or correction write. A December action
whose response was lost and that is retried on 1 January therefore does not
make January active.

**On allow** (`ApplyWrite`, after the worker), in the same transaction, the
gate adds the month to R-D `activeMonths` if missing and publishes the audit row (REQ monthly-activity), the selection
from step 8, and the plan correction from step 6. The status correction is not
persisted by the gate; the transition's own batch does that.

A refusal writes nothing. Phase 2 inserts a billing-scope step and a coverage
step (REQ business-coverage).

The gate lives in the Sneat Work backend, `sneat-work/backend` (R29: "sneat-work/backend"),
and is offered as a port that sneat-go only wires.

#### REQ: free-member-cap

In a work space, a Free member's billable actions are refused once **more than
9** Free members count S, and they are not among the **first 9 by join order**
(R7, R8, R18, R23: "Only the newest").

- **Who is counted.** Users for whom S is a counted membership, active or
  paused (PROPOSED, OQ-25). Shadowed members (every member of an
  ancestor through propagation) are never counted (R26, R27). Pro members are
  not counted.
- **Join order.** The tuple `(joinedAt, uid)`, everywhere. `joinedAt` is the
  time the user's membership of S was granted (R-W); for a solo space's
  creator, it is the creation time. Equal times break by `uid`.
- **Pro actors** are never refused. The cap blocks only the Free members beyond
  the first 9, whoever triggers the activity.
- **Phase 2:** covered spaces have no cap (REQ business-coverage).
- **The first nine are recomputed, never maintained.** R-D holds S's
  **Free-member index**, `freeMembers` (`{uid: joinedAt}`), one entry per
  counted Free member: exactly the R-W documents with `counted` and basis
  `free`. Every transaction that changes a member's `counted` or `basis` in S
  already writes that R-W and R-D, and sets or deletes the member's index
  entry in the same write. The first nine are computed from the index in
  memory, by `(joinedAt, uid)`, whenever they are needed.
  - There is no stored first-nine list, no promotion task and no
    insertion rule: when a member leaves or goes Pro, the next member in
    order is in the first nine at once.
  - The index is idempotent: re-applying a change sets the same entry.
  - **Scale.** An entry is about 40 bytes, so R-D stays under 100 KB up to
    about 2,000 Free members in one space; it is read whole by the gate.
    Spaces this large are a phase 2 concern (OQ-20, OQ-22).
  - A periodic check is not needed: an operator command compares the index
    with an R-W query for any space on demand.
- **Warning, not block.** A grant that makes a space's count of Free members
  exceed 9 succeeds. The inviter and the new member are told that the new
  member's billable work needs Pro.

#### REQ: ancestor-posting

A member of an ancestor for whom it is shadowed (every team member, through
propagation, R35) may do member-level billable work there only with Pro, or in
phase 2 when the ancestor is covered by Business (R24 as narrowed by R26:
"Free = one active space"). The action makes the ancestor an active space this
month. A Free actor's attempt is refused with `pro_required`, with the Pro and
Business offer. Pricing is enforced only by the Work gate; core's `member`
role allows the write.

Admin actions in an ancestor need a manager role (core REQ
inherited-rights-allowlist), which propagation never gives.

Contact details in an ancestor follow core REQ inherited-rights-allowlist
(former core OQ-8, (Recommended) default, founder pre-approval, 2026-12-11):
every member sees names and roles; phone, email and other details only a
manager, or a reader in their own team (plan task 24).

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
3. when E holds on its live listener, resubmits the operation once, with
   the same mutation ID.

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

### Monthly activity

#### REQ: monthly-activity

Sneat Work keeps two records of billable work:

- in Firestore, **the months in which a space was active**: R-D
  `activeMonths` (R46), written atomically with the action;
- in BigQuery, **an audit row per billable action** (R43), from which the
  billing report is built (R44). Nothing in the product reads it.

R42 to R46 replace R20's "audit of billable actions and counters per month":
counts are computed in BigQuery.

**R-D `activeMonths`** (R46): the last 12 months in which S had billable
activity, as `YYYY-MM` strings, sorted, newest last; for example
`["2026-11", "2026-12"]`. It replaces `lastActiveMonth`, which is its last
element. (The founder suggested `months`; `activeMonths` says what it holds.)

- **Write rule.** The gate already reads R-D on every billable action, so
  this costs no read. If the current UTC month is not in the list, the gate
  inserts it in sorted order and drops the oldest beyond 12 (so clock skew
  between instances at midnight cannot unsort or duplicate it), in the action's own
  transaction (R20): the action and its month commit together or not at
  all. That is 1 write per space per month; every later action that month
  writes nothing to Firestore for activity. It is never written outside the
  transaction: a committed action could then leave its month unmarked.
- **Why 12.** Invoicing month M runs in M+1, so 2 months would do; 12 leave
  room for late runs and disputes. Older history is in the BigQuery audit.
- **Size and indexing.** 12 short strings, under 120 bytes; no exemption is
  needed, and nothing queries it.
- **Contention.** R-D is written once per month for this, by the month's
  first action; two first actions at the same moment conflict once, and the
  retried one finds the month present.

**The BigQuery audit (R43 to R45).** Table `sneat_work.billable_actions`, one
row per allowed billable action: `action_id`, `occurred_at`, `space_id`,
`root_space_id`, `user_id`, `operation`, `kind` and `basis`. `occurred_at`, a
UTC `TIMESTAMP`, is the only time column: no month, year or day is stored.
It follows the existing `ai_telemetry.events` pattern (sneat-core-modules
`aicloud/telemetry`, sneat-go `pkg/modules/aicloud/telemetry.go`): Pub/Sub
with a BigQuery subscription (`--use-table-schema`, a dead-letter topic),
partitioned by day on `occurred_at`, clustered by `space_id` and `user_id`,
and kept 24 months by partition expiry (R50; former OQ-21), set as 730 UTC
days (`partition_expiration_days = 730`), the value every retention rule
here uses.

- **Identity.** `action_id` = `base62(sha256(spaceID, actorID, operation,
  mutationID))`, each field length-prefixed so no field can shift into the
  next, so a transaction rerun and a client retry produce the same ID, and a
  mutation ID reused in another space or operation never shares one. Every count
  removes repeats by `action_id`.
- **One clock reading, in UTC (R48).** The gate reads the server clock once
  per transaction attempt and truncates it to microseconds, BigQuery's
  `TIMESTAMP` resolution, so the instant written and the month derived from
  it never differ by rounding. That instant is the row's `occurred_at`, and its
  UTC `YYYY-MM` is the month the gate checks and appends to `activeMonths`.
  The day partitions and the view's month are UTC as well: BigQuery's
  `DATE()` defaults to UTC. An action at 23:59:59 UTC on 31 December is in
  December on both sides, whatever the user's or the server's time zone.
- **The dedup view.** `billable_actions_dedup` keeps one row per `action_id`,
  the latest (as `ai_telemetry.events_dedup` does: the last attempt is the
  one most likely to have committed), and adds `month` = `DATE_TRUNC(DATE(occurred_at), MONTH)`,
  computed, not stored. It is for ad-hoc reads only: a filter applied
  outside the view cannot prune partitions, because the dedup's window
  function sits between them, so a query through it scans the whole table.
- **Report queries** filter the base table on a half-open UTC range of
  `occurred_at` first, so BigQuery reads only that month's partitions, and
  remove repeats after the filter. A filter on a derived or stored month
  column would not prune. The December billing report:

  ```sql
  WITH december AS (
    SELECT space_id, user_id
    FROM `sneat_work.billable_actions`
    WHERE occurred_at >= TIMESTAMP('2026-12-01 00:00:00+00')
      AND occurred_at <  TIMESTAMP('2027-01-01 00:00:00+00')
    QUALIFY ROW_NUMBER() OVER (PARTITION BY action_id ORDER BY occurred_at DESC) = 1
  )
  SELECT space_id, COUNT(DISTINCT user_id) AS people, COUNT(*) AS actions
  FROM december
  GROUP BY space_id
  ```

- **When (R45).** The row is written **before the commit**, inside the
  transaction function, in the gate's `ApplyWrite` after the worker has run
  and the gate has allowed the action. Writing it more than once is
  harmless: nothing is charged per action, and repeats are removed by
  `action_id`.
- **Failover (founder's question, 2026-12-11).** `ApplyWrite` writes the row
  in up to two ways:
  1. publish to the Pub/Sub topic, bounded at 1 second;
  2. on a publish error or timeout, write the same row directly to
     `sneat_work.billable_actions` with BigQuery `tabledata.insertAll`,
     bounded at 1.5 seconds. It succeeds only when the call returns and its
     per-row `insertErrors` is empty; an HTTP 200 with a row error is a
     failure. `insertId` is `action_id` plus the row's UTC month, so
     BigQuery's best-effort dedup can never drop a later month's row of the
     same action.

  When both fail, the outcome depends on R-D, which the gate already holds
  (R49):

  - **The current UTC month is already in `activeMonths`:** the space is
    already billable for the month. The gate logs at ERROR with
    `action_id`, `space_id`, `user_id` and `operation`, increments the
    alertable metric `work_audit_write_failed`, and lets the action commit.
  - **The month is not in `activeMonths`** (this action would make the space
    active): the action fails with 503 `audit_unavailable`; nothing commits,
    and the client retries with the same mutation ID.

  The worst case is about 2.5 seconds. Pub/Sub usually accepts in tens of
  milliseconds; the AI telemetry publish allows 300 ms best-effort
  (sneat-core-modules `api4aicloud/interaction.go`), and the audit allows
  more because a refused post costs more than a slow one. insertAll rather
  than the Storage Write API: sneat-go has no BigQuery client yet, its
  Pub/Sub adapter uses the REST `google.golang.org/api/pubsub/v1` service,
  and insertAll is one REST call in the same library family
  (`google.golang.org/api/bigquery/v2`); the Storage Write API needs a gRPC
  stream for a single row.
- **The invariant (R49).** Every month in `activeMonths` has at least one
  audit row submitted: the action that added the month could commit only
  once its row was accepted by Pub/Sub or written to BigQuery. A row Pub/Sub
  accepted reaches the table after delivery (or the dead-letter replay),
  which is why the report waits for delivery (below); the coverage holds
  for months whose every UTC day is inside the 730-day retention, and a month retained in
  `activeMonths` past it has no rows to report anyway. R49's commit
  decision stays based on the transaction's R-D read. So the BigQuery
  billing report can never miss a billable space-month; a row lost later in the month costs audit detail
  only, never billing. Rows Pub/Sub accepted but BigQuery refused wait in
  the dead-letter topic, which alerts and is replayed, so they still count.
- **Per attempt.** The decision is taken in each transaction attempt from
  that attempt's R-D read. A rerun reads R-D again and decides again; the
  row is written again in every attempt.
- **Two first actions at once.** A and B are Backend's first actions of
  January, both read R-D without "2027-01", A's row is accepted and B's
  both writes fail. B's `ApplyWrite` returns 503 `audit_unavailable`, which
  aborts B's transaction without a rerun (core REQ write-gate-port), and A
  commits the month. B's client retries with the same mutation ID: that
  attempt reads R-D with "2027-01", and if the writes still fail it logs
  the ERROR and commits. B is never committed without a row while the month
  is absent; the only cost is one 503 and a retry.
- **Duplicates from failover.** A publish that timed out but was delivered,
  followed by the direct write, leaves two rows with one `action_id`.
  insertAll's `insertId` removes repeats only on a best-effort basis and only
  within a month; the removal by `action_id` covers the rest, as it does for Pub/Sub redelivery
  and reruns.
- **One schema.** Both paths send the same row, built by one function; a
  test checks that the Pub/Sub message and the insertAll row are identical.
- **Failover is visible.** Every failover is logged with the Pub/Sub error
  and counted by the metric `work_audit_failover` with outcome `direct_ok`
  or `both_failed`. Routine failovers mean Pub/Sub is unhealthy. An action
  committed without a row is counted by `work_audit_write_failed`, which
  alerts.
- **Residual risk.** Pub/Sub and BigQuery are separate services: either one
  failing does not block posts. A failure common to both, such as a regional
  outage, a revoked IAM grant or a network fault between the backend and
  Google's APIs, blocks only a space's first billable action of a month,
  until it ends (R49); later actions in an already active month commit
  without their rows.
- **Phantom rows.** A row can exist for an action that never committed: a
  crash after the write, a final transaction failure, or a later error,
  with no successful retry. Nothing is charged per action, so such a row
  only adds a stray line to the audit; it cannot make a team billable.
- **Billing source (R44 to R46).** The billing report above proposes the
  active `(space_id, month)` pairs; each is confirmed by reading the space's
  R-D by ID (1 read per candidate space) and checking `activeMonths`. A pair
  not in `activeMonths` is a phantom and is not billed. Phase 2 charges the
  confirmed pairs through Paymentus metering (REQ business-usage-report).
- **When a month's report is final.** Rows Pub/Sub accepted can still be
  undelivered or in the dead-letter topic. A row's `occurred_at` is read at
  the start of its transaction attempt and can precede its publish by up to
  the 270-second transaction limit plus the write bounds, so the delivery
  cutoff for month M is the end of M plus 5 minutes. The report for
  M runs on or after the 2nd of M+1 (UTC), and only when the BigQuery
  subscription is drained up to the cutoff (it has no undelivered message,
  or its oldest undelivered message was published after the cutoff), the
  dead-letter replay subscription has no unacknowledged message, leased
  ones included, in two readings of its backlog 10 minutes apart (the
  operator acknowledges a dead letter only after recording it in an
  incident and replaying it, so a dead letter whose alert is still on its
  way, or one an operator holds, keeps every open month `incomplete`), and
  no **delivery incident** holds M. An incident is opened by every
  dead-letter alert and by every alert that the primary subscription's
  oldest undelivered message is older than 1 day (well inside its 7-day
  retention, so a row cannot expire unnoticed even if forwarding fails).

  - **A dead-letter incident.** The operator pulls its messages from the
    replay subscription, records each row's `action_id` and UTC month, from
    its `occurred_at`, republishes it to the main topic, and acknowledges it
    once Pub/Sub accepts the republish. It holds
    a month while one of its rows from that month is not confirmed in the
    base table by `action_id` **and** that month (a row of the same action
    from another month does not count). Once its messages are replayed and
    acknowledged, a January row's incident leaves a drained December free
    to close.
  - **A primary-backlog incident.** Its rows cannot be pulled: the primary
    is a BigQuery export subscription. It records `t0`, the publish time of
    the oldest undelivered message at the alert, and holds every UTC month
    from that of `t0` minus 5 minutes to that of the time the backlog
    drains. It closes only when the subscription is drained (two readings
    of zero, 10 minutes apart) before `t0` plus the 7-day retention, the
    oldest message's absolute expiry: every later message expires later,
    so none was lost. A message dead-lettered meanwhile is covered by its
    own dead-letter incident. If the backlog is not drained by that
    deadline, the incident never closes and its months stay `incomplete`.
  - An incident whose months are still unknown holds every open month. A
  January incident therefore never holds a December that has drained.
  Otherwise the report says `incomplete` and is rerun; an incident whose
  rows expired unconfirmed keeps its months open. A month any of whose UTC
  days is past the table's 730-day partition expiry (the same setting, so
  leap days count) is reported `not_retained`,
  never as final, so a historical rerun cannot return a partial month as
  complete. Direct writes do not
  pass through Pub/Sub and need no check. The operator owns
  dead-letter replay. A row replayed after a final report reopens that
  month: the report is rerun, and phase 2 sends the difference as Paymentus
  late units (paymentus `metered-billing` REQ period-close).
- **Confirmation.** A candidate month found in R-D `activeMonths` is
  confirmed, however old. One that is absent is a phantom, unless
  `activeMonths` is full (12 months) and the candidate is older than its
  oldest month, which means it may have been dropped: then it is
  `unverifiable`. A candidate whose R-D no longer exists (the space was
  deleted) is `unverifiable` too. `unverifiable` is never billed
  automatically; the audit rows stay for 24 months. Resolving deleted
  spaces is phase 2 work
  ([sneat-co/backstage#912](https://github.com/sneat-co/backstage/issues/912)).
- **The accounting month** is the UTC month sampled by the attempt that
  commits. An attempt that samples December and commits a moment after
  midnight is December's.
- **A retry across midnight.** A December attempt that wrote its row and
  failed to commit, retried and committed in January, leaves rows in both
  months in the base table. January is confirmed by the committing attempt
  (it is in `activeMonths`). December's row is a phantom: if it was the
  space's only December activity, December is not in `activeMonths` and the
  report excludes the space for December; otherwise it can raise
  December's action count by one. (A December action that committed and is
  retried in January is a replay and writes no January row.) Billing is per
  `(space, month)` and confirmed against `activeMonths`, so nothing is
  charged wrongly.
- **Refused actions** get no row. Logging them with `outcome:"refused"` is
  not recommended: refusals are already visible in logs and the gate's
  metrics, and a billing table should hold only billable rows.
- **Environments and access.** Each Firebase project has its own dataset and
  topic, so TEST and LIVE never mix. The backend's service account may
  publish to the topic and append rows to the table (BigQuery Data Editor
  on that table only).

**Retries.** Each billable operation carries a
client-generated **mutation ID**, generated once per user intent, reused on
every retry, and refused with 400 when missing.

- **Derived IDs.** Modules derive the IDs of the items they create from it,
  `base62(sha256(actorID, mutationID, i))`, length-prefixed like
  `action_id`, where `i` is the item's index in the request, 16 base62 characters (about 95 bits) for every new item
  and list, so two distinct intents never collide in practice. Existing items keep their IDs. The
  actor is part of the derivation, so two users can never collide.
- **Replay.** A retried create that still passes the current gate (core
  steps; see "On a replay") finds its items already present, changes
  nothing, returns the same IDs, and reports a replay to the runner (core
  REQ write-gate-port), so the gate writes no activity and no audit row.
  A retry of an attempt that never committed is not a replay: it is applied
  and billed in the UTC month sampled by its committing attempt (the
  accounting month, above).
- **Client-sent IDs** (scrum tasks, list items, which the app shows before
  the server answers): the client computes the same derived ID from its
  mutation ID (one shared function, in Go and TypeScript); the server
  recomputes it and refuses any other ID with 400 `item_id_not_derived`. An
  existing item at a derived ID is then a replay, even if someone has edited
  it since, so a retry never creates a second item. The app ships the shared
  function before the cutover.
- **Only with a mutation ID.** Derivation, `item_id_not_derived` and
  replay by ID apply only when the request carries a mutation ID. Outside
  work spaces (families, squads, personal spaces) a request may have none,
  and the module keeps today's random or client IDs; the derivation
  function refuses an empty mutation ID.
- **Replay is decided by the ID alone,** never by comparing content, so a
  genuine retry after someone renamed or edited the item is still a replay.
- **Updates, moves, reorders and deletes** are last-writer-wins, as today:
  a retried update re-applies its absolute values. A write that changes no
  persisted value (an update to the stored value, a reorder to the current
  order, an actor-keyed vote already in that state) is reported as a
  replay too, so its retry in a new month adds no month and no row. If
  another user edited the item in between, the retry overwrites that edit,
  exactly as the original request arriving late would; likewise a retried
  create whose item another user deleted in between creates it again. No
  module has version preconditions today, and adding them is out of scope
  (tracked in
  [sneat-co/backstage#911](https://github.com/sneat-co/backstage/issues/911)). A retried delete of an absent item is a replay.

The modules' current ID generation and the change each needs are in plan
task 7.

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
  Members' `coveredSpaceIDs` are recomputed by `WorkPlanSync`.
- **Money.** Prepaid capacity, metering, overage, invoices and VAT numbers
  belong only to Paymentus (`metered-billing`, `buyer-business-billing`). The
  company's product record E (`swork_business`) is the entitlement that
  `CoverageSync` mirrors. A
  reverse-charged EU business pays the full price with €0 VAT (R25).
- **Launch.** Business does not launch before both Paymentus features are
  Stable (R11).

**What phase 2 adds to phase 1 rules.** Phase 1 is complete without these;
none of them is built before task 16.

- **REQ counted-memberships.** Covered spaces leave the counted set and enter
  `coveredSpaceIDs` (R-C).
- **REQ billable-gate.**
  - After the R-D check (step 4), a billing-scope step: if R-D shows coverage, the
    action is reported (REQ business-usage-report), whatever the
    actor's plan.
  - After the Pro step, a coverage step: allow, basis `business`, no cap.
- **REQ free-member-cap.** Covered spaces have no cap.
- **REQ home-page-one-read.** "Covered by {company}" from R-C
  `coveredSpaceIDs`, within the plan labels' 2 reads.

**Business-only stored fields** (approved with task 16, not task 1):

- R-D `coverage` and `reported`;
- R-C `coveredSpaceIDs`;
- the R-W basis value `business`.

#### REQ: business-usage-report

Billing scope is decided by the gate's step 4, before the actor's plan is
considered, so a covered space with only Pro activity is billed.

On a covered space's first billable action in a month, for the current
subscription generation (R-D `reported` ≠ `{month, generation}`), the
gate:

1. **before commit**, enqueues a `ReportActiveUnit` Cloud Task. Its name is a
   hash of `(spaceID, month, generation)`, it carries `occurredAt`, and
   it has a 60-second delay;
2. sets `reported` in its transaction.

When the task runs, it re-reads R-D and reports to Paymentus only if the
transaction committed (the month is in `activeMonths` and `reported` is
set). Otherwise it does nothing. Nothing is lost if the
dispatch or the commit fails: a failed enqueue fails the transaction, and the
user retries.

The first covered action after a mid-month purchase reports the space, even if
the space was already active earlier that month. Activity before coverage
started is not billed. Paymentus de-duplicates reports itself; Sneat Work keeps
no store of what it reported beyond R-D's marker.

### Business: known issues (phase 2, open)

Phase 2 stays Draft and is outside this approval round. These round 2 review
findings are recorded here, not fixed. Each must be resolved before phase 2 is
proposed for approval.

- **Carbon 3. Children created under a covered company.** A child created
  after the Business purchase has no `coverage` until `CoverageSync` runs
  again, which today happens only when the company's E changes. Its first actions are not
  reported, and Free members are refused there. The fix direction:
  `CreateChildSpace` copies the parent's R-D `coverage` in the
  creation transaction (+1 read), plus an AC.
- **Astra 2. A usage report can be lost.** The named `ReportActiveUnit` task is
  enqueued before the commit. If it runs before a delayed commit, it exits
  successfully and the committed `reported` marker suppresses every later
  report. The fix direction: commit a durable report intent with the mutation
  (occurrence time, scope, generation), retained until Paymentus accepts
  it. A task must not exit on "not committed" until it is older than the
  270-second transaction limit.
- **Astra 3. Coverage transitions are not authoritative for the write.** A
  post between purchase and `CoverageSync` emits no report. After a
  cancellation, the stale mirror can grant Free access. The fix direction:
  decide coverage from the company E's effective intervals at write time, or reconcile
  committed actions against them. Test the month's only action on each side of
  both transitions.
- **Paymentus.** The phase 2 Paymentus specs list their own known issues:
  - `metered-billing`: Carbon 1, 2 and 8; Astra 4, 5 and 6; the metering half
    of Astra 17;
  - `buyer-business-billing`: Carbon 2 and Astra 7.
- **A space deleted before its month's report**
  ([sneat-co/backstage#912](https://github.com/sneat-co/backstage/issues/912)).
  Its R-D is gone, so its months are `unverifiable` and never billed:
  revenue leakage once Business is sold. Resolved in phase 2 (plan task 16).
- **The audit delivery-incident procedure**
  ([sneat-co/backstage#910](https://github.com/sneat-co/backstage/issues/910)).
  The close rules for a month's report are specified (REQ monthly-activity);
  the operator runbook and its automation are built and rehearsed with phase 2
  billing.

### Known issues (tracked, outside this review)

- **Retried updates and deleted items**
  ([sneat-co/backstage#911](https://github.com/sneat-co/backstage/issues/911)).
  Updates are last-writer-wins, so a retried update whose first attempt
  committed can overwrite an edit made in between, and a retried create can
  recreate an item deleted in between. Fixing it needs version preconditions,
  outside the pricing work.
- **Support-made subscriptions**
  ([sneat-co/backstage#915](https://github.com/sneat-co/backstage/issues/915)).
  The support command's create and recovery for space products are not
  specified; until they are it refuses them, so every Pro subscription
  comes from a checkout. Support re-grants (OQ-12) wait for it.
- **Reversal cancel racing a renewal**
  ([sneat-co/backstage#914](https://github.com/sneat-co/backstage/issues/914)),
  paymentus `space-products` REQ reversal-outcomes.
- **Checkout restart and expiry races**
  ([sneat-co/backstage#909](https://github.com/sneat-co/backstage/issues/909)).
  The interleavings beyond those paymentus `space-products` REQ checkout
  already specifies are checked against the code in plan task 21.
- **A parent's first nine during a child's fan-out (R52)**, accepted: see
  REQ billable-gate, step 6.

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

- **First payment** declined or needing 3DS: the subscription is
  `incomplete`, and there is no Pro. G7 saves the card on a setup page and
  charges off-session, so 3DS happens on Stripe's hosted invoice page: E
  `actionInvoiceID` is set, and **Complete payment** opens it (REQ
  pro-entitlement) only while E has no `pending`: once a replacement
  checkout has started, the sheet follows it (its open card page, or
  "processing" after `Ready`), as paymentus REQ checkout orders the cases. The refused operation stays kept.
- **Renewal fails:** `past_due`. Pro holds through the merchant's Stripe retry
  window (paymentus `stripe-settings` §2). E `paymentFailed` and
  `actionInvoiceID` drive the "Update card" or "Pay invoice" banner.
- **Recovery:** `active`, and the banner clears.
- **Stripe gives up:** `ended`.

Sneat Work keeps no timer of its own.

#### REQ: lifecycle-refunds-disputes

Refunds and disputes go through Paymentus, which owns the outcome (paymentus
`space-products` REQ reversal-outcomes, `refund-lifecycle`). Sneat
Work stores no refund, dispute or subscription state; it sees only E.

- **Ends Pro:** a settled full reversal (succeeded refunds, lost disputes and
  out-of-band refunds reaching the captured amount) of the **current**
  period's invoice. Paymentus cancels the subscription through a task bound
  to that subscription and invoice, which re-reads the subscription when it
  runs and does nothing if a later invoice has become the latest.
- **Changes nothing:** an open dispute, a pending refund, a partial reversal,
  or a reversal of an earlier period's payment.

Support re-grants by a new subscription (OQ-12) are deferred: the support
command refuses space-product subscriptions until
[sneat-co/backstage#915](https://github.com/sneat-co/backstage/issues/915)
specifies their create and recovery. Until then a re-grant is a new
checkout by the buyer.

#### REQ: lifecycle-downgrade

When Pro stops holding:

- **Nothing is removed.** No membership, data, role or activity record.
- **The active space.** The entitlement-changed hook clears `activeSpaceID`
  (REQ active-space). With more than one counted space, the first one where the
  user performs an allowed billable action after the lapse becomes active,
  in that action's transaction. The others are paused (decision table).
- **Counts.** `WorkPlanSync` moves the user from Pro to Free in every counted
  space. Their place in each first nine follows from their original
  `joinedAt` (REQ free-member-cap).

### Archive and restore

#### REQ: archive-and-restore

- **Archive.** The space leaves every member's counted set (core REQ
  status-hook). From the archive's commit on, the space record says
  `archived`, so the gate refuses every write and `Admit` every grant with
  `space_archived`, even while member batches are still running (REQ
  billable-gate, REQ admission-policy). An open invitation stays open.
- **A child of an archived parent** cannot be restored (core REQ
  child-counters).
- **Restore.** The space re-enters the counted set of each member for whom it
  is a lowest, non-solo membership. A Free member who now has more than one
  counted membership keeps their active space, and the restored space is paused
  for them. Restoring is never refused.

  Archive, join another team, restore therefore gives a paused team, never two
  active ones.
- **Last member.** The last member of a solo team can delete it or archive it
  (core REQ last-member-can-close). This needs a cleanup participant for every
  module on the space. listus and meetingus register theirs (plan task 7), each
  reporting core's **deferred** outcome (core REQ last-member-can-close): a
  tombstone in the delete transaction, no query in it, and a delayed unnamed
  task that deletes the content in batches. Sneat Work's `work` participant
  has no history left in Firestore (R46): in the delete transaction it
  deletes the member's R-W and S's R-D, 2 writes, and reports **empty**. Its
  audit rows stay in BigQuery.

### The brief's edge cases (§2)

#### REQ: edge-cases

| Case | Rule |
|---|---|
| Membership in a non-leaf unit | It counts unless it is an ancestor of another of the user's candidate memberships (R27). Propagation makes every team member a member of its ancestors, which therefore never count for them. |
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

The sneat.work home page renders **the spaces list from exactly 1 read**,
`users/{uid}`, including rules reads: the briefs, each with `title`, `status`,
`parentSpaceID` and `modules`. **Plan labels add at most 2 more reads by
ID**, loaded after the list without blocking it, R-C first, because R-C says
whether and where E is:

- `users/{uid}/ext/work` (R-C): `activeSpaceID` and `soloSpaceIDs`, which with
  the briefs give "Your team", "Paused" and "Setting up";
- the entitlement E on the Personal Space: "Pro until {date}", the period, a
  cancellation, and the dunning or **Complete payment** banner.

One read cannot serve both without copying Paymentus's entitlement into
Sneat Work's record, which R32 rules out. Firestore rules authorise both from
the path and the document itself, so neither adds a rules `get`: R-C by the
`uid` in its path; E by `plan.payerUserID` or, for a pending-only checkout,
`pending.payerUserID` (read with defaults, so a missing `plan` does not deny
the read). The client reads E only when R-C's `entitlementSpaceID` is set:
a Free user who never started a checkout has none, so the labels cost 1
read. An absent E is never readable without a rules check, so no one can
probe which spaces hold a product. One rare case costs 1 rules `get`: after
a first checkout that failed (no `plan`, no `pending`), E is read as a
member of the entitlement space.

**Parent names.** Briefs carry only `parentSpaceID` (R33, R34). The list shows
a team's parent chain ("Backend · Engineering · Acme") only where those
parents are themselves in the list, which propagation makes the usual case;
otherwise it shows the team alone. Reading parent space records for the chain
would cost 1 read per parent, and is not done.

No feature in this spec may add a read to the spaces list.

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
no existing customers, and there are about 30 Work spaces. The cutover is
therefore **one maintenance window with one global pass**, not a live
migration. Its exact steps are plan task 8; the spec fixes these invariants:

- **Founder-approved list.** An operator command lists the candidate trees
  (`company` and `team` spaces of no other product); the founder approves them.
- **Still sources.** While `work.maintenance` (host configuration, not a
  stored record) is set, Sneat Work's policy names
  the approved trees to core (core REQ policy-required-for-marked-spaces).
  Before the first marker is written, core refuses every grant, removal,
  archive, restore and guarded content write in those trees with
  `work_maintenance`, marked or not. No write in an approved space can bypass
  the gate, and no membership changes under the pass. The pass starts only
  after the fence of plan task 8: no instance with the old configuration
  serves traffic **and** every transaction, task and brief fan-out started
  under it has finished (rehearsed with a grant paused inside its
  transaction when maintenance begins).
- **No paid state to lose.** LIVE Pro checkout stays off until the verify
  passes (REQ pro-entitlement). The pass still reads each user's entitlement E
  and derives `basis` from it; it never assumes Free.
- **Recomputed from sources, idempotently.** The pass marks the approved
  spaces, propagates memberships upward through core's standard path, and
  writes each user's plan record, each membership's R-W (`joinedAt` from the
  member contact's `createdAt`, else the space's; ties by `uid`) and each
  space's R-D. A rerun deletes any R-W whose user is no longer a member, and
  recomputes that user's plan record.
- **Deterministic.** R-C `entitlementSpaceID` is written only where E
  already exists (else `""`); a Free user with more than one counted
  membership gets as active space the one with the earliest
  `(joinedAt, spaceID)`; an existing R-D `activeMonths` is kept on a rerun.
  So the pass and the verify agree on every run.
- **Verified before resuming.** A read-only pass recomputes every derived
  record and compares; the window ends only on a clean comparison. Then LIVE
  checkout opens and the flag is cleared.

After the cutover, creation commits R-D, the creator's R-W and R-C with the space
(REQ admission-policy). A marked space without R-D is refused with
`work_state_missing` and logged.

Sneat Club squads and every other unmarked tree are untouched: no marker and no
`inheritUpward`.

### Money references

#### REQ: money-references

Sneat Work states only its commercial terms. Everything else is a reference:

- **Pro:** paymentus `space-products` (the product record E,
  checkout, reversal outcomes, the change hook) over G7 `backend/stripesubs`
  (Start, Terms, Facts, Cancel, card update, hosted invoice), plus the
  prerequisite Uncancel.
- **Period change:** `card-subscription-changes` REQ scheduled-price-change.
- **Money movement:** paymentus `wallet-money-movements`.
- **VAT:** paymentus `vat` REQ automatic-tax-everywhere, shipped in
  paymentus `backend/v0.111.0` (`automatic-tax-on`, f256dfb8). Phase 1 Pro checkout collects no tax ID, so every Pro
  buyer pays €11 or €99 with VAT included. Business money references are in
  REQ business-coverage (phase 2).
- **Event dedup:** Paymentus `processedMessages` and the G7 stale-snapshot
  guard. The Sneat Work hooks add no dedup of their own.

Sneat Work keeps no balance, ledger, invoice, prepaid capacity, refund state
or subscription state (R32).

## Storage layout

**Approved (R50, 2026-12-11).** The founder approved this layout from the
plain-English storage review with every field, cost and example (R30: "Show
me details first"; backstage rule `storage-layout-needs-human-approval`),
including the extension ID `work` (the `sneat-go-core/firestorepolicy`
registry has `team` and gets `work`, plan task 4), the BigQuery audit with
its direct-write failover and 24-month retention, and all times in UTC.
R51 ("Add the flag (Recommended)") adds core's `briefFanout.affectsRank`.
Phase 2 fields are approved separately with plan task 16. A change to any
record here needs a new approval.

**What the rulings changed.**

- **R31:** nothing is a field of `users/{uid}`; Sneat Work's per-user state is
  the document `users/{uid}/ext/work`.
- **R32:** the subscription is Paymentus's generic product record E
  (paymentus `space-products`). The former R-A
  (`proSubscription/current`) and R-B (`proStarts`) are gone, and so is `pro`
  on the plan record.
- **R33, R35:** no hierarchy or access field on the user record; upward access
  is ordinary membership. `countedSpaceIDs` and `shadowedSpaceIDs` are gone:
  they are computed from the briefs.
- **R28:** no `pendingSync` marker. Round 3's `firstFree` list and
  `PromoteFree` are gone: the first nine are computed from R-D's index.
- **S1:** no record or key carries a mode.
- **R42 to R46 (superseding R39 to R41):** R-D `activeMonths`, the last 12
  active months, and the per-action audit in BigQuery, published before the
  commit; billing confirms BigQuery's candidates against `activeMonths`.
  Gone from Firestore: `workBillableActions` (R-G), the per-person month
  record R-F, the month record `workMonths` (R-E), every TTL, R-D
  `lastActiveMonth` and `deletedAt`, and the `WorkSpaceCleanup` task.

**No new root-level collections (R38).** Every proposed path starts at an
existing root, `users/{uid}` or `spaces/{S}`, and sits under that document's
`ext/{extension}`: `ext/work` for Sneat Work, `ext/paymentus` for E. The
subcollections below are nested there.

**All times in UTC (R48: "All times in UTC").** One rule for every record
below and for Paymentus's (paymentus `space-products`, `metered-billing`):

- **Stored timestamps** are UTC instants: Firestore fields such as R-W
  `joinedAt`, R-C `sync.at`, the `freeMembers` join times and E's dates;
  BigQuery `occurred_at`; Paymentus's dates, which come from Stripe as Unix
  times.
- **Month keys** are `YYYY-MM` of the UTC calendar: R-D `activeMonths` and
  `reported.month`, R-C `activeSpaceChangedMonth`, the audit view's computed
  `month`, and Paymentus periods.
- **Monthly windows** are UTC calendar months: the Free user's once-a-month
  active-space change, invoicing month M in M+1, and Paymentus metering
  periods and their `billing_cycle_anchor`.
- **Source.** The server derives a month from its own clock, converted to
  UTC before formatting (Go: `t.UTC().Format("2006-01")`), never from a
  client value, the server's local zone, or a user's or space's zone. Tests
  of month logic run with a non-UTC `TZ`.
- **Display is out of scope.** The UI may show times in the user's own zone.
  A space's time zone setting (core `SetSpaceTimezone`) is display only and
  never decides a month.
- **Audit (2026-12-11).** No Sneat Work, core or Paymentus spec in this
  effort uses a local or user time zone for a stored value or a window; the
  space time zone setting above is the only zone in them.

**Naming (R37, R38: keep the `work` prefix; backstage
`rule:firestore-collection-naming`).** Extension sub-collections carry the
extension prefix because a Firestore collection ID is global: indexes,
exemptions, TTL policies and collection-group queries apply to every
collection with that ID. A collection is named for its document IDs:
`workUsers` holds user IDs. It has no collection-group query, exemption or
TTL; the `work` prefix stays for consistency (R38), so a later index cannot
reach another product's collection. Phase 1 records are R-C, R-D, R-W and the BigQuery audit table (plan
task 1); phase 2 fields are approved with plan task 16.

| ID | Path | Fields (example) | Written by | Read by |
|---|---|---|---|---|
| E | `spaces/{personalSpaceID}/ext/paymentus/products/swork_pro` | Paymentus's record (paymentus `space-products`) | Paymentus only | gate, policy, `WorkPlanSync`, home page labels |
| R-C | `users/{uid}/ext/work` | `{entitlementSpaceID:"p_ana", activeSpaceID:"s_backend", activeSpaceChangedMonth:"2026-12", soloSpaceIDs:["s_draft"], sync:{rev:7, at, afterSpaceID:""}, syncedRev:7}` (`sync.afterSpaceID`: `WorkPlanSync`'s keyset cursor, `""` when no walk is under way) | policy, gate (selection), entitlement-changed hook (`sync.rev`, the lapse reset), `WorkPlanSync` (`syncedRev`), settings, cutover | home page labels, policy, gate, `WorkPlanSync` |
| R-D | `spaces/{S}/ext/work` | `{counts:{free:10, pro:3}, freeMembers:{u_ana:t1, u_ben:t2, …}, activeMonths:["2026-11","2026-12"]}` | policy (including at creation), gate, `WorkPlanSync`, cutover, `work` cleanup (delete) | gate, policy, the billing report's confirmation |
| Audit (BigQuery, not Firestore) | `sneat_work.billable_actions`, view `billable_actions_dedup` (adds the computed `month`) | `{action_id, occurred_at:"2026-12-11T09:30:00Z", space_id:"s_backend", root_space_id:"s_acme", user_id:"u_ana", operation:"standup.add", kind:"standup", basis:"free"}`; no stored month | the gate's `ApplyWrite`, before the commit, through Pub/Sub, or a direct BigQuery write on failover | reports, including the billing report |
| R-W | `spaces/{S}/ext/work/workUsers/{uid}` | `{joinedAt, counted:true, basis:"free"}`. One per work-space membership, propagated ones included. `basis` is meaningful only while `counted`. | policy, `WorkPlanSync`, gate (actor correction), cutover | gate, policy |

**Phase 2 fields** (REQ business-coverage):

- No Business plan record in Sneat Work (R32): Business is the company
  space's product record E, `spaces/{companyID}/ext/paymentus/products/swork_business`,
  read by `CoverageSync` through the entitlement-changed hook. The former R-H is
  gone.
- R-D `coverage` `{companyID, generation, since}` and `reported`
  `{month, generation}`.
- R-C `coveredSpaceIDs`.

**Client access** (rules, plan task 5): R-C is readable by its own user;
E as paymentus `space-products` states; R-D and R-W are readable and
writable by no client: the generic member grants on space extensions exclude
`work` (a Firestore deny rule cannot override a grant), so no teammate can
see who holds Personal Pro.

**Indexes and exemptions** (deployed by plan task 5):

- **None new.** Every Work record is read by ID.
- **Exemptions:** field `freeMembers` on collection group `ext` (R-D is
  `spaces/{S}/ext/work`), with no indexes, which also covers its per-user
  keys. No TTL.

### Reads and writes per operation (honest counts)

Each row counts only what Sneat Work adds to today's code. The spaces list
stays at **1 read**; plan labels add 2 reads by ID. Task counts are listed
apart from document writes.

| Operation | Reads (by ID, in the transaction) | Writes | Tasks |
|---|---|---|---|
| Home page | 1 for the spaces list; plan labels +1 before any checkout (R-C), +2 with a pending checkout or as the payer (R-C, E), +3 after a failed first checkout (with the rules lookup) | 0 | 0 |
| Grant into a work space (accept, add, SSO) | user and space (core, today), then **+4**: R-C, E, S's R-D, the user's R-W. **Free user:** +1 to 2 space records (status correction). **+2 per space whose counted state changes** (its R-D and R-W), and on a setup transition the creator's user record, R-C, E and R-W (+4; +k space records for a Free creator). **+1 R-D per propagated ancestor** (its state and solo check). Core's propagation adds its own reads per ancestor (core REQ upward-membership) | **+3**: R-C, R-W, R-D. **+1 R-W per propagated ancestor** (counted false). **+1 creator R-W per space where the creator starts counting** on a setup transition. Writes to one document are merged and counted once. **+2 per space whose counted state changes**. **+1** creator's R-C on a setup transition | 0 |
| Create a space | + parent, by core; **+1** the creator's R-C | R-D + the creator's R-W + R-C (`soloSpaceIDs`), with the space (**+3**) | 0 |
| Refused grant | as above, up to the refusal | 0 | 0 |
| Removal | **+3**: R-C, S's R-D, the leaver's R-W. **+4** on shared→solo (the remaining member's user record, R-C, E and R-W). **+1** E of the user for whom a space becomes counted again. **+2 per space that becomes counted again** | **+3**: R-C, R-D, the R-W delete. **+2** on shared→solo. **+2 per space that becomes counted again** | 0 |
| Billable action, Pro actor | **+4**: R-C, R-D, R-W, E. **+1** space read in `RunModuleSpaceWorkerNoUpdates` | **0**; **+1** (R-D `activeMonths`) on S's first action of the month. **+2** on an actor correction (R-W, R-D). **1** Pub/Sub publish (a BigQuery row) per attempt, before the commit; on failover, **+1** direct BigQuery write | 0 |
| Billable action, Free actor | **+5**: as Pro, plus the user record, in 4 read rounds; **+4** in up to 3 rounds for a user who never opened checkout (`entitlementSpaceID` empty, E skipped); **+k** space records (status correction), typically 1 to 2, one per other candidate or archived work-space brief. **+1** in `RunModuleSpaceWorkerNoUpdates` | as Pro, **+1** R-C when the action selects the active space | 0 (1 when a stale sync is seen) |
| Billable action, refused or retried | the same reads as allowed, up to the step that decides | 0 | 0 (1 when a stale sync is seen) |
| Any E write (Paymentus: checkout start, `Ready`, `Refused`, expiry, Fact, reversal) | Paymentus: E and its own; the hook: **0** when neither snapshot names a payer; otherwise R-C (**+1**) when E is new, `payer(after)` is a new non-empty payer, or whether E holds changes; otherwise **0** (a `Refused` or an expiry reads nothing) | Paymentus: E; the hook: R-C (**+1**) when it reads it (the first checkout start sets `entitlementSpaceID`) | 1 `WorkPlanSync` when whether E holds changes |
| Change the active space (settings) | **+5 to 6**: the user record, R-C, E (when set), T's space record, R-D and the user's R-W in T; **+k** space records (status correction) | **1** (R-C); 0 on a no-op or refusal | 0 |
| `WorkPlanSync` batch of 200 spaces | **403**: R-C, the user, E, and the R-W and R-D of each of 200 work-space briefs | up to 400 (R-W and R-D per corrected space) + 1 (R-C) | 1 continuation |
| Rename (core fan-out) | per member: R-C, E (when set), the member's R-W in S and in each of S's ancestors (the hook's skip check) | **0** when every member already matches; as archive or restore for a member a superseded chain left unconverged | core's chain |
| Archive or restore (core fan-out) | per member: R-C, E, the member's R-W in S and in each of S's ancestors (the skip check); per batch, once: the R-D of each space whose counted state changes for any member | per member: R-W of each changed space; R-C when the active space changes; per batch, once: the R-D of each changed space (all members' deltas merged) | core's chain |
| Delete the last member's space | R-D, R-W and the member's R-C | 3 (R-W and R-D deleted; R-C without S in `soloSpaceIDs` or `activeSpaceID`) | 0 |
| Cutover pass (about 30 spaces, a few hundred users) | per space: its members' user records and contacts, and E per user; the verify pass reads the same again, per run | per space: marker, R-D, one R-W per member; per user: R-C | 0 |

**Large cases:**

- **A company retro with 300 Pro posters.** Only the space's first post of
  the month writes R-D `activeMonths`; every other post writes nothing to
  Sneat Work in Firestore, and publishes one audit row.
- **Bulk SSO onboarding into one team.** Every grant writes that team's R-D,
  and Firestore sustains about 1 write per second per document. Measure before
  sharding (OQ-20).
- **A Pro user in 200 counted spaces** lapses: 1 hook write, then 1 sync batch
  of 403 reads and up to 401 writes.

**Approved by:** founder, 2026-12-11, "Approve layout" (R50).

## Acceptance Criteria

Phase and plan task for each AC are in § Rehearse Integration.

### AC: first-team-free

**Requirements:** sneat-work-plans#req:free-limit-at-admission

**Scenario:** Ana joins her first team
**Given** Ana is Free with no work-space memberships, and is invited to Backend under Engineering under Acme, where others are members
**When** she accepts
**Then** she is a member of Backend and of its ancestors, her counted set computed from her briefs is [Backend], `activeSpaceID` = Backend, and nothing was refused

### AC: second-team-needs-pro

**Requirements:** sneat-work-plans#req:free-limit-at-admission, sneat-work-plans#req:refusal-response

**Scenario:** accepting a second shared team
**Given** Ana is Free with counted [Backend]
**When** she accepts an invitation to Frontend, a sibling with other members
**Then** the response is 403 `pro_required` with Frontend, her active space Backend, the Pro prices from the canonical source and whether Business is on sale; she is not added; and the invitation stays open

### AC: setup-spaces-free

**Requirements:** sneat-work-plans#req:setup-spaces

**Scenario:** ruling R22
**Given** Ana is Free with counted [Backend]
**When** she creates the root company Globex and a team under it
**Then** both creations succeed, and her counted memberships stay [Backend]

### AC: setup-space-gets-members

**Requirements:** sneat-work-plans#req:setup-spaces

**Scenario:** a solo space starts to count
**Given** Ana is Free with counted [Backend] and is the only member of Frontend
**When** Erin (Free, no teams) accepts an invitation to Frontend
**Then** Erin is admitted; Ana's counted becomes [Backend, Frontend] with `activeSpaceID` Backend; Ana's standup in Frontend is refused with `pro_required`; and she can still invite to Frontend

### AC: setup-space-solo-again

**Requirements:** sneat-work-plans#req:setup-spaces

**Scenario:** back to solo
**Given** Ana's counted is [Backend, Frontend], and Erin is Frontend's only other member
**When** Erin leaves Frontend
**Then** Ana's counted becomes [Backend], in Erin's removal transaction

### AC: direct-parent-counts-once

**Requirements:** sneat-work-plans#req:counted-memberships

**Scenario:** ruling R27
**Given** Ana is Free and is invited to Engineering, then to Backend inside it, both with other members
**When** she accepts both
**Then** both succeed, her counted memberships are [Backend], and her retro item in Engineering is refused with `pro_required`

### AC: siblings-count-twice

**Requirements:** sneat-work-plans#req:counted-memberships

**Scenario:** two departments
**Given** a Free executive who is a member of Engineering, which has other members
**When** they accept an invitation to Marketing, Engineering's sibling
**Then** the response is 403 `pro_required`

### AC: sub-team-replaces-parent

**Requirements:** sneat-work-plans#req:counted-memberships, sneat-work-plans#req:edge-cases

**Scenario:** restructuring (brief §9)
**Given** Backend's 5 Free members each have counted [Backend]
**When** an admin creates Backend-API under Backend, and two of them accept invitations to it
**Then** the other three keep counted [Backend], the two have counted [Backend-API], and no grant was refused

### AC: invitation-never-blocked

**Requirements:** sneat-work-plans#req:invitations-never-blocked

**Scenario:** inviting a Free user who already has a team
**Given** Ana is Free with counted [Backend]
**When** an admin of Frontend invites her
**Then** the invitation is created and delivered without any plan check

### AC: switch-team

**Requirements:** sneat-work-plans#req:switch-team

**Scenario:** leave and join instead of upgrading
**Given** Ana's acceptance of Frontend was refused with `pro_required`
**When** she chooses "Leave Backend and join Frontend instead"
**Then** in one server call she leaves Backend and joins Frontend, with counted [Frontend], and her Backend contributions remain

### AC: switch-team-rolls-back

**Requirements:** sneat-work-plans#req:switch-team

**Scenario:** the invitation expired
**Given** Ana's invitation to Frontend expired a moment ago
**When** she chooses the switch
**Then** it is refused, and she is still in Backend with counted [Backend]

### AC: active-space-only

**Requirements:** sneat-work-plans#req:active-space, sneat-work-plans#req:billable-gate

**Scenario:** ruling R26
**Given** 9 Free colleagues in Backend, under Engineering under Acme
**When** they post standups in Backend, a retro item in Engineering and a list item in Acme
**Then** the standups are saved, and the retro and list items are refused with `pro_required`, offering Pro, and Business as "coming soon"

### AC: pro-posts-in-parent

**Requirements:** sneat-work-plans#req:ancestor-posting

**Scenario:** R24 with Pro
**Given** Ben holds Pro and is a member of Platform under Acme
**When** he adds a retro item at Acme level
**Then** it is saved with basis `pro`, and Acme's R-D `activeMonths` holds this month

### AC: pro-across-organisations

**Requirements:** sneat-work-plans#req:pro-entitlement

**Scenario:** Ben, Pro in two organisations
**Given** Ben holds Pro and is a member of Platform (Acme)
**When** he accepts Data (Globex) and posts standups in both
**Then** everything is allowed with basis `pro`, and neither organisation's records reference his subscription

### AC: non-work-space-not-counted

**Requirements:** sneat-work-plans#req:work-space

**Scenario:** squads and families don't count
**Given** Ana is Free with counted [Backend]
**When** she joins a Sneat Club squad and a family space and edits lists in both
**Then** both joins succeed, and the edits are saved with no gate and no activity record; two list items created in the family space without a mutation ID get two distinct random IDs, and a client-sent random ID there is accepted

### AC: admin-actions-unbillable

**Requirements:** sneat-work-plans#req:billable-actions

**Scenario:** admin work
**Given** a Free owner of Backend
**When** they rename it, invite to it and change its settings
**Then** no activity record is written

### AC: shared-list-non-member

**Requirements:** sneat-work-plans#req:billable-actions

**Scenario:** shared resources
**Given** a list in Backend shared with Zoe, a Free user who is not a member
**When** Zoe edits it
**Then** the edit is refused with `pro_required`; after Zoe goes Pro (her R-C, created by the entitlement-changed hook, holds `entitlementSpaceID`) it is saved, and the month is in Backend's R-D `activeMonths`

### AC: unclassified-route-refused

**Requirements:** sneat-work-plans#req:gate-at-common-write-point

**Scenario:** the classification guard
**Given** a module that adds a new write route in a work space without a classification
**When** the guard test runs, and when the route is called
**Then** the test fails, and the call is refused with `operation_unclassified` and writes nothing

### AC: join-order-kept-on-regrant

**Requirements:** sneat-work-plans#req:admission-policy

**Scenario:** a grant for an existing member
**Given** Ana is the first of 10 Free members of Backend by join order
**When** she signs in through SSO, which grants her Backend membership again, and later accepts a role change there
**Then** her R-W keeps its `joinedAt`, neither R-W nor R-D is written, and she is still first; whereas after leaving and rejoining she is tenth

### AC: tenth-free-member-cap

**Requirements:** sneat-work-plans#req:free-member-cap

**Scenario:** ruling R23
**Given** Backend has 9 Free members, and Gus (Free, no other team) accepts an invitation
**When** Gus posts a standup, and Chloe (one of the first 9) posts one
**Then** the acceptance has succeeded with a warning; Gus is refused with `free_member_cap`; Chloe's standup is saved

### AC: pro-actor-never-capped

**Requirements:** sneat-work-plans#req:free-member-cap

**Scenario:** a Pro member in a space over the cap
**Given** Backend has 10 Free members and Pro member Ben
**When** Ben starts a retro item, and the 10th Free member adds one
**Then** Ben's is saved with basis `pro`, and the 10th Free member's is refused

### AC: pro-members-not-counted

**Requirements:** sneat-work-plans#req:free-member-cap

**Scenario:** ruling R8, 10 Pro and 9 Free
**Given** a work space with 10 Pro and 9 Free members
**When** a Free member posts a standup
**Then** it is allowed with basis `free`

### AC: next-in-line-promoted

**Requirements:** sneat-work-plans#req:free-member-cap

**Scenario:** a first-nine member goes Pro
**Given** Backend has 10 Free members, and Gus is the 10th by join order
**When** Hana, one of the first nine, goes Pro and her sync reaches Backend
**Then** Gus's next standup is saved, with no promotion task involved

### AC: lapse-takes-join-order-place

**Requirements:** sneat-work-plans#req:free-member-cap

**Scenario:** a Pro lapse pushes a space over 9
**Given** Backend has 9 Free members and Pro member Ben, who joined first
**When** Ben's Pro ends and `WorkPlanSync` has run
**Then** Ben is in R-D's `freeMembers`, so he is in the first nine, and the newest of the other 9 Free members is refused with `free_member_cap`

### AC: grant-races-lapse

**Requirements:** sneat-work-plans#req:concurrency-and-convergence

**Scenario:** a grant racing a Pro lapse
**Given** Ben is Pro with counted [Platform], and his Pro-ended fact is being processed
**When** he accepts an invitation to Data concurrently
**Then** exactly one ordering is committed: either he was Pro at the grant and Data is admitted and later paused, or he was Free at the grant and it is refused with `pro_required`

### AC: plan-sync-idempotent

**Requirements:** sneat-work-plans#req:concurrency-and-convergence

**Scenario:** retries and out-of-order tasks
**Given** a user in 450 counted spaces, whose Pro lapses and then resumes
**When** the `WorkPlanSync` tasks for both facts run twice each, in reverse order
**Then** every space's counts and R-W basis match the current plan, and no count is negative

### AC: concurrent-acceptances

**Requirements:** sneat-work-plans#req:concurrency-and-convergence

**Scenario:** two acceptances at once
**Given** a Free user with no team and open invitations to two sibling teams with members
**When** both acceptances run concurrently
**Then** exactly one succeeds, and the other is refused with `pro_required` after its transaction retries

### AC: concurrent-first-actions-after-downgrade

**Requirements:** sneat-work-plans#req:lifecycle-downgrade

**Scenario:** choosing the active space twice at once
**Given** Ben had `activeSpaceID` Platform before buying Pro; his Pro has just ended, with counted [Platform, Data]
**When** the lapse fact is processed, and he then posts in Platform and Data concurrently
**Then** the fact sets `activeSpaceID` to ""; exactly one post is saved, and its space becomes `activeSpaceID` in the same transaction; the other is refused with `pro_required`

### AC: archive-join-restore

**Requirements:** sneat-work-plans#req:archive-and-restore

**Scenario:** restore is admission-relevant
**Given** Ana (Free) has counted [TeamA]; TeamA is archived, then she joins TeamB
**When** TeamA is restored
**Then** her counted is [TeamB, TeamA], TeamB is active, and her standup in TeamA is refused with `pro_required`

### AC: solo-team-delete

**Requirements:** sneat-work-plans#req:archive-and-restore

**Scenario:** no dead end for a solo space
**Given** Ana is the only member of the team Frontend, which has lists, standups and 14 months of audit rows in BigQuery
**When** she deletes it
**Then** the delete commits with the listus, meetingus and `work` participants; the `work` participant reports empty after deleting R-W and R-D (2 writes); no Work task is enqueued; and the audit rows remain in BigQuery

### AC: upgrade-resumes-acceptance

**Requirements:** sneat-work-plans#req:upgrade-keeps-intent

**Scenario:** a successful upgrade
**Given** Ana's acceptance of Frontend was refused
**When** she completes the Pro checkout
**Then** she is a member of Frontend without tapping Accept again, and the acceptance ran once

### AC: upgrade-resumes-draft

**Requirements:** sneat-work-plans#req:upgrade-keeps-intent

**Scenario:** a refused standup draft
**Given** Gus's standup was refused with `free_member_cap`
**When** he completes the Pro checkout
**Then** the draft is posted once, with its original mutation ID

### AC: abandoned-upgrade-keeps-invitation

**Requirements:** sneat-work-plans#req:upgrade-keeps-intent

**Scenario:** an unsuccessful upgrade
**Given** Ana's acceptance was refused
**When** her card is declined, 3DS fails, or she closes the card page
**Then** the invitation is still open, and she has no Pro

### AC: sheet-not-repeated

**Requirements:** sneat-work-plans#req:no-aggressive-upselling

**Scenario:** "Not now" is respected
**Given** Ana dismissed the sheet in Frontend this month
**When** the same kind of refusal recurs there this month
**Then** she sees a one-line notice, not the sheet, and no email or push is sent

### AC: activity-commits-with-action

**Requirements:** sneat-work-plans#req:monthly-activity

**Scenario:** the month commits with the action
**Given** Backend's R-D `activeMonths` is ["2025-12", …, "2026-11"] (12 months), with no action yet in December
**When** Ana's first action's transaction commits, or fails; then Ben's action commits
**Then** on commit, `activeMonths` is ["2026-01", …, "2026-12"]: December appended and 2025-12 dropped; on failure, it is unchanged; Ben's action writes nothing to Sneat Work in Firestore

### AC: lost-response-retry

**Requirements:** sneat-work-plans#req:monthly-activity

**Scenario:** a retry after a lost response
**Given** a list-item create with mutation ID m1 committed and created item `i1`, but the response was lost, and the space is still active and the actor still allowed
**When** the client retries with m1 and the same payload
**Then** the item ID is derived from m1, so the worker finds `i1` already in the list, adds nothing and reports a replay; the response carries `i1`; R-D is unchanged and no audit row is written

**Scenario:** a retry the current gate refuses
**Given** the same committed create, and the space archived before the retry
**When** the client retries with m1
**Then** the retry is refused with `space_archived`; no item changes, no month is marked and no row is written

**Scenario:** a committed December action retried in January
**Given** Ana's list-item create with m2 committed at 2026-12-31T23:59:50Z, its response was lost, and Backend has no January action
**When** the client retries m2 at 2027-01-01T00:00:05Z
**Then** the worker reports a replay; `activeMonths` does not gain "2027-01" and no January row is written; whereas a December attempt of m3 that failed to commit, retried in January, is applied, adds "2027-01" and writes a January row

**Scenario:** a committed December delete retried in January
**Given** Ana's `delete_listitem` with m4 committed at 2026-12-31T23:59:50Z, its response was lost, and Backend has no January action
**When** the client retries m4 at 2027-01-01T00:00:05Z
**Then** the worker finds the item absent and reports a replay; nothing is written, `activeMonths` does not gain "2027-01", and no audit row is written

### AC: conflicting-mutation-id

**Requirements:** sneat-work-plans#req:monthly-activity

**Scenario:** a reused ID with a different payload
**Given** mutation ID m1 was applied by Ana
**When** Ana sends m1 with a different payload, and Ben sends m1 with any payload
**Then** Ana's finds the items derived from m1 already present and changes nothing, and Ben's is applied as a new action, because the actor is part of the derivation

### AC: monthly-totals

**Requirements:** sneat-work-plans#req:monthly-activity

**Scenario:** reports
**Given** on staging with the audit pipeline deployed, in December Ana made 3 edits and Ben 2 in Backend, one of them published twice, and nobody acted in Frontend
**When** an operator runs the December billing report (the base table filtered on December's UTC range, repeats removed)
**Then** Backend is listed with 2 people and 5 actions, Frontend is not, and Backend's R-D `activeMonths` contains "2026-12"

### AC: audit-row-before-commit

**Requirements:** sneat-work-plans#req:monthly-activity

**Scenario:** the BigQuery audit, before the commit
**Given** a fake audit sink, and Ana's standup with mutation ID m1
**When** the transaction function runs twice before it commits; then the client retries m1; separately, an action whose transaction fails after the publish
**Then** every publish of m1 carries the same `action_id`, and within one attempt both sinks would receive identical rows; `occurred_at` (and so the month) may differ between attempts, and the dedup view shows one row; the failed transaction leaves one phantom row and R-D unchanged

**Scenario:** attempts across midnight
**Given** the same standup, once with its first attempt at 2026-12-31T23:59:59Z aborted and rerun at 2027-01-01T00:00:01Z, and once with a single attempt that samples 2026-12-31T23:59:59.5Z and commits at 2027-01-01T00:00:00.2Z
**When** each commits
**Then** in the first case both rows share the `action_id`, the committed attempt's month (January) is added to `activeMonths`, and December keeps a phantom row; in the second the action is December's in `occurred_at` and `activeMonths`

### AC: audit-failover

**Requirements:** sneat-work-plans#req:monthly-activity

**Scenario:** Pub/Sub unavailable
**Given** a fake Pub/Sub publisher, a fake BigQuery writer and the failover metric, and Ana's standups
**When** (a) the publish succeeds; (b) the publish fails and the direct write succeeds; (c) both fail, and the current month is not in Backend's `activeMonths`; (d) both fail, and the month is already in `activeMonths`; (e) the publish times out after 1 second but is delivered, and the direct write succeeds
**Then** (a) one row arrives through Pub/Sub, with no direct write and no failover counted; (b) one row arrives through the direct write (an insertAll answer of HTTP 200 with a per-row error counts as a failure, as in (c) or (d)), identical to the Pub/Sub message, the action commits, and `direct_ok` is counted; (c) the action fails with 503 `audit_unavailable`, nothing commits, and `both_failed` is counted; (d) the action commits with no row, an ERROR log carries `action_id`, `space_id`, `user_id` and `operation`, and `work_audit_write_failed` is counted; (e) two rows carry one `action_id` and the dedup leaves one

**Scenario:** two first actions of a month at once (R49)
**Given** Backend's `activeMonths` lacks the current month, and A and B both read that R-D
**When** A's row is accepted and B's two writes fail; A commits; then B's client retries with the same mutation ID while the writes still fail
**Then** B's first attempt fails with 503 `audit_unavailable` and commits nothing; its retry sees the month in `activeMonths`, logs the ERROR, counts `work_audit_write_failed` and commits; the month has A's row

### AC: utc-month-boundary

**Requirements:** sneat-work-plans#req:monthly-activity

**Scenario:** an action at the last second of the month, all times in UTC (R48)
**Given** the backend runs with `TZ=America/Los_Angeles`, an injected clock, and Backend's R-D `activeMonths` is `["2026-11"]`
**When** Ana acts in Backend at 2026-12-31T23:59:59Z and Ben at 2027-01-01T00:00:00Z
**Then** Ana's row has that `occurred_at`, the dedup view gives it month 2026-12, the December report counts it and the January report does not; Ben's is in January on both; and `activeMonths` becomes `["2026-11", "2026-12", "2027-01"]`

### AC: propagated-member-names-only

**Requirements:** sneat-work-plans#req:ancestor-posting

**Scenario:** an ancestor's member list
**Given** Ana is in Backend and propagated into Acme; Ben is her teammate in Backend; Carl is Acme's admin
**When** Ana opens Acme's members and Backend's members
**Then** in Acme she sees names and roles and no phone or email; in Backend she sees Ben's phone and email; Carl sees every Acme member's details

### AC: phantom-audit-row-not-billed

**Requirements:** sneat-work-plans#req:monthly-activity

**Scenario:** a stray audit row
**Given** Frontend has a December audit row from an action whose transaction never committed, no other December action, and R-D `activeMonths` without "2026-12"
**When** the December billing report runs
**Then** Frontend is a candidate from BigQuery, its R-D is read by ID, December is not in `activeMonths`, the report excludes it, and (phase 2) Frontend is not charged

### AC: test-live-isolated

**Requirements:** sneat-work-plans#req:test-live-isolation

**Scenario:** TEST traffic on the production host
**Given** the production host serves Sneat Work in `live`, with the TEST webhook route mounted for other products; Ana holds Pro in production
**When** a TEST event for `swork_pro` arrives on that route, and staging cancels its own TEST subscription for Ana
**Then** production writes no product record and calls no Sneat Work hook, and Ana's production E, R-C, R-W and R-D are unchanged

### AC: pro-checkout-prices

**Requirements:** sneat-work-plans#req:lifecycle-monthly-yearly

**Scenario:** checkout
**Given** the upgrade sheet
**When** the user chooses monthly, or yearly
**Then** the first invoice totals €11.00, or €99.00, stating that VAT is included, on a quantity-1 G7 subscription on their Personal Space

### AC: period-change-at-renewal

**Requirements:** sneat-work-plans#req:lifecycle-period-change

**Scenario:** both directions
**Given** Ben holds monthly Pro, and Cara holds yearly Pro
**When** Ben switches to yearly and Cara to monthly
**Then** both changes take effect at renewal, Pro is uninterrupted, and the renewals charge €99.00 and €11.00 with no proration

### AC: cancel-keeps-pro-until-period-end

**Requirements:** sneat-work-plans#req:lifecycle-cancel

**Scenario:** cancel at period end
**Given** Ben holds Pro paid until 2027-01-11
**When** he cancels on 2026-12-20
**Then** he holds Pro until 2027-01-11, the home page shows "Pro until 11 Jan 2027", and he is Free afterwards

### AC: undo-cancel

**Requirements:** sneat-work-plans#req:lifecycle-cancel

**Scenario:** keep Pro
**Given** Ben cancelled at period end, and G7 `Uncancel` exists
**When** he taps "Keep Pro" before the period ends
**Then** the subscription renews, and Pro never stops holding

### AC: failed-payment-grace

**Requirements:** sneat-work-plans#req:lifecycle-failed-payment

**Scenario:** a failed renewal
**Given** Ben's renewal fails
**When** Paymentus reports `past_due`, and later `active` after he updates his card
**Then** Pro holds throughout, the banner offers "Update card" while `past_due` and disappears on `active`

### AC: refund-binds-to-period

**Requirements:** sneat-work-plans#req:lifecycle-refunds-disputes

**Scenario:** which payment was reversed
**Given** Ben paid November and December, and December's invoice is the subscription's latest
**When** November's payment is fully refunded; then December's is fully refunded, and January renews successfully before Paymentus's cancel task runs
**Then** the November refund changes nothing; the cancel task for December re-reads the subscription, finds January is now the latest invoice, and cancels nothing; Pro holds

### AC: stale-fact-for-old-subscription

**Requirements:** sneat-work-plans#req:pro-entitlement

**Scenario:** a replaced subscription
**Given** Ben's first subscription ended and he bought a new one
**When** a delayed fact for the old subscription arrives
**Then** E still describes the new subscription, Pro holds for the gate, and Sneat Work wrote no subscription state

### AC: fact-replay-no-double-effect

**Requirements:** sneat-work-plans#req:money-references

**Scenario:** webhook idempotency
**Given** a Stripe event for Ben's subscription was processed
**When** it is redelivered
**Then** Paymentus ignores the resend, the entitlement-changed hook is not called again, and R-C, R-D and R-W are unchanged

### AC: home-page-one-read

**Requirements:** sneat-work-plans#req:home-page-one-read

**Scenario:** the plan on the home page
**Given** a signed-in Free user with a counted active team, a paused team and a solo space
**When** the sneat.work home page renders cold
**Then** the spaces list rendered from exactly 1 read, including rules reads, measured on its own; the plan labels added exactly 1 read (R-C, whose `entitlementSpaceID` is empty because she never opened checkout); and the page shows "Your team", "Paused", "Setting up", and a team's parent chain only where those parents are in the list

**Scenario:** other entitlement states
**Given** the same user, once with a pending first checkout and once after a failed first checkout
**When** the home page renders cold
**Then** the labels cost 2 reads (R-C and E, authorised by `pending.payerUserID`) with a pending checkout or as the payer, and 3 after a failed first checkout (R-C, E, and the rules lookup of the entitlement space)

### AC: home-page-one-read-pro

**Requirements:** sneat-work-plans#req:home-page-one-read

**Scenario:** a cancelling Pro user
**Given** a signed-in user holding a cancel-at-period-end Pro subscription, a member of two teams in different organisations
**When** the sneat.work home page renders cold
**Then** the spaces list rendered from exactly 1 read and the plan labels from exactly 2 more by ID, including rules reads; the page shows "Pro until {date}" and both teams; and no team is shown as "Paused"

### AC: pricing-page-content

**Requirements:** sneat-work-plans#req:pricing-page

**Scenario:** the pricing page
**Given** a visitor opens `/en/pricing/`
**When** it renders
**Then** it shows Free and Pro, €11/month and €99/year, a "save 25%" toggle, "Prices include VAT", the examples and the FAQ, and no per-seat price

### AC: price-contract-verified

**Requirements:** sneat-work-plans#req:canonical-pricing-source

**Scenario:** one source
**Given** the Paymentus catalogue amount for Pro monthly changes
**When** CI runs on sneat-work
**Then** the contract test fails until `pricing.contract.json` is regenerated, and the Astro build makes no network fetch

### AC: maintenance-refuses-work-writes

**Requirements:** sneat-work-plans#req:cutover

**Scenario:** the maintenance window
**Given** the host runs with `work.maintenance = true`
**When** a member posts a standup in a marked space, a Free user accepts an invitation into one, a member leaves one, an admin archives one, and a user creates a team in a Work tree
**Then** each is refused with `work_maintenance`, nothing is written, and the invitation stays open

### AC: new-space-created-with-state

**Requirements:** sneat-work-plans#req:admission-policy, sneat-work-plans#req:cutover

**Scenario:** creation commits the Work state
**Given** maintenance is off; separately, a marked space whose R-D was deleted by hand
**When** Ana creates a team Design under Acme, and someone accepts an invitation into the damaged space
**Then** Design, its R-D, Ana's R-W and her R-C (Design in `soloSpaceIDs`) commit in one transaction, and her first standup there is saved; the acceptance into the damaged space is refused with `work_state_missing`, writes nothing, and is logged

### AC: cutover-leaves-club-untouched

**Requirements:** sneat-work-plans#req:cutover

**Scenario:** backfill scope
**Given** a Sneat Club squad and an approved Sneat Work tree
**When** the backfill runs
**Then** only the Work tree gains `work`, `inheritUpward`, R-W and R-D, and the squad's members' access is unchanged

### AC: parent-counts-again-on-leave

**Requirements:** sneat-work-plans#req:counted-memberships

**Scenario:** R27 when the sub-team goes
**Given** Ana is Free and a member of Engineering and of Backend under it, both with other members, so her counted is [Backend] and shadowed is [Engineering]
**When** she leaves Backend, and separately (in a copy of the fixture) Backend is archived; then she accepts an invitation to Marketing, Engineering's sibling
**Then** on leaving, her counted becomes [Engineering] in the leave transaction, where Engineering's R-D starts counting her and her R-W is counted; on archiving, the Marketing acceptance is refused with `pro_required` at once, by the in-memory correction, and Engineering's R-D and her R-W change when Backend's archive fan-out reaches her

### AC: solo-child-keeps-parent

**Requirements:** sneat-work-plans#req:counted-memberships

**Scenario:** a solo sub-team does not shadow its parent (PROPOSED, OQ-27)
**Given** Ana is Free with counted [Engineering]
**When** she creates Backend-Setup under Engineering, alone, and posts a standup in Engineering; then Chloe joins Backend-Setup
**Then** the standup is saved; after Chloe joins, Ana's counted is [Backend-Setup] and shadowed is [Engineering], in Chloe's grant transaction

### AC: setup-ancestor-not-counted

**Requirements:** sneat-work-plans#req:setup-spaces

**Scenario:** a solo ancestor gets members
**Given** Ana created Acme and Backend under it, both solo for her
**When** Chloe accepts an invitation to Backend, which propagates her into Acme in the same transaction; later Dan accepts an invitation to Acme
**Then** Chloe's grant removes both Backend and Acme from Ana's `soloSpaceIDs`; Ana's counted is [Backend] with Acme shadowed; after Dan joins, it stays [Backend]; and her `SwitchTeam` from Backend to Frontend still succeeds

### AC: restore-races-acceptance

**Requirements:** sneat-work-plans#req:admission-policy

**Scenario:** an unfinished restore
**Given** Ana (Free) has counted [] after TeamA was archived; TeamA is being restored, and Ana is in a batch that has not run yet
**When** she accepts an invitation to TeamB, which has other members, and later the restore batch runs
**Then** the acceptance sees TeamA's space record active, corrects her view in memory, and is refused with `pro_required`, writing nothing (her stored counted stays []); the batch then writes counted [TeamA]

### AC: host-mode-mismatch-refused

**Requirements:** sneat-work-plans#req:test-live-isolation

**Scenario:** a host configured for the wrong mode
**Given** a host serving Sneat Work configured `live` on the staging project, another configured `test` on the production project, and a third whose Stripe keys are of the other mode
**When** each host starts
**Then** each refuses to start, naming the mismatch, and serves no request

### AC: reorder-refused-keeps-order

**Requirements:** sneat-work-plans#req:gate-at-common-write-point

**Scenario:** a reorder cannot bypass the gate
**Given** Ana is Free with counted [Backend, Frontend] and active space Backend, so Frontend is paused for her; Frontend has a list of 3 items
**When** she calls the real list-item reorder endpoint on that list
**Then** it is refused with `pro_required`; the items keep their original order; and R-D was not written. The guard test that calls every classified billable route with a refusing gate passes only when every route writes zero documents

### AC: cutover-user-across-two-trees

**Requirements:** sneat-work-plans#req:cutover

**Scenario:** one user in two approved trees
**Given** Ana is a member of Backend in tree Acme and of Data in tree Globex, both approved, each with other members; Chloe left Backend after an earlier pass run had written her R-W
**When** maintenance starts, the pass reruns, and the verify pass runs
**Then** every write into Acme or Globex during the window, including a standup in a not yet marked space, was refused with `work_maintenance`; Ana is a member of each tree's ancestors through core's standard path; her counted set is [Backend, Data] with one active and one paused; Chloe's R-W is deleted and her plan record recomputed; and the verify is clean

### AC: stalled-sync-bounded

**Requirements:** sneat-work-plans#req:concurrency-and-convergence

**Scenario:** brief catch-up after a lapse (R28)
**Given** Backend has 9 Free members and Pro member Ben, who joined first; Ben's Pro lapses and his `WorkPlanSync` is held back; Ben stays idle
**When** Chloe, ninth by `(joinedAt, uid)`, posts during the hold; then the sync is released and she posts again
**Then** her post during the hold is saved (catch-up is allowed); after the sync, Ben is in the first nine and Chloe is refused with `free_member_cap`; while Ben stays idle, the queue retries the held task and the oldest-task alert fires after 10 minutes

**Scenario:** self-healing by the stale user
**Given** Ben's `WorkPlanSync` has been held for more than 10 minutes
**When** Ben himself posts in Backend
**Then** his post enqueues a replacement sync, because his own R-C shows `syncedRev` below `sync.rev`

### AC: partial-refunds-reach-full

**Requirements:** sneat-work-plans#req:lifecycle-refunds-disputes

**Scenario:** cumulative settled reversals
**Given** Ben paid €11 for the current month
**When** Paymentus refunds €5 (succeeded), then €6 that stays `pending`, then the €6 succeeds
**Then** Pro holds after the first and while the second is pending; when it succeeds, Paymentus ends the subscription and Pro ends; and Sneat Work holds no refund state

### AC: pro-null-until-holds

**Requirements:** sneat-work-plans#req:pro-entitlement

**Scenario:** 3DS on the first payment
**Given** on staging, Ana's first Pro invoice needs 3DS after the card page
**When** she reopens the upgrade sheet, completes the hosted invoice, and the facts arrive
**Then** before payment E does not hold and shows `actionInvoiceID`, the sheet offers Complete payment, and her client does not resubmit; after payment E holds and the client resubmits once

**Scenario:** a replacement checkout with the old invoice still shown
**Given** Ana's plan is `incomplete` with `actionInvoiceID`, and she started a replacement checkout before the old subscription's cancellation fact arrived
**When** the sheet opens while the replacement card page is open, and again after its `Ready`
**Then** it offers the replacement card page, then "processing", never Complete payment for the old invoice

### AC: archived-space-refuses

**Requirements:** sneat-work-plans#req:archive-and-restore, sneat-work-plans#req:billable-gate

**Scenario:** writes and grants after an archive
**Given** Backend (3 list items) has just been archived; its member batches have not run; Ben (Pro) is a member; Erin has an open invitation
**When** Ben calls the real list-item reorder endpoint, and Erin accepts her invitation
**Then** both are refused with `space_archived`; the item order is unchanged; no R-D or R-W was written; and Erin's invitation stays open

### AC: lazy-upgrade-promotes-next

**Requirements:** sneat-work-plans#req:free-member-cap, sneat-work-plans#req:billable-gate

**Scenario:** a first-nine member upgrades and acts first
**Given** Backend has 10 Free members; Hana, one of the first nine, buys Pro, and her sync is held back
**When** Hana posts in Backend, and then the 10th member posts
**Then** Hana's post is saved with basis `pro` and, in the same transaction, her R-W and R-D's `freeMembers` drop her; the 10th member's standup is then saved

### AC: first-nine-tie-inline

**Requirements:** sneat-work-plans#req:free-member-cap

**Scenario:** a tie at ninth place
**Given** Backend has 9 Free members, the ninth is Ivo, and Hal joins with the same `joinedAt` as Ivo and a lower `uid`
**When** Hal and Ivo each post
**Then** Hal is in the first nine and Ivo is refused with `free_member_cap`, by the `(joinedAt, uid)` order

### AC: archive-child-exact-counts

**Requirements:** sneat-work-plans#req:archive-and-restore, sneat-work-plans#req:concurrency-and-convergence

**Scenario:** a multi-member child archived and restored in one batch
**Given** Backend, under Engineering, has Free members Ana, Ben, Chloe, Dan and Eve, who are Engineering's only members (by upward membership) and have no other team; Backend's R-D has `counts.free` 5 and Engineering's has 0; all five fit in one fan-out batch
**When** Backend is archived, the fan-out finishes, and Backend is restored
**Then** after the archive Backend's R-D has `counts.free` 0 and no `freeMembers`, and Engineering's has `counts.free` 5 with exactly the five `freeMembers`, each R-D written once in the batch; after the restore both R-D records are exactly as before the archive

**Scenario:** superseded chains
**Given** the same five members, with fan-out batches of 2
**When** (1) Backend, archived, is restored, and renamed while active after the restore's first batch; and (2) separately, Backend is archived, an admin regrants Ana a role in Engineering before the fan-out reaches her (her grant converges her Backend R-W to uncounted and her Engineering R-W to counted), Backend is restored before either fan-out reaches her, and, from that same paused state, once she posts in Backend and once (independently) she changes her active space to Backend in settings
**Then** in (2), after the regrant her Backend R-W is uncounted and her Engineering R-W counted; the post is allowed, and the settings change writes `activeSpaceID` = Backend and `activeSpaceChangedMonth`, both with her original join-order place (Backend has five members); and in both cases, once the last chain finishes, both R-D records hold exactly the counts and `freeMembers` of Backend's final status

### AC: restore-rank-not-trusted-before-fanout

**Requirements:** sneat-work-plans#req:billable-gate, sneat-work-plans#req:free-member-cap

**Scenario:** a large team restored
**Given** TeamA has 12 Free members, none in another team; it was archived and the archive's fan-out finished, so its `freeMembers` is empty
**When** it is restored, and its tenth member by join order posts (i) before the first restore batch and (ii) after a batch that converged the tenth member but not yet the first nine (user IDs sort differently from join order)
**Then** both posts are refused with `work_converging`, writing nothing; a settings change to TeamA is refused with `work_converging` in (i), where TeamA is not yet selected and the rank decides, and is a no-op in (ii) if TeamA is already selected, neither using the month's change; once the fan-out finishes the tenth member's post is refused with `free_member_cap` and the ninth's is allowed

**Scenario:** a rename's run (R51)
**Given** TeamA, active, has 12 Free members and converged counts
**When** an admin renames it and, while its fan-out runs (`briefFanout.affectsRank` false), the ninth and tenth members post
**Then** no post gets `work_converging`: the ninth is allowed and the tenth refused with `free_member_cap`

**Scenario:** a rename during a restore
**Given** TeamA (12 Free members) is restored, and its fan-out has converged the tenth member but not yet the first nine
**When** an admin renames it, superseding the restore's chain, and the tenth member posts before the new chain finishes
**Then** the new `briefFanout` keeps `affectsRank` true and the post is refused with `work_converging`

### AC: active-space-settings-change

**Requirements:** sneat-work-plans#req:active-space

**Scenario:** changing the active team in settings
**Given** Ana (Free) has counted [TeamA, TeamB, TeamC], TeamA active, is 10th in TeamC's join order, is also in Engineering (shadowed by her team under it), and has not changed her active space this UTC month; TeamD was archived a moment ago and its fan-out has not reached her brief
**When** she picks TeamA, then TeamD, then TeamC, then Engineering, then TeamB, then TeamA again
**Then** TeamA is a no-op; TeamD is refused with `space_archived` (read from its space record), TeamC with `free_member_cap` and Engineering with `pro_required`, none of which writes R-C or uses her change; TeamB becomes active and R-C records the current UTC month; and the last change is refused with `active_space_change_used`, naming the next month

**Scenario:** two solo spaces
**Given** Ben (Free) has no counted membership and two solo, active spaces, Draft1 selected
**When** he picks Draft2 in settings
**Then** Draft2 becomes active with no rank check, and the change uses his month

### AC: restored-child-shadows-parent-at-once

**Requirements:** sneat-work-plans#req:billable-gate, sneat-work-plans#req:counted-memberships

**Scenario:** a restore before the fan-out reaches Ana
**Given** Ana (Free) is a member of Engineering and its child Backend, both with other members; Backend is archived, so Engineering is her counted, active team
**When** Backend is restored, and before the fan-out reaches Ana she posts a retro in Engineering
**Then** the gate reads Backend's space record, corrects her view in memory (Backend counted, Engineering shadowed), and refuses with `pro_required`; nothing is written

### AC: left-child-kept-parent

**Requirements:** sneat-work-plans#req:counted-memberships

**Scenario:** leaving a team but not its department
**Given** Ana (Free) joined Backend and was propagated into Engineering and Acme, each with other members
**When** she leaves Backend
**Then** she stays a member of Engineering and Acme; her counted set becomes [Engineering]; and her next standup in Engineering is saved with basis `free`

### AC: solo-owner-first-standup

**Requirements:** sneat-work-plans#req:active-space

**Scenario:** the first standup in a solo team
**Given** Ana (Free) has just created the solo team Draft and has no counted membership
**When** she posts a standup in Draft
**Then** it is saved, Draft becomes her active space, and no rank check applied, because a solo space has no Free-member index

### AC: checkout-off-until-cutover

**Requirements:** sneat-work-plans#req:pro-entitlement, sneat-work-plans#req:cutover

**Scenario:** LIVE Pro before the window ends
**Given** the production host before the cutover verify passes
**When** a user opens the upgrade sheet
**Then** Pro checkout is unavailable in production and no product record is created; on staging the same request opens a checkout

### AC: business-two-units

**Requirements:** sneat-work-plans#req:business-coverage

**Scenario:** ruling R17 (phase 2)
**Given** Acme holds Business, and in one month standups happened in Backend and a retro at Acme level
**When** the month closes
**Then** Acme is billed 2 active units

### AC: business-covered-not-counted

**Requirements:** sneat-work-plans#req:business-coverage

**Scenario:** covered memberships (phase 2)
**Given** Backend and Design are under Acme's Business, and a Free designer is in Backend
**When** the designer accepts Design and posts in both
**Then** the acceptance succeeds, both posts are allowed with basis `business`, and no cap applies

### AC: mid-month-business-purchase

**Requirements:** sneat-work-plans#req:business-usage-report

**Scenario:** a space active before coverage (phase 2)
**Given** Backend had Free standups on 3 December, and Acme buys Business on 10 December
**When** Backend's next standup happens on 11 December
**Then** Backend is reported once for December, under the new subscription

### AC: pro-only-activity-billed

**Requirements:** sneat-work-plans#req:business-usage-report

**Scenario:** billing scope is independent of the actor (phase 2)
**Given** Acme holds Business, and only Pro members act in Platform this month
**When** the month closes
**Then** Platform is one of Acme's active units

### AC: home-page-covered-one-read

**Requirements:** sneat-work-plans#req:business-coverage

**Scenario:** mixed Business coverage on the home page (phase 2)
**Given** a signed-in Free user with a counted team and a team covered by Acme's Business
**When** the sneat.work home page renders cold
**Then** "Your team" and "Covered by Acme" are shown; the spaces list read 1 document and the plan labels 2 more by ID, including rules reads

## Rehearse Integration

Brief §9, mapped to ACs with phase and plan task. ✱ marks a Rehearse scenario.
Emulator ACs run on the Firestore emulator; Stripe ACs in Stripe TEST.

Each AC links its requirement in its body (`**Requirements:**`), the upstream
SpecScore form. `specscore rehearse new sneat-work-plans#ac:first-team-free`
scaffolds a stub with v0.65.6, which was verified on 2026-12-11. That version
cannot resolve a heading that carries a `(verifies …)` suffix. Stubs are
scaffolded by the plan task that owns each AC.

| Brief §9 test | ACs | Phase | Task |
|---|---|---|---|
| Free user joining their first team | first-team-free ✱ | 1 | 6 |
| Free user attempting a second team | second-team-needs-pro ✱, invitation-never-blocked ✱, switch-team ✱, switch-team-rolls-back ✱ | 1 | 6, 12 |
| Setup spaces (R22) | setup-spaces-free ✱, setup-space-gets-members ✱, setup-space-solo-again, setup-ancestor-not-counted ✱, solo-child-keeps-parent, solo-team-delete | 1 | 6, 7 |
| Organisational memberships (propagated upward, R35) | direct-parent-counts-once ✱, siblings-count-twice, parent-counts-again-on-leave ✱, active-space-only ✱, pro-posts-in-parent ✱, left-child-kept-parent ✱, solo-owner-first-standup | 1 | 6 |
| Pro user joining multiple teams | pro-across-organisations ✱ | 1 | 9 |
| Pro user across multiple organisations | pro-across-organisations ✱ | 1 | 9 |
| Concurrent membership requests | concurrent-acceptances ✱, grant-races-lapse ✱, concurrent-first-actions-after-downgrade ✱, restore-races-acceptance ✱, restored-child-shadows-parent-at-once ✱, plan-sync-idempotent, stalled-sync-bounded ✱ | 1 | 6, 9 |
| The 9-Free-member cap (R23) | tenth-free-member-cap ✱, pro-actor-never-capped ✱, pro-members-not-counted, next-in-line-promoted, lapse-takes-join-order-place ✱, first-nine-tie-inline, lazy-upgrade-promotes-next ✱, join-order-kept-on-regrant, restore-rank-not-trusted-before-fanout, active-space-settings-change | 1 | 6 |
| Successful and unsuccessful upgrades | upgrade-resumes-acceptance ✱, checkout-off-until-cutover, upgrade-resumes-draft ✱, abandoned-upgrade-keeps-invitation ✱, sheet-not-repeated, pro-null-until-holds | 1 | 9, 12 |
| Subscription expiration and downgrade | concurrent-first-actions-after-downgrade ✱, cancel-keeps-pro-until-period-end, undo-cancel, failed-payment-grace, refund-binds-to-period ✱, partial-refunds-reach-full ✱, stale-fact-for-old-subscription | 1 | 9 (undo-cancel after Paymentus Uncancel) |
| Team hierarchy restructuring | sub-team-replaces-parent ✱, archive-join-restore ✱, archive-child-exact-counts, propagated-member-names-only; core ACs | 1 | 2, 6, 24 |
| Monthly and annual pricing | pro-checkout-prices ✱, period-change-at-renewal | 1 | 9 (after scheduled-price-change) |
| VAT-inclusive checkout | pro-checkout-prices ✱ (paymentus `vat` automatic tax) | 1 | 9 |
| Business VAT registration and reverse charge | paymentus `buyer-business-billing` ACs | 2 | 14, 16 |
| Payment webhook idempotency | fact-replay-no-double-effect ✱, stale-fact-for-old-subscription ✱, test-live-isolated ✱, host-mode-mismatch-refused; paymentus `space-products` ACs | 1 | 6, 9, 21 |
| Duplicate checkouts | paymentus `space-products` two-tabs-one-subscription, abandoned-checkout-keeps-plan | 1 | 21 |
| Server-side entitlement enforcement | audit-row-before-commit, audit-failover, utc-month-boundary, phantom-audit-row-not-billed, unclassified-route-refused ✱, reorder-refused-keeps-order ✱, archived-space-refuses ✱, shared-list-non-member ✱, activity-commits-with-action ✱, lost-response-retry ✱, conflicting-mutation-id ✱, monthly-totals, new-space-created-with-state ✱, non-work-space-not-counted, admin-actions-unbillable, maintenance-refuses-work-writes, cutover-user-across-two-trees ✱, cutover-leaves-club-untouched | 1 | 6, 7, 8, 23 |
| Home page and pricing | home-page-one-read ✱, home-page-one-read-pro ✱, pricing-page-content, price-contract-verified | 1 | 11, 12, 13 |
| Business units and usage | business-two-units ✱, business-covered-not-counted ✱, mid-month-business-purchase ✱, pro-only-activity-billed ✱, home-page-covered-one-read | 2 | 16 |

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
  checkout; R-C `entitlementSpaceID` is then set by the entitlement-changed
  hook when E is first written.
- **OQ-10, an immediate prorated period switch.** Recommendation: not offered.
- **OQ-12, refund terms.** Recommendation: no pro-rata refunds; refunds as the
  law requires, or by support decision. Pro is cancelled only on a settled
  full reversal of the current period's payment (succeeded refunds and lost
  disputes), never on an open dispute.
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
- **OQ-22, phase 1 large spaces.** Until Business launches, only a space's
  first 9 Free members can do billable work. Recommendation: accept, and say so
  in the FAQ.
- **OQ-25, which Free members a space's cap counts.** Recommendation: users for
  whom it is a counted membership, active or paused. Example: Ana, paused in
  Frontend, still holds a first-9 place there by join order. Alternative:
  count only users whose active space it is. That frees her place, but a
  member's change of active space would then reshuffle who may post.
- **OQ-27, whether a solo or archived descendant shadows its parent (R22 with
  R27).** Unchanged by R35, which changed only how memberships are stored.
  Recommendation: no. Only a descendant that itself could count (not
  solo, not archived) shadows an ancestor.
  - Example: Ana, an executive counted in Engineering, creates a solo
    "Backend-Setup" under it. Engineering stays her team, and her standups
    there keep working.
  - Alternative, the literal reading of R27: Engineering stops counting the
    moment she creates the sub-team, and her Engineering standups are refused
    until the sub-team has members.
  - Reviewers required the "non-archived" half (Carbon round 2, finding 4).
    The "non-solo" half is the author's reading of R22, which says solo spaces
    don't count.

Resolved by rulings and removed: OQ-21 (24 months by partition expiry,
R50), OQ-9 (R29), OQ-3 (UTC month, R48), OQ-4 (R27), OQ-5 and OQ-23
(R22), OQ-7 (Pro actors are never refused, R23), OQ-8 (R23), OQ-11 (the retry
window in `stripe-settings`), OQ-16 (archived spaces never count), OQ-19 (the
price contract), OQ-24 (R24 and R26), OQ-26 (R26).

---
*This document follows the https://specscore.org/feature-specification*
