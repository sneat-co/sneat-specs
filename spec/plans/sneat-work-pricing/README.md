---
format: https://specscore.md/plan-specification
status: Draft
---
# Plan: Sneat Work pricing: phase 1 (Free + Pro) and phase 2 (Business)

**Status:** Draft
**Source Feature:** sneat-work-plans
**Date:** 2026-12-11
**Owner:** alex
**Supersedes:** —

## Summary

Implements [`sneat-work-plans`](../../features/sneat-work-plans/README.md) and
[decision 0008](../../decisions/0008-sneat-work-pricing.md) in two phases:

- **Phase 1:** Free and personal Pro.
- **Phase 2:** Business, per active space.

It spans these repos:

- sneat-co/sneat-core-modules (hierarchy and admission);
- sneat-co/contactus (grant paths, upward propagation, removal,
  archive_contact, contact-detail reads under propagation);
- sneat-co/sneat-go-core (the `work` extension registration);
- sneat-co/sneat-firebase (rules, indexes, exemptions);
- `sneat-work/backend`, a new Go module in sneat-co/sneat-work (R29);
- github.com/sneat-co/meetingus and sneat-co/listus (write classification);
- sneat-co/sneat-go (wiring only);
- sneat-co/paymentus (`space-products`, catalogue, G7
  prerequisites; phase 2 metering and business billing);
- sneat-co/sneat-work and sneat-co/sneat-astro (app, pricing page and price
  contract).

Umbrella: [sneat-co/backstage#898](https://github.com/sneat-co/backstage/issues/898).

## Approach

### End-to-end journey and observable results

Journeys 1 and 2 of the feature, walked in a browser in Stripe TEST with no
reload between steps:

1. **Join.** Ana is a member of Backend and, through core's propagation, of
   its parents; nothing is asked.
2. **First standup.** Saved; the home page shows Free with one team, Backend.
3. **Invited to Frontend.** The invitation arrives, never blocked.
4. **Accept.** Refused, with the sheet; the invitation stays open.
5. **Pro yearly.** €99.00, VAT included.
6. **Back in Frontend.** Already a member, without accepting again.

Task 15 owns this end-to-end test.

### Prerequisites and ordering

1. **Founder approval of storage (task 1)** gated every phase 1 write path, in
   core, Paymentus and Sneat Work: core's space fields, the Paymentus
   product record E, R-C, R-D and R-W, the BigQuery audit, the indexes,
   exemptions, and the `work` extension. The founder approved them from
   the plain-English storage review on 2026-12-11 (R50: "Approve layout"). The phase 2 fields (R-D
   `coverage` and `reported`, R-C `coveredSpaceIDs`) are approved with
   task 16.
2. **Founder answers to the blocking open questions:** feature OQ-1 (the
   marker) blocks tasks 4 to 9. OQ-9 is resolved by R29.
3. **Core, contactus, sneat-go-core and sneat-firebase** (tasks 2 to 5, and
   the core prerequisite task 22, `brief-fanout-batched`) come before the
   Sneat Work backend (task 6).
4. **The cutover (task 8)** is one maintenance window with one global pass
   over the roughly 30 Work spaces. It waits for Pro checkout (task 9) and the
   upgrade sheet (task 12), so that every refusal after it offers a way
   forward. LIVE checkout stays off until its verify passes.
5. **Paymentus prerequisites** (tasks 17 to 21) come before the Pro product
   (task 9):
   - `automatic-tax-on` landed and tagged;
   - scheduled-price-change built;
   - G7 Uncancel;
   - paymentus `space-products` (tasks 20 and 21): the generic
     entitlement record, checkout, generations, reversal outcomes and the
     change hook (R32).

   Catalogue rows are added only after `automatic-tax-on` is tagged (task 10).
6. **Phase 2 (task 16)** starts only when paymentus `metered-billing` and
   `buyer-business-billing` are Stable (R11). The Stripe TEST fixtures
   (task 14) run early, so Business is designed against real invoices.

## Tasks

### Task 1: Founder approval of every storage layout

**Id:** task-1
**Verifies:** sneat-work-plans#ac:home-page-one-read
**Depends-On:** —
**Status:** planning

Show the founder:

- the core fields (`ancestorSpaceIDs`, `ancestors`, `inheritUpward`, child
  counters, `briefRev` and fan-out progress, all on space records) and the
  core backfill;
- the Paymentus product record E (paymentus `space-products`);
- the feature's phase 1 records R-C, R-D (with `activeMonths`) and R-W;
- the BigQuery audit: dataset `sneat_work`, table `billable_actions` and its
  dedup view, the Pub/Sub topic and subscription, the direct-write failover,
  and its retention (24 months by partition expiry). This is new
  infrastructure;
- the indexes, single-field exemptions and collection-group names;
- the `work` extension registration.

Record the approval verbatim in both features. No write path is built before
it.

**Done 2026-12-11:** the founder answered "Approve layout" (decision 0008,
R50), including all times in UTC (R48). Recorded in the Work feature, core
`space-hierarchy-and-admission` and paymentus `space-products`.

### Task 2: Core space hierarchy and admission

**Id:** task-2
**Verifies:** sneat-work-plans#ac:sub-team-replaces-parent
**Depends-On:** 1
**Status:** planning

Implement sneat-core-modules `space-hierarchy-and-admission`:

- unlimited nesting and one-transaction registration;
- child counters, and DeleteSpace without its in-transaction query;
- the hierarchy on space records only (R33), with briefs keeping
  `parentSpaceID` and `modules` (R34);
- opt-in upward propagation as ordinary membership (R35; the contactus side
  is task 3), and manager-role checks on space settings;
- the admission port (prepare before apply), failing closed for marked spaces,
  plus the removal and status hooks, `SwitchTeam`, last-member delete and
  archive routes (the last member authorised whatever their role, core AC
  last-member-closes-whatever-role), the manager-role check on the slug
  workers too, and the user-record ceiling;
- `ClaimPersonalInvite` reading before writing;
- the write-gate port (`WriteClassifier` and the two-phase `WriteGate`) in
  every `dal4spaceus` runner, plus `RunGuardedWrite`, the guard against
  module writes in their own transactions, the startup check that the gate is
  registered, typed refusals carrying their HTTP status, and
  `write_gate_unavailable`;
- maintenance refusals for marked spaces and named trees;
- restore refused under an archived parent; the status fan-out is task 22;
- an `ApplyWrite` error (including a timed-out external publish) aborts the
  transaction and returns its typed status; a worker's `Replayed` outcome
  skips `ApplyWrite` (core AC replay-skips-apply), and
  `dal4spaceus.DeleteSpaceItem` returns `Replayed`, writing nothing (module
  briefs included), when the item is already absent (core AC
  replayed-delete-skips-apply);
- nested guarded runners in one transaction run the gate once, at the
  outermost runner, which marks the transaction context (core AC
  nested-runners-gate-once);
- the maintenance pass for the product's cutover job, scoped to the named
  roots (core AC cutover-job-passes-maintenance);
- the deferred cleanup outcome;
- `SwitchTeam` preparing removal and grant against one in-memory view,
  created before the first `Removed` with the whole leaving set already
  removed, `Removed` called top-down and each applied to the view before
  the next, leaving the
  old tree's ancestors that the user no longer needs (core AC
  switch-leaves-old-ancestors);
