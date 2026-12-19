# Sneat Dev — Canonical Ecosystem Documentation

Authoritative public ecosystem documentation for **Sneat Dev** (*Intent-driven development with deterministic tools and verifiable outcomes*), approved on 2026-12-06.

Product-specific architecture, CLI references, deployment guides, and local APIs remain owned by each product repository (`sneat-dev/wb`, `sneat-co/desk`, `specscore/specscore`, `code-grapher/codegrapher`, `datatug/datatug`, `sneat-co/sneat-team`).

## Contents

| Document | Purpose |
|---|---|
| [Canonical Ecosystem Architecture](architecture.md) | Vision, product ownership & verified licenses, glossary, domain model & invariants, capability contracts, onboarding flow, data ownership, connectivity, security, and testing |
| [MVP Epic & Roadmap](mvp-epic-and-roadmap.md) | Shared milestones (`M0`–`M3`), independent product roadmaps, Efforts `001`–`010`, and Core MVP vs. Integrated Ecosystem MVP release gates |
| [Decision Register (Markdown)](decision-register.md) & [JSON](decision-register.json) | 108 confirmed questionnaire decisions + `BR1` brand migration + Phase 5 inception decisions (`HQ-1`–`HQ-9`) |
| [Archived Blueprint v1.2](blueprint-archive/sneat-dev-blueprint-v1.2.html) | Preserved original interactive HTML blueprint (`R6`, read-only archive) |

## Confirmed Phase 5 Decisions (2026-12-06)

- **`HQ-1` (Ontology):** Keep Specs Core `Feature`/`Plan`/`Task` intact; add first-class `Epic` + `Effort` types obeying `E5`, `E10`, `E15`, `E18`; bind `wb` Work Logs via an optional `SpecRef` field (never overloading `Manifest.EffortID`).
- **`HQ-2` (Spellings):** Standardize on **`CodeGrapher`** and **`Rehearse`** (with **`Specs Core`** per `BR1`).
- **`HQ-3` (`BR1` Boundaries):** Keep `SpecStudio`, lowercase `specscore`, `SPECSCORE_*`, Go module paths, domains (`specscore.org`, `specscore.org`, `specscore.studio`), and WinGet `SpecScore.CLI`/`Publisher: SpecScore` unchanged; ship Wave 0 dual-accept compatibility in `specscore-cli` + `strongo/cli-helpers` + `.goreleaser.yml` before migrating consumer repos.
- **`HQ-4` (Rehearse):** Consolidate on embedded `specscore rehearse` engine/schema with `environment`/`build_id`/staleness extensions.
- **`HQ-5` & `HQ-5b` (Cockpit Parity & Selective Sync):** Unify brand as **Sneat Cockpit** (`cockpit.sneat.dev`), superseding `wb` Decision 0005; treat Local Cockpit (`wb cockpit`) + live-remote HTTP/SSH + `wb remote` as Core MVP self-hosted multi-machine surface; schedule making `sneat-co/desk` public & DALgo self-hostable post-Core MVP; add per-repo/per-effort selective sync filter to `api/desk` + `deskpublish` in Effort 005.
- **`HQ-6` (Projects):** Consume existing `specscore.yaml` `project.repositories` / `projects` in WB/Cockpit; defer distinct `Workspace` UI.
- **`HQ-7` (External Issue Drift):** Surface a reconciliation attention item offering a new native entity (`supersedes`) rather than mutating types in place.
- **`HQ-8` (Docs & Licenses):** Central public docs live here (`sneat-co/sneat-specs/standards/sneat-dev/`) with pointer ADR `0027` in `sneat-co/backstage`; fix `sneat-apps`/`sneat-go` license metadata conflicts in Effort 009.
- **`HQ-9` (Synchestra):** `synchestra-io/synchestra` remains an independent sibling ecosystem consuming `wb` for local worktrees/merges.
- **Onboarding (MVP Addition):** GitHub-first discovery onboarding (Effort `004c`, Gate `CG-8`) + 1-click CodeGrapher onboarding slice (Effort `006`, gated on `GAP-01` auth fix).
