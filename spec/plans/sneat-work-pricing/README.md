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
- sneat-co/contactus (two grant paths, removal, archive_contact);
- sneat-co/sneat-go-core (the `work` extension registration);
- sneat-co/sneat-firebase (rules allowlist, indexes, TTL, exemptions);
- the Sneat Work backend (its home is feature OQ-9);
- github.com/sneat-co/meetingus and sneat-co/listus (write classification);
- sneat-co/sneat-go (wiring only);
- sneat-co/paymentus (catalogue, G7 prerequisites; phase 2 metering and
  business billing);
- sneat-co/sneat-work and sneat-co/sneat-astro (app, pricing page and price
  contract).

Umbrella: [sneat-co/backstage#898](https://github.com/sneat-co/backstage/issues/898).

## Approach

### End-to-end journey and observable results

Journeys 1 and 2 of the feature, walked in a browser in Stripe TEST with no
reload between steps:

1. **Join.** Ana is a member of Backend and an inherited member of its
   parents; nothing is asked.
2. **First standup.** Saved; the home page shows Free with one team, Backend.
3. **Invited to Frontend.** The invitation arrives, never blocked.
4. **Accept.** Refused, with the sheet; the invitation stays open.
5. **Pro yearly.** €99.00, VAT included.
6. **Back in Frontend.** Already a member, without accepting again.

Task 15 owns this end-to-end test.

### Prerequisites and ordering

1. **Founder approval of storage (task 1)** gates every phase 1 write path, in
   core and in Sneat Work. It covers core's fields, R-A to R-G (including the
   audit R-G), the indexes, exemptions and TTL, and the `work` extension. The
   phase 2 fields (R-H, R-D `coverage` and `reported`, R-C `coveredSpaceIDs`)
   are approved with task 16.
2. **Founder answers to the blocking open questions:** feature OQ-1 (the
   marker) and OQ-9 (the backend's home) block tasks 4 to 9.
3. **Core, contactus, sneat-go-core and sneat-firebase** (tasks 2 to 5) come
   before the Sneat Work backend (task 6).
4. **The cutover (task 8)** is one maintenance window with one global pass
   over the roughly 30 Work spaces. It waits for Pro checkout (task 9) and the
   upgrade sheet (task 12), so that every refusal after it offers a way
   forward.
5. **Paymentus prerequisites** (tasks 17 to 21) come before the Pro product
   (task 9):
   - `automatic-tax-on` landed and tagged;
   - scheduled-price-change built;
   - G7 Uncancel;
   - reversal outcomes: a settled full reversal of the current payment cancels
     the subscription;
   - one billable subscription per person and product, subscription
     generations, and a per-subscription observation guard.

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
  counters, `inheritedSpaceIDs`, `statusTransition`) and the core backfill;
- the feature's phase 1 records R-A to R-G, including the audit R-G, its
  24-month TTL and its stored `result`;
- the indexes, single-field exemptions and collection-group names;
- the `work` extension registration.

Record the approval verbatim in both features. No write path is built before
it.

### Task 2: Core space hierarchy and admission

**Id:** task-2
**Verifies:** sneat-work-plans#ac:sub-team-replaces-parent
**Depends-On:** 1
**Status:** planning

Implement sneat-core-modules `space-hierarchy-and-admission`:

- unlimited nesting and one-transaction registration;
- child counters, and DeleteSpace without its in-transaction query;
- opt-in upward membership and the inherited-rights allowlist;
- the admission port (prepare before apply), failing closed for marked spaces,
  plus the removal and status hooks, `SwitchTeam`, last-member delete and
  archive routes, and the user-record ceiling;
- `ClaimPersonalInvite` reading before writing;
- the write-gate port (`WriteClassifier` and the two-phase `WriteGate`) in
  every `dal4spaceus` runner, plus `RunGuardedWrite`, the guard against
  module writes in their own transactions, the startup check that the gate is
  registered, and `write_gate_unavailable`;
