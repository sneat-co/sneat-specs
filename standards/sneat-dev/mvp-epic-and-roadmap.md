---
title: Epic — Sneat Dev MVP Roadmap & Effort Breakdown
status: Approved
approved_date: 2026-12-06
---

# Epic: Sneat Dev MVP — Roadmap & Effort Breakdown

> **Status:** Approved (2026-12-06 — Human Phase 5 Approval)
> **Date:** 2026-12-06
> **Decision Basis:** `BR1`, `M1–M12`, `R1–R4`, `R7–R9`, `E1–E24`, `I1–I16`, Phase 5 `HQ-1`–`HQ-9`, GitHub-First Discovery Onboarding
> **Rule:** Effort 001 is the confirmed `BR1` brand migration. Every subsequent effort is derived strictly from verified Phase 2–4 audit gaps. No dates or invented effort estimates are fabricated without evidence.

---

## 1. Release Boundaries & Shared Milestones (`M2`, `R1`, `R3`)

Sneat Dev uses **shared ecosystem milestones** coordinated across **independent product roadmaps** (preserving standalone product value `I3` and vertical slices `R1`):

| Milestone | Scope | Release Blockers | Explicitly Excluded |
|---|---|---|---|
| **M0 · Inception, Security & Rebrand** | Approved canonical docs, Effort 001 (`BR1` Specs Core rebrand), Effort 002 (P0 security fixes in `code-grapher/server` & `datatug updateUrlConfig`) | Zero-breakage `BR1` Waves 0–1; `code-grapher/server` auth bypass fixed & tested | Unrelated refactors, domain/DNS changes, Git history rewrites |
| **M1 · Core MVP** *(Workbench + Cockpit + Core Specs Core alignment)* | Linux/macOS machine & Git discovery, **GitHub-first discovery onboarding** (read-only login, bounded repo scan, branch/PR & inferred effort/task detection, logical project suggestions, "Needs You" digest, optional `wb` local bridge), bounded local unregistered-agent discovery + `claude-code` `wb agent` adapter, reconciled Effort/nested-Task/Decision views in Cockpit, prioritized attention + safe tracked operations, explicit sharing & honest cost provenance, offline resilience | Core MVP Release Gates (`CG-1`–`CG-8`) + human release decision (`M12`) | Epic UI (`E8`), Windows parity (`M5`), CodeGrapher/DataTug/Rehearse Cockpit UI slices (incl. 1-click CodeGrapher onboarding slice in M2), Sneat Teamwork standups/retros, full workflow engine, AI-mandatory features |
| **M2 · Integrated Ecosystem MVP** | Selected vertical slices proving cross-product synergy: Specs Core full traceability, CodeGrapher `/codegrapher/v1` symbol search/navigation in Cockpit, Rehearse consolidated AC evidence + staleness in Cockpit, DataTug read-only `compare`/`reconcile` slice in Cockpit | Integrated Release Gates (`IG-1`–`IG-5`) + end-to-end dogfooding scenario + human release decision | Advanced Teamwork (Stage 7), enterprise SSO/RBAC, autonomous multi-agent management, comprehensive billing/cost accounting |
| **M3 · Collaboration & Maturity (Post-MVP / Stages 6–7)** | Self-hosted team Desk parity (if deferred from M1 per `HQ-5`), Sneat Teamwork standup repair + evidence feed, optional AI advisory, Epic UI, Windows support | Defined after M1/M2 dogfooding evidence | — |

---

## 2. Independent Product Roadmaps (Shared Dependency View)

