---
title: Sneat Dev — Canonical Ecosystem Architecture & Reference
status: Approved
approved_date: 2026-12-06
---

# Sneat Dev — Canonical Ecosystem Architecture & Reference

> **Status:** Approved (2026-12-06 — Human Phase 5 Approval)
> **Date:** 2026-12-06
> **Authoritative Intent Baseline:** 108 Confirmed Decisions + `BR1` + Phase 5 Inception Decisions (`HQ-1`–`HQ-9`) + GitHub-First Discovery Onboarding (`§5.4`)
> **Epistemic Hygiene:** Every capability claim below is explicitly labeled **Available today (verified)**, **Coming next (approved/planned)**, or **Long-term vision**. Unverified features are never advertised as available.

---

## 1. Mission, Identity & Product Ownership Boundaries

**Positioning (`R11`):** *Intent-driven development with deterministic tools and verifiable outcomes.*
**Identity (`2`, `5`, `10`, `17`):** Sneat Dev is an **AI-native development control centre** connecting intent, implementation, observable reality, and validation while preserving human authority and optional AI.

### 1.1 Ecosystem Product Matrix (Verified Naming, Boundaries & Licenses)

| Product | Layer / Role | Authoritative Repository | Verified License | Standalone Value (`I3`) | Current Verified Status |
|---|---|---|---|---|---|
| **Sneat Workbench (`wb`)** | Execution CLI & local daemon | `sneat-dev/wb` | Apache-2.0 | Fleet discovery, worktrees, safe landing, streams, governed `wb run`, multi-agent dispatch, local loopback Cockpit | **Available today (verified)** (`v0.221.0`) |
| **Sneat Cockpit** | Coordination UI (Local + Hosted) | `sneat-dev/wb/cockpit/web` (Local) + `sneat-co/desk` (Hosted) | Apache-2.0 *(note: `sneat-co/desk` is currently a private repo)* | Connected context, "Needs you" attention, multi-perspective views, authorized two-phase operations, multi-machine overview | **Available today (verified: Local 6 views + Desk enrollment/fleet/relevant-specs)**; Efforts/Decisions/AC views **Coming next** |
| **Specs Core** *(migrating from SpecScore via `BR1`)* | Intent & Canonical Spec Model | `specscore/specscore`, `specscore/specscore-cli` | CC-BY-4.0 (spec) / Apache-2.0 (CLI) | Markdown+YAML specs, 183 lint rules, lifecycle/events, source traceability (`specscore:`), Studio multi-repo indexer | **Available today (verified)** (`v0.55.1` local / `v0.59.5` tap); `BR1` rebrand **Coming next (Effort 001)** |
| **CodeGrapher** *(verified spelling, `HQ-2`)* | Implementation Graph | `code-grapher/codegrapher`, `codegrapher-dev`, `server` | Apache-2.0 (CLI); *No LICENSE on `server`/`codegrapher-dev`* | 30+ target SQLite symbol graph, CoW worktree seeding, `/codegrapher/v1` API, MCP server, `codegrapher trace`, Cytoscape views | **Available today (verified: CLI, trace, Cockpit stats)**; Cockpit symbol search/embed **Coming next** |
| **DataTug** | Observable Reality | `datatug/datatug-cli`, `datatug-core`, `datatug-apps`, `backend` | Mixed: Apache-2.0 + Proprietary `commercial/` (CLI/Core), Proprietary (Apps), Commons Clause (Cloud), MIT (Backend) | 25+ DB adapters, engine-level read-only `secureread`, PII `labelguard`, `compare`, `reconcile`, signed offline `--web-ui`, MCP | **Available today (verified: CLI/secureread/labelguard/compare)**; Cockpit data slice **Coming next** |
| **Rehearse** *(verified spelling, `HQ-2`)* | Verification & Evidence | `specscore/specscore-cli` (`internal/rehearse`) + `specscore/rehearse` *(consolidation pending `HQ-4`)* | Apache-2.0 | Markdown acceptance scenarios (`bash|hurl|sql|dtql|graphql|file`) bound to `#ac:` with Git-SHA provenance JSON | **Available today (verified: embedded `specscore rehearse`)**; Cockpit AC evidence & staleness **Coming next** |
| **Sneat Teamwork** | Collaboration & Improvement | `sneat-co/sneat-apps`, `sneat-go`, `sneat-team` | Apache-2.0 + Commons Clause v1.0 (`sneat-apps`/`sneat-go`, metadata conflict to fix) | Retrospectives + mood pulse (wired); Standups (backend wired, frontend broken/unrouted) | **Partial (Retros only, Firebase-only)**; Evidence-based standups & work-plan integration **Long-term vision (Stage 7)** |