- a grant and its propagated grants prepared through one transaction view,
  child first, with merged writes and no brief-status writes (core AC
  grant-with-propagation-one-view);
- the descendants-first rule in the removal function for leaving, admin
  removal and contact archive (core AC admin-removal-descendants-first);
- re-parenting stays refused (core AC re-parenting-refused), and the
  ancestor-rename task chain for descendant `ancestors` titles (core AC
  ancestor-rename-updates-titles);
- the backfill of hierarchy fields (`ancestorSpaceIDs`, `ancestors`, child
  counters) on **every** existing child space (`parentSpaceID` set), Club
  squads and Work trees alike, with no `inheritUpward`; it runs before the
  cutover (task 8), so every Work child carries its ancestors when the
  maintenance trees are matched.

### Task 3: contactus grant paths and removals

**Id:** task-3
**Verifies:** sneat-work-plans#ac:setup-space-solo-again
**Depends-On:** 2
**Status:** planning

- Move `EnsureSpaceMember` and `ProvisionPrivateRoleSpace` onto the port.
- Upward propagation (core REQ upward-membership, R35): in an opted-in tree,
  `EnsureSpaceMember` and the invite claim also make the user a member of each
  ancestor through the standard path (space `userIDs`, a brief with
  `parentSpaceID`, a member contact with role `member`), each through the
  port with grant path `propagate`; leaving an ancestor while still in a
  descendant is refused (core OQ-7).
- Move `remove_member` onto `RemoveSpaceBrief` and `Removed`.
- Make `archive_contact` remove a member's membership through the removal
  function (core OQ-5).
- Make the guard tests pass.

### Task 4: Register the work extension in sneat-go-core

**Id:** task-4
**Verifies:** sneat-work-plans#ac:non-work-space-not-counted
**Depends-On:** 1
**Status:** planning

- Register `work` in `firestorepolicy`.
- Add a `SpaceRegistrationProfile` that stamps `work` and `inheritUpward` at
  creation.
- Declare the marker, so a host without the policy fails at startup.

### Task 5: Rules, indexes and exemptions in sneat-firebase

**Id:** task-5
**Verifies:** sneat-work-plans#ac:home-page-one-read
**Depends-On:** 1, 2
**Status:** planning

- **Rules.** No inherited-access rule: propagated members are ordinary
  members (R35). R-C readable by the `uid` in its path; E readable by its
  `plan.payerUserID` or `pending.payerUserID` (read with defaults), with no
  rules `get`, guarding each map against `null` as well as absence;
  otherwise a member of the entitlement space, with one rules
  `get` (Sneat App, and a record holding only a failed `lastCheckout`); an
  absent E is not readable without that check; no client writes to either.
  R-D (`spaces/{S}/ext/work`) and R-W (`spaces/{S}/ext/work/**`) are never
  client-readable or writable. Firestore allows a request when **any**
  matching rule allows it, so a deny rule cannot override a grant: the
  generic space-member grants on `spaces/{S}/ext/{extID}` and its
  descendants exclude `extID == "work"` instead, and no other rule matches
  those paths. R-C (`users/{uid}/ext/work`) keeps its owner read. So no
  teammate can see who holds Personal Pro.
  Emulator tests: a pending-only checkout, a payer, a failed first checkout,
  a non-member refused, an absent E refused to a non-member, and, against
  the composed host rules, a member's direct read of R-D and of R-W refused
  while the owner's read of their own R-C is allowed.
- **Indexes.** `parentSpaceID` and `ancestorSpaceIDs` on spaces; the
  no Work index: every Work record is read by ID.
- **Exemptions.** `fieldOverrides`: collection group `ext`, field path
  `freeMembers`, `indexes: []` (R-D is `spaces/{S}/ext/work`). No TTL.
- **Test.** Rules tests in the emulator.

### Task 6: Sneat Work backend: policy, gate, activity and limits

**Id:** task-6
**Verifies:** sneat-work-plans#ac:restore-rank-not-trusted-before-fanout, sneat-work-plans#ac:join-order-kept-on-regrant, sneat-work-plans#ac:first-team-free, sneat-work-plans#ac:second-team-needs-pro, sneat-work-plans#ac:setup-spaces-free, sneat-work-plans#ac:setup-space-gets-members, sneat-work-plans#ac:setup-space-solo-again, sneat-work-plans#ac:setup-ancestor-not-counted, sneat-work-plans#ac:solo-child-keeps-parent, sneat-work-plans#ac:parent-counts-again-on-leave, sneat-work-plans#ac:left-child-kept-parent, sneat-work-plans#ac:restore-races-acceptance, sneat-work-plans#ac:restored-child-shadows-parent-at-once, sneat-work-plans#ac:new-space-created-with-state, sneat-work-plans#ac:lazy-upgrade-promotes-next, sneat-work-plans#ac:first-nine-tie-inline, sneat-work-plans#ac:direct-parent-counts-once, sneat-work-plans#ac:siblings-count-twice, sneat-work-plans#ac:invitation-never-blocked, sneat-work-plans#ac:active-space-only, sneat-work-plans#ac:solo-owner-first-standup, sneat-work-plans#ac:pro-posts-in-parent, sneat-work-plans#ac:tenth-free-member-cap, sneat-work-plans#ac:pro-actor-never-capped, sneat-work-plans#ac:pro-members-not-counted, sneat-work-plans#ac:next-in-line-promoted, sneat-work-plans#ac:concurrent-acceptances, sneat-work-plans#ac:archive-join-restore, sneat-work-plans#ac:activity-commits-with-action, sneat-work-plans#ac:sub-team-replaces-parent, sneat-work-plans#ac:active-space-settings-change, sneat-work-plans#ac:archive-child-exact-counts
**Depends-On:** 2, 3, 4, 22
**Status:** planning