| Product | M0 (Rebrand & Security) | M1 (Core MVP) | M2 (Integrated MVP) | M3 (Stage 6–7) |
|---|---|---|---|---|
| **Specs Core (`specscore/*`)** | **Effort 001** (Wave 0 dual-accept CLI + Wave 1 rebrand + fix 9 `specscore/specscore` lint errors + `internal/cli` test timeout) | **Effort 003** (Align `Epic`/`Effort` model per `HQ-1`) | **Effort 007** (Consolidate Rehearse `RunReport` w/ env/build/staleness per `HQ-4`) | Studio self-host / non-Firebase viewer |
| **Sneat Workbench (`sneat-dev/wb`)** | Effort 001 consumer update (`SpecScore`→`SpecsCore`, `specScore`→`specsCore`); fix `README.md` URLs | **Effort 003** (Work Log `EffortID` ↔ Specs Core ref); **Effort 004** (bounded OS agent discovery + `claude-code` adapter); **Effort 005** (benchmarks, offline/privacy gates) | **Effort 006–008** (thin capability discovery & read-only proxy routes in daemon) | `wb peers` WS completion or deprecation; Windows |
| **Sneat Cockpit (`wb/cockpit/web` + `sneat-co/desk`)** | Effort 001 display update in `desk` Relevant Specs | **Effort 003b** (Effort/nested-Task/Decision views); **Effort 004c** (GitHub-first discovery onboarding: bounded repo scan, inferred efforts/projects, stats, "Needs You" digest, `wb` bridge); **Effort 005** (self-hosted/cloud parity per `HQ-5` + privacy tests) | **Effort 006** (CodeGrapher search/embed + 1-click onboarding graph slice); **Effort 007** (Rehearse AC evidence); **Effort 008** (DataTug compare/reconcile view) | Epic UI (`E8`); custom perspectives (`27`); Teamwork links |
| **CodeGrapher (`code-grapher/*`)** | **Effort 002** (Fix `server/internal/auth` bypass!); Effort 001 consumer update (177 `SpecScore`, 27 `specScore`); update `README.md` language list | Preserve existing `codestats` & `trace` | **Effort 006** (Expose/validate `/codegrapher/v1` search & embed contract for Cockpit) | Multi-repo hosted graph sync |
| **DataTug (`datatug/*`)** | **Effort 002** (Guard/retire `updateUrlConfig`); Effort 001 consumer update | Preserve standalone CLI/`secureread`/`labelguard` | **Effort 008** (Expose clean read-only `compare`/`reconcile --json` evidence contract for Cockpit) | Cross-env incident link to Efforts |
| **Rehearse** | Effort 001 branding update | Preserve embedded `specscore rehearse` | **Effort 007** (Consolidate `specscore/rehearse` vs `specscore rehearse` per `HQ-4`; add env/build/staleness) | Multi-driver CI evidence publishing |
| **Sneat Teamwork (`sneat-co/*`)** | **Effort 009** (Fix `sneat-apps`/`sneat-go` license conflicts & `sneat-dev/website` truthfulness) | Out of Core MVP scope | Out of Integrated MVP blockers | **Effort 010** (Fix Daily Standup routing/service, wire evidence summaries & authorized work-plan proposals) |

---

## 3. Effort Definitions (Specs Core-Compatible Format)