### 1.2 Explicit Non-Goals (Ch. 3, Confirmed Principles)
Sneat Dev is **not** an IDE, Git host, coding agent, generic project management suite, CI/CD replacement, general cloud manager, full observability platform, or employee surveillance system (`I13`: never rank individuals by token/commit volume).

---

## 2. Documentation Authority & Single-Source-of-Truth Map (`R5`, `R6`)

To eliminate duplicated authoritative sources across repos:

| Concern | Authoritative Home | Cross-Linked Consumers |
|---|---|---|
| **Ecosystem vision, 109-decision register, shared domain semantics, capability contracts, shared MVP milestones** | Central public Sneat Dev ecosystem docs (`HQ-8`: proposed `sneat-dev/website` docs or `sneat-co/sneat-specs/sneat-dev/` + pointer ADR in `sneat-co/backstage`) | Linked from every product `README.md` |
| **Original Blueprint (`v1.2` HTML) & Derived Human Handbook (`R6`)** | Original blueprint archived read-only under `docs/blueprint/archive/sneat-dev-blueprint-v1.2.html`; maintainable derived HTML generated deterministically from canonical Markdown + decision register JSON via a static build script (no hand-edited monolithic inline JS blobs) | Published on `sneat.dev` with clear Verified / Planned / Vision badges |
| **Product architecture, CLI reference, deployment, local APIs** | Owned exclusively by each product repo (`sneat-dev/wb`, `sneat-co/desk`, `specscore/specscore`, `code-grapher/codegrapher`, `datatug/datatug`, `sneat-co/sneat-team`) | Never duplicated in central docs; central docs link by stable path/anchor |
| **Internal strategy, pricing, non-public ADRs, Synchestra boundary** | `sneat-co/backstage` (private) | Referenced only by ADR ID when public summary is needed |

---

## 3. Canonical Glossary

- **Project (`30`):** Logical long-lived product or system grouping repositories and associated efforts (association, not hierarchy owner).
- **Workspace (`31`):** Logical grouping of active development resources (e.g., `studio.yaml` multi-repo indexing scope or personal multi-project working set; deferred as a distinct Cockpit UI entity post-Core MVP per `HQ-6`).
- **Epic (`E1`, `E2`, `E6`, `E8`):** Strategic, optionally nested cross-project objective. Domain model supported first; dedicated Epic UI deferred post-Core MVP (`E8`).
- **Effort (`E1`, `E3`, `E6`, `E23`):** Focused, optionally nested objective providing continuity across multiple attempts, repositories, and sessions. *(Alignment with Specs Core `Plan` pending `HQ-1`.)*
- **Task (`E10`):** Recursively decomposable unit of work with optional dependencies and acceptance criteria.
- **Stage (`E7`):** Separate maturity milestone associated with epics and efforts; never an ownership container.
- **Activity (`29`, `E21`):** Independently discovered actual work (e.g., dirty worktree, active agent process, branch activity) that can exist before being associated with an Effort/Task.
- **Session (`13`, `40`):** Human or coding-agent interaction context (`wb session` or discovered process).
- **Attempt (`E17`):** One bounded execution try toward a Task or Effort (e.g., a `wb agent` dispatch or `wb` Work Log run).
- **Operation (`39`, `M9`):** Explicitly tracked, authorized executable action with auditable lifecycle (`requested → authorized → queued → running → terminal`).
- **Decision (`E19`):** First-class immutable ADR record (`spec/decisions/<NNNN>-<slug>.md`) capturing choice, rationale, linked entities, and observed consequences.
- **Acceptance Criterion (`E14`, `I8`):** Provider-independent verifiable expectation (`<feature>#ac:<slug>`) optionally linked to an executable validator (e.g., Rehearse scenario) and bound to build/commit/environment evidence.

---

