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

- sneat-co/sneat-core-modules (hierarchy prerequisites);
- the Sneat Work backend (home is OQ-9 in the feature);
- github.com/sneat-co/meetingus and sneat-co/listus (the gate at billable
  writes);
- sneat-co/sneat-go (wiring only);
- sneat-co/paymentus (catalogue rows; phase 2 metering and business billing);
- sneat-co/sneat-work (app and pricing page).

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

Task 9 owns this end-to-end test.

### Ordering

The order follows the dependencies:

1. The core hierarchy work comes first, because the gate and Business coverage
   read ancestors.
2. The storage approval gates every write path.
3. The gate is built once, then wired into each action module.
4. Paymentus catalogue rows wait for the peer's `automatic-tax-on` branch to
   land, because it makes every row VAT-inclusive.
5. Phase 2 starts only when paymentus `metered-billing` and
   `buyer-business-billing` are Stable (ruling R11).

## Tasks

### Task 1: Space hierarchy prerequisites in sneat-core-modules

**Id:** task-1
**Verifies:** sneat-work-plans#ac:propagation-never-counts
**Depends-On:** —
**Status:** planning

Implement sneat-core-modules `space-hierarchy-and-admission`:

- multi-level nesting and the replay re-link fix;
- the child marker, and DeleteSpace without its in-transaction query;
- upward membership propagation;
- brief status sync;
- the admission port, with every grant path moved onto it. Two of those paths
  are in sneat-co/contactus.

### Task 2: Founder approval of the storage layout and the work extension

**Id:** task-2
**Verifies:** sneat-work-plans#ac:home-page-one-read
**Depends-On:** —
**Status:** planning

Show the feature's storage layout (R-A to R-F) and the `work` extension
registration to the founder. Record the approval verbatim in the feature. No
write path is built before it.

### Task 3: Sneat Work backend: admission policy, gate, audit, counters and limits

**Id:** task-3
**Verifies:** sneat-work-plans#ac:first-team-free, sneat-work-plans#ac:second-team-needs-pro, sneat-work-plans#ac:second-team-created-needs-pro, sneat-work-plans#ac:company-and-team-free, sneat-work-plans#ac:siblings-count-twice, sneat-work-plans#ac:non-work-space-not-counted, sneat-work-plans#ac:tenth-free-member-cap, sneat-work-plans#ac:pro-members-not-counted, sneat-work-plans#ac:large-company-retro-refused, sneat-work-plans#ac:quiet-large-space-is-fine, sneat-work-plans#ac:concurrent-acceptances, sneat-work-plans#ac:counts-follow-grants, sneat-work-plans#ac:audit-and-counters-atomic, sneat-work-plans#ac:replayed-action-counted-once, sneat-work-plans#ac:monthly-counters-report
**Depends-On:** 1, 2
**Status:** planning

Build, as ports:

- the admission policy: counted memberships, the Free limit, and member counts
  for grants and removals;
- the billable gate: the work-space rule, the Free-member cap, suspension, and
  the audit and monthly counters;
- the limits file.

Each piece has 100% coverage tests, including concurrency tests against the
Firestore emulator.

### Task 4: Wire the policy and the gate

**Id:** task-4
**Verifies:** sneat-work-plans#ac:admin-actions-unbillable, sneat-work-plans#ac:invitation-never-blocked
**Depends-On:** 3
**Status:** planning

Wire both through sneat-go (wire only):

- the admission policy into the core admission port;
- the gate into the meetingus scrumus and retrospectus billable endpoints and
  the listus endpoints, inside their transactions.

Invitation creation and admin paths get no plan check.

### Task 5: Personal Pro product on Paymentus G7

**Id:** task-5
**Verifies:** sneat-work-plans#ac:pro-across-organisations, sneat-work-plans#ac:pro-checkout-prices, sneat-work-plans#ac:period-change-at-renewal, sneat-work-plans#ac:cancel-keeps-pro-until-period-end, sneat-work-plans#ac:failed-payment-grace, sneat-work-plans#ac:full-refund-ends-pro, sneat-work-plans#ac:fact-replay-no-double-effect
**Depends-On:** 2, 6
**Status:** planning

Build the Sneat Work Pro product on stripesubs, following the DataTug Pro
precedent:

- Start, Terms, Facts and refund hooks;
- Start.Space set to the Personal Space;
- R-A and R-B, with the `workPlan.pro` mirror.

### Task 6: Paymentus catalogue rows for EUR Pro, VAT included

**Id:** task-6
**Verifies:** sneat-work-plans#ac:prices-from-canonical-source
**Depends-On:** —
**Status:** planning

Make the catalogue changes:

- add `swork_pro_monthly_eur_v2` (1100) and `swork_pro_yearly_eur_v2` (9900);
- retire `swork_pro_monthly_v1` and the manual lifetime price;
- separate Sneat Work from `workSuitePlans()`.

This lands after the peer's `automatic-tax-on`.

### Task 7: App upgrade experience and downgrade

**Id:** task-7
**Verifies:** sneat-work-plans#ac:upgrade-resumes-acceptance, sneat-work-plans#ac:abandoned-upgrade-keeps-invitation, sneat-work-plans#ac:sheet-not-repeated, sneat-work-plans#ac:switch-team, sneat-work-plans#ac:downgrade-suspends-without-removal
**Depends-On:** 4, 5
**Status:** planning

Build in the app:

- the refusal sheet, with the switch-team option;
- the refused operation kept, and resumed after checkout;
- the inline notice after "Not now";
- the past-due banner;
- the suspended-team notice;
- the home-page plan line.

### Task 8: Pricing page and old ladder removal

**Id:** task-8
**Verifies:** sneat-work-plans#ac:pricing-page-content
**Depends-On:** 6
**Status:** planning

Build sneat.work `/en/pricing/` from the canonical sources. Remove the old
ladder from `landings/src/data/pricing.ts`, from its `@sneat/astro` original,
and from the team page.

### Task 9: Journey end-to-end in Stripe TEST

**Id:** task-9
**Verifies:** sneat-work-plans#ac:upgrade-resumes-acceptance
**Depends-On:** 7, 8
**Status:** planning

Run the whole-journey browser test described under Approach, then a LIVE smoke
test with one real Pro purchase and its refund.

### Task 10: Phase 2: Business

**Id:** task-10
**Verifies:** sneat-work-plans#ac:business-two-units, sneat-work-plans#ac:business-covered-not-counted
**Depends-On:** 9
**Status:** planning

Build Business once paymentus `metered-billing` and `buyer-business-billing`
are Stable:

- R-H;
- the coverage step in the gate;
- usage reports;
- the company checkout;
- the Business pricing on the page.

## Open Questions

The product questions are listed in the feature (OQ-1 to OQ-22). OQ-1, OQ-4 and OQ-9
block tasks 3 to 5.

---
*This document follows the https://specscore.md/plan-specification*
