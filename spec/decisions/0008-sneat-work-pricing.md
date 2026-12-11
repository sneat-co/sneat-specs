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

Sneat Work (sneat.work) needs a pricing model before it charges anyone. Two
things existed before this decision.

- **The founder's brief (2026-12-11).** It asks for Free and Pro plans that
  monetise cross-team collaboration rather than headcount, under the
  proposition **"No per-seat tax on teamwork."**
- **A live ladder.** The "Launch pricing" section on
  `sneat.work/en/team/#pricing` comes from `landings/src/data/pricing.ts`, which
  cites a "SETTLED ladder v2" in backstage `strategy/pricing.md`:
  - Free $0 (1 team, up to 5 members);
  - Pro $9/month;
  - Team $29/month flat (10 members);
  - Team Lifetime $299, then $499;
  - Company $9/seat/month (up to 100 users).

  The Paymentus catalogue backs it with `swork_pro_monthly_v1`: 900, the same
  numeral in USD, EUR and GBP. There is no VAT wording.

In one session on 2026-12-11 the founder refined the brief through the rulings
recorded verbatim below. Where they differ from the brief, the later ruling
wins.

The specification is the
[`sneat-work-plans`](../features/sneat-work-plans/README.md) feature. Umbrella:
[sneat-co/backstage#898](https://github.com/sneat-co/backstage/issues/898).

## Decision

### Plans

| | Free | Personal Pro | Business (phase 2) |
|---|---|---|---|
| Who pays | nobody | the person | the company |
| Price (VAT included) | €0 | €11/month or €99/year | €33 per active space per month, or €330 per space place per year |
| Teams | 1 team; its parent spaces are included | any number, in any number of organisations | members of covered spaces are free |
| Counts toward a space's 9-Free-member cap | yes | no | no cap in covered spaces |

- **Free is one team (R21).** A Free user may be a direct member of one leaf
  team. Joining or creating a second team needs Pro. The check runs when a
  membership is granted (create, accept an invitation, add a member).
  Invitations are never blocked; the check runs at acceptance.
- **Membership propagates upward (R21).** A member of Backend is automatically
  a member of Engineering and Acme Ltd (read access per R5; member-level writes
  PROPOSED). Those inherited memberships never count
  toward the Free limit, so a company space can have hundreds of members.
- **Billable actions.** Standup updates, retro participation, and list and task
  edits (R16, R18). Join, leave and admin actions are unbillable. Billable
  actions drive three things:
  - **the Business unit:** any work space, at any level, with a billable action
    in the calendar month. Standups in Backend and retros at Acme level in the
    same month bill as 2 units (R17);
  - **the Free-member cap:** a space where billable actions happen may have at
    most 9 Free members, counting direct and inherited members, but not Pro
    members (R7, R8, R18, R19). It is checked at the billable action, never at
    join;
  - **an audit of every billable action, with counters per month (R20).**
- **Business yearly.** It buys space places in advance at 10 months' price, and
  active spaces beyond them are billed monthly (R10).
- **Launch order.** Free and Personal Pro launch first. Business follows when
  Paymentus has metered billing (`metered-billing`) and buyer VAT numbers on
  invoices (`buyer-business-billing`) (R11).
- **Currency and VAT.** EUR only for now (R3). Every advertised price includes
  VAT (backstage rule `advertised-prices-include-vat`).
- **Old ladder.** Retired in full (R3).
- **Hierarchy.** Multi-level nesting (company › department › team) is a
  prerequisite (R4). Access flows upward only (R5). Both are specified in
  sneat-core-modules `space-hierarchy-and-admission`.

### Founder rulings, verbatim (2026-12-11)

Only the quoted words are the founder's; the text around each quote is an
agent's summary of the question it answered. Typos are kept. Superseded rulings
are marked, and a later ruling wins.

1. Asked whether a Free user who creates a second team uses up the free slot:
   "Yes, creating a second work team requires a Pro account".
2. "Let's simplify - membership in any 2nd work space requires Pro account
   regardless of level". **Refined by R21:** spaces reached by upward
   propagation do not count.
3. On the old ladder: "I think Retire all, EUR only. We can add USD&GBP later,
   right?"
4. On lifting the one-level nesting cap before launch: "Yes, prerequisite".
5. On the direction of inherited access: "I think 'A. Upwards only'". Option A
   as put to him: a direct member of a team gets inherited read access to its
   parents, and membership of a parent never opens a child. Whether inherited
   members may also write in parents (a company-level retro, R17) is PROPOSED in
   `sneat-work-plans` OQ-24.
6. "Users can pay for personal Pro account themselfs and can join any number of
   teams. Or business pay per monthly active team - and any number of user can
   be on a team." Modelled on DataTug pricing: Free, Pro €19, Business €199
   with 10 MAU and €25 per MAU, and Enterprise; yearly = 10 months.
7. "On free I suggest we limit team size to 9". This reverses the brief's
   "unlimited team size" for Free. Refined by R8, R18 and R19.
8. "Personal Pro does not count towards 9 limit. You can have 10 pro users and
   9 free users on team. 9 is more then enough for most team."
9. On the Business price: "Team price should be higher. I suggest 33/team".
10. On Business yearly: "€330 (10 months)".
11. On launch order: "OK to launch order".
12. Asked whether two active members make a team active: "at least 1 member did
    something? Why 2?"
13. "Yes, teamwork only". **Refined by R16:** teamwork means billable actions.
14. "Company + single team 2 spaces is not a problem as long as user adds other
    users only to a team and they collaborate only on team level."
15. "From my perspective 'only spaces where you collaborate with others
    count'". **Refined by R21:** direct membership of leaf teams counts, and
    spaces reached by upward propagation do not.
16. "There could be 100s of members on company space - simply joining space is
    not collaboration. We should have billable and non billable actions.
    Billable: standup update; Retro participation. Unbillable: Join/leave; Admin
    (accept, rename, archive, etc)".
17. "If users want standaups on team level and retros on company level it's
    billed as 2 teams".
18. Three answers to questions put to him:
    - asked whether list and task edits are billable: "Billable";
    - asked what the Free window is: "Per calendar month". **Superseded by
      R21:** there is no monthly Free window; Free is one team;
    - asked what the 9 cap counts: "All Free members".
19. Asked whether the cap applies to company and department spaces: "Any space
    with activity".
20. "We should have audit of billable actions and counters per month".
21. "Join any numebr of spaces: joining is always free - incorrect statement. If
    user already part of a free team it can't join another team for free if it
    has no Pro account. User can have only 1 team (leaf team). If user added to
    backend and automatically propagated upwards the parent spaces does not
    count."

The fleet VAT principle is from the brief (§3), in the founder's words: "All
advertised product prices are inclusive of applicable VAT, regardless of
whether a product targets businesses or consumers."

### What the rulings change in the brief

- **Team size.** The brief promised "Unlimited team size". Now a space with
  activity may have at most 9 Free members, while Pro members are unlimited.
- **Business.** The brief listed "Additional paid tiers" as a non-goal. The
  founder introduced Business himself (R6), so it is not a silent addition.
- **Counting.** The brief counted direct leaf-team memberships. It still does,
  stated precisely: the leaves of the user's own membership tree, with spaces
  reached by propagation excluded. This precise form is PROPOSED in
  `sneat-work-plans` OQ-4.

## Rationale

- **"No per-seat tax on teamwork."** A company can onboard 1,000 people into
  teams and pay nothing while each person is in one team. Money starts when a
  person works across teams (Pro, paid by the person) or when a company wants
  everyone covered (Business, per active space, never per seat).
- **Propagation keeps hierarchy free.** A team member sees and takes part in
  their department and company without a second membership counting, so a
  company structure costs nothing (R14, R21).
- **The cap and Business use billable actions, not membership.** A company space
  with hundreds of inherited members is not billed while nobody collaborates
  there (R16, R19). Billing what happened is decidable at the write and hard to
  game.
- **Against the retired ladder.** Per-seat Company pricing taxed headcount, a
  5-member Free cap capped teams, the lifetime deal is a brief non-goal, and
  "$9" and "€9" were different amounts with no VAT statement. Phase 1 has two
  paid prices, both in EUR and VAT included.

## Declined Alternatives

### Structural leaf-only counting (proposed to decline, pending OQ-4)

Count a Free user's direct memberships of leaf teams, where "leaf" means
childless in the organisation tree. This is one literal reading of R21's "1
team (leaf team)", and the founder has not declined it. The spec proposes
declining it on two grounds:

- **Restructuring.** A team turns from leaf to parent when anyone adds a
  sub-team, which silently changes a member's status.
- **A loophole.** Direct memberships of non-leaf spaces would never count, so an
  executive could sit directly in several departments for free.

The proposed rule counts the leaves of the user's *own* membership tree, which
neither restructuring nor non-leaf placement can change. If the founder prefers
the structural reading in OQ-4, this entry moves back into the Decision.

### Downward inheritance

Let membership of a parent open every child team. It lost on a loophole: one
Free membership at company level would open every team below it. R5 chose
upward only.

### Pro lifting a team's Free-member cap

Let one Pro member lift the 9-Free-member cap for a whole team. It lost because
one €11 subscription would then cover an unlimited Free team, which is Business
without the price. R8 keeps Pro personal.

### Two active members to make a team active

It lost because one person running a team's lists or standups is still using
the team (R12).

### A monthly Free window based on billable actions

Let a Free user join any number of spaces, with their first billable action
each month choosing their free space. It was briefly adopted (R18 "Per calendar
month") and lost to R21: joining a second team for free is wrong, and Free is
one team.

### Counting co-membership as collaboration

Count a space once another person is a direct member (R15 as first phrased). It
lost because hundreds of members of a company space do not mean collaboration
(R16), and R21 refined it to leaf teams.

## Consequences at Decision Time

- **Old ladder.** The ladder is replaced, the `swork_*` rows and the lifetime
  price are retired, and new EUR rows are added: 1100 monthly, 9900 yearly.
- **Core platform work comes first.** sneat-core-modules gains:
  - multi-level nesting;
  - upward membership propagation;
  - a child marker;
  - brief status sync;
  - an admission port that every membership grant passes through.
- **Sneat Work gains a backend.** It holds:
  - the admission policy;
  - the billable-action gate;
  - the audit and counters;
  - the Pro product.

  Where that backend lives is an open question.
- **Phase 1 limit on large spaces.** Until Business launches, a space with more
  than 9 Free members cannot host Free members' billable actions.
- **Admins need Pro to set up several teams.** An admin who sets up several
  sibling or unrelated teams needs Pro (R1). Leaving after setup works only when
  another direct member remains, since the last member cannot leave a space.
  A founder setting up her own company's teams is `sneat-work-plans` OQ-23.
- **Net revenue varies by VAT rate.** The brief accepts this.

## Observed Consequences

None observed yet.

## Affected Features

- [`sneat-work-plans`](../features/sneat-work-plans/README.md) (this repo): implements this decision.
- `space-hierarchy-and-admission` (sneat-core-modules): nesting, upward membership propagation, child marker, brief status sync and the admission port, the prerequisites.
- `metered-billing` and `buyer-business-billing` (paymentus): the phase 2 prerequisites.
- `advertised-prices-include-vat` (backstage rule): the fleet VAT principle.

## Open Questions

Every open product question is listed, with an ID and a recommendation, in
`sneat-work-plans` § Open Questions.

---
*This document follows the https://specscore.md/decision-specification*