- status transitions that read everything before any write, with batches
  bounded by 450 writes and 4 MiB (halving on failure), a monotonic
  `statusRev`, follower batches that wait for the committed transition, and
  restore refused under an archived parent;
- bounded cleanup participants: a tombstone in the delete transaction and a
  delayed unnamed task for content;
- `SwitchTeam` preparing removal and grant against one in-memory view;
- brief sync, and the Club squads backfill (no `inheritUpward`).

### Task 3: contactus grant paths and removals

**Id:** task-3
**Verifies:** sneat-work-plans#ac:setup-space-solo-again
**Depends-On:** 2
**Status:** planning

- Move `EnsureSpaceMember` and `ProvisionPrivateRoleSpace` onto the port.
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

### Task 5: Rules, indexes and TTL in sneat-firebase

**Id:** task-5
**Verifies:** sneat-work-plans#ac:home-page-one-read
**Depends-On:** 1, 2
**Status:** planning

- The `isInheritedMember` allowlist, never on contactus, invitus, paymentus or
  work.
- The `parentSpaceID` and `ancestorSpaceIDs` indexes.
- The R-W composites and the collection groups `workSpaceMonths` and
  `workMemberMonths`.
- Single-field exemptions on R-F and R-G, and the TTL on R-G `expireAt`.

### Task 6: Sneat Work backend: policy, gate, audit and limits

**Id:** task-6
**Verifies:** sneat-work-plans#ac:first-team-free, sneat-work-plans#ac:second-team-needs-pro, sneat-work-plans#ac:setup-spaces-free, sneat-work-plans#ac:setup-space-gets-members, sneat-work-plans#ac:setup-space-solo-again, sneat-work-plans#ac:setup-ancestor-not-counted, sneat-work-plans#ac:solo-child-keeps-parent, sneat-work-plans#ac:parent-counts-again-on-leave, sneat-work-plans#ac:promote-free-race, sneat-work-plans#ac:restore-races-acceptance, sneat-work-plans#ac:archived-space-refuses, sneat-work-plans#ac:new-space-created-with-state, sneat-work-plans#ac:lazy-upgrade-promotes-next, sneat-work-plans#ac:first-nine-tie-inline, sneat-work-plans#ac:direct-parent-counts-once, sneat-work-plans#ac:siblings-count-twice, sneat-work-plans#ac:invitation-never-blocked, sneat-work-plans#ac:active-space-only, sneat-work-plans#ac:pro-posts-in-parent, sneat-work-plans#ac:tenth-free-member-cap, sneat-work-plans#ac:pro-actor-never-capped, sneat-work-plans#ac:pro-members-not-counted, sneat-work-plans#ac:next-in-line-promoted, sneat-work-plans#ac:concurrent-acceptances, sneat-work-plans#ac:archive-join-restore, sneat-work-plans#ac:solo-team-delete, sneat-work-plans#ac:audit-and-counters-atomic, sneat-work-plans#ac:lost-response-retry, sneat-work-plans#ac:conflicting-mutation-id, sneat-work-plans#ac:monthly-totals
**Depends-On:** 2, 3, 4
**Status:** planning

In the backend whose home OQ-9 decides, build:

- the admission policy: candidate, counted and shadowed memberships, setup
  transitions, the active space, R-W, R-D, `firstFree` and `rev`,
  `PromoteFree` with `(joinedAt, uid)` order, the status hook (with in-memory
  convergence of unfinished transitions), archived-space refusals, creation
  committing R-D and R-W with the space, and the bounded `work` cleanup
  participant with its `WorkSpaceCleanup` task and tombstone recovery;
- the billable gate as a core `WriteGate`, with the classification table, the
  mutation-ID audit, replay results, the monthly counters, in-memory actor
  convergence, and the `pendingSync` freshness rule;
- the limits file.

Every AC runs on the Firestore emulator.

### Task 7: Wire the policy and gate; classify every write route

