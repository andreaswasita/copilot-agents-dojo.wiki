# 🗺 Roadmap

The strategic **Now / Next / Later** view for the board. This wiki page mirrors the
canonical [`docs/ROADMAP.md`](https://github.com/andreaswasita/copilot-agents-dojo/blob/main/docs/ROADMAP.md)
in the repo so the roadmap is navigable from the wiki sidebar.

> **Sources of truth.** [`docs/ROADMAP.md`](https://github.com/andreaswasita/copilot-agents-dojo/blob/main/docs/ROADMAP.md)
> is canonical for **sequencing and success metrics**; the engineering-level
> [Roadmap & Gaps](Roadmap-and-Gaps) page is the task-level source of truth for fine-grained gaps
> and good-first-issues. This page is the prioritized narrative that links the two.

> **Status:** Draft for board approval · **Owner:** CTO · **Horizon:** rolling 2-quarter
> **Baseline:** `main` @ PR #30 (one-command installer) · **Version:** v1.1 · **Last synced:** 2026-06-05

---

## Strategic Themes

| # | Theme | Why it matters | Primary horizon |
|---|-------|----------------|-----------------|
| T1 | **Distribution & frictionless adoption** | A framework only compounds if it spreads. The installer + publish pipeline exist; we have not shipped a registry release. | Now |
| T2 | **Discoverability of skills** | Auto-activation is elegant but invisible; users can't list/invoke skills. Hurts trust and adoption. | Next |
| T3 | **Closing the verify loop** | `verify-before-done` stops at unit tests; real verification needs browser/E2E/production smoke. | Next |
| T4 | **Compounding knowledge cross-repo** | In-repo memory loop is closed; lessons don't yet travel between repos. | Later |
| T5 | **Governance & supply-chain hardening** | The framework's credibility *is* its discipline. Keep the gate and supply-chain posture ahead of adoption. | Continuous |

---

## Now

**Current cycle — commit-ready, low risk.**

| Initiative | Theme | Deliverable | Depends on | Effort |
|---|---|---|---|---|
| **N1. Cut first npm registry release** | T1 | `copilot-dojo` published; `npx copilot-dojo init` works without `github:` ref | `NPM_TOKEN` secret or trusted publishing; tag `copilot-dojo-v0.1.0` | S |
| **N2. Resolve traceability gate strict-mode FAIL** | T5 | `verify.sh --check` green; exempt `requirements/sample/` teaching fixture from strict `ratified_by` assertion | none | S |
| **N3. Restore skill smoke-test coverage in gate** | T5 | `verify.sh` runs top-level `tests/` (currently only globs `skills/*/tests`, so 27 passing tests false-skip) | none | S |
| **N4. Triage dependabot PR #21** | T5 | Decide pytest `8.3.3 → 9.0.3`; merge or pin with rationale | CI green | S |
| **N5. Doc & badge hygiene** | T1 | README skill/persona badges match reality; fix stale cross-links; reference generated index instead of hardcoded counts | none | S |

**Exit criteria:** registry release live; `verify.sh --check` fully green; dependabot triaged; docs accurate.

---

## Next

**Following cycle — 1–2 sprints out.**

| Initiative | Theme | Deliverable | Depends on | Effort |
|---|---|---|---|---|
| **X1. Slash-command surface for skills** | T2 | `slash:` frontmatter field → generated `.github/prompts/*.prompt.md`; `/dojo-help` listing | spec bump | M |
| **X2. Stack auto-detection in installer/CLI** | T1/T2 | Detect `package.json`/`pyproject.toml`/`pom.xml`/`go.mod`/`*.csproj` → emit stack-specific `copilot-instructions.md` | scanner heuristics | M |
| **X3. `browser-verify` skill + `scripts/browser-check.sh`** | T3 | Playwright-backed verification step, optional gate in `verify.sh`, screenshot + `tasks/verify-report.md` | Playwright pin (supply-chain review) | M |
| **X4. In-repo skill catalog** | T2 | Auto-generated `docs/skills/` per-skill pages from SKILL.md frontmatter | X1 frontmatter | M |
| **X5. `scripts/wiki-sync.sh` drift check** | T5 | CI fails when repo state and wiki drift (counts/links) | none | S |

**Exit criteria:** skills are listable/invokable; installer adapts to the host stack; the verify loop covers a browser path; wiki drift is caught by CI.

---

## Later

**Strategic bets — validate before committing.**

| Initiative | Theme | Deliverable | Risk to retire first |
|---|---|---|---|
| **L1. Cross-repo lesson sharing** | T4 | `dojo lessons publish/subscribe`; anonymised portable lesson schema | Privacy/PII leakage; schema portability |
| **L2. Effectiveness scoring** | T4 | Per-rule pre/post error metrics; auto-revise low-value rules | Signal quality; measurement overhead |
| **L3. Automated lesson harvesting** | T4 | Agent auto-appends candidate lessons on correction; `lessons.md` → queryable graph | Noise/false positives; context cost |
| **L4. `e2e-test-writing` + `production-smoke-check` skills** | T3 | E2E discipline + post-deploy 2xx/timing smoke | Overlap with X3; environment access |
| **L5. VS Code extension** | T2 | Sidebar of active skills, one-click load | Maintenance surface vs. value |
| **L6. New personas & stacks** | T2 | `devops-engineer`, `sre`, `data-engineer`, `ml-engineer`, …; Rust/Ruby/Kotlin/Swift examples | Demand-driven; keep registry lean |

---

## Sequencing & Dependencies

```
NOW    N2 ─┐
       N3 ─┼─► verify.sh --check GREEN ──► (unblocks confident releases)
       N1 ─┘            │
       N4 ──────────────┘
       N5 (parallel, no deps)

NEXT   X1 ─► X4 (catalog needs slash/frontmatter)
       X2 (parallel)
       X3 ─► L4 (e2e/smoke extend browser-verify)
       X5 (parallel; pairs with WAS-13 wiki sync)

LATER  L1 ─ L2 ─ L3  (knowledge-graph cluster, sequence after T4 schema lands)
       L5, L6 demand-gated
```

**Critical path to a credible public launch:** N1 → N2/N3 (green gate) → X1 (discoverability) → X3 (verify loop). Everything else is parallelizable or demand-gated.

---

## Success Metrics

| Theme | Leading indicator | Target (this horizon) |
|---|---|---|
| T1 Distribution | npm weekly installs; `init` runs | First release live; >0 external installs |
| T1 Distribution | Time-to-first-green-PR in a fresh repo | < 30 min from `init` |
| T2 Discoverability | % skills invokable via slash command | 100% of core/practical tier |
| T2 Discoverability | `/dojo-help` usage in sessions | Adopted in onboarding docs |
| T3 Verify loop | Skills with a browser/E2E verification path | ≥ 1 shipped (`browser-verify`) |
| T4 Knowledge | Lessons shared cross-repo | Schema + 1 publish/subscribe round-trip |
| T5 Governance | Required CI checks green on `main` | 11/11, `verify.sh --check` clean |
| T5 Governance | Unpinned Actions / unbounded deps | 0 (enforced by gate) |

---

## Risks & Constraints

**Supply-chain policy (from `AGENTS.md`, adopted after the litellm & Shai-Hulud incidents) is binding on every roadmap item:**

- **GitHub Actions** — pin to commit SHA + version comment (`uses: actions/checkout@<sha>  # v4`). `dojo-enforce.yml` fails the build on unpinned `uses:`.
- **PyPI / npm deps** — `>=floor,<next_major`; bare `>=X.Y.Z` without a ceiling is rejected at review. Lockfiles committed.
- **Shell binaries** — document expected version in Prerequisites.
- New surfaces (Playwright for X3, any npm publish tooling) must clear this policy **before** landing.

**Other constraints & risks:**

- **Canonical scaffold guard** — `tasks/todo.md` must stay in scaffold form; the `Plan sanity` required check blocks PRs that replace it with a real plan. Roadmap work plans live in PR descriptions / issues, never in `tasks/todo.md`.
- **Cache-aware mutations** — changes to skills, `skills.md`, or `copilot-instructions.md` invalidate Copilot's prompt cache; default to deferred invalidation (`--now` only when correctness requires it).
- **Distribution gating (N1)** — first npm release needs `NPM_TOKEN` or trusted publishing; this is an org/secret action outside code.
- **Scope creep on personas/stacks (L6)** — keep `agents/registry.yaml` lean; add personas on demonstrated demand, not speculatively.
- **Verify-loop overlap (X3 ↔ L4)** — sequence E2E/smoke after `browser-verify` to avoid duplicate Playwright surfaces.

---

## Governance

- This roadmap is a **proposal pending board approval** (per WAS-14). No item below NOW is committed work until the board approves.
- On approval, the project lead decomposes NOW initiatives into tracked issues and delegates to CTO / Architect / specialist personas.
- Revisited each cycle; "Recently Closed" items graduate to the wiki's [Roadmap & Gaps](Roadmap-and-Gaps) history table.

---

> **Drift note.** This page and `docs/ROADMAP.md` are baselined at PR #30; `main` has since advanced.
> When re-baselining, update both together and run `scripts/wiki-sync.sh` (X5) once it lands.