### Effort 001 · Specs Core Rebrand (`BR1` — Confirmed First Implementation Effort)
- **Objective:** Rebrand `Spec Score` → `Specs Core` and `SpecScore` → `SpecsCore` across all active ecosystem repositories while keeping all domains (`specscore.org`, `specscore.org`, `specscore.studio`), lowercase `specscore` identifiers (CLI binary, `specscore.yaml`, `.specscore/`, `specscore:`, Go module paths `github.com/specscore/*`), and uppercase `SPECSCORE_*` env vars unchanged.
- **Owner:** Optional (Human approval required at Phase 5 & completion gate `AC6`).
- **Dependencies:** Phase 5 human sign-off (specifically `HQ-3` boundary decisions on `SpecStudio`, dual-accept transition, and Wave 1/Wave 2 scope).
- **In Scope:**
  - Exact verified replacements: `SpecScore` → `SpecsCore`, `Spec Score` → `Specs Core`, `specScore` → `specsCore` (semantic matches verified, zero occurrences of `SPEC_SCORE`/`spec_score`/`spec-score` found in Phase 2 scan).
  - **Pre-Wave `T0` (Mandatory Refresh & Baseline, `ARG-03`, `ARG-12`):** Sync `specscore/specscore-cli` to `origin/main` (`44d9c312f937`, `v0.59.5`+, 57 commits ahead of stale local checkout), upgrade local `specscore` binary (`0.55.1` → `0.59.5`), clone `sneat-co/desk` into `~/projects/sneat-co/desk`, and re-run baseline `BR1` scan, `go test`, Vitest/Playwright, and `specscore spec lint`!
  - **Wave 0 (`specscore-cli` + upstream catalogs, `ARG-04`):** Dual-accept compatibility release in `specscore/specscore-cli` (`ValidateSchemaHeader` accepts `# SpecScore` or `# SpecsCore`, emits `# SpecsCore` on `--fix`; `studio-toolbar` accepts `SpecScore.Studio` or `SpecsCore.Studio`; alias `exitcode.TargetNotSpecsCore = exitcode.TargetNotSpecScore`; update `.goreleaser.yml` Homebrew/Scoop copy while preserving WinGet publisher/ID per `HQ-3`), update compiled-in descriptions in `strongo/cli-helpers/cliinstall/catalog_specscore.go`, and coordinate runtime templates at `specscore.org/new/*.md` with CLI embedded fallbacks.
  - **Wave 1 (Core active orgs):** `specscore/*` (excl. archived & `winget-pkgs` upstream manifests), `strongo/cli-helpers`, `sneat-dev/*`, `sneat-co/desk`, `code-grapher/*` (respecting `v0.40.0` `specscore-cli` pin cleanly), `datatug/*` (core active repos), `sneat-co/sneat-specs`, `sneat-co/backstage`.
  - **Wave 2 (Fleet consumers):** Remaining active consumer repos (~180 repos with `specscore.yaml` headers / `spec/` docs) updated via deterministic `wb migrate` / `specscore spec lint --fix` in isolated `wb` worktrees.
- **Explicit Exclusions:** No Git history rewrites; no domain/DNS/hosting changes; no production deploys unless separately authorized; no changes to archived repos, third-party forks, or frozen handover directories; no unrelated refactors; `SpecStudio` & WinGet `SpecScore.CLI` publisher/ID unchanged (pending `HQ-3`).
- **Tasks:**
  - `T0`: Refresh `specscore-cli` to `origin/main`, upgrade local `specscore` CLI, clone `sneat-co/desk`, and re-run baseline scan & tests.
  - `T1`: Finalize per-repo file/symbol inventory, resolve `specscore/specscore` lint errors & `/app/p/` toolbar drift (`ARG-14`), and confirm `specscore-cli/internal/cli` test runtime.
  - `T2` *(Wave 0)*: Implement dual-accept compatibility + `.goreleaser.yml` in `specscore/specscore-cli`, update `strongo/cli-helpers`, coordinate `specscore.org/new/*.md` templates, run full `go test ./...`, publish/verify release.
  - `T3` *(Wave 1)*: Apply deterministic branding, UI, docs, and symbol migration across core org repos in isolated `wb` worktrees.
  - `T4` *(Wave 2)*: Run coordinated consumer migration (`wb migrate` / `specscore spec lint --fix`) across remaining active fleet repos.
  - `T5`: Build & test all affected repositories; run residual `rg` scan (`SpecScore|Spec Score|specScore`); verify URLs (`specscore.org`, `specscore.org`, `specscore.studio`) and integration contracts (`codegrapher trace`, `wb verify`).
  - `T6`: Persist evidence, intentional exceptions list (`winget-pkgs` `SpecScore.CLI`, legacy aliases, archived repos), commit SHAs/PR links, and request explicit human completion decision.
- **Acceptance Criteria:**
  - `AC1`: Residual scan confirms zero unintended `SpecScore`/`Spec Score`/`specScore` references in audited active scope.
  - `AC2`: Consistent `Specs Core` / `SpecsCore` branding and canonical specification positioning across core docs, CLI output, and UI.
  - `AC3`: Domains unchanged (`specscore.org`, `specscore.org`, `specscore.studio`) and live URLs + CLI/module/env contracts verified intact.
  - `AC4`: Builds, unit tests, and `specscore spec lint` pass across affected repos (or any environment blockers explicitly recorded without claiming verified).
  - `AC5`: Intentional exceptions documented; zero unrelated code changes; zero Git history rewrites.
  - `AC6`: Complete evidence bundle recorded and explicit human completion decision granted.
