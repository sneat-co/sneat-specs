---
format: https://specscore.org/decision-specification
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
| Teams | 1 team with others, plus any spaces where they are alone; its parent spaces are included for reading | any number, in any number of organisations | members of covered spaces are free |
| Billable work (standups, retros, lists, tasks) | only in the one active space (R26) | everywhere they are a member, parents included (R24) | everywhere in covered spaces |
| Counts toward a space's 9-Free-member cap | yes: the first 9 by join order keep working (R23) | no, and never refused | no cap in covered spaces |

- **Free is one team (R21, R27).** Only a user's lowest work-space
  memberships count. A membership of an ancestor of another of their
  memberships never counts; that includes the ancestors a team member is
  propagated into (R35), until they leave the team. Joining a second team
  that has other members needs Pro. The check runs when a membership is
  granted. Invitations are never blocked; the check runs at acceptance.
- **Setup spaces are free (R22).** A space whose only direct member is the
  user does not count, so a Free founder can create Acme, Backend and Frontend.
  When colleagues join a second of her spaces, she is not refused: the space
  is paused for her until she goes Pro. The founder ruled this after seeing
  exactly that trade-off against R1, so it is not reopened.
- **One active space (R26).** A Free user does billable work only in their one
  counted team. Their parents' spaces are for reading; posting there needs Pro,
  or Business for the parent. This narrows R24, which stays in force for Pro and
  Business.
- **Billable actions.** Standup updates, retro participation, and list and task
  edits (R16, R18). Join, leave and admin actions are unbillable. Billable
  actions drive three things:
  - **the Business unit:** any work space, at any level, with a billable action
    in the calendar month. Standups in Backend and retros at Acme level in the
    same month bill as 2 units (R17);
  - **the Free-member cap (R7, R8, R23):** when more than 9 Free members count
    a space, only the first 9 by join order may do billable work there. It is
    checked at the billable action, never at join, and Pro actors are never
    refused;
  - **the last 12 months in which each space was active (R46), and an
    audit of every billable action in BigQuery (R43 to R45, R49), from
    which billing reports are built; counts are computed there. All times
    are UTC (R48). The storage layout is approved (R50), with
    `briefFanout.affectsRank` added by R51.**
- **Business yearly.** It buys space places in advance at 10 months' price, and
  active spaces beyond them are billed monthly (R10).
- **Launch order.** Free and Personal Pro launch first. Business follows when
  Paymentus has metered billing (`metered-billing`) and buyer VAT numbers on
  invoices (`buyer-business-billing`) (R11).
- **Currency and VAT.** EUR only for now (R3). Every advertised price includes
  VAT (backstage rule `advertised-prices-include-vat`). A reverse-charged EU
  business pays the full advertised amount with €0 VAT (R25).
- **Old ladder.** Retired in full (R3).
- **Hierarchy.** Nesting at any depth is a prerequisite (R4). Access flows
  upward only (R5). Both are specified in sneat-core-modules
  `space-hierarchy-and-admission`.

### Founder rulings, verbatim (2026-12-11)

Only the quoted words are the founder's; the text around each quote is an
agent's summary of the question it answered. Typos are kept. Superseded rulings
are marked, and a later ruling wins.

1. Asked whether a Free user who creates a second team uses up the free slot:
   "Yes, creating a second work team requires a Pro account". **Refined by
   R22:** creating a space is free while the user is its only member.
2. "Let's simplify - membership in any 2nd work space requires Pro account
   regardless of level". **Refined by R21:** spaces reached by upward
   propagation do not count.
3. On the old ladder: "I think Retire all, EUR only. We can add USD&GBP later,
   right?"
4. On lifting the one-level nesting cap before launch: "Yes, prerequisite".
5. On the direction of inherited access: "I think 'A. Upwards only'". Option A
   as put to him: a direct member of a team gets inherited read access to its
   parents, and membership of a parent never opens a child. Writing in parents was
   ruled later by R24 and narrowed by R26.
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
22. Asked whether a space where the user is the only member counts toward their
    one Free team (Ana creating Acme, Backend and Frontend before inviting
    anyone): "Solo spaces don't count".