In `sneat-work/backend` (R29), build:

- **The admission policy:** the counted set computed from the briefs and R-C
  `soloSpaceIDs`; setup transitions; the active space; R-W; R-D with its
  Free-member index; the status hook; archived-space refusals; creation
  committing R-D, R-W and R-C with the space; the `work` cleanup
  participant (deletes R-W and R-D, reports empty).
- **The billable gate** as a core `WriteGate`: the classification table, the
  mutation-ID requirement, R-D `activeMonths`, the in-memory
  actor correction (plan and status), and typed refusals with HTTP status.

**Protocols specified here, reviewed as code:**

- **Read-before-write.** Every policy and gate call reads by ID in its
  prepare phase, and writes only in apply. The gate reads in dependency
  order (feature REQ billable-gate), after steps 1 to 3 and the mutation-ID
  check: R-C, R-D and R-W; then E, skipped when
  `entitlementSpaceID` is empty; then, for a Free actor, the user record;
  then the space records its briefs name. Tests measure the Pro path, the
  Free path, and the empty-pointer path separately.
- **The delta rule** (feature REQ concurrency-and-convergence) in every
  writer of R-W and R-D, with a property test over random sequences of
  grants, removals, archives, restores, plan changes and syncs: R-D always
  equals the sum over counted R-Ws.
- **Status correction.** Where a space record's `status` differs from a
  brief, decide on the corrected view, in memory only; neither a grant nor
  the gate writes the brief's `status`. An allowed grant writes the R-W and
  R-D of every space whose stored `counted` or `basis` differs from the
  post-grant corrected view. `StatusChanged` skips a member only when its
  R-W in the space and in each of the space's ancestors in the member's tree
  already match. Test: a grant into a deeper child during an unfinished
  restore, then the restore's fan-out; the ancestor's `freeMembers` entry is
  gone after both.
- **Membership operations** (grants, leaving, admin removal, contact
  archive) pass the gate at once; admission governs them.
- **Unbillable operations** check maintenance and archive status on the
  loaded space (steps 1 to 3), then pass with no further read, no mutation
  ID and no write; `get_scrum` in an archived or maintenance space serves
  the read without its lazy write. Tests: a timer and `fix_counts` refused
  in an archived space; `get_scrum` answers there.
- **Setup and removal reads.** On a setup transition, the creator's user
  record, R-C, E and R-W; on shared→solo, the remaining member's; the E of a
  user for whom a space becomes counted again.
- **The active-space setting.** A settings route that changes a Free user's
  active space at most once per UTC month (feature REQ active-space), with
  its UI in task 12: it refuses in maintenance; it reads the user, R-C, E,
  the target's space record, R-D and the user's R-W there, and the
  status-correction space records, and ranks on the corrected index; the current space and a
  Pro user are no-ops; a target ineligible as a first selection (archived,
  neither counted nor an allowed solo space, or capped) is refused without
  using the month's change; a second change in the month is refused with
  `active_space_change_used`.
- **The status hook in a batch.** Core calls `StatusChanged` for each member
  of a fan-out batch through one shared view; the policy reads R-D through
  it, so each member's delta builds on the previous one, and core merges the
  R-D updates into one write per space per batch.
- **Free-member index.** Every change to a member's `counted` or `basis`
  sets or deletes its `freeMembers` entry in the same R-D write; the first
  nine are sorted in memory by `(joinedAt, uid)`.