## 4. Shared Domain Model, Relationships & Invariants (`E1–E24`, `I1`)

```mermaid
flowchart TD
  P["Project / Workspace (Associations)"] -.-> Ep["Epic (Optional, Nested)"]
  P -.-> Ef["Effort (Nested; HQ-1: align w/ Specs Core Plan)"]
  St["Stage (Maturity Milestone)"] -.-> Ep
  St -.-> Ef
  Ep --> Ef
  Ef --> T["Task (Recursively Nested)"]
  T --> ST["Subtask"]
  Dec["Decision (First-class ADR)"] -.-> Ef
  Dec -.-> T
  AC["Acceptance Criterion (#ac:slug)"] -.-> Ef
  AC -.-> T
  Ev["Outcome / Evidence (Build + Commit + Env + Time)"] --> AC
  Act["Activity (Independently Discovered)"] -.-> Ef
  Act --> Ses["Session (Human / Agent)"]
  Ses --> Att["Attempt (Run)"]
  Att --> Op["Operation (Tracked Action)"]
  Op --> Ev
```

### 4.1 Hard Domain Invariants (Confirmed)
1. **Immutable Types (`E5`):** Once created, an `Epic`, `Effort`, or `Task` never changes entity type. To escalate scope, create a new parent and associate the existing item. *(External issue reclassification reconciliation pending `HQ-7`.)*
2. **Single Hierarchical Parent, No Cycles (`E11`):** Every entity has at most one hierarchical parent (`0` or `1`). All hierarchy levels are optional (`E4`). Cycles in parent chains are forbidden (enforced deterministically, matching existing `specscore` rule `P-005`).
3. **Independent Acyclic Dependency Graph (`E12`):** Blocking/prerequisite dependencies are modeled separately from parent-child hierarchy and strictly reject cycles (matching existing `specscore` rules `P-002` and `P-009`).
4. **Cross-Project Associations (`E6`, `E11`):** Projects and Workspaces associate with Epics/Efforts/Tasks without owning their hierarchy.
5. **Separated State Dimensions (`E18`):**
   - *Lifecycle* (e.g., Specs Core prep/disposition bands: `Draft | In Review | Approved | Active/Executing | Paused | Completed/Implemented | Cancelled/Withdrawn`) — **distinct from**
   - *Execution* (`idle | queued | running | waiting | failed`) — **distinct from**
   - *Readiness* (`ready | blocked | prerequisites_incomplete`) — **distinct from**
   - *Attention* (`none | informational | action_required | critical`).
6. **Explicit Completion (`E15`):** Child completion, merged PRs, or passing Rehearse runs may *suggest* completion, never auto-complete an Effort or Epic. Completion requires an explicit authorized decision.
7. **Evidence Freshness & Non-Stale Acceptance (`E14`, `I7`, `I8`):** Every verification result MUST bind `(criterion_id, provider, commit_sha, git_dirty, build_or_env, observed_at, status[pass|fail|inconclusive|skipped])`. Evidence becomes **stale** whenever target repo `HEAD` changes, `git_dirty == true`, validator source changes, or target environment changes. Stale evidence MUST be visibly flagged and MUST NOT be presented as current acceptance.
8. **Effort Types (`E9`) & Progress Model (`E24`):** Built-in effort types are supported first with optional custom types (`E9`, deferred past Core MVP UI); progress (`E24`) is reported transparently across five explicit facets — child task counts, associated maturity stage/milestones (`E7`), active blockers, verified outcomes, and non-stale acceptance evidence — never collapsed into an opaque percentage.

---

## 5. Capability Contracts & Portable References (`I2`, `I4`, `I9`)

Rather than building a monolithic universal RPC bus or inventing new custom URI schemes (*Simplicity before abstraction*, `ARG-10`), Sneat Dev standardizes **thin, versioned, file/HTTP/CLI capability contracts** and a **structured reference envelope** carrying each product's already-verified native identifier:

### 5.1 Portable Structured Reference Convention (`I4`, `36`)
```json
{
  "provider": "specscore | codegrapher | datatug | rehearse | wb | github",
  "scope": "github.com/<org>/<repo>",
  "kind": "feature | ac | req | plan | effort | task | decision | symbol | query | worktree",
  "id": "<provider-native-stable-id>",
  "external_url": "https://... (optional clickable canonical link)"
}
```
Verified native identifiers preserved without translation layers (any compact URI serialization remains `provisional`):
- **Specs Core:** `https://specscore.org/...` (source refs), `<feature>#ac:<slug>` / `<feature>#req:<slug>`, `<repo-slug>:<plan-id>`, `https://specscore.studio/app/{host}/{org}/{repo}/{path}`
- **CodeGrapher:** `(repository_id, revision_sha, symbol_id)` matching `/codegrapher/v1`
- **DataTug:** `datatug://<project>/<db>?env=<ENV>` *(already implemented in `datatug-cli`)*
- **Workbench (`wb`):** Repository-scoped effort/task/claim IDs + optional `SpecRef` linking to Specs Core (never embedding `<machine-id>` in Effort identity, preserving `36` & `E6`).

### 5.2 Existing Verified Capability Seams to Preserve & Evolve
| Interface | Current Verified Contract | Ownership | Planned Evolution |
|---|---|---|---|
| **Machine → Hosted Cockpit** | `github.com/sneat-dev/wb/api/desk` (JSON over HTTPS, RFC 8628 device code, privacy-reduced snapshots) | `sneat-dev/wb` (wire) + `sneat-co/desk` (server) | Add Effort/AC summary counts under explicit `ShareRepositories`/`ShareFull` opt-in |
| **CodeGrapher Read API** | `code-grapher/codegrapher/typespec/main.tsp` → OpenAPI `/codegrapher/v1` + `codegrapher status --json` + `codegrapher trace` | `code-grapher/codegrapher` | Consume `/codegrapher/v1/repositories/{id}/revisions/{rev}/search` & `symbols/{id}/graph` from Cockpit |
| **Specs Core Trace & Facts** | `specscore-cli/pkg/trace` (`ContractVersion`), `specscore spec lint`, `.specscore/events.jsonl`, `.specscore-studio/facts.db` + INGR | `specscore/specscore-cli` | Dual-accept `SpecsCore` headers (Effort 001); align Effort/Epic schema (`HQ-1`) |
| **Rehearse Verification Evidence** | `.specscore/rehearse/latest.json` (`RunReport`: `runner_version`, `git_sha`, `git_dirty`, `started_at`, `scenarios[]`) | `specscore/specscore-cli` (`HQ-4`) | Add `environment`, `build_id`, `inconclusive` status, and staleness evaluator |
| **DataTug Contextual Checks** | `datatug query run --format json`, `datatug compare --json`, `datatug reconcile --json` (exit codes `0/1/2/3`) | `datatug/datatug-cli` | Read-only Cockpit adapter displaying masked diff/reconcile summaries (zero raw PII) |
| **Local Execution Queue** | Unix-socket ConnectRPC `wb.daemon.v1.DaemonService` + 6 Ed25519-signed Cockpit actions | `sneat-dev/wb` | Extend closed typed-action set incrementally (never arbitrary shell from browser) |

### 5.3 Contextual Discovery & Opt-In Activation (`I9`, `22`)
Cockpit/Workbench discovers installed capabilities deterministically (checking binary on PATH, local repo markers like `specscore.yaml` / `.codegraph/` / `datatug.json`, or daemon status). When a capability is present but inactive, Cockpit offers an explicit opt-in prompt explaining exact permissions and data-sharing scope; declining persists quietly.