23. Asked who is refused when a space with activity has more than 9 Free
    members: "Only the newest". The 9 Free members who joined first keep
    working.
24. Asked what inherited members may do in parent spaces: "Read and post".
    **Narrowed by R26:** posting in a parent needs Pro, or Business for the
    parent.
25. Asked whether a reverse-charged EU business buyer pays the full listed
    price: "Yes, full €11". They pay €11.00 with €0.00 VAT, and Sneat Co.
    keeps the full amount.
26. Asked: "9 Free colleagues can nest Acme → Engineering → Backend and run
    standups in Backend, retros in Engineering and lists in Acme, all free.
    Should Free teams be able to collaborate at more than one level?" The
    founder answered "Free = one active space". The option he picked read: "A
    Free group gets one space with billable activity. If Backend runs
    standups, a company-level retro in Acme needs Pro for those posting, or
    Business. Matches 'standups on team, retros on company = 2 teams'."
27. Asked whether Ana, a direct member of the Engineering department and of the
    Backend team inside it through two explicit invitations, counts one team or
    two on Free: "One". Only her lowest spaces count.
28. Asked when the 10th Free member must stop posting after another member's
    Pro lapses: "Allow brief catch-up". Counts may catch up for up to about
    15 minutes, best effort, with no blocking until they are proven fresh.
29. Asked where the Sneat Work backend lives: "sneat-work/backend". A new Go
    module in the sneat-work repository, wired by sneat-go.
30. Asked to approve the storage layout: "Show me details first". Every
    record, field and cost is shown to him in plain English before approval.
31. On storing Sneat Work fields on the user document: "/users/{uid}.anything
    is wrong. The record shoudl always be an ID. We can do
    /users/{uid}/ext/work"
32. On a Work-specific Pro subscription record: "Wait a second, why plan data
    is specific to extension? Should not it be generic paymentus data?"
33. On ancestor lists in user briefs: "Spaces hiearchy belongs to speceus. It
    has no place on user record"
34. Asked whether `parentSpaceID` (and `modules`) may stay on user briefs:
    "Keep it".
35. On how upward membership is stored: "Spaceus has standard way to add
    memebers to space - we should use that. It's not concern of sneat work how
    it's done", and, on which modules own it: "Spaceus and contactius
    probably".
36. On updating member briefs when a space changes: "Updateding members with
    space brief should be a task that run bach updates"
37. On the generic record's path: "Why `/entitlements/{product}` ? Why not
    `/products/{product}`? The collection name and ID meaning should match"
38. On new collections: "We should not have new root level collections". Told
    that `workUsers` and the rest sit under `spaces/{S}/ext/work/` and why the
    prefix exists: "Keep work prefix".
39. On the monthly records: "Do we really need both workMonths/{YYYY-MM} and
    workMonths/{YYYY-MM}/workMonthUsers/{uid} or can simply have
    workMonthUsers/{YYYY-MM}-{uid} ?"
40. On per-action counts: "Do we really need count of actions? For report we
    can offload workBillableActions to bigQuery? I dob;t we need number of
    actions in UI?"
41. On the audit record: "I'd have workBillableActions as no data record. We
    have month and uid in the key"
42. Superseding R39 to R41: "Do we even need UID? All we need to know if space
    was active. Would `spaces/s_backend/ext/work/workMonths/2026-12` do? We
    can have userIDs []string there to mark what users were active." One
    record per space and month; no per-action audit and no counters. This
    supersedes R20's "audit of billable actions and counters per month".
43. Amending R42: "No, we keep the audit collection
    spaces/s_backend/ext/work/workBillableActions/{action_id} - or maybe store
    it do BigQuery directly? I think BigQuery is much better for audit
    records". The audit is a BigQuery table written by the backend;
    nothing per action is stored in Firestore.
44. Amending R42 and R43: "Let's remove userIDs and have just the record (was
    active or not). The billing report will be created from BigQuery audit
    records"