- **All times in UTC (R48; feature Storage layout).** One server clock
  reading per transaction attempt, converted to UTC before a month is
  formatted: R-D `activeMonths` and R-C `activeSpaceChangedMonth` (the Free
  user's once-a-month change, which reopens on the 1st, UTC). The clock is
  injected, and month tests run with a non-UTC `TZ`.

**Tests** (Firestore emulator): every AC above, plus a property test that the
index equals an R-W query after random grant, removal, lapse, archive and
restore sequences.

### Task 7: Wire the policy and gate; classify every write route

**Id:** task-7
**Verifies:** sneat-work-plans#ac:lost-response-retry, sneat-work-plans#ac:conflicting-mutation-id, sneat-work-plans#ac:unclassified-route-refused, sneat-work-plans#ac:host-mode-mismatch-refused, sneat-work-plans#ac:reorder-refused-keeps-order, sneat-work-plans#ac:shared-list-non-member, sneat-work-plans#ac:non-work-space-not-counted, sneat-work-plans#ac:admin-actions-unbillable, sneat-work-plans#ac:archived-space-refuses, sneat-work-plans#ac:solo-team-delete
**Depends-On:** 6, 9
**Status:** planning

- Register meetingus and listus classifications, and every other module write
  route mounted on the Sneat Work host.
- **Item IDs derived from the mutation ID** (feature REQ monthly-activity, R42),
  through one core helper, `DerivedItemID(actorID, mutationID, i, length)`
  with `length` 16 for every new item and list, next to
  `dal4spaceus.GenerateNewSpaceModuleItemKey`, and the same function in
  TypeScript for the app, shipped before the cutover. Each worker returns
  `Replayed` with the existing IDs when every item it would create already
  exists, when the item it would delete is already absent (every delete
  route: `delete_list`, `delete_listitem`, `delete_task`,
  `delete_retro_item`; test: a December delete retried in January writes
  nothing, feature AC lost-response-retry), or when its update changes no
  persisted value. A client-sent ID
  must equal the derived one (else 400 `item_id_not_derived`); an existing
  item at it is a replay even after another user's edit (test: Ana's
  retried create after Ben's edit keeps one item and Ben's title). Found today (all random
  except where the client sends an ID; all but lists are entries inside a
  parent document, so a retry checks the parent's array):
  - scrum task add (meetingus `scrumus/facade4scrumus/add_task.go:58-66`):
    `rand.Int31n(9999)`, and its collision check never retries (the
    `continue` at line 62 is in the inner loop). The client's `task` ID is
    used when sent, and duplicates are skipped already. Fix: derive the ID
    when absent.
  - scrum comment add (`add_comment.go:62,73`): `random.ID`. Fix: derive, and
    skip an existing ID.
  - retro item add (`retrospectus/facade4retrospectus/add_retro_item.go:85-97`):
    `random.ID(5)`; the space path appends with `ArrayUnion`, so a retry
    duplicates the item, and its response returns the retro ID, not the
    item's (line 247). Fix: derive, check membership before appending, and
    return the item ID.
  - list item create (listus `facade4listus/random_id.go:12-22`): the
    client's `id` is used, but a colliding one is silently replaced by a
    random ID. Fix: derive when absent, and treat an existing ID as already
    applied.
  - list create (`facade4listus/list_create.go:44-61`), its own document:
    `random.ID(2)`; a retry fails with "duplicate title". Fix: derive the
    list ID with 16 characters (existing lists keep theirs), and return
    `Replayed` when the document exists. Tests: a genuine retry after the
    list was renamed is a replay; two intents whose IDs share an 8-character
    prefix are two lists.
  - movie watch (`movie_watch.go:60`): server-side `random.ID(12)`. Fix:
    derive.
  - derivation and replay by ID apply only with a mutation ID; requests
    without one (outside work spaces) keep today's random or client IDs;
  - toggles (scrum `thumb_up_task`, retro `vote_item`): write the actor's own
    state as an absolute value, keyed by the actor (set or unset the actor's
    ID in the voters, never a blind `+1`), so a retry changes nothing.
  - list template apply: already idempotent through its receipt
    (`list_template_apply.go:128`); it now returns `Replayed`, with the
    receipt's item IDs, when the receipt exists.
- Any other billable operation that is not naturally idempotent (a toggle or
  an increment) gets the same treatment; the route-classification guard test
  lists them.
- Put every module write on a guarded runner:
  - meetingus `RunMeetingWorker` calls `RunGuardedWrite`. It carries every
    standup write, and today no meetingus write uses a `dal4spaceus` runner;
  - the transactions opened directly move onto a guarded runner: listus
    `listitem_reorder.go` and `item_date_task.go`; scrumus `reorder_task.go`
    and `get_scrum.go`; retrospectus `add_retro_item.go`,
    `delete_retro_item.go`, `move_retro_item.go` and `fix_counts.go`.
- Register `SpaceDataCleanupParticipant`s for listus and meetingus, using
  core's deferred outcome: a tombstone in the delete transaction, no query in
  it, and a delayed unnamed task for the content. Today they have none, so
  `DeleteSpace` refuses every Sneat Work space. `DeleteSpace` asks every
  host-declared and required extension, not only the space's modules, so
  the Sneat Work host calls `DeclareHostExtensions` with a participant for
  every mounted extension, `paymentus` included (task 21), and an
  integration test runs feature AC solo-team-delete on the wired host.
- The host startup checks: the policy and the gate are both registered; the
  Work mode matches the Firebase project and a Stripe key of that mode
  exists; Sneat Work's G7 `Config.Stripe(live)` returns a client only for
  that mode, and its hooks drop other-mode starts and facts.
- Add the guard test that calls every classified billable route with a
  refusing gate and asserts zero writes.
- Wire the policy and gate through sneat-go (wire only).
- Add the route-classification guard test.

### Task 8: Cutover backfill of existing Work spaces

**Id:** task-8
**Verifies:** sneat-work-plans#ac:maintenance-refuses-work-writes, sneat-work-plans#ac:cutover-user-across-two-trees, sneat-work-plans#ac:cutover-leaves-club-untouched, sneat-work-plans#ac:checkout-off-until-cutover
**Depends-On:** 5, 7, 9, 12, 23, 24
**Status:** planning

Tasks 23 (the audit pipeline) and 24 (contact details) must be deployed and
verified first: otherwise every first action of a month would answer 503, or
company memberships would be propagated before the contact restriction holds.

The exact window (feature REQ cutover states its invariants):

1. List the candidate trees; the founder approves them.
2. Rehearse the whole window on a production snapshot in the emulator.
3. Deploy the policy, the gate and the upgrade sheet, with LIVE Pro checkout
   off.
4. Set `work.maintenance` naming the approved roots; then fence: wait until
   no instance with the old configuration serves traffic **and** every
   transaction, task and brief fan-out started under the old configuration
   has finished (old revisions' instances drained, the fan-out and sync
   queues empty for the approved trees), before the first marker write
   (rehearsal: a grant paused inside its transaction when maintenance
   begins).
5. Global pass, idempotent: mark the approved spaces and set `inheritUpward`
   on roots; propagate existing memberships upward through core's standard
   path, with the cutover job's maintenance pass for the approved roots (core
   REQ policy-required-for-marked-spaces). Work's `Admit` recognises the pass:
   it skips its maintenance and missing-R-D refusals and returns no updates,
   because the recompute below writes every Work record after propagation.
   The rehearsal (step 2) runs the real Work policy, with R-D initially
   absent, a genuinely missing ancestor membership, and a user's grant to
   the same ancestor that is still refused; per user, write R-C
   (`entitlementSpaceID` only where E exists, else `""`; `soloSpaceIDs`; the
   active space, for a Free user with several counted memberships the
   earliest `(joinedAt, spaceID)`; `sync.rev` 0); keep any existing R-D
   `activeMonths` on a rerun; per membership, R-W (`joinedAt` from the member
   contact's `createdAt`, else the space's; ties by `uid`; `basis` from E);
   per space, R-D. Delete every R-W whose user is no longer a member, and
   recompute that user's R-C.
6. Verify: a read-only pass recomputes every derived record and compares;
   rerun step 5 until clean.
7. Turn LIVE Pro checkout on, then clear `work.maintenance`.

### Task 9: Personal Pro product and lifecycle

**Id:** task-9
**Verifies:** sneat-work-plans#ac:pro-across-organisations, sneat-work-plans#ac:pro-checkout-prices, sneat-work-plans#ac:period-change-at-renewal, sneat-work-plans#ac:cancel-keeps-pro-until-period-end, sneat-work-plans#ac:undo-cancel, sneat-work-plans#ac:failed-payment-grace, sneat-work-plans#ac:refund-binds-to-period, sneat-work-plans#ac:stale-fact-for-old-subscription, sneat-work-plans#ac:fact-replay-no-double-effect, sneat-work-plans#ac:test-live-isolated, sneat-work-plans#ac:grant-races-lapse, sneat-work-plans#ac:plan-sync-idempotent, sneat-work-plans#ac:lapse-takes-join-order-place, sneat-work-plans#ac:concurrent-first-actions-after-downgrade, sneat-work-plans#ac:stalled-sync-bounded, sneat-work-plans#ac:partial-refunds-reach-full, sneat-work-plans#ac:pro-null-until-holds
**Depends-On:** 6, 10, 17, 18, 19, 20, 21
**Status:** planning