- **Rollback Plan:** Wave 0 dual-accept ensures any Wave 1/Wave 2 repo can be reverted independently via `git revert` without breaking `specscore spec lint` or `wb verify`.

---

### Effort 002 · Critical Security Remediation (`GAP-01`, `GAP-10`, `ARG-08`)
- **Objective:** Close verified authentication, fail-open, and read-only safety bypasses discovered in Phases 2 & 4 before expanding ecosystem integrations.
- **Dependencies:** Phase 5 approval (can run in parallel with Effort 001 Wave 1 on independent repos).
- **Scope:**
  1. `code-grapher/server/internal/auth/auth.go:18-72`: Remove `Origin`/`Referer` authentication bypasses; require constant-time (`subtle.ConstantTimeCompare`) verified auth credential on protected endpoints; add negative HTTP security tests (spoofed `Origin`, `Referer` prefix tricks, missing key).
  2. `sneat-dev/wb/hub/http.go:32,632-644`: Fail closed in `authorizedForCoverage` when both auth resolvers are `nil`, enforce non-peer/owner scoping on coverage reads, and parameterize `installationOpenerOrigin`.
  3. `datatug/datatug-cli/apps/datatugapp/commands/cmd_execute_sql.go`: Route `updateUrlConfig` through `secureread` or gate behind explicit opt-in / retire with test coverage.
- **Acceptance Criteria:**
  - `AC1`: Negative tests prove spoofed `Origin: https://codegrapher.dev` and `Referer: https://codegrapher.dev.evil.com` return `401/403` without valid secret.
  - `AC2`: Negative tests prove `wb/hub` fails closed with nil resolvers and denies peer-scoped tokens on coverage reads.
  - `AC3`: `datatug` legacy SQL command cannot silently execute unguarded writes; all affected suites pass.

---

### Effort 003a · Specs Core Ontology & Invariant Alignment (`GAP-02`, `ARG-02`, `ARG-12`)
- **Objective:** Implement the human-approved `HQ-1` domain model alignment in `specscore/specscore` and `specscore/specscore-cli` (resolving `E5`, `E10`, `E15`, `E18` collisions, adding `Epic` domain support without Epic UI per `E8`, cycle prevention `E12`, and explicit completion `E15`).
- **Dependencies:** `HQ-1` decision, Effort 001 Wave 0.
- **Acceptance Criteria:** `specscore spec lint` deterministically enforces `E5` immutability, `E10`/`E11`/`E12` acyclic nesting & dependencies, `E15` explicit completion (no silent auto-close), and `E18` lifecycle separation without breaking existing standalone `Feature`/`Plan` repos (`I3`).

---

### Effort 003b · Workbench `SpecRef` Binding & Local Cockpit Effort/Decision Views (`GAP-08`, `ARG-05`, `ARG-09`, `ARG-12`)
- **Objective:** Add an optional `SpecRef` field to `wb` Work Log manifests (keeping local path-safe `EffortID` intact per `ARG-05`), read existing `specscore.yaml` `project.repositories` (`ARG-09`), and surface `Efforts` (nested tasks, blockers, linked worktrees/sessions, explicit completion) and `Decisions` views in Local Cockpit.
- **Dependencies:** Effort 003a, `HQ-6`.
- **Exclusions:** Dedicated Epic UI (`E8`), Hosted Cockpit Firestore rewrite, external Jira/Linear two-way sync.
- **Acceptance Criteria:**
  - `AC1`: Attach worktree and agent session to an Effort via `SpecRef` without breaking `ValidEffortPath`; completing all child tasks *suggests* completion without auto-closing (`E15`).
  - `AC2`: Standalone `wb` + Local Cockpit work cleanly on a repo with zero Specs Core files (`I3`), and consume `specscore.yaml` `project:` grouping when present.
  - `AC3`: First-class Decision records link to Efforts and render in Cockpit (`E19`).

---