45. Replacing R44's delivery: "Let's write it before the save? Even if we
    write it multiple times it's not a big deal as we do not charge per
    action and we have action ID for deduplication."
46. Replacing the month records of R42 to R45: "What if instead of
    collection we just keep last N months in
    `spaces/s_backend/ext/work.months` ?" Recorded as R-D `activeMonths`,
    the last 12 active months.
47. On that field: "Yes, I approve activeMonths field". This approves R-D
    `activeMonths` only; the rest of the storage layout awaited approval
    (approved by R50).
48. "All times in UTC". Every stored timestamp, every month key and every
    monthly window is UTC; display in the user's own zone is out of scope.
49. On a failed audit write: "If work space is already marked active and we
    failed to write audit record log it as error but do not fail
    operation". If both audit writes fail and the current UTC month is
    already in R-D `activeMonths`, the action commits with an ERROR log and
    an alertable metric; otherwise it fails with 503 `audit_unavailable`.
50. Asked "Do you approve the storage layout in the attached review,
    including the BigQuery audit kept for 24 months?", the founder answered
    "Approve layout" (2026-12-11). This approves the records in the storage
    review, the extension ID `work`, the BigQuery table
    `sneat_work.billable_actions` fed through Pub/Sub with a direct-write
    failover and kept 24 months by partition expiry, and all times in UTC.
51. On the short `work_converging` answer during a rename's brief update
    (2026-12-11): "Add the flag (Recommended)". `spaces/{S}.briefFanout`
    gains a boolean, `affectsRank`: an archive or a restore sets it true; a
    rename, which cannot change anyone's place, sets it false, and the
    first-nine step never answers `work_converging` for such a run. An
    approved layout change.
52. On a parent's Free-member list while a child's archive or restore is
    converging (2026-12-11): "Accept it (Recommended)". A known limit, with
    no marker on the parent: it lasts a few seconds, is rare, and its worst
    case is one extra Free post.
53. On deleting a space with an active plan or an open checkout
    (2026-12-11): "Refuse until cancelled (Recommended)". Paymentus refuses
    the deletion while a product record holds, has a `pending` checkout, or
    has an `incomplete` plan, with a clear message such as "Cancel the
    Business plan first".

Two founder questions were answered by the coordinator, not ruled
(2026-12-11):

- "Should we split year and month into separate fields in BigQuery?" No:
  `occurred_at` is the only time column, the dedup view computes `month`,
  and reports filter a UTC range of `occurred_at` so partitions are pruned.
- "Can we fail over if Pub/Sub unavailable to direct write to BigQuery?"
  Yes: on a publish error or timeout (1 s), the gate writes the same row
  with BigQuery insertAll (1.5 s), and failovers are counted.

Open questions closed at their recommended defaults, by the founder's
standing pre-approval of recommended options (2026-12-11):

- Sneat App's plan summary (paymentus `space-products` OQ-1): (Recommended)
  default, founder pre-approval. Option B: every locked write reads the
  product record by ID, +1 read per locked write; no Paymentus summary on
  `spaces/{family}`.
- Contact details under propagation (core OQ-8): (Recommended) default,
  founder pre-approval. Members who came in through a team see the company's
  member names and roles; phone and email stay visible to managers and to
  the person's own teams.
- Leaving under propagation (core OQ-7): (Recommended) default, founder
  pre-approval. Leaving an ancestor while still a member of a descendant is
  refused with `leave_descendants_first`.

The fleet VAT principle is from the brief (§3), in the founder's words: "All
advertised product prices are inclusive of applicable VAT, regardless of
whether a product targets businesses or consumers."

### What the rulings change in the brief

- **Team size.** The brief promised "Unlimited team size". Now a space with
  activity may have at most 9 Free members, while Pro members are unlimited.
- **Business.** The brief listed "Additional paid tiers" as a non-goal. The
  founder introduced Business himself (R6), so it is not a silent addition.