- **Pro on Paymentus.** Sneat Work's G7 product `swork_pro` with
  `EntitlementSpace` = the Personal Space; the upgrade sheet calls Paymentus's
  start (`space-products` REQ checkout) and reads E. Sneat Work
  stores no subscription state.
- **The entitlement-changed hook:** called in every transaction that
  creates or changes E (start, `Ready`, `Refused`, expiry, Fact, reversal,
  support allocation); returns no updates when no payer is resolvable, and,
  without reading R-C under the feature's skip predicate (`before` exists,
  holds unchanged, and `payer(after)` empty or unchanged: tests assert 0 R-C
  reads on a renewal, a `Refused` and an expiry); otherwise upserts the payer's R-C with
  `entitlementSpaceID` (paymentus `space-products` REQ change-hook now passes
  the entitlement space and product IDs); only when whether E holds changes,
  raises `sync.rev`, resets `activeSpaceID` on a lapse, and enqueues
  `WorkPlanSync`. Tests: Pro bought before joining any work space (feature
  AC shared-list-non-member); a renewal that reads and enqueues nothing; a
  first checkout start that sets `entitlementSpaceID`; a support allocation
  on a new E that writes nothing.
- **`WorkPlanSync` protocol** (feature REQ concurrency-and-convergence states
  the invariants):
  - walks every work-space brief of the user in `spaceID` order with a
    keyset cursor on R-C (`sync.afterSpaceID`, inside the approved `sync`
    map; `""` when idle), at most 200 spaces per transaction, and by the
    delta rule corrects only the `basis` of R-Ws with `counted` true, with
    R-D and the Free-member index; it never changes `counted`;
  - guards: a task whose `sync.rev` is above the stored one retries until it
    is 5 minutes old (past the 270-second transaction limit), never finishing
    early; a lower one stops; a task whose cursor is behind the stored one
    stops (its batch already committed), and one whose cursor is ahead of
    it retries until 5 minutes old (the previous batch's commit is not yet
    visible); `syncedRev` at or above the task's rev stops; raising
    `sync.rev` resets the stored cursor to the start;
  - `syncedRev` is set only by the final batch; self-healing replacements
    carry no cursor and resume from the stored one;
  - the queue retries without limit; an alert on oldest-task age above
    10 minutes, with a test of its configuration.
- **Cancel and Uncancel** through G7.
- **Tests:** Stripe TEST for every lifecycle AC; emulator tests for the sync:
  a batch interrupted after the first commit, a duplicate delivery after the
  cursor moved, and a newer plan arriving mid-walk.

### Task 10: Paymentus catalogue rows

**Id:** task-10
**Verifies:** sneat-work-plans#ac:pro-checkout-prices
**Depends-On:** 17
**Status:** planning

Only after paymentus `automatic-tax-on` has landed and been tagged:

- Mark `swork_pro_monthly_v1`, `swork_team_monthly_v1` and
  `swork_company_seat_monthly_v1` `Historical: true`.
- Move chatwright.dev's `SiteSpec` off `workSuitePlans()`.
- Add the EUR VAT-inclusive Pro rows.

### Task 11: Price contract

**Id:** task-11
**Verifies:** sneat-work-plans#ac:price-contract-verified
**Depends-On:** 6, 10
**Status:** planning

Generate `pricing.contract.json` from the Paymentus catalogue package and the
limits file, and add the CI test that fails on drift.

### Task 12: App experience

**Id:** task-12
**Verifies:** sneat-work-plans#ac:switch-team, sneat-work-plans#ac:switch-team-rolls-back, sneat-work-plans#ac:upgrade-resumes-acceptance, sneat-work-plans#ac:upgrade-resumes-draft, sneat-work-plans#ac:abandoned-upgrade-keeps-invitation, sneat-work-plans#ac:sheet-not-repeated, sneat-work-plans#ac:home-page-one-read, sneat-work-plans#ac:home-page-one-read-pro
**Depends-On:** 5, 7, 9, 23
**Status:** planning

- The refusal sheet, with switch through `SwitchTeam`.
- Intent kept with its mutation ID, and resumed after checkout.
- Paused and setting-up states, and the home page: the spaces list from 1
  read, then the plan labels, including rules reads, measured separately: 1
  read before any checkout (R-C), 2 with a pending checkout or as the payer
  (R-C and E), 3 after a failed first checkout (plus the rules lookup).
- The active-space setting (once per UTC month) in settings.
- The dunning banner and "Pro until".

### Task 13: Pricing page

**Id:** task-13
**Verifies:** sneat-work-plans#ac:pricing-page-content
**Depends-On:** 11
**Status:** planning

Build `/en/pricing/` from `pricing.contract.json`, and remove the old ladder in
sneat-work and `@sneat/astro`.

### Task 14: Stripe TEST invoice fixtures

**Id:** task-14
**Verifies:** sneat-work-plans#ac:business-two-units
**Depends-On:** —
**Status:** planning

Phase 2 preparation; no phase 1 task depends on it. Early experiments, saved as
acceptance fixtures (invoice lines, VAT lines,
legends and dates):

- one finalized reverse-charge invoice;
- one operator-exempt invoice;
- one annual prepaid subscription with a monthly overage invoice.

They prove the phase 2 billing shape: the reverse-charge and exempt totals
(paymentus `buyer-business-billing`, R25) and metered overage.

### Task 15: End-to-end journey and LIVE smoke test

**Id:** task-15
**Verifies:** sneat-work-plans#ac:first-team-free, sneat-work-plans#ac:upgrade-resumes-acceptance
**Depends-On:** 8, 12, 13
**Status:** planning

- Run the whole-journey browser test described under Approach.
- Then run a LIVE smoke test with one real Pro purchase and its refund.

### Task 16: Phase 2: Business

**Id:** task-16
**Verifies:** sneat-work-plans#ac:phantom-audit-row-not-billed, sneat-work-plans#ac:business-two-units, sneat-work-plans#ac:business-covered-not-counted, sneat-work-plans#ac:mid-month-business-purchase, sneat-work-plans#ac:pro-only-activity-billed, sneat-work-plans#ac:home-page-covered-one-read
**Depends-On:** 14, 15
**Status:** planning

Once paymentus `metered-billing` and `buyer-business-billing` are Stable, and
the phase 2 known issues (feature § Business: known issues) are resolved and
approved with the phase 2 storage fields, build:

- `CoverageSync`, reading the company's E for `swork_business`;
- the gate's billing-scope step and usage reports, with every month and
  window in UTC (R48): R-D `reported.month`, invoicing month M in M+1, and
  Paymentus metering periods;
- the company checkout;
- the Business pricing on the page;
- a decision and fix for a space deleted before its month's report
  ([sneat-co/backstage#912](https://github.com/sneat-co/backstage/issues/912));
- the audit delivery-incident runbook, rehearsed on staging
  ([sneat-co/backstage#910](https://github.com/sneat-co/backstage/issues/910)).

### Task 17: Paymentus prerequisite: automatic-tax-on landed and tagged

**Id:** task-17
**Verifies:** sneat-work-plans#ac:pro-checkout-prices
**Depends-On:** —
**Status:** planning

Owned by the Sneat App checkout lane, and shipped: paymentus
`backend/v0.111.0` (f256dfb8, "Automatic tax on everywhere; VAT-inclusive
prices") collects the billing address in `SaveCard` and turns automatic tax
on. Done when the Sneat Work host's paymentus dependency is at
`backend/v0.111.0` or later. The €11 and €99 first-invoice assertions (feature
AC pro-checkout-prices) run in task 9, once the catalogue rows (task 10) and
the checkout wiring exist. This task verifies only that AC's tax prerequisite
(automatic tax on, so the advertised price includes VAT).

### Task 18: Paymentus prerequisite: scheduled price change

**Id:** task-18
**Verifies:** sneat-work-plans#ac:period-change-at-renewal
**Depends-On:** 17
**Status:** planning

Implement `card-subscription-changes` REQ scheduled-price-change: a period
switch at renewal, in both directions. `ChangePrice` refuses interval changes
today.

### Task 19: Paymentus prerequisite: G7 Uncancel

**Id:** task-19
**Verifies:** sneat-work-plans#ac:undo-cancel
**Depends-On:** —
**Status:** planning

Add a G7 command that clears cancel-at-period-end, ordered against `Cancel` by
the sequence metadata.

### Task 20: Paymentus prerequisite: reversal outcomes

**Id:** task-20
**Verifies:** sneat-work-plans#ac:refund-binds-to-period, sneat-work-plans#ac:partial-refunds-reach-full
**Depends-On:** 21
**Status:** planning

Build paymentus `space-products` REQ reversal-outcomes:

- a settled-only reversal sum per payment, with a lost-dispute amount in
  `DisputeFacts` (today `moneymodule/dispute.go` `Withdrawn` and `target.go`
  `countsOut` count open disputes and pending refunds);
- the payment resolved to its invoice and subscription;
- a cancel task bound to the subscription and the reversed invoice, which
  re-reads the subscription when it runs and does nothing unless that invoice
  is still the latest;
- a single-mode product's `moneymodule` wiring (`StripeClients`,
  `DisputeLister`, the cancel task) holds only its mode's client and drops
  other-mode payments, refunds and disputes (paymentus REQ mode).

Tests: Stripe TEST, including a renewal between the task's creation and its
execution.

### Task 21: Paymentus prerequisite: the generic product record

**Id:** task-21
**Verifies:** sneat-work-plans#ac:stale-fact-for-old-subscription, sneat-work-plans#ac:pro-null-until-holds, sneat-work-plans#ac:fact-replay-no-double-effect
**Depends-On:** 1
**Status:** planning

Build paymentus `space-products` (R32):

- the record `spaces/{entitlementSpaceID}/ext/paymentus/products/{productID}`,
  written once per fact, idempotent, with no mode field;
- subscription generations delivered by G7 and a per-subscription observation
  guard (today `stripesubs/facts.go` `loadFact` compares the product record);
- the start and the support allocation reading the entitlement space's
  record in their transaction (+1 read), so a start and a space deletion
  serialize (tests: both commit orders); the support allocation writes a
  payer-less `pending` that blocks deletion until its first fact, or until
  the support task clears it on Stripe's confirmed create failure; the
  command binds the customer ID, account, mode, G7 scope, space, product
  and ref in one support task's payload, enqueued in the allocation's
  transaction, and every create attempt is that task's, using only its
  payload, after a `FindSubscription` lookup (tests, one Stripe fake
  counting creates: a deletion at each of the task's pauses; a crash
  before the first create, retried, creates under the bound customer only;
  after the idempotency window, with the first create's response lost and
  its fact delayed, the retry binds the existing subscription, with a G7
  scope that differs from the entitlement space ID, and Stripe sees
  exactly one create; the host's scope or the payer's customer resolution
  changed between attempts: no second create, the scope change alerts and
  stops; two products with the same ref act only on their own record; a
  task whose ref tuple matches an open customer checkout's `pending` (with
  a payer) creates nothing; a
  retry after a confirmed failure, its cleanup and the space's deletion
  stops without creating; a retry after the first `incomplete` fact sees
  `plan.ref` and creates nothing, and a fresh allocation is refused while
  the plan is `incomplete` or holds); fact application reads the
  entitlement space and skips a deleted one (test: a delayed fact, ended
  and holding, after a successful deletion);
- the start, with its cases in the spec's order (a `pending` before an
  `incomplete` plan): one checkout at a time, reuse of an open card page
  re-read from Stripe by `sessionID` (`open` returned, `complete` answers
  `processing`, `expired` applies the expiry and allows a new start;
  paymentus AC open-page-reread-from-stripe), cancel and
  restart from `incomplete`: a subscription Stripe shows `canceled` or
  `incomplete_expired` allows a fresh checkout at once (test: the buyer gets
  the next `ref` before the delayed webhook); one Stripe shows `incomplete`
  is cancelled only after its first invoice is confirmed void, by
  `VoidInvoice` with `VoidKey(product, invoice)` (the Stripe call and key of
  `stripesubs/void.go`, whose single-invoice path can skip an unfunded
  invoice), with any wallet give-back left to the existing `invoice.voided`
  handling (`OutcomeVoidedReturned`), never a separate refund (test: an
  unfunded open first invoice; an `incomplete` plan's invoice is never
  funded, because G7 funds only `subscription_cycle` drafts and a failed
  cycle invoice makes the subscription `past_due`, which holds); one Stripe
  shows holding, or whose void fails, is never cancelled and the start
  answers `processing`; the final transaction re-applies the ordered cases
  (tests: payment between the read and the void; a restart that stopped
  after the void resumes; two tabs restarting at once get one `ref`), `pending` kept through Ready (its `sessionID`
  cleared) and cleared on Refused, the first fact for its ref, or expiry, and
  one billable subscription per entitlement space and product;
- `EntitlementSpace` carried on `SaveCardRequest` and the setup session's
  metadata, for products whose entitlement space differs from the buyer's
  space (Sneat App);
- the G7 `ref` as `{key}_{n}`, `key` = 16 base62 characters of
  `sha256(entitlementSpaceID)`, so two buyers' first checkouts never share a
  Stripe idempotency key and a maximum-length space ID fits G7's limit
  (tests: two buyers check out and retry concurrently; a 128-character space
  ID through creation, lookup and retry); the generation is `n`, allocated by every
  checkout and by the support command, and a fact without a `ref` is
  refused and alerted;
- after `Ready`, the start answers `processing`, and expiry applies only
  before `Ready` and only on Stripe's confirmation for that session and ref
  (its `checkout.session.expired` event, or a start's re-read showing
  `expired`) (tests: expiry and a second start before the first fact;
  a session completed before its deadline with `Ready` delayed past it);
- the 3DS path through `HostedInvoiceURL` for `actionInvoiceID`;
- a bounded `SpaceDataCleanupParticipant` for `paymentus`, required with
  `RequireSpaceDataCleanup("paymentus")` (paymentus REQ space-deletion): it
  reads the registered products' records by ID (no query), refuses the
  deletion while any record holds, has a `pending` or has an `incomplete`
  plan, and otherwise deletes them with the space, so `ext/paymentus`
  records are never orphaned;
- the entitlement-changed hook for products, called in every transaction
  that creates or changes E, the support command's allocation included
  (paymentus AC change-hook-on-every-write).

Sneat App adopts the same record in place of its R1; DataTug migrates later.
Tests: the feature's ACs, in the emulator and Stripe TEST. This task also
verifies paymentus `space-products` AC space-deletion-guarded, among that
feature's ACs (a plan's `Verifies` field can name only this repository's
source feature, so the cross-repository link is stated here).

### Task 22: Core prerequisite: brief-fanout-batched

**Id:** task-22
**Verifies:** sneat-work-plans#ac:archive-join-restore
**Depends-On:** 1, 2
**Status:** planning

Core REQ brief-status-sync and REQ status-hook (R36). Specified here,
reviewed as code:

- any change to a space's brief fields commits on the space with a raised
  `briefRev` and enqueues the first task before its commit; archive and
  restore commit only the space and the parent's counters, after reading
  everything first;
- a task chain per space and revision updates member briefs and runs the
  policy's status hook, in batches bounded by 450 writes and about 4 MiB,
  halving on a size or deadline failure;
- each batch reads every member first, then calls `StatusChanged` for each
  member through one shared transaction view, and merges updates to the same
  document into one write (core AC archive-batch-shares-one-view); every
  revision's chain, a rename's included, calls the hook for every member,
  so a superseded chain's work is finished (core AC
  rename-supersedes-archive);