### Effort 004a · `claude-code` Execution Adapter in `wb agent` (`GAP-05`, `ARG-12`)
- **Objective:** Add `claude-code` execution adapter to `sneat-dev/wb/internal/agents/harness.go` matching `codex`/`opencode` JSON-event, token/cost provenance, and credential-redaction invariants.
- **Dependencies:** None (small, immediate-dogfooding vertical slice).
- **Acceptance Criteria:** `wb agent run` executes a bounded task via `claude-code` with chunk-safe redacted output and honest token/cost provenance (`available` vs `unavailable`).

---

### Effort 004b · Bounded Opt-In Discovery of Independently Launched Agents (`GAP-05`, `ARG-12`)
- **Objective:** Close the Core MVP agent-neutral discovery gap (`22`, `E21`, `M6`) using deterministic lock/session files first and bounded process probing second for the 3 daily-driver harnesses (`claude`, `codex`, `agy`), mapping working directories to discovered worktrees with `inferred` provenance (`41`).
- **Dependencies:** None (independent vertical slice; additional harnesses added incrementally).
- **Exclusions:** Reading private chat transcripts or exfiltrating prompt contents; remote OS scraping without daemon consent.
- **Acceptance Criteria:**
  - `AC1`: Launching `claude`, `codex`, or `agy` outside `wb` inside a discovered worktree appears in `wb session list` and Local Cockpit within one discovery cycle, labeled `discovered (inferred)` without exceeding idle CPU budgets.
  - `AC2`: Secret scanner / privacy tests prove zero env secrets or raw prompts leak into Cockpit metadata.

---

### Effort 004c · Core MVP — GitHub-First Discovery Onboarding (`22`, `30`, `32`, `41`, `I9`, Confirmed User Addition)
- **Objective:** Deliver a ≤2-minute, discovery-first onboarding experience in Hosted Cockpit (`sneat-co/desk`, with local `wb cockpit` zero-cloud-login equivalent) that turns a read-only GitHub login into immediate fleet awareness, inferred Efforts/Tasks, suggested Logical Projects, actionable "Needs You" attention items, development stats, and a 1-command bridge to local `wb`.
- **Dependencies:** Effort 001 `T0` (`sneat-co/desk` cloned & baseline-tested), Effort 003b (Effort/Project read model).
- **Scope:**
  - Read-only GitHub sign-in with explicit privacy/trust summary (*private by default; read-only scan; zero code/prompts synced without opt-in*) + existing public `/explore` zero-login trial.
  - Bounded active-repo scanner (paginated/selectable orgs, skipping archived repos by default) detecting manifests, open/failing PRs, non-default/stale branches, and ecosystem markers (`specscore.yaml`/`spec/`, `.codegraph/`, DataTug files, `_tests/*.md`).
  - Evidence-based inference (`41`) proposing candidate Efforts/Tasks from cross-repo branch/PR patterns and existing Specs Core `Plans`/`Tasks`, explicitly tagged `inferred` with provenance for 1-click user confirmation/dismissal.
  - Logical Project suggester honoring `specscore.yaml` `project.repositories` deterministically first (`ARG-09`), then clustering remaining repos by org/name prefix and dependency edges (`go.mod`/`package.json`), with 1-click *Accept / Edit*.
  - Development-oriented fleet stats (active branches, failing/blocked PRs, dependency topology, spec coverage — zero individual developer rankings per `I13`) + immediate **"Needs You" attention digest** (first 60s).
  - Contextual `I9` activation cards shown *only* when markers exist (Specs Core Relevant Specs, DataTug, Rehearse) + optional non-blocking **Local Bridge** callout (`wb desk connect`, reusing existing `/connect` RFC 8628 flow).
- **Exclusions:** 1-click CodeGrapher symbol/ego-graph onboarding slice (scheduled in Effort 006 M2 so CodeGrapher stays a non-blocking M2 integration per `M2`/`M8` and depends on `GAP-01` auth remediation); write operations during onboarding; automatic team sharing.
- **Acceptance Criteria:**
  - `AC1`: A new user signing in with read-only GitHub OAuth reaches their bounded repo scan, active branches/PRs, "Needs You" digest, and fleet stats within ≤2 minutes without installing any local CLI.
  - `AC2`: Inferred Efforts/Tasks and suggested Logical Projects display provenance (`specscore.yaml` vs `inferred`) and require explicit user confirmation before persisting; all created state is private by default (`14`, `26`).
  - `AC3`: Contextual `I9` prompts appear only when matching repo markers exist; the optional `wb desk connect` local bridge completes cleanly without blocking standalone web onboarding.
  - `AC4`: Negative privacy tests verify zero repository writes and zero unapproved data sharing during onboarding.

