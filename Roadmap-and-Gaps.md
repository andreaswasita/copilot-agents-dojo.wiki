# Roadmap & Gaps

What's shipped, what's missing, and where the dojo is heading. This page is both a status tracker and an open call for contributions.

> **Last refreshed:** 2026 Q2 — incorporates the kata/waza/kumite/dō reorg, the 5 specialized agents, the CLI Skill Marketplace, and a competitive review against peer projects (ATV-StarterKit, obra/superpowers, EveryInc/compound-engineering).

---

## Where We Are Today

The dojo has grown well past "framework prototype." It now ships:

- ✅ **22 skills** organized as a martial-arts progression
  - 6 **Core Kata** — `plan-before-code`, `subagent-strategy`, `self-improvement`, `verify-before-done`, `demand-elegance`, `autonomous-bug-fix`
  - 7 **Flow Waza** — `brainstorming`, `using-git-worktrees`, `executing-plans`, `requesting-code-review`, `receiving-code-review`, `finishing-a-development-branch`, `dispatching-parallel-agents`
  - 6 **Practical Kumite** — `code-review`, `refactoring`, `test-writing`, `pr-workflow`, `debugging`, `codebase-onboarding`
  - 3 **Meta Dō** — `skill-creator`, `writing-skills`, `using-superpowers`
- ✅ **5 specialized agent personas** in `agents/` (architect, security-engineer, software-engineer, technical-program-manager, test-engineer)
- ✅ **Mandatory 8-step pipeline:** `BRAINSTORM → WORKTREE → PLAN → EXECUTE → TEST → REVIEW → FINISH → LEARN`
- ✅ **CLI Skill Marketplace** (`cli/`) — Python-based interactive picker, profiles, generator, scanner
- ✅ **Helper scripts** — `init.sh`, `verify.sh`, `lesson-updater.sh`
- ✅ **GitHub Action enforcement** — `dojo-enforce.yml` blocks PRs that skip the workflow
- ✅ **Multi-stack code standards** — TS, Python, Java, Go, .NET in `copilot-instructions.md`
- ✅ **Self-improvement loop** — lesson YAML, 3+ pattern detection, amendment proposals
- ✅ **Skill spec + template** for community contributions

This puts us at roughly **feature-parity with the "Starter" preset** of larger meta-frameworks like ATV, with a tighter mental model and zero binary dependencies.

---

## Strategic Themes for the Next Cycle