- guards: a task acts only once the space shows its revision (retrying until
  5 minutes old, never finishing early); a newer revision stops it; it acts
  only when the stored `briefFanout.afterUserID` equals the task's own
  cursor: a stored cursor ahead of the task's means its batch already
  committed, and it stops; a stored cursor behind the task's means its
  predecessor has not committed yet, and it retries until 5 minutes old,
  then stops. Continuations are unnamed tasks (no name deduplication), so
  every attempt of a batch enqueues its own: a predecessor that aborts and
  commits on a later retry enqueues a fresh continuation from the cursor it
  committed, and the queue retries batches without limit, with the
  oldest-task-age alert (tests: a continuation delivered before its
  predecessor commits; one whose predecessor aborted, which is redelivered
  and resumes the chain; a predecessor that recovers after the early
  continuation stopped at 5 minutes, whose fresh continuation finishes the
  chain and clears `briefFanout`); the
  brief-change commit sets `briefFanout` with an empty cursor and
  `affectsRank` (true for archive and restore, false for a rename, R51; a
  rename that supersedes an unfinished chain whose `affectsRank` is true
  keeps it true, since its chain finishes that chain's convergence; tests:
  a rename of a converged 12-member team never yields `work_converging`; a
  rename during a restore keeps the guard), so a cleared
  `briefFanout` at the task's own revision means the chain finished, and
  the task writes nothing (test: the final batch redelivered writes
  nothing);
- this fixes `UpdateSpaceTitle` above 500 members.

Tests (emulator): 1,200 members; a batch interrupted after its commit and
redelivered; a superseding revision mid-chain; a follower run before the
transition's commit is visible.

### Task 23: The BigQuery audit of billable actions

**Id:** task-23
**Verifies:** sneat-work-plans#ac:audit-row-before-commit, sneat-work-plans#ac:monthly-totals, sneat-work-plans#ac:audit-failover, sneat-work-plans#ac:utc-month-boundary, sneat-work-plans#ac:phantom-audit-row-not-billed
**Depends-On:** 1, 6
**Status:** planning

Feature REQ monthly-activity, R43 to R45, R48, R49:

- the `AuditSink` interface in `sneat-work/backend`, written from the gate's
  `ApplyWrite` before the commit (R45): Pub/Sub first, bounded at 1 second;
  on an error or timeout, the same row by BigQuery `tabledata.insertAll`,
  bounded at 1.5 seconds, successful only with an empty per-row
  `insertErrors`, and `insertId` = `action_id` plus the row's UTC month. When both fail:
  if the current UTC month is already in the R-D `activeMonths` read in
  that attempt, log at ERROR (`action_id`, `space_id`, `user_id`,
  `operation`), increment `work_audit_write_failed` and commit (R49);
  otherwise fail with 503 `audit_unavailable`. One row builder for both
  paths; failovers counted by `work_audit_failover`;
- one clock reading per attempt, in UTC, truncated to microseconds (test: an
  instant of 23:59:59.9999996 on 31 December is December in both
  `occurred_at` and `activeMonths`), feeding `occurred_at` and the
  `activeMonths` month (R48);