**Id:** task-7
**Verifies:** sneat-work-plans#ac:unclassified-route-refused, sneat-work-plans#ac:host-mode-mismatch-refused, sneat-work-plans#ac:reorder-refused-keeps-order, sneat-work-plans#ac:shared-list-non-member, sneat-work-plans#ac:non-work-space-not-counted, sneat-work-plans#ac:admin-actions-unbillable
**Depends-On:** 6
**Status:** planning

- Register meetingus and listus classifications, and every other module write
  route mounted on the Sneat Work host.
- Put every module write on a guarded runner:
  - meetingus `RunMeetingWorker` calls `RunGuardedWrite`. It carries every
    standup write, and today no meetingus write uses a `dal4spaceus` runner;
  - the transactions opened directly move onto a guarded runner: listus
    `listitem_reorder.go` and `item_date_task.go`; scrumus `reorder_task.go`
    and `get_scrum.go`; retrospectus `add_retro_item.go`,
    `delete_retro_item.go`, `move_retro_item.go` and `fix_counts.go`.
- Register bounded `SpaceDataCleanupParticipant`s for listus and meetingus.
  Each writes a tombstone in the delete transaction, runs no query in it, and
  leaves the content to a delayed unnamed task. Today they have none, so
  `DeleteSpace` refuses every Sneat Work space.
- The host startup checks: the policy and the gate are both registered, and
  the configured mode matches the Firebase project and the Stripe keys.
- Add the guard test that calls every classified billable route with a
  refusing gate and asserts zero writes.
- Wire the policy and gate through sneat-go (wire only).
- Add the route-classification guard test.

### Task 8: Cutover backfill of existing Work spaces

**Id:** task-8
**Verifies:** sneat-work-plans#ac:maintenance-refuses-work-writes, sneat-work-plans#ac:cutover-user-across-two-trees, sneat-work-plans#ac:cutover-leaves-club-untouched
**Depends-On:** 5, 7, 9, 12
**Status:** planning

1. List the candidates for founder review.
2. Rehearse the whole window on a production snapshot in the emulator, for
   legacy Work and non-Work spaces.
3. Deploy the policy and the gate. This needs Pro checkout (task 9) and the
   upgrade sheet (task 12).
4. Run the window (feature REQ cutover): set `work.maintenance`, run the
   global pass, verify until clean, then clear the flag.

### Task 9: Personal Pro product and lifecycle

**Id:** task-9
**Verifies:** sneat-work-plans#ac:pro-across-organisations, sneat-work-plans#ac:pro-checkout-prices, sneat-work-plans#ac:period-change-at-renewal, sneat-work-plans#ac:cancel-keeps-pro-until-period-end, sneat-work-plans#ac:undo-cancel, sneat-work-plans#ac:failed-payment-grace, sneat-work-plans#ac:refund-binds-to-period, sneat-work-plans#ac:stale-fact-for-old-subscription, sneat-work-plans#ac:fact-replay-no-double-effect, sneat-work-plans#ac:test-live-isolated, sneat-work-plans#ac:grant-races-lapse, sneat-work-plans#ac:plan-sync-idempotent, sneat-work-plans#ac:lapse-takes-join-order-place, sneat-work-plans#ac:concurrent-first-actions-after-downgrade, sneat-work-plans#ac:stalled-sync-bounded, sneat-work-plans#ac:partial-refunds-reach-full, sneat-work-plans#ac:pro-null-until-holds, sneat-work-plans#ac:partial-sync-not-complete, sneat-work-plans#ac:pending-marker-cleared-on-leave, sneat-work-plans#ac:two-checkouts-one-subscription, sneat-work-plans#ac:abandoned-checkout-keeps-pro, sneat-work-plans#ac:replacement-ordered-by-generation
**Depends-On:** 6, 10, 17, 18, 19, 20, 21
**Status:** planning

- The Pro start endpoint: one start per person (`pendingStartRef` on R-A,
  reused for 24 hours), and `already_pro` routing to the period change.
- The G7 hooks writing R-A and R-C. A non-holding subscription never
  replaces a holding one, and replacements are ordered by generation.