- **Counting.** The brief counted direct leaf-team memberships. It still does,
  stated precisely by R27: the user's lowest memberships, with setup spaces
  (R22) excluded. Propagated ancestor memberships are ordinary memberships
  (R35); they never count while the user is in a team below them, and an
  ancestor can count again after the user leaves that team.

## Rationale

- **"No per-seat tax on teamwork."** A company can onboard 1,000 people into
  teams and pay nothing while each person is in one team. Money starts when a
  person works across teams (Pro, paid by the person) or when a company wants
  everyone covered (Business, per active space, never per seat).
- **Propagation keeps hierarchy free.** A team member sees their department and
  company without a second membership counting, so a company structure costs
  nothing (R14, R21, R27). Collaborating at a second level is a second unit of
  value, paid by Pro or Business (R26), which matches R17.
- **The cap and Business use billable actions, not membership.** A company space
  with hundreds of inherited members is not billed while nobody collaborates
  there (R16, R19). Billing what happened is decidable at the write and hard to
  game.
- **Against the retired ladder.** Per-seat Company pricing taxed headcount, a
  5-member Free cap capped teams, the lifetime deal is a brief non-goal, and
  "$9" and "€9" were different amounts with no VAT statement. Phase 1 has two
  paid prices, both in EUR and VAT included.

## Declined Alternatives

### Structural leaf-only counting

Count a Free user's direct memberships of leaf teams, where "leaf" means
childless in the organisation tree. It is one literal reading of R21's "1 team
(leaf team)". R27 chose the user's lowest memberships instead. The structural
reading loses on two grounds:

- **Restructuring.** A team turns from leaf to parent when anyone adds a
  sub-team, which silently changes a member's status.
- **A loophole.** Direct memberships of non-leaf spaces would never count, so an
  executive could sit directly in several departments for free.

The adopted rule counts the user's lowest memberships, which neither
restructuring nor non-leaf placement can change.

### Free collaboration at every level of the hierarchy

Let inherited Free members post in every ancestor (R24 as first ruled). It lost
because 9 Free users could run standups, retros and lists at three levels for
€0 (R26).

### Refusing every Free member of a space over the cap

It lost to R23: the first 9 by join order keep working, so one new joiner never
stops an existing team.

### Counting setup spaces

Count a space where the user is the only member. It lost to R22: a founder must
be able to set up her company's spaces before inviting anyone.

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
  - unlimited nesting and one-transaction registration;
  - opt-in upward membership with an allowlist of inherited rights;
  - child counters and brief status sync;
  - an admission port that every membership grant, removal and status change
    passes through;
  - deletion and archiving of a space by its last member.
- **Sneat Work gains a backend.** It holds:
  - the admission policy;
  - the billable-action gate;
  - R-D `activeMonths` and the BigQuery audit;
  - the Pro product.

  It lives in `sneat-work/backend` (R29).
- **Phase 1 limit on large spaces.** Until Business launches, only a space's
  first 9 Free members by join order can do billable work there.
- **Admins set up for free, work in one team.** A Free founder can create and
  manage any number of spaces. Once colleagues join two of them, she works in
  one and the other is paused for her until she goes Pro (R22, R26).
- **Paymentus prerequisites.** `automatic-tax-on`, scheduled price changes, G7
  Uncancel and reversal facts come before the Pro product.
- **Net revenue varies by VAT rate.** The brief accepts this.

## Observed Consequences

None observed yet.

## Affected Features

- [`sneat-work-plans`](../features/sneat-work-plans/README.md) (this repo): implements this decision.
- `space-hierarchy-and-admission` (sneat-core-modules): nesting, upward membership, child counters, brief status sync and the admission port, the prerequisites.
- `space-products` (paymentus): the generic product record Pro is read from (R32), a phase 1 prerequisite.
- `metered-billing` and `buyer-business-billing` (paymentus): the phase 2 prerequisites.
- `advertised-prices-include-vat` (backstage rule): the fleet VAT principle.

## Open Questions

Every open product question is listed, with an ID and a recommendation, in
`sneat-work-plans` § Open Questions.

---
*This document follows the https://specscore.org/decision-specification*
