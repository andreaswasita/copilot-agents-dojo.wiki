# 🗺 Roadmap & Gaps

What's shipped, what's missing, and where the dojo is heading. This page is both a status tracker and an open call for contributions.

> **Canonical roadmap:** the board-reviewed, prioritized Now/Next/Later plan lives in [`docs/ROADMAP.md`](https://github.com/andreaswasita/copilot-agents-dojo/blob/main/docs/ROADMAP.md) in the repo. This wiki page is the narrative status tracker; `docs/ROADMAP.md` is the source of truth for sequencing and success metrics.

> **Last refreshed:** 2026-06-05 — incorporates the v1.1+ wave (PRs #14–#30): spec hardened to 0 violations, full CI rewrite into split required jobs (now **11 required checks** on `main`), `npx copilot-dojo init` installer, the one-command `curl … | bash` / `irm … | iex` bootstrap installer (PR #30), `@dojo/mcp-memory` smoke suite, gate-aware curator promotion, pytest harness for the traceability gate, self-improvement skill rewritten around observable checks, and a tag-driven npm publish workflow with sigstore provenance.

---

## Where We Are Today

The dojo is a working **v1.1** framework, not a prototype. Ground truth from the filesystem on `main`:

- ✅ **29 skill folders** = **25 in `skills/`** (always discoverable) + **4 in `optional-skills/`** (installed explicitly)
  - 8 **Core Kata** — `using-superpowers`, `plan-before-code`, `durable-work`, `subagent-strategy`, `self-improvement`, `verify-before-done`, `demand-elegance`, `autonomous-bug-fix`
  - 7 **Flow Waza** — `brainstorming`, `using-git-worktrees`, `executing-plans`, `requesting-code-review`, `receiving-code-review`, `finishing-a-development-branch`, `dispatching-parallel-agents`
  - 7 **Practical Kumite** — `code-review`, `refactoring`, `test-writing`, `pr-workflow`, `debugging`, `codebase-onboarding`, `requirements-elicitation`
  - 3 **Red-Thread (TOGAF)** — `derive-nfr-from-driver`, `derive-security-from-risk`, `traceability-gate` *(landed in PR #8)*
  - 4 **Meta Dō (optional)** — `writing-skills`, `using-mcp`, `calling-mcp-tools-via-subprocess`, `building-mcp-servers`
- ✅ **8 specialised agent personas** (was 5) — generalist `architect` + 3 TOGAF specialists (`business-architect`, `solution-architect`, `platform-architect`) + `security-engineer`, `software-engineer`, `technical-program-manager`, `test-engineer`. Single source of truth in `agents/registry.yaml`; `verify.sh` blocks drift.
- ✅ **Mandatory 8-step pipeline** — `BRAINSTORM → WORKTREE → PLAN → EXECUTE → TEST → REVIEW → FINISH → LEARN`
- ✅ **Single gate** — `scripts/verify.sh` with `spec / plan / tests / actions / traceability / all` modes (default `all`); Windows parity via `scripts/run-checks.ps1`
- ✅ **Single sources of truth** — `skills.md` ← `SKILL.md` frontmatter; `agents/registry.yaml` ← persona briefs; `cli/dojo_cli/registry.py` ← CLI commands; `.dojo/bundled-manifest.txt` ← curator provenance
- ✅ **Self-improving curator (v1.1)** — `active → stale → archived` state machine, per-run audit trail, tar.gz backups with rollback (rollback itself is reversible), idle-gated trigger, three-layer provenance guard
- ✅ **Memory Vault + MCP Memory Server + Time Machine** — see **[Memory Vault](Memory-Vault)**, **[MCP Memory Server](MCP-Memory-Server)**, **[Time Machine](Time-Machine)**
- ✅ **Red-Thread TOGAF traceability** — schema, derivation skills, gate, RTM generator, 3 TOGAF personas. See **[Red-Thread Traceability](Red-Thread-Traceability)**.
- ✅ **CLI Skill Marketplace** (`cli/`) — Python-based interactive picker, profiles, generator, scanner
- ✅ **Cache-aware self-improvement** — `lesson-updater.sh` defers SKILL.md mutations to session boundaries by default
- ✅ **Multi-instance profiles** under `~/.dojo/profiles/<name>/`
- ✅ **Multi-stack code standards** — TS, Python, Java, Go, .NET in `copilot-instructions.md`
- ✅ **GitHub Action enforcement** — `dojo-enforce.yml`, **11 required checks** on `main` (CodeQL, 3 × Analyze, Action SHA-pinning, Spec invariants, Red-Thread traceability, Traceability tests, Installer tests, MCP memory tests, Plan sanity) — no informational jobs remain
- ✅ **`npx copilot-dojo init`** zero-install bootstrap (`control-plane/packages/installer/`) — 6 presets, dry-run, GitHub-ref pinning, reversible installs via `.dojo/installer-backups/<utc-ts>/`
- ✅ **Tag-driven npm release workflow** — `.github/workflows/release-copilot-dojo.yml`; pushes to `copilot-dojo-v*.*.*` publish with sigstore provenance (`id-token: write` + `npm publish --provenance --access public`)

---

## Strategic Themes for the Next Cycle

Four themes remain the highest-leverage investments, partly carried over from the Q2 review (ATV-StarterKit, obra/superpowers, Compound Engineering) and partly emerging from v1.1.

### Theme 1 — **Frictionless Adoption** *(largely shipped)*
`npx copilot-dojo init` landed in PR #22; preset tiers ship as `lean / tdd-focus / code-review-focus / onboarding / requirements-first / full-dojo`; the npm publish workflow landed in PR #29. **Remaining:** cut the first registry release (needs `NPM_TOKEN` secret or trusted-publishing setup), and add stack auto-detection so the right code-standards block is pre-selected.

### Theme 2 — **Discoverability of Skills**
ATV's `/ce-brainstorm`, `/gstack-review` slash commands win on UX because the user *sees* the skill. Our auto-activation is elegant but invisible.

### Theme 3 — **Closing the Verify Loop with the Browser**
`verify-before-done` and `test-writing` stop at unit tests / CLI assertions. Real production verification needs a browser layer; we ship nothing for that step.

### Theme 4 — **Compounding Knowledge Across Repos**
The Memory Vault + MCP server now make the loop *queryable* within a repo. Cross-repo lesson sharing is still missing.

### Theme 5 — **Closing the Red-Thread Loop** *(shipped — see "Recently Closed")*
Gate-aware curator promotion landed in PR #19; pytest harness for `verify-traceability.sh` landed in PR #20; the 20 pre-existing spec violations were cleared in PR #16 and `Spec invariants` is now a required check. The loop the blog ends on is now closed in code.

---

## Active Gaps & Planned Work

### 🚀 Theme 1 — Frictionless Adoption

#### 1.1 One-command installer ✅ **shipped — PR #22 / PR #29 / PR #30**
Two install paths now ship. **`curl … | bash` / `irm … | iex`** (root `install.sh` / `install.ps1`, PR #30): no clone, no Python — fetches a tarball/zip and merge-copies the dojo-owned trees, idempotent and provenance-aware via `.dojo/install-manifest.txt`, finishes with a `verify.sh spec` health gate. **`npx copilot-dojo init`** (PR #22) now resolves from the **npm registry** — `copilot-dojo` 0.1.0 was published with sigstore provenance via the tag-driven workflow (PR #29 + tag `copilot-dojo-v0.1.0`, N1). **Remaining work:**
- Set repo secret `NPM_TOKEN` (or claim the package on npm and configure trusted publishing), then `git tag copilot-dojo-v0.1.0 && git push --tags` to cut the first release
- Once on the registry, document `npx copilot-dojo init` (today: `npx github:andreaswasita/copilot-agents-dojo`)

#### 1.2 Stack auto-detection
**Status:** None — user manually edits `copilot-instructions.md`.
**Goal:** Detect `package.json`, `pyproject.toml`, `pom.xml`, `go.mod`, `*.csproj`, `Gemfile`, etc. and pre-select the right "Code Standards" block.
**Tasks:**
- Extend `cli/dojo_cli/scanner.py` heuristics per stack
- Emit a stack-specific `copilot-instructions.md` instead of the multi-stack mega-file
- Optionally surface the same detection in the new `copilot-dojo` installer

#### 1.3 Preset tiers ✅ **shipped — PR #22**
Installer ships 6 presets today (`lean`, `tdd-focus`, `code-review-focus`, `onboarding`, `requirements-first`, `full-dojo`). The `custom` interactive multi-select preset is a v2 follow-up.

---

### 🔍 Theme 2 — Discoverability

#### 2.1 Slash-command surface for skills
**Status:** Skills auto-activate via Copilot's discovery; users can't easily list/invoke them.
**Goal:** Each skill exposes a slash command (`/dojo-plan`, `/dojo-review`, `/dojo-verify`, `/dojo-debug`, …).
**Tasks:**
- Add a `slash:` field to SKILL.md frontmatter
- Generate a `.github/prompts/` folder of `.prompt.md` files from skills
- Add `/dojo-help` listing all commands grouped by belt level

#### 2.2 In-repo skill catalog page
**Status:** `skills.md` is a flat index; no per-skill landing.
**Goal:** Auto-generate `docs/skills/` (mkdocs or pure markdown) from SKILL.md frontmatter with examples, related skills, and "when not to use."

#### 2.3 VS Code extension (stretch)
A sidebar showing active skills in the current session with one-click "load skill into context."

---

### 🌐 Theme 3 — Verify Loop with Browser & E2E

#### 3.1 `browser-verify` skill (NEW)
**Status:** Missing entirely.
**Goal:** A Practical Kumite skill wrapping Playwright as part of `verify-before-done`.
**Tasks:**
- `skills/browser-verify/SKILL.md` with snapshot-based interaction patterns
- `scripts/browser-check.sh` — boots headless browser, runs scenario, captures screenshot, writes `tasks/verify-report.md`
- Wire into `verify.sh` as an optional gate

#### 3.2 `e2e-test-writing` skill (NEW)
Companion to `test-writing` for end-to-end / integration tests with the same RED-GREEN-REFACTOR discipline.

#### 3.3 `production-smoke-check` skill (NEW)
Post-deploy verification — hit the deployed URL, assert key paths return 2xx, capture timing, log to lessons.

---

### 🧠 Theme 4 — Compounding Knowledge

**Closed since Q2:** the Memory Vault, MCP Memory Server, and Time Machine collectively land the *in-repo* knowledge-graph layer described in the old Theme 4. The remaining items are now about going **cross-repo**.

#### 4.1 Cross-repo lesson sharing
**Status:** Lessons stay in the repo where they were learned.
**Goal:** Opt-in publishing of anonymised lessons to a central dojo-lessons registry that other repos can subscribe to.
**Tasks:**
- Portable lesson schema (subset of current YAML)
- `dojo lessons publish` / `dojo lessons subscribe` CLI commands
- Privacy by default — strip file paths, repo names, snippets

#### 4.2 Effectiveness scoring
**Status:** Amendments are proposed but never measured post-merge.
**Goal:** Track pre/post-fix error counts per rule; auto-revise or remove rules that don't reduce occurrences.
**Tasks:**
- `scripts/metrics-report.sh` per-rule effectiveness scores
- `effectiveness:` field on lessons
- A/B mode in the CLI

#### 4.3 Cognee-style automated observation
**Status:** Manual lesson logging.
**Goal:** Agents auto-scan their own output/errors after each turn and append candidate lessons.
**Tasks:**
- `skills/lesson-harvesting/SKILL.md` — instruct the agent to append a lesson whenever a correction occurs
- `scripts/lesson-graph.sh` — convert `lessons.md` into a queryable YAML graph
- Optional sqlite backend for repos with 100+ lessons

---

### 🧵 Theme 5 — Closing the Red-Thread Loop ✅ **shipped**

#### 5.1 Gate-aware curator promotion ✅ **PR #19**
`scripts/curator.sh transition` now runs the verifier hook declared in each skill's frontmatter before promoting candidate → active. `derive-nfr-from-driver` and `derive-security-from-risk` point at `scripts/verify-traceability.sh`.

#### 5.2 Pytest smoke for `verify-traceability.sh` ✅ **PR #20**
Pytest harness covers happy path, broken cycle, missing parent, unratified leaf, and illegal cross-layer link fixtures. Promoted to a required CI check in PR #23 (now `Traceability tests`).

#### 5.3 Fix the pre-existing non-conforming skills ✅ **PR #16**
All 20 spec-checker failures + 5 warnings on `main` cleared. `Spec invariants` is now a required CI check (promoted in PR #17) and runs in strict `--check` mode where warnings are fatal.

---

## Smaller, Always-Open Gaps

Good first contributions, independent of strategic themes.

### Additional reusable scripts

| Script | Purpose | Priority |
|--------|---------|----------|
| `scripts/metrics-report.sh` | Lesson dashboards from `lessons.md` | High |
| `scripts/skill-lint.sh` | Per-file validator (extracted from `verify.sh` for CLI use) | High |
| `scripts/wiki-sync.sh` | Diff repo state vs wiki, fail CI if drift | High |
| `scripts/lesson-graph.sh` | Export lessons to queryable graph | Medium |
| `scripts/amendment-apply.sh` | Auto-apply proposed amendments with rollback | Medium |
| `scripts/context-budget.sh` | Estimate context window cost of active skills | Low |
| `scripts/skill-test.sh` | Automated skill effectiveness testing | Low |

### More agent personas

Currently 8 (`architect`, `business-architect`, `solution-architect`, `platform-architect`, `security-engineer`, `software-engineer`, `technical-program-manager`, `test-engineer`).

**Wanted:** `devops-engineer`, `sre`, `data-engineer`, `ml-engineer`, `frontend-engineer`, `accessibility-specialist`, `technical-writer`.

### More language/stack examples

Have: TS, Python, Java, Go, .NET.
**Wanted:** Rust (cargo + clippy), Ruby (RSpec + RuboCop), Kotlin (Spring + Gradle), Swift (XCTest + SwiftUI), PHP (PHPUnit + Laravel), Elixir (ExUnit + Phoenix).

### Repo hygiene

- ✅ **Branch protection on `main`** — enforced with **11 required checks** (no direct commits, no merge without green CI). Every job in `dojo-enforce.yml` is required; no informational jobs remain.
- ✅ **`Spec invariants` runs in `--check` mode** — warnings are fatal (PR #17).
- ✅ **Action SHA-pinning enforced** — `verify.sh actions` blocks unpinned `uses:` lines; checked in CI on every PR.
- **GitHub Discussions** are off — natural home for "should X be a skill?" Q&A
- **CODEOWNERS** is missing — every PR currently has no auto-reviewer
- **Stale remote branch** — `feat/v1.1-self-improving-curator` merged via #5; safe to delete
- **README skill badge** says `26` — actual is `29` (25 + 4 optional)

### Production-grade GitHub Actions

- Full test runner integration (`npm test` / `pytest` / `go test`, not just file checks)
- Skill linting on every PR
- Lesson-metrics PR comment bot
- Auto-labeling PRs by discipline (`needs-plan`, `needs-tests`, `needs-review`)
- Wiki-drift check (Theme 2.2 dependency)

---

## Recently Closed

| Item | Closed in |
|------|-----------|
| Six Disciplines + Practical Skills baseline | v0.1 |
| Multi-stack code standards | v0.2 |
| Helper scripts + GitHub Action enforcement | v0.3 |
| Reorg into kata/waza/kumite/dō (22 skills) | v0.4 |
| 5 specialized agent personas | v0.4 |
| 8-step BRAINSTORM→…→LEARN pipeline | v0.5 |
| CLI Skill Marketplace (Python) | v0.5 |
| Conflict-resolution protocol for parallel subagents | v0.5 |
| Obsidian-compatible memory vault + link graph | PR #3 |
| MCP Memory Server (`@dojo/mcp-memory`, 10 tools) | PR #3 |
| Control Plane UI + Time Machine | PR #3 |
| Spec v1 + single gate (`verify.sh`) + tier reorg | v1.0 / PR #4 |
| `tasks/board/` durable per-task files + roll-up | v1.0 / PR #4 |
| `.dojo/` per-clone state, telemetry, profiles | v1.0 / PR #4 |
| Persona registry single-source-of-truth + drift check | v1.0 / PR #4 |
| Self-improving curator — state machine, backups, audit trail, manifest, idle tick | v1.1 / PR #5 |
| `skill-creator` retired and folded into `writing-skills` | v1.0 |
| TOGAF red-thread traceability — schema, derivation skills, gate, RTM, 3 TOGAF personas | PR #8 |
| CI rewrite into split, gradable jobs | PR #15 |
| Clear 20 pre-existing spec violations + 5 warnings | PR #16 |
| Promote `Spec invariants` to required check (with `--check` strict mode) | PR #17 |
| Gate-aware curator promotion via verifier hook (Theme 5.1) | PR #19 |
| Pytest harness for `verify-traceability.sh` (Theme 5.2) | PR #20 |
| `npx copilot-dojo init` zero-install installer with 6 presets (Theme 1.1 / 1.3) | PR #22 |
| Promote `Traceability tests` to required check | PR #23 |
| Promote `Installer tests` to required check | PR #24 |
| Rewrite self-improvement Verification section around observable checks | PR #25 |
| Promote `Plan sanity` to required + Task Plan Policy (canonical-repo detection) | PR #26 |
| `@dojo/mcp-memory` 26-test vitest smoke suite (hermetic) | PR #27 |
| Promote `MCP memory tests` to required — every CI job now required | PR #28 |
| Tag-driven npm publish workflow with sigstore provenance | PR #29 |
| One-command `curl … \| bash` / `irm … \| iex` bootstrap installer (`install.sh` / `install.ps1`) | PR #30 |
| Traceability gate strict-mode green — `requirements/sample/` teaching-fixture exemption (N2) | PR #65 |
| Skill smoke-tests restored in `verify.sh` — runs top-level `tests/` + python3 fallback (N3) | PR #66 |
| First npm registry release — `copilot-dojo` 0.1.0 with sigstore provenance (`npx copilot-dojo init`) (N1) | PR #67 + tag `copilot-dojo-v0.1.0` |
| Dependabot triage — pytest pinned `8.3.3 → 9.0.3` (107 tests green, rationale in `tests/requirements-dev.txt`) (N4) | PR #21 + PR #70 |
| Doc & badge hygiene — README/CLI metadata reconciled to generated `skills.md` (32 skills = 28 + 4), version badge 1.2, broken `--ref v1.1` → `v1.0.0` (N5) | PR #70 |

---

## Architectural Decisions (still valid)

### Why YAML in Markdown (not a database)?
Still valid for **Starter** and **Pro** tiers. Once Theme 4.1 (cross-repo lesson sharing) lands, a sqlite or graph backend becomes worth it for the **Full** tier. The starter experience stays markdown-only.

### Scripts vs CLI?
**Both.** Bash scripts remain the zero-dependency baseline. The Python CLI in `cli/` is the on-ramp for guided install. The planned Theme 1.1 binary installer adds a third option for users who don't want Python.

### Why no browser automation today?
Historical: keep the dojo dependency-free. Strategic: the verify loop is incomplete without it. Theme 3 closes this — as an **opt-in skill**, never a baseline requirement.

### Why TOGAF specifically for traceability?
TOGAF is the most widely recognised enterprise-architecture cascade; mapping the dojo's cascade onto Phases A–E gives it a vocabulary architects already speak. The implementation is **not** TOGAF-only — the schema is just `parent_ids` + `layer`, which works for any acyclic requirement hierarchy.

---

## Competitive Position

| Capability | Dojo today | After this roadmap | Peers |
|---|---|---|---|
| Drop-in markdown skills | ✅ | ✅ | obra/superpowers |
| Mandatory pipeline | ✅ 8-step | ✅ + slash commands |  |
| Self-improvement loop | ✅ vault + curator + MCP | ✅ + cross-repo |  |
| **Memory graph + Time Machine** | **✅ unique** | ✅ | — |
| **TOGAF red-thread traceability** | **✅ unique** | ✅ + curator integration | — |
| One-command install | ✅ `npx copilot-dojo init` | ✅ + on npm registry | ATV (`npx atv-starterkit`) |
| Stack auto-detection | ❌ | ✅ |  |
| Preset tiers | ✅ 6 presets in installer | ✅ + `custom` interactive picker | |
| Slash-command surface | ❌ | ✅ | |
| Browser/E2E verification | ❌ | ✅ opt-in skill |  |
| CI enforcement | ✅ 11 required checks | ✅ + wiki-drift check | unique strength |
| Specialized agents | ✅ 8 | ✅ 10+ | |
| Zero-dependency baseline | ✅ | ✅ (preserved) | unique strength |

The aim is to keep our zero-dependency, hackable core *and* close the UX/verification gaps that currently push first-time users toward heavier alternatives — while pulling further ahead on the two pieces nobody else ships (Memory + Red-Thread).

---

## How to Contribute

See **[Contributing](Contributing)**. **PR-first** is mandatory — direct commits to `main` are blocked by branch protection; every change must pass all 11 required checks. The most-wanted help right now:

1. **Cut the first npm release** (Theme 1.1 follow-up) — set `NPM_TOKEN` or claim the package via npm trusted publishing, then push `copilot-dojo-v0.1.0`
2. **`browser-verify` skill** (Theme 3.1) — anyone with Playwright experience
3. **Stack auto-detection** (Theme 1.2) — small, mechanical, high UX win
4. **Slash-command generator** (Theme 2.1) — small, mechanical, big UX win
5. **Cross-repo lesson sharing** (Theme 4.1) — the next big knowledge-graph step
6. **Stack examples** for Rust / Ruby / Kotlin
7. **Additional agent personas** — `devops-engineer`, `sre`, `data-engineer`, `ml-engineer`, `frontend-engineer`

The north-star: make this the **reference repo** every Copilot user copies from when they want disciplined agents — without forcing them to adopt a 7 MB binary, 4 upstream projects, and a Bun runtime to get started.