### 5.4 GitHub-First Discovery Onboarding Flow (`22`, `32`, `41`, Confirmed User Addition)
Onboarding delivers immediate value within ≤2 minutes without requiring local CLI setup upfront, while preserving full standalone/self-hosted parity (`4`):
1. **Zero-Friction Entry:** Read-only GitHub login in Hosted Cockpit (`cockpit.sneat.dev`, plus zero-login public `/explore`) — or direct local `wb cockpit` (reusing local clones & `gh` auth with zero cloud login).
2. **Bounded Repo Scan (`32`):** Scan recently active repositories first (selectable orgs, archived excluded by default) and deterministically detect manifests (`go.mod`, `package.json`, etc.), open PRs, CI status, and ecosystem markers (`specscore.yaml`/`spec/`, `.codegraph/`, DataTug files, `_tests/*.md`).
3. **Branches, PRs & Inferred Efforts/Tasks (`41`, `E21`):** Surface active/stale branches, failing/blocked PRs, and existing Specs Core `Plans`/`Tasks`; cluster related cross-repo branches/PRs into suggested Efforts/Tasks explicitly labeled **`inferred` with provenance** for user confirmation.
4. **Logical Project Suggestions (`30`, `ARG-09`):** Honor existing `specscore.yaml` `project.repositories` deterministically first, then infer candidate Logical Projects from org/name prefixes and cross-repo dependency edges (`go.mod`/`package.json`) with a 1-click *Accept / Edit* review (private by default, `14`/`26`).
5. **Development Stats + Optional CodeGrapher Slice (`I5`, `I13`):** Show actionable fleet stats (never individual rankings, `I13`) and offer a 1-click CodeGrapher symbol/ego-graph slice on 1–2 active repos (M2 Integrated MVP, gated on `GAP-01` auth fix).
6. **High-Leverage Trust & Bridge Elements:**
   - Instant **"Needs You" attention digest** (first 60 seconds, `19`).
   - Optional 1-command **Local Bridge** (`wb desk connect`, RFC 8628 `/connect`) unlocking unpushed local worktrees, running local AI agents, and machine CPU/RAM metrics.
   - **Contextual capability prompts (`I9`)** shown *only* when repo markers exist (Specs Core Relevant Specs, DataTug, Rehearse).
   - **Explicit privacy & trust summary** (*private by default; read-only scan; zero code/prompts synced without opt-in*).
   - **Guided low-risk first win** (*confirm one Project + pin one Effort*).

---

## 6. Data Ownership, Synchronization, Connectivity & Offline Resilience (`8`, `14`, `21`, `33–35`, `E20`)

| Data Domain | Authoritative Owner | Storage Mechanism | Sync & Conflict Rule |
|---|---|---|---|
| Code, branches, worktrees, commits | Git / Local OS | Git repos & `.worktrees/` | Read-only observed; never mutated without authorized action |
| Portable work definitions (Features, Plans/Efforts, Tasks, Decisions, ACs) | Specs Core-compatible files in Git | `spec/**/*.md` + `specscore.yaml` | Versioned in Git; deterministic merge drivers (`specscore-events`, `specscore-index`); Cockpit never silently overwrites dirty/diverged files |
| Local work logs, command runlogs, operation queue | Workbench (`wb`) | `<wbhome>/worklogs/`, `<wt>/.wb/local/run/events.jsonl`, atomic op `.json` | Local-first; privacy-reduced summary optionally published outbound |
| Agent session internals & transcripts | Originating agent harness | Harness-native storage | Never bulk-uploaded; only sanitized metadata, provenance IDs, and available token/cost summaries read |
| Coordination associations, saved repos, team space sharing | Hosted Cockpit (`sneat-co/desk`) or Local Cockpit | Local JSON/memory or Desk store (`HQ-5`: DALgo self-host path) | Explicit sharing scope (`private` default → `ShareSummary` → `ShareRepositories` → `ShareFull`); stale `observed_at` timestamps always shown |
| Code graph & verification evidence | CodeGrapher / Rehearse / DataTug | `.codegraph/*.db`, `.specscore/rehearse/latest.json`, INGR snapshots | Read-only projections; source provider re-generates on demand |

### 6.1 Offline & Hybrid Connectivity Model (`21`, `33`, `34`)
- **Standalone / Offline:** `wb` CLI + Local Cockpit (`127.0.0.1:8766`) + `specscore` + `codegrapher` + `datatug` operate with zero network dependency.
- **Hybrid Updates:** Local Cockpit uses 1m fingerprint-cached Git snapshotter + 2s/15s ETag `304` polling with `local | live-remote | cached` route badges and exponential backoff. Remote machines connect via outbound HTTPS (`wb desk`), Git state repo (`wb remote`), or hardened HTTP/SSH pull (`internal/cockpit/fleet/remote*.go`).

---

## 7. Execution, Security, Privacy & Cost Provenance (`5`, `20`, `24`, `26`, `39`, `M9`, `M11`)