---

### Effort 005 · Self-Hosted/Cloud Parity, Privacy/Offline Verification & Core MVP Dogfooding Gate (`GAP-04`, `GAP-15`, `GAP-16`)
- **Objective:** Verify and harden Core MVP release gates (`CG-1`–`CG-7`): macOS + remote Linux discovery, offline resilience, explicit private-vs-shared boundaries, repeatable performance/resource benchmarks, and documented self-hosted path (`HQ-5`).
- **Dependencies:** Efforts 003 & 004, `HQ-5` decision.
- **Scope:**
  - Implement approved `HQ-5` self-hosted parity scope (verify Local Cockpit + live-remote HTTP/SSH + `wb remote` on macOS + Linux VM; document or start DALgo decoupling of `sneat-co/desk` per decision).
  - Add automated E2E privacy-boundary test (private local effort/branch/session vs. `ShareRepositories`/`ShareFull` payload sent to Desk — zero leakage).
  - Add automated offline disconnect/reconnect resilience test (stale `observed_at` timestamps shown; local CLI & Cockpit actions continue working).
  - Measure actual daemon idle RAM/CPU, CLI startup latency, Cockpit load time, and onboarding time; record measured baselines vs. proposed targets (`GAP-15`).
  - Execute a full week/milestone of real Sneat Dev dogfooding and record friction findings (`M1`, `R2`).
- **Acceptance Criteria:** All 7 Core MVP Release Gates (`§4.1`) pass with reproducible evidence and human release decision (`M12`).

---

### Effort 006 · Integrated Ecosystem Slice — CodeGrapher Search, Navigation & Onboarding Graph in Cockpit (`GAP-09`, Step 5 Onboarding)
- **Objective:** Elevate existing `codegrapher status` counts in Cockpit into a full capability-driven symbol search, code-navigation, and **1-click onboarding CodeGrapher experience** via CodeGrapher's TypeSpec `/codegrapher/v1` API & secured INGR snapshots (`I5`, `M8`).
- **Dependencies:** Effort 001, Effort 002 (`code-grapher/server` auth fix `GAP-01` mandatory!), Effort 003b, Effort 004c.
- **Scope:** Contextual discovery of local `codegrapher` daemon/index (and secured hosted INGR snapshots for GitHub onboarding); 1-click CodeGrapher onboarding card on 1–2 selected active repos showing symbol hotspots & Cytoscape ego-graph; Cockpit symbol search box & callers/callees/trace links from an Effort/AC directly to implementing symbols (`codegrapher trace`); graceful degradation when CodeGrapher is absent (`I3`).
- **Acceptance Criteria:** During onboarding or from a Specs Core AC in Cockpit, developer explores symbol hotspots/ego-graph and navigates to implementing Go/TS symbols without manual CLI commands; disabling/uninstalling CodeGrapher leaves Cockpit fully functional.

---

### Effort 007 · Integrated Ecosystem Slice — Consolidated Rehearse & AC Verification Evidence (`GAP-06`)
- **Objective:** Consolidate Rehearse onto one canonical engine/contract (`HQ-4`), extend `RunReport` with `environment`, `build_id`, `inconclusive` state, and staleness detection, and display AC verification evidence in Cockpit (`E14`, `I7`, `I8`, `M8`).
- **Dependencies:** Effort 001, Effort 003, `HQ-4`.
- **Scope:** Align `specscore rehearse` and `specscore/rehearse`; emit `(criterion, commit_sha, git_dirty, environment, build_id, observed_at, status)`; compute staleness deterministically when `HEAD` advances; add read-only AC Evidence panel & authorized "Run Rehearse scenario" typed Cockpit action.
- **Acceptance Criteria:** Failing, passing, inconclusive, and stale AC runs render accurately with exact commit/env provenance; modifying a tracked file deterministically marks prior passing evidence `stale`.