After reviewing the field (notably ATV-StarterKit, obra/superpowers, and EveryInc's Compound Engineering), four themes emerge as the highest-leverage investments. Gaps on this page are organized by theme, not just by file.

### Theme 1 — **Frictionless Adoption**
Dropping files into a repo is fine for early adopters; mainstream adoption needs one command. The Python CLI is a start, but it's not what most teams reach for first.

### Theme 2 — **Discoverability of Skills**
ATV's `/ce-brainstorm`, `/gstack-review` slash commands win on UX because the user *sees* the skill. Our auto-activation is elegant but invisible — users don't know what's available unless they read `skills.md`.

### Theme 3 — **Closing the Verify Loop with the Browser**
Our `verify-before-done` and `test-writing` skills stop at unit tests / CLI assertions. Real production verification needs a browser layer. ATV ships `agent-browser`; we ship nothing for that step.

### Theme 4 — **Compounding Knowledge**
The lesson loop works but is still mostly manual. To scale beyond a single repo, lessons need to flow between repos and across teams.

---

## Active Gaps & Planned Work

### 🚀 Theme 1 — Frictionless Adoption

#### 1.1 One-command installer (npm + binary)
**Status:** Python CLI exists but requires `pip install`.
**Goal:** `npx copilot-dojo init` works on a clean machine with zero pre-reqs (no Python, no Go).
**Tasks:**
- Publish `copilot-dojo` (or `agents-dojo`) on npm as a thin wrapper that downloads a platform-specific binary.
- Compile the installer once (Go, Bun-compiled JS, or Rust — TBD) and ship via GitHub Releases.
- Add `--guided` TUI for interactive stack/preset selection (mirrors ATV's UX).
- Add `uninstall` with checksum-based preservation of user-modified files.

#### 1.2 Stack auto-detection
**Status:** None — user manually edits `copilot-instructions.md`.
**Goal:** Detect `package.json`, `pyproject.toml`, `pom.xml`, `go.mod`, `*.csproj`, `Gemfile`, etc., and pre-select the right "Code Standards" block.
**Tasks:**
- Add `cli/dojo_cli/scanner.py` heuristics for each major stack (already partially there — extend it).
- Generate a stack-specific `copilot-instructions.md` instead of the multi-stack mega-file.

#### 1.3 Preset tiers
**Status:** All 22 skills install together; new users are overwhelmed.
**Goal:** Three tiers analogous to ATV: **Starter** (6 kata only), **Pro** (kata + waza + kumite = 19), **Full** (everything + agents + future browser layer).
**Tasks:**
- Define tier metadata in `skills.md` frontmatter or a new `tiers.yml`.
- Have the CLI install only the selected tier.

---

### 🔍 Theme 2 — Discoverability

#### 2.1 Slash-command surface for skills
**Status:** Skills auto-activate via Copilot's discovery; users can't easily list/invoke them.
**Goal:** Each skill exposes a slash command (`/dojo-plan`, `/dojo-review`, `/dojo-verify`, `/dojo-debug`, …) so users can invoke explicitly.
**Tasks:**
- Add a `slash:` field to SKILL.md frontmatter.
- Generate a `.github/prompts/` folder of `.prompt.md` files (Copilot's native slash-command format) from skills.
- Add `/dojo-help` that lists all available slash commands grouped by belt level.

#### 2.2 In-repo skill catalog page
**Status:** `skills.md` is a flat index; no per-skill landing.
**Goal:** Auto-generate a `docs/skills/` site (mkdocs or just markdown) from SKILL.md frontmatter, with examples, related skills, and "when not to use."

#### 2.3 VS Code extension (stretch)
**Goal:** A sidebar showing which skills are active in the current session, with one-click "load skill into context."

---

### 🌐 Theme 3 — Verify Loop with Browser & E2E

#### 3.1 `browser-verify` skill (NEW)
**Status:** Missing entirely.
**Goal:** A Practical Kumite skill that wraps Playwright (or similar) to drive an actual browser as part of `verify-before-done`.
**Tasks:**
- Add `skills/browser-verify/SKILL.md` with snapshot-based interaction patterns (inspired by Vercel's `agent-browser`).
- Bundle a `scripts/browser-check.sh` that boots a headless browser, runs a test scenario, captures a screenshot, and writes the result to `tasks/verify-report.md`.
- Wire into `verify.sh` as an optional gate.

#### 3.2 `e2e-test-writing` skill (NEW)
**Goal:** Companion to `test-writing` for end-to-end / integration tests, with the same RED-GREEN-REFACTOR discipline but covering page objects, fixtures, network mocking.

#### 3.3 `production-smoke-check` skill (NEW)
**Goal:** Post-deploy verification — hit the deployed URL, assert key paths return 2xx, capture timing, log to lessons.

---

### 🧠 Theme 4 — Compounding Knowledge

#### 4.1 Cognee-style automated observation
**Status:** Manual lesson logging.
**Goal:** Agents auto-scan their own output/errors after each turn and append candidate lessons.
**Tasks:**
- New skill `skills/lesson-harvesting/SKILL.md` instructing the agent to append a lesson whenever a correction occurs.
- `scripts/lesson-graph.sh` to convert `lessons.md` into a queryable YAML graph (lessons → rules → disciplines).
- Optional sqlite backend for repos with 100+ lessons.

#### 4.2 Cross-repo lesson sharing
**Status:** Lessons stay in the repo where they were learned.
**Goal:** Opt-in publishing of anonymized lessons to a central dojo-lessons registry that other repos can subscribe to.
**Tasks:**
- Define a portable lesson schema (subset of current YAML).
- Build `dojo lessons publish` / `dojo lessons subscribe` CLI commands.
- Privacy by default — strip file paths, repo names, snippets.

#### 4.3 Effectiveness scoring
**Status:** Amendments are proposed but never measured post-merge.
**Goal:** Track pre/post-fix error counts per rule; auto-revise or remove rules that don't reduce occurrences.
**Tasks:**
- `scripts/metrics-report.sh` — generate per-rule effectiveness scores.
- Add `effectiveness:` field to lessons graph.
- A/B mode in the CLI: install a skill in repo-A, omit in repo-B, compare error rates.

---

## Smaller, Always-Open Gaps

These are good first contributions and don't depend on the strategic themes above.

### Additional reusable scripts

| Script | Purpose | Priority |
|--------|---------|----------|
| `scripts/metrics-report.sh` | Lesson dashboards from `lessons.md` | High |
| `scripts/skill-lint.sh` | Validate every `SKILL.md` against the spec | High |
| `scripts/lesson-graph.sh` | Export lessons to queryable graph | Medium |
| `scripts/amendment-apply.sh` | Auto-apply proposed amendments with rollback | Medium |
| `scripts/wiki-sync.sh` | Diff repo state vs wiki, fail CI if drift | **Medium (NEW)** |
| `scripts/context-budget.sh` | Estimate context window cost of active skills | Low |
| `scripts/skill-test.sh` | Automated skill effectiveness testing | Low |

### More agent personas

Currently 5 (`architect`, `security-engineer`, `software-engineer`, `technical-program-manager`, `test-engineer`).
**Wanted:** `devops-engineer`, `sre`, `data-engineer`, `ml-engineer`, `frontend-engineer`, `accessibility-specialist`, `technical-writer`.

### More language/stack examples

Have: TS, Python, Java, Go, .NET.
**Wanted:** Rust (cargo + clippy), Ruby (RSpec + RuboCop), Kotlin (Spring + Gradle), Swift (XCTest + SwiftUI), PHP (PHPUnit + Laravel), Elixir (ExUnit + Phoenix).

### Production-grade GitHub Actions

- Full test runner integration (run `npm test` / `pytest` / `go test`, not just file checks).
- Skill linting on every PR.
- Lesson-metrics PR comment bot (new patterns, amendments due).
- Auto-labeling PRs by discipline (`needs-plan`, `needs-tests`, `needs-review`).
- Wiki-drift check (Theme 2.2 dependency).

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

---

## Architectural Decisions (Updated)

### Why YAML in Markdown (not a database)?
**Still valid for Starter/Pro tiers.** Once we hit Theme 4.2 (cross-repo lesson sharing), a sqlite or graph backend becomes worth it for the **Full** tier. The starter experience stays markdown-only.

### Scripts vs CLI?
**Both, now.** Bash scripts remain the zero-dependency baseline. The Python CLI in `cli/` is the on-ramp for users who want guided install / marketplace browsing. The planned Theme 1.1 binary installer adds a third option for users who don't want Python at all.

### Why no browser automation today?
Historical: keep the dojo dependency-free. Strategic: the verify loop is incomplete without it. Theme 3 closes this — but as an **opt-in skill**, never a baseline requirement.

---

## Competitive Position

| Capability | Dojo today | After this roadmap | Peers |
|---|---|---|---|
| Drop-in markdown skills | ✅ | ✅ | obra/superpowers, ATV |
| Mandatory pipeline | ✅ 8-step | ✅ + slash commands | ATV (`/ce-*`) |
| Self-improvement loop | ✅ markdown | ✅ + graph + cross-repo | ATV (`docs/solutions/`) |
| One-command install | ⚠️ Python CLI | ✅ `npx` + binary | ATV (`npx atv-starterkit`) |
| Stack auto-detection | ❌ | ✅ | ATV |
| Preset tiers | ❌ | ✅ Starter/Pro/Full | ATV |
| Slash-command surface | ❌ | ✅ | ATV |
| Browser/E2E verification | ❌ | ✅ opt-in skill | ATV (`agent-browser`) |
| CI enforcement | ✅ | ✅ + drift check | unique strength |
| Specialized agents | ✅ 5 | ✅ 10+ | ATV (29) |
| Zero-dependency baseline | ✅ | ✅ (preserved) | unique strength |

The aim is **not** to become ATV. It's to keep our zero-dependency, hackable core *and* close the UX/verification gaps that currently push first-time users toward heavier alternatives.

---

## How to Contribute

See **[Contributing](Contributing)**. The most-wanted help right now:

1. **Theme 1.1 — npm installer** (high impact, well-scoped).
2. **`browser-verify` skill** (Theme 3.1) — anyone with Playwright experience.
3. **Stack examples** for Rust / Ruby / Kotlin.
4. **Slash-command generator** (Theme 2.1) — small, mechanical, big UX win.
5. **`scripts/skill-lint.sh`** — guard against spec drift as more skills land.

The north-star: make this the **reference repo** every Copilot user copies from when they want disciplined agents — without forcing them to adopt a 7 MB binary, 4 upstream projects, and a Bun runtime to get started.
