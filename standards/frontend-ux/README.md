# Frontend UX Standards

House UX conventions for Sneat extensions, codified from the live frontends of
**calendarius**, **contactus**, **listus**, and **trackus** (web), plus the
**debtus / splitus** Telegram bots (see [`bot-ux.md`](./bot-ux.md)). Each rule
cites a real example so you can see it in context.

These are conventions, not a framework: extensions use **native Ionic** building
blocks (`ion-card`, `ion-list`, `ion-item`, `ion-button`, `ion-modal`, …)
directly — there is no custom card/button/modal wrapper component. Consistency
comes from following these patterns, not from a shared widget.

**Ionic is primary; PrimeNG is a guest**, admitted only where Ionic has no
component at all (brackets / org charts, chat surfaces, trees, rich tables) and
only inside a bounded island — see
[`ionic-and-primeng.md`](./ionic-and-primeng.md). Every other document in this
folder assumes Ionic unless that one says otherwise.

## This is the single UI bible

**Every Sneat web app and extension follows this folder — it is the only
source.** Do not copy its rules into an app; link here. Each web app's
`README.md` and `AGENTS.md` (and the `README.md` of each app directory inside a
monorepo) MUST carry this pointer:

```md
> **Web UI:** follow the [Sneat web UI bible](https://github.com/sneat-co/sneat-specs/blob/main/standards/frontend-ux/README.md).
```

Rules marked **MUST / NEVER** below are hard rules. Everything else is a
recommended convention.

## Hard rules

