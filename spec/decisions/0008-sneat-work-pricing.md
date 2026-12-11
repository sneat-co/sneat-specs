---
format: https://specscore.md/decision-specification
status: Draft
---

# Decision: Sneat Work pricing: Free, personal Pro and per-active-team Business

**Status:** Draft
**Date:** 2026-12-11
**Owner:** alex
**Tags:** pricing,sneat-work,billing,vat,paymentus
**Source Idea:** —
**Supersedes:** —
**Superseded By:** —

## Context

Sneat Work (sneat.work) needs a pricing model before it charges anyone.
Two things existed before this decision:

- **The founder's brief (2026-12-11).** It asks for Free and Pro plans that
  monetise cross-team collaboration rather than headcount. Its commercial
  proposition is **"No per-seat tax on teamwork."**
- **A live ladder.** It is the "Launch pricing" section on
  `sneat.work/en/team/#pricing`, from `landings/src/data/pricing.ts`, which
  cites a "SETTLED ladder v2" in backstage `strategy/pricing.md`:
  - Free $0 (1 team, up to 5 members);
  - Pro $9/month;
  - Team $29/month flat (10 members);
  - Team Lifetime $299, then $499;
  - Company $9/seat/month (up to 100 users).

  The Paymentus catalogue backs it with `swork_pro_monthly_v1`: 900, with the
  same numeral in USD, EUR and GBP. There is no VAT wording.

The brief's model counted *direct leaf-team memberships*. In one session on
2026-12-11 the founder refined it through a series of rulings, recorded
verbatim below. The end state prices **billable teamwork actions**, not
membership, seats or hierarchy position.