- the billing report query: a half-open UTC range on `occurred_at` over the
  base table (pruned), repeats removed after the filter, each candidate
  space-month confirmed against R-D `activeMonths` (1 read per candidate
  space, read in chunked `GetMulti` calls of up to 500); the report runs on or after the 2nd of M+1, only when the
  subscription is drained to the cutoff (end of M plus 5 minutes: no
  undelivered message, or the oldest published after it) and no delivery
  incident holds M (feature REQ monthly-activity: incidents from dead-letter
  alerts, each holding the UTC months of its rows until each row is
  confirmed by `action_id` and month, and from a primary backlog older than
  1 day, holding the months from that of its oldest message's publish time
  `t0` minus 5 minutes until it drains, closing only if drained before `t0` plus 7 days), and the
  replay subscription has no unacknowledged message, leased ones included,
  else `incomplete`; a month in
  `activeMonths` is confirmed however old; an absent month is a phantom
  unless `activeMonths` is full and the month predates its oldest entry, or
  R-D is gone: then `unverifiable`; a replayed dead-letter row reruns the
  month;
- the Pub/Sub and BigQuery adapters in sneat-go, wired like
  `pkg/modules/aicloud/telemetry.go` with the REST `google.golang.org/api`
  services (wire only);
- `bigquery.sql` for dataset `sneat_work`, table `billable_actions` (no
  month column; partitioned by day on `occurred_at` with 730-day partition
  expiry, R50; clustered by `space_id, user_id`) and view
  `billable_actions_dedup` (one row per `action_id`, computed `month` =
  `DATE_TRUNC(DATE(occurred_at), MONTH)`), applied in the EU region per
  project, with the topic, the BigQuery subscription with
  `--use-table-schema`, a dead-letter topic (message retention 31 days)
  with an alert and a replay subscription on it, provisioned before
  forwarding is enabled; the operator pulls, records the row's `action_id`
  and UTC month in the incident, republishes it to the main topic, and
  acknowledges it once Pub/Sub accepts the republish; the incident stays
  open until BigQuery confirms the row by `action_id` and month (rehearsed
  on staging with an early-month row; test: December closes while a
  replayed January row's confirmation is still pending); and
  narrow IAM
  (publish on the topic; BigQuery Data Editor on the table only), as
  `aicloud/telemetry/README.md` does;
- alerts on `work_audit_write_failed` and on routine `work_audit_failover`;
- the BigQuery client built at host startup on the process's token source
  and transport, so the first failover does not spend its 1.5 seconds on
  setup.

Tests, with fakes for both sinks and an injected clock:

- a rerun transaction function, a client retry and a phantom row;
- publish OK; publish fails and the direct write succeeds; publish times
  out but delivers, plus the direct write (two rows, one after dedup);
- both fail in a month not yet in `activeMonths`: 503, nothing commits;
- both fail in a month already in `activeMonths`: commit, ERROR log,
  `work_audit_write_failed`;
- the race: two first-of-month actions, A's row accepted and B's two writes
  failing; B answers 503 and commits nothing, and B's retry commits with
  the ERROR log once A has added the month;
- both writers produce identical rows (one schema);
- an insertAll answer of HTTP 200 with a per-row error is a failure (R49
  then decides); one action's December and January rows both land, with
  different `insertId`s;
- a committed December action retried in January is a replay: no January
  row, `activeMonths` unchanged;
- the report: a month any of whose UTC days is past the table's 730-day
  partition expiry (the same setting the table uses, with a leap-year
  boundary fixture) is flagged `not_retained`, never final, while R-D still lists it; a pending
  December message blocks December while a January-only backlog does not; with that message the space's first
  December action, Pub/Sub's acceptance lets `activeMonths` gain December
  while BigQuery is still empty, the report stays incomplete, and the
  delivery then puts the space in December's report; a row sampled at 23:59:59 on 31 December
  and published on 1 January blocks December while pending; an empty
  subscription counts as drained; a December row dead-lettered in January
  blocks December; a dead-letter message from December
  blocks it; a phantom candidate excluded; a space active once, 13 months
  ago, still confirmed; a space with 13 active months whose oldest is
  `unverifiable`; a deleted space `unverifiable`; a late replayed row
  reopening a final month;
- a no-op update (the stored value) retried in a new month: `Replayed`, no
  month, no row;
- delivery incidents, on one two-month fixture whose two attempts share an
  `action_id`: a January dead letter with only the December row present
  keeps January open; a known January incident leaves a drained December
  final; a primary backlog past 1 day with forwarding broken opens an
  incident, which closes once the backlog drains before `t0` plus 7 days
  and stays open when a message expires between two backlog readings
  (fixture: `occurred_at` 2026-12-31T23:59Z, oldest publish time
  2027-01-01T00:02Z; December stays `incomplete` when the backlog survives
  past seven days from that publish time); a
  drained primary with one December dead letter whose alert is delayed, or
  that an operator holds on a lease, keeps December `incomplete`; and with
  one December and one January dead letter, December stays open until its
  own row is confirmed, while the January row, replayed and acknowledged,
  no longer holds December; a refused request in an archived space reads nothing beyond the
  space;
- a BigQuery dry run of the report query records the bytes scanned, so a
  query that stops pruning fails the test;
- the month boundary, with `TZ=America/Los_Angeles`: an action at
  2026-12-31T23:59:59Z is December in `occurred_at`, the view's `month`,
  the December report and `activeMonths`; one at 2027-01-01T00:00:00Z is
  January on all four;
- the billing report on staging against the deployed table and view;
- 100% statement coverage of the sink package.

### Task 24: contactus contact details under propagation

**Id:** task-24
**Verifies:** sneat-work-plans#ac:propagated-member-names-only
**Depends-On:** 3
**Status:** planning

Core REQ inherited-rights-allowlist, former core OQ-8 ((Recommended) default,
founder pre-approval, 2026-12-11). In a tree with `inheritUpward`:

- every member sees the space's member names and roles;
- phone, email and other contact details only where the reader is a manager
  or the space is one of the reader's own teams (lowest memberships);
- Firestore rules deny a non-manager's direct reads of the contactus record
  and contact documents there; contactus serves the member list through its
  backend; trees without `inheritUpward` are unchanged;
- the Sneat app's members page reads that endpoint in such trees.

Tests (emulator): core AC propagated-member-sees-names-only, the rules
(direct reads denied, managers allowed, other trees unchanged) and the
endpoint's filtering.

## Open Questions

Phase 1 is blocked by:

- feature OQ-1 (the marker);
- core OQ-5 (archive_contact removes membership).

The other feature OQs have recommendations that tasks follow unless the founder
rules otherwise. Feature OQ-27 (whether a solo sub-team shadows its parent)
changes task 6's recount rule and the AC `solo-child-keeps-parent`.

---
*This document follows the https://specscore.md/plan-specification*