1. **NEVER put a card inside a card.** A card (`ion-card`, or any container
   styled as one — border, shadow, raised background) is never a child of another
   card. A nested card is allowed only when it is **explicitly asked for** *and*
   carries a **written justification** (why a list, item, divider or section
   cannot do the job). No justification, no nested card — see
   [`cards.md`](./cards.md#never-a-card-inside-a-card).

2. **Content-page headers MUST have a light background in every Sneat app.**
   Set `color="light"` on the page's `ion-toolbar`; use the equivalent neutral
   light background for a non-Ionic header. See
   [`page-layout.md`](./page-layout.md#toolbar).

## Principles

1. **Wrap content in cards.** A page is a stack of `ion-card`s, each grouping a
   coherent block of content.
2. **Actions live in the header, end-aligned.** Put action buttons in
   `<ion-buttons slot="end">` of the card/section/page header.
3. **Icon-only by default, label only when it matters.** Header buttons are
   icon-only (`color="medium"`); add a text label only for a primary affordance
   like "Add".
4. **Colour carries meaning.** Use Ionic colours semantically
   (`primary`/`danger`/`success`/`warning`/`medium`) — never decoratively.
5. **Lists belong in cards.** Scrollable collections are `ion-list` inside a card,
   with sliding/grouping patterns as needed.
6. **Modern Angular control flow + signals.** Use `@if` / `@for` / `@empty` and
   `signal()`-backed state (`$data()`, `$isLoading()`), not `*ngIf` / `*ngFor` or
   RxJS in templates.
7. **Always handle the three transient states.** Every data-bound view shows a
   **loading**, **empty**, and **error** state — not just the happy path.
8. **Connect every screen.** A screen isn't done until its entry (who links here)
   and exit (where it sends the user) are wired to real screens. Map the flow
   before building — see [`flows.md`](./flows.md).
9. **Dense but clear, especially on a phone.** Founder, 2026-09-07: "Great UX is
   paramount for retaining users. I don't mind reasonable whitespace in landing
   pages but usage of screen estate should be efficient, especially on mobile
   screens, but information density should not come at cost of clarity." Keep
   rows compact, drop decorative padding and empty hero areas, and aim to keep
   the primary action inside the first viewport of a 375px-wide phone where the
   flow allows (a routed form still puts its submit under its last field, see
   [`forms.md`](./forms.md)). Density never
   beats clarity: group related data, label amounts and states plainly, and
   prefer one clear row over two cramped ones. Landing pages may breathe.
10. **Purposeful motion.** Founder, 2026-11-13: "Always think about animations-
    let's make feel of exclusive and polished product. If you can make some
    smart/cool transitions even better." Design transitions between states,
    progress that visibly moves and subtle living backgrounds, always with a
    `prefers-reduced-motion` fallback and no layout shift.

## Reviewing a new or redesigned screen

- **UX first, then wow.** Founder, 2026-11-13: "review all new UI screens from 2
  perspectives: excellent UX (primary priority), awesome UI (wow factor)". Look
  at real screenshots at phone and desktop width and write the UX findings first
  (clarity, contradictions, reachability, contrast), then visual polish and
  motion. Judge the product page members see, not a library demo in a neutral
  theme.
- **A redesign keeps everything it was not asked to change.** A UI or TUI
  restyling brief requires this before any result is shown: render `origin/main`
  as a baseline with the same fixtures and
  sizes, decide per element whether it is REDESIGNED or UNCHANGED, and make every
  UNCHANGED element match the baseline. Report an `element | baseline | now |
  intended` table and add regression tests for anything restored. (2026-09-25: a
  chat redesign silently lost the composer's background; founder: "It was fine
  before - degradation".)

## Landing pages

Heroes and large bands in the light theme stay light: a white or very light
ground, with colour carried by the picture, accents and buttons. No heavy
full-colour or dark grounds, and never an orange or red one. Founder,
2026-12-10: "It's not just color - I don't like the heavy full color dark
backgrounds in hero. Unless it's dark theme", and "Ideally we should be able to
support both light (default) and dark themes". So a dark ground appears only in
the dark theme, selected by `prefers-color-scheme`.

## Contents

### Start here

- [`flows.md`](./flows.md) — **how screens connect**, plus the per-component
  lifecycle checklist (entry · validation · in-progress · output · exit). Work
  through this *before* building a form/page/wizard so screens don't end up
  orphaned. The other docs cover one component; this one covers the arrows between
  them.

### Building blocks

- [`cards.md`](./cards.md) — when and how to use `ion-card`, the required header row.
- [`card-title-buttons.md`](./card-title-buttons.md) — action buttons in card /
  section headers.
- [`buttons.md`](./buttons.md) — colour, fill, expand, and icon conventions.
- [`lists.md`](./lists.md) — `ion-list`, sliding items, grouped/collapsible lists.

### Component reference

- [`components/README.md`](./components/README.md) — the component-by-component
  index. Each page describes where that Ionic element belongs and the shared
  rules for using it; start with [`ion-item-divider`](./components/ion-item-divider.md).

### Composition

- [`page-layout.md`](./page-layout.md) — page scaffolding: header/toolbar,
  `ion-content`, footers, segments, back/menu buttons.
- [`forms.md`](./forms.md) — inputs, labels, reactive forms, validation, submit.
- [`modals.md`](./modals.md) — modals, alerts, popovers, toasts, dialog structure.
- [`states.md`](./states.md) — loading, empty, and error states.

### Libraries & theming

- [`ionic-and-primeng.md`](./ionic-and-primeng.md) — **which library for which
  need**, PrimeNG islands, the one-owner-per-flow overlay rule, and how
  `@sneat/design-tokens` keeps both stacks visually in unison (light and dark).
  Read this before adding any non-Ionic UI dependency.

### Other media

- [`bot-ux.md`](./bot-ux.md) — conversational UX for the Telegram bots
  (debtus / splitus): messages, inline keyboards, confirm/undo, pending state,
  multi-step flows.

## How to read the citations

Each rule cites a real component using **repo-relative shorthand**:
`listus/.../pages/list/list-item.component.html`. The leading segment names the
sibling extension repo under `github.com/sneat-co/` (`calendarius`, `contactus`,
`listus`); `/.../` elides the intermediate
`frontend/libs/extensions/<id>/<tier>/src/lib/` path. Open the repo and search
for the trailing filename to find the live example.

## Where divergences exist

The three surveyed apps mostly agree. Where they differ, these docs **recommend
one convention and note the alternative** — they don't pretend a single style is
universal. Look for the **"Recommended"** callouts.

## Relationship to extension standards

These UX standards are one of the three pillars of the broader
[Sneat extension standards](https://github.com/sneat-co/sneat-libs/blob/main/docs/extension-standards/README.md)
(backend wiring · frontend apps · **UX**), which live in `sneat-libs`. The UX
pillar is maintained here because it spans every extension repo, not just
`sneat-libs`.