- The `pendingSync` markers on R-D, written in the Facts transaction.
- `WorkPlanSync`: idempotent, convergent and batched, with a keyset cursor
  (`sync.afterSpaceID`), `syncedRev` set only after the final batch,
  self-healing re-enqueue, and the queue's oldest-task alert, with a test of
  the alert's configuration.
- `pro` written only while Pro holds; `activeSpaceID` reset on a lapse.
- No refund state in Sneat Work: reversal outcomes arrive as subscription
  facts (task 20).
- Cancel and Uncancel.
- Stripe TEST runs for every lifecycle AC.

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
**Depends-On:** 7, 9
**Status:** planning

- The refusal sheet, with switch through `SwitchTeam`.
- Intent kept with its mutation ID, and resumed after checkout.
- Paused and setting-up states, and the home summary (1 read, including rules
  reads).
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
**Verifies:** sneat-work-plans#ac:business-two-units, sneat-work-plans#ac:business-covered-not-counted, sneat-work-plans#ac:mid-month-business-purchase, sneat-work-plans#ac:pro-only-activity-billed, sneat-work-plans#ac:home-page-covered-one-read
**Depends-On:** 14, 15
**Status:** planning

Once paymentus `metered-billing` and `buyer-business-billing` are Stable, and
the phase 2 known issues (feature § Business: known issues) are resolved and
approved with the phase 2 storage fields, build:

- R-H;
- `CoverageSync`;
- the gate's billing-scope step and usage reports;
- the company checkout;
- the Business pricing on the page.

### Task 17: Paymentus prerequisite: automatic-tax-on landed and tagged

**Id:** task-17
**Verifies:** sneat-work-plans#ac:pro-checkout-prices
**Depends-On:** —
**Status:** planning

This is owned by the Sneat App checkout lane. Today `SaveCard` collects no
billing address, so `start.go` refuses new buyers with `tax_unsupported` until
it lands.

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
**Verifies:** sneat-work-plans#ac:refund-binds-to-period
**Depends-On:** —
**Status:** planning

- **A settled-only sum per payment.** Succeeded refunds, plus lost
  disputes, plus out-of-band refunds. `moneymodule` today counts open-dispute
  withdrawals and pending refunds as money out (`dispute.go` `Withdrawn`,
  `target.go` `countsOut`). Add a lost-dispute amount to `DisputeFacts`, and
  keep the existing sum for its current uses.
- **Resolve the payment** to its invoice and subscription (PaymentIntent →
  invoice payments → subscription).
- **Cancel at once**, through an idempotent G7 task, only when the reversed
  invoice is the subscription's latest invoice and the settled sum reaches
  the captured amount. Anything less changes nothing. The product sees an
  `ended` fact.
- The product stores no refund or dispute state.

### Task 21: Paymentus prerequisite: one subscription per person, ordered generations

**Id:** task-21
**Verifies:** sneat-work-plans#ac:two-checkouts-one-subscription, sneat-work-plans#ac:replacement-ordered-by-generation
**Depends-On:** —
**Status:** planning

- **One billable subscription.** G7 refuses a second start for the same
  person and product while one is pending or billable. Today it deduplicates
  only per `Start.Ref` (`stripesubs/start.go` `FindSubscription`).
- **Generation.** G7 delivers each subscription's generation (its creation
  order for that person and product) on every fact. Today the snapshot has no
  creation time (`stripeplumbing/g7_subscriptions.go` `Subscription`).
- **Per-subscription observation guard.** The stale-snapshot guard compares a
  snapshot only with its own subscription's last observation. Today it
  compares with the product record's (`stripesubs/facts.go` `loadFact`).

## Open Questions

Phase 1 is blocked by:

- the founder's storage approval (task 1);
- feature OQ-1 (the marker);
- feature OQ-9 (the backend's home);
- core OQ-5 (archive_contact removes membership).

The other feature OQs have recommendations that tasks follow unless the founder
rules otherwise. Feature OQ-27 (whether a solo sub-team shadows its parent)
changes task 6's recount rule and the AC `solo-child-keeps-parent`.

---
*This document follows the https://specscore.md/plan-specification*