---

### Effort 008 · Integrated Ecosystem Slice — DataTug Read-Only Contextual Views & Comparisons (`GAP-10`, `ARG-11`)
- **Objective:** Surface read-only DataTug structured TugQL and `datatug compare` / `datatug reconcile --json` evidence inside Effort context in Cockpit within verified `secureread` and `labelguard` bounds (`I6`, `M8`).
- **Dependencies:** Effort 002, Effort 003b.
- **Scope:** Contextual activation when a DataTug project is discovered; read-only display of structured TugQL queries and schema/environment comparison & reconciliation discrepancies (exit codes `0/1/2/3`) attached to an Effort; explicitly document verified `secureread` limits (policy-enforced reads currently supported on SQLite/inGitDB, refused on server DBs; native SQL refused on labeled sources); zero raw PII/secret cells ever persisted or synced to Hosted Cockpit.
- **Acceptance Criteria:** Staging-vs-baseline discrepancy renders in Effort context with provenance; protected PII/secret columns are masked (`null`/`FIELD_PROTECTED`) and verified absent from synced payloads.

---

### Effort 009 · Documentation Truthfulness, Marketing Alignment & License Hygiene (`GAP-12`, `GAP-13`, `ARG-07`, `ARG-14`)
- **Objective:** Eliminate verified doc contradictions, license metadata conflicts, and the undocumented Synchestra vs. Sneat Dev boundary while preserving intentional Worker routing.
- **Dependencies:** Phase 5 approvals (`HQ-2`, `HQ-5`, `HQ-8`, `HQ-9`).
- **Scope:**
  - Fix `sneat-dev/website` (resolve Sneat CLI contradiction, fix OpenVaultDB repo link, add Cockpit with verified status labels, update `SpecScore`→`SpecsCore`; **preserve** intentional `/wb` Astro exclusion owned by `sneat-dev/workbench-web` Worker per `astro.config.mjs:6-7,15`).
  - Fix `sneat-dev/wb/README.md` (`sneat.work/bench` → `sneat.dev/wb`) and amend/supersede `wb` Decision 0005 per `HQ-5`.
  - Reconcile `sneat-co/backstage` ADR 0020 with current 6-layer stack & publish Synchestra boundary ADR (`HQ-9`).
  - Resolve `sneat-co/sneat-apps` & `sneat-co/sneat-go` `LICENSE` (`Commons Clause v1.0`, incl. `sneat-go/LICENSE:7,9` typo `"Commons Cause"` & `"Software: Sneat Apps"`) vs `package.json` (`MIT`) / README (`"open-source"`) conflicts and add explicit `LICENSE` files where missing (`HQ-8`).
  - Publish maintainable build pipeline for derived Sneat Dev HTML Handbook (`R6`) preserving v1.2 original archive.

---

### Effort 010 · Stage 7 (Post-MVP) — Sneat Teamwork Standups & Evidence Feed (`GAP-14`)
- **Objective:** Repair `dailyscrum` frontend routing/service, connect verified Effort/Rehearse/Workbench evidence summaries into participant-reviewed standups and retrospectives, and enable authorized work-plan proposals (`I11–I14`).
- **Dependencies:** M2 Integrated Ecosystem MVP complete. *(Explicitly non-blocking for M1 & M2.)*

---

## 4. Release Gates & Measurable Verification Scenarios (`M12`)

### 4.1 Core MVP Release Gates (M1)