The specification that implements this decision is the
[`sneat-work-plans`](../features/sneat-work-plans/README.md) feature.
Umbrella issue: [sneat-co/backstage#898](https://github.com/sneat-co/backstage/issues/898).

## Decision

### The unit priced is a billable action

A **billable action** is teamwork done in a **work space** (defined in
`sneat-work-plans` REQ work-space):

- a standup update;
- retro participation;
- a list or task edit.

These are **unbillable**:

- joining and leaving a space;
- admin actions (accepting, inviting, renaming, archiving, settings);
- reading.

Joining any number of spaces, at any level, is free and never limited.

### Plans

| | Free | Personal Pro | Business (phase 2) |
|---|---|---|---|
| Who pays | nobody | the person | the company |
| Price (VAT included) | €0 | €11/month or €99/year | €33 per active space per month, or €330 per space per year |
| Billable actions | in 1 work space per calendar month | in any number of work spaces, in any number of organisations | unlimited for everyone in covered spaces |
| Counts toward a space's 9-Free-member cap | yes | no | the cap does not apply in covered spaces |

- **Free window.** The first work space in which a Free user does a billable
  action in a calendar month is their free space for that month. A billable
  action in a second work space that month asks for Pro.
- **Free-member cap.** A space where billable actions happen may have at most
  9 Free members. Joining stays unlimited: the cap is checked at the billable
  action, never at join. A company space with 300 members is fine while nobody
  does a billable action in it.
- **Business unit.** The unit is any work space, at any level (company,
  department or team), where a billable action happened in the calendar month.
  Standups in Backend and retros at Acme level in the same month bill as 2
  units. The yearly price buys space places in advance at 10 months' price;
  active spaces beyond the prepaid places are billed monthly.
- **Audit.** Every billable action is audited, with counters per space and per
  user per month (see `sneat-work-plans` REQ billable-action-audit).
- **Launch order.** Free and Personal Pro launch first. Business follows once
  Paymentus has metered billing
  ([`metered-billing`](https://github.com/sneat-co/paymentus/tree/main/spec/features/metered-billing))
  and buyer VAT numbers on invoices
  ([`buyer-business-billing`](https://github.com/sneat-co/paymentus/tree/main/spec/features/buyer-business-billing)).
- **Currency and VAT.** EUR only for now. Every advertised price includes VAT
  (backstage rule `advertised-prices-include-vat`).
- **Old ladder.** Retired in full: Team, Team Lifetime and Company per-seat
  are gone, and so are the USD and GBP numerals.
- **Hierarchy.** Multi-level nesting (company › department › team) is a
  prerequisite. Access flows upwards only: a direct member of a team gets
  inherited read access to its ancestor spaces, and membership of a parent never
  opens its child teams. Specified in sneat-core-modules
  [`space-hierarchy`](https://github.com/sneat-co/sneat-core-modules/tree/main/spec/features/space-hierarchy).

### Founder rulings, verbatim (2026-12-11)

Only the quoted words are the founder's; the text around them is an agent's
summary of what the quote answered. Typos are kept. Later rulings win where they
differ, and the superseded ones are marked.

1. Asked whether a Free user who creates a second team uses up the free slot:
   "Yes, creating a second work team requires a Pro account".
   **Superseded by 15 and 16:** creating or joining a space is unbillable.
2. "Let's simplify - membership in any 2nd work space requires Pro account
   regardless of level". **Superseded by 15 and 16:** membership is not
   collaboration. Kept: "regardless of level", so a company space counts like a
   team.
3. On the old ladder: "I think Retire all, EUR only. We can add USD&GBP later,
   right?"
4. On lifting the one-level nesting cap before pricing launches: "Yes,
   prerequisite".
5. On the direction of inherited access: "I think 'A. Upwards only'". Option A,
   as put to him: a direct member of a team gets inherited read access to its
   parent spaces, and membership of a parent never opens its child teams.
6. "Users can pay for personal Pro account themselfs and can join any number of
   teams. Or business pay per monthly active team - and any number of user can
   be on a team." Modelled on DataTug pricing: Free, Pro €19, Business €199
   with 10 MAU plus €25 per MAU, and Enterprise; yearly = 10 months.
7. "On free I suggest we limit team size to 9". This reverses the brief's
   "unlimited team size" for Free. Refined by 8 and 18.
8. "Personal Pro does not count towards 9 limit. You can have 10 pro users and
   9 free users on team. 9 is more then enough for most team."
9. On the Business price: "Team price should be higher. I suggest 33/team".
10. On Business yearly: "€330 (10 months)".
11. On launch order (Free and Personal Pro first; Business after Paymentus has
    metered billing and buyer VAT numbers on invoices): "OK to launch order".
12. Asked whether a team is active with two active members: "at least 1 member
    did something? Why 2?"
13. "Yes, teamwork only". **Refined by 16:** teamwork is the closed list of
    billable actions.
14. "Company + single team 2 spaces is not a problem as long as user adds other
    users only to a team and they collaborate only on team level."
15. "From my perspective 'only spaces where you collaborate with others count'".
16. "There could be 100s of members on company space - simply joining space is
    not collaboration. We should have billable and non billable actions.
    Billable: standup update; Retro participation. Unbillable: Join/leave; Admin
    (accept, rename, archive, etc)".
17. "If users want standaups on team level and retros on company level it's
    billed as 2 teams".
18. Three answers to questions put to him:
    - asked whether list and task edits are billable: "Billable";
    - asked what the Free window is: "Per calendar month";
    - asked what the 9 cap counts: "All Free members".
19. Asked whether the cap applies to company and department spaces too: "Any
    space with activity".
20. "We should have audit of billable actions and counters per month".

The fleet VAT principle comes from the brief (§3), in the founder's words:
"All advertised product prices are inclusive of applicable VAT, regardless of
whether a product targets businesses or consumers." Recorded as backstage rule
`advertised-prices-include-vat`.

### What the rulings change in the brief

- **Counting.** The brief counted direct leaf-team memberships (§1, §2). Now
  billable actions are counted, at any level, per calendar month.
- **Team size.** The brief promised "Unlimited team size" and "no artificial
  team-size limits". Now a space where billable actions happen has at most 9
  Free members, while Pro members stay unlimited. Joining stays unlimited.
- **Business tier.** The brief listed "Additional paid tiers" as a non-goal. The
  founder added Business himself (ruling 6), so it is approved by him, not a
  silent addition.
- **Tagline.** "One team. Free forever." stays true only as "one work space per
  month". The pricing page copy is specified in `sneat-work-plans`
  REQ pricing-page.

## Rationale

- **"No per-seat tax on teamwork."** A company can put 1,000 people in its
  spaces and pay nothing while each person collaborates in one space a month.
  Money starts only when a person works across spaces (Pro, paid by the person)
  or when a company wants everyone covered (Business, paid per active space,
  never per seat).
- **Billable actions are decidable and hard to game.** Membership-based
  counting broke on large company spaces: hundreds of members who only read
  would each need Pro (ruling 16). A leaf/non-leaf rule broke on restructuring.
  A billable action is a server-side write with a known actor, space and time,
  so the check runs in the same transaction as the write.
- **Compared with the retired ladder:**
  - Per-seat Company pricing taxed headcount, which the brief rejects.
  - The 5-member Free cap and the 10-member Team plan capped team size.
  - The lifetime deal is a non-goal of the brief.
  - USD, EUR and GBP shared one numeral, so "$9" and "€9" were different amounts,
    and none of the copy said whether VAT was included.

  The new model has two paid prices in phase 1, both in EUR and VAT included.
- **The cap counts members, not participants (ruling 18).** It stops a company
  running a large Free collaboration in one space. Business, or Pro for the
  actor, lifts it.

## Declined Alternatives

### Leaf-only counting

Count only direct memberships of leaf teams (the brief's model). It lost because
"leaf" changes when a sub-team is created under a team. A Free member of
Backend would silently become Pro-only, or exempt, when someone else
restructures. Executives placed directly in a parent unit would be free forever
however much they collaborate. Ruling 2 ("regardless of level") and then
ruling 16 replaced it.

### Downward inheritance

Let a member of a parent space see and act in every descendant team. It lost on
a loophole: one Free membership at company level would open every team below
it, so a Free user would collaborate in many teams through a single counted
membership. Ruling 5 chose upward-only access, and billable actions in a space
need direct membership of that space.

### Pro lifting a team's Free-member cap

Let one Pro member lift the 9-Free-member cap for the whole team. It lost
because one €11 subscription would then cover an unlimited Free team, which is
Business without the price. Ruling 8 keeps Pro personal: a Pro member does not
count toward the cap, but does not lift it for others. Only Business lifts it
for a space.

### Two active members to make a team active

Bill a team as active only if two or more members did teamwork in the month.
It lost because one person keeping a team's lists or standups is still using the
team. Ruling 12 asked "Why 2?", and ruling 13 settled one member.

### Membership counts (collaboration by co-membership)

Count a space toward Free once another person is a direct member (ruling 15
before ruling 16). It lost because a company space with hundreds of members who
only read would make every member pay (ruling 16).

## Consequences at Decision Time

- **Pricing code.** The `landings/src/data/pricing.ts` ladder and its
  `@sneat/astro` original are replaced. The `swork_*` catalogue rows are retired
  for new EUR rows: 1100 monthly, 9900 yearly, VAT included. The decoupling
  from chatwright.dev in `workSuitePlans()` is specified in
  `sneat-work-plans`.
- **Billable-action gate.** Sneat Work gains server-side code that runs inside
  every billable write. Its home is an open question in `sneat-work-plans`.
- **Core platform work comes first:**
  - multi-level nesting;
  - inherited upward read access;
  - a child marker on the parent;
  - brief status sync.
- **Phase 1 limit on large spaces.** Until Business launches, a space with more
  than 9 Free members cannot host billable actions by Free members. A large
  company that wants retros at company level must wait for Business, or have
  everyone but 9 go Pro.
- **Net revenue varies by VAT rate.** An inclusive €11 nets less in a
  high-VAT country. The brief accepts this in favour of simple pricing.

## Observed Consequences

None observed yet.

## Affected Features

- [`sneat-work-plans`](../features/sneat-work-plans/README.md) (this repo): implements this decision.
- `space-hierarchy` (sneat-core-modules): nesting, upward read access, child marker and brief status sync, the prerequisites.
- `metered-billing` and `buyer-business-billing` (paymentus): the phase 2 prerequisites.
- `advertised-prices-include-vat` (backstage rule): the fleet VAT principle.

## Open Questions

Every open product question is listed, with an ID and a recommendation, in
`sneat-work-plans` § Open Questions.

---
*This document follows the https://specscore.md/decision-specification*