### 7.1 Enforced Security Invariants (Grounded in Verified `wb` & `datatug` Controls)
1. **Authorization at Executing Boundary (`5`, `20`, `M9`):** Every browser-initiated action uses a closed typed action registry + two-phase preview + Ed25519-signed immutable snapshot bound to session and exact Git SHAs (`internal/cockpitaction`), re-verified at the daemon before execution. *Offline boundary (`ARG-08`):* `cockpitaction.Observe` currently requires GitHub `p.Remote` verification for Git-retire/PR actions; strictly local actions added later (e.g., local Rehearse runs) MUST implement an offline-safe local observation path. Local raw command execution requires out-of-tree `0600` admin opt-in (`~/.config/wb/daemon-raw-exec.json`).
2. **Loopback Hardening (`44`):** Bind strictly to `127.0.0.1` (`RequireLoopbackAddress`), enforce `Host` validation (`421` anti-DNS-rebinding), exact-Origin CORS, `Sec-Fetch-Site`, and dual-factor session auth (`HttpOnly; SameSite=Strict` port-scoped cookie + `#key=` header); keep admin/RPC channels on owner-only Unix socket.
3. **Immediate Security Remediation (`GAP-01`, `GAP-10`, `ARG-08`):** Remove `Origin`/`Referer` auth bypass in `code-grapher/server/internal/auth/auth.go` (constant-time token auth only), harden `sneat-dev/wb/hub/http.go` (`authorizedForCoverage` fail-closed + non-peer scope check + configurable `installationOpenerOrigin`), and retire/guard legacy `datatug updateUrlConfig` bypassing `secureread`.
4. **Read-Only DataTug & PII Protection (`I6`, `ARG-11`):** Contextual DataTug queries run through `pkg/secureread` (engine-level read-only hooks/tx rollback) + `pkg/labelguard` (`secret|financial|pii` masked to null, filtered out of `WHERE`/`ORDER BY`, never synced raw to Cockpit). *Verified engine boundary:* policy-enforced reads are currently refused on server DBs (Postgres/MySQL/Oracle/SQL Server) and native SQL is refused on labeled sources; Effort 008 targets structured TugQL and `compare`/`reconcile` within these verified bounds.
5. **Default-Private Team Sharing (`14`, `26`, `M10`, `ARG-06`):** Client-side privacy reduction runs on the developer's machine *before* upload (`deskpublish/reduce.go`: machine-wide `desk.Level` `repositories` vs `full` + local `TaskKey` hashing, Gitleaks secret scanning, chunk-safe credential redaction; server-side space `ShareLevel` adds `summary`). Per-resource/per-effort selective sync is tracked in `HQ-5b`.
6. **Prompt-Injection / Confused-Deputy Defense (`5`, `10`, `I12`):** Optional AI summaries or standup work-plan proposals MUST display exact concrete parameters for human review and NEVER auto-execute operations.
7. **Honest Cost & Resource Provenance (`24`, `M11`, `I13`):** Every metric records `(source: events|harness-estimated|unavailable, kind: api_equivalent|subscription|local_compute, period, units)`. Missing/subscription cost is explicitly `unavailable` — never `$0` and never fabricated. Individual developer rankings are forbidden.

---

## 8. Testing, Verification & Performance Baselines

- **Verification Tiers:**
  1. *Deterministic unit & contract tests* (`go test`, Vitest, `specscore spec lint`, OpenAPI/TypeSpec parity).
  2. *Security negative tests* (DNS rebinding `421`, forged Origin `403`, stale-SHA action refusal, unauthorized API access, PII masking `FIELD_PROTECTED`, privacy reduction leak checks).
  3. *Rehearse acceptance scenarios* (`specscore rehearse run --report-out .specscore/rehearse/latest.json`) proving end-to-end release gates.
  4. *Real dogfooding runs* on Sneat Dev repos with friction logged as findings (`R2`).
- **Performance Targets (Proposed — NOT Yet Measured Baselines):**
  - Handbook targets (≤2 min onboarding, ≤2 s initial Cockpit load, ≤5 s connected metrics freshness, <50 MB idle daemon RAM, <0.5% idle CPU, <100 ms simple `wb` CLI startup) remain **`proposed`** until verified by automated benchmarks in Effort 005. Notice local Cockpit currently polls every 15s steady-state and snapshots Git every 1m (so ≤5s freshness applies specifically to live machine metrics / connected push, not full-fleet Git rescans).