| Gate | Measurable Scenario & Required Evidence |
|---|---|
| **CG-1 · Discovery** | Connect local macOS (`darwin`) + remote Linux host; launch an agent *outside* `wb` in an existing worktree; verify repo, worktree, branch, machine metrics, and inferred agent session appear in Cockpit without launching through Sneat. |
| **CG-2 · Resilience** | Disconnect remote host & internet; verify Cockpit shows last-known state with `cached` badge and explicit `observed_at` timestamps; execute local `wb` worktree/verify operations offline; reconnect and verify clean reconciliation without silent overwrite. |
| **CG-3 · Effort & Invariants** | Create Effort + nested Tasks + Decision; attempt to add a cyclic dependency (must fail deterministically); attach worktree & agent attempt; complete all child tasks and verify completion is *suggested* but remains open until explicit human decision. |
| **CG-4 · Safety & Auth** | Authorize one typed Cockpit operation (e.g., `worktree.retire` or `pr.comment`) via preview→sign→run and verify audit log + effect; mutate repo state between preview and run and verify fail-closed refusal; run negative DNS-rebinding (`421`) & forged-Origin (`403`) tests. |
| **CG-5 · Privacy & Sharing** | *(Per `HQ-5b`)* If Option A approved: run a private ad-hoc session alongside a shared Effort and assert per-resource filter omits/hashes private items in `wb desk push`; if Option B approved: verify machine-wide `LevelRepositories` hashes all task/branch names + space-level `ShareSummary` omits details, with zero secret leakage. |
| **CG-6 · Cost Provenance** | Run `codex`, `opencode`, and `claude-code` attempts; verify `agent-session-stats` displays exact `source` (`events` vs `harness-estimated` vs `unavailable`), never shows `$0` for subscription runs, and contains zero individual developer rankings. |
| **CG-7 · Dogfooding & Release** | Execute Local Cockpit Angular test suite (`pnpm nx test`) + dogfood `wb` + Local Cockpit + `specscore` on real Sneat Dev effort(s); log all friction findings; obtain explicit human release decision (`M12`). |
| **CG-8 · Onboarding** | New user signs in via read-only GitHub login (or runs `wb cockpit` locally); bounded scan surfaces active branches/PRs, "Needs You" digest, inferred Efforts/Tasks (`inferred` provenance), and Logical Project suggestions (`specscore.yaml` + dependency clustering) within ≤2 min; privacy summary verified; optional `wb desk connect` bridge works without blocking. |

### 4.3 Confirmed Decisions Explicitly Deferred Post-Core MVP (`ARG-13`)

| Decision ID | Topic | Post-Core Target | Rationale |
|---|---|---|---|
| `27` | Configurable custom perspectives | M3 (Stage 6–7) | Core MVP ships fixed multi-perspective views (`M3`); custom layout/perspectives follow after Effort/Decision views stabilize. |
| `42` | Configurable notification channels | M3 (Stage 6–7) | Core MVP uses Cockpit "Needs you" attention centre (`19`); outbound Slack/email/webhook channels follow post-MVP. |
| `E7` | Stage UI / custom maturity milestones | M3 (domain metadata ready in Effort 003a) | Stages are modeled as optional metadata in Specs Core without blocking Core MVP UI. |
| `E8` | Dedicated Epic UI | M3 (`E8` confirmed: domain model now, UI later) | Explicitly deferred by `E8`. |
| `E9` | Custom effort types beyond built-in defaults | M3 (built-in types in Effort 003a) | Built-in types ship first; custom user-defined effort types follow post-Core MVP. |

### 4.2 Integrated Ecosystem MVP Release Gates (M2)

| Gate | Measurable Scenario & Required Evidence |
|---|---|
| **IG-1 · Standalone Preservation** | Verify `wb` + Local Cockpit run with zero errors when `specscore`, `codegrapher`, `datatug`, and `rehearse` are unavailable/disabled (`I3`). |
| **IG-2 · Intent → Code Trace** | Navigate from a Specs Core Feature/AC in Cockpit → CodeGrapher symbol search & `trace` links → source location. |
| **IG-3 · Reality Check (DataTug)** | Attach a read-only `datatug compare` / `reconcile` run to an Effort; verify discrepancy summary renders with PII columns masked (`labelguard`). |
| **IG-4 · Validation & Staleness (Rehearse)** | Run a Rehearse scenario bound to `#ac:` against a known commit/env; verify evidence links in Cockpit; make a code edit and verify prior evidence deterministically flips to `stale`. |
| **IG-5 · End-to-End Loop & Release** | Execute one complete dogfooded vertical slice (Intent → CodeGrapher → DataTug → Worktree fix → Rehearse → Explicit human acceptance) and obtain human release approval. |
