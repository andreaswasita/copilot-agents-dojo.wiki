# Roadmap & Gaps

What's in the repo today, what's missing, and what's planned. This page is both a status tracker and a call for contributions.

---

## Current Status: ~90% Complete

The repo ships with a solid framework:

- ✅ Six Core Disciplines with full SKILL.md files
- ✅ Seven Practical Skills covering common workflows
- ✅ Skill specification and template for creating new skills
- ✅ Multi-stack code standards (TS, Python, Java, Go, .NET)
- ✅ Helper scripts (init, verify, lesson-updater)
- ✅ GitHub Actions enforcement workflow
- ✅ Self-improvement loop with lesson tracking and metrics
- ✅ Task management (todo.md + lessons.md)
- ✅ LICENSE and CONTRIBUTING.md
- ✅ Session-start lesson review in copilot-instructions.md
- ✅ Over-engineering guard in the Demand Elegance skill
- ✅ Zero hand-holding in the Autonomous Bug Fix skill
- ✅ Core Principles section in skills.md
- ✅ Subagent coordination with conflict resolution protocol
- ✅ Rollback strategies for failed fixes

---

## Active Gaps

### 1. Cognee-Style Automated Observation

**Status:** Partially implemented

**What exists:**
- Lesson-updater.sh scans for patterns at 3+ occurrences
- Lessons use YAML tags for queryability
- Metrics section in lessons.md

**What's missing:**
- **Automatic observation of agent runs** — Currently requires manual lesson logging after corrections. Ideally, agents would automatically scan output/errors after each run and append to lessons.
- **Graph-based storage** — YAML in markdown works but doesn't support relationship queries. A graph structure (even YAML-based) would enable "show me all lessons related to the `plan-before-code` discipline."
- **Pattern-based amendments with scoring** — Current detection is occurrence-count-based. More sophisticated pattern matching (semantic similarity across lessons, not just tag matching) would catch subtler patterns.

**Proposed approach:**
```yaml
# lessons-graph.yaml
nodes:
  - id: lesson-001
    type: lesson
    error_type: security-gap
    tags: [api, validation]
    linked_discipline: plan-before-code
    occurrences: 3
    effectiveness: null

  - id: rule-001
    type: rule
    source: lesson-001
    text: "Validate API input at boundaries"
    effectiveness: 0.85

edges:
  - from: lesson-001
    to: rule-001
    relationship: graduated-to
```

**Contribution opportunity:** Build a `scripts/lesson-graph.sh` that converts lessons.md to a queryable graph format.

---

### 2. Evaluation Metrics and Measurement

**Status:** Framework exists, implementation is basic

**What exists:**
- Metrics table in lessons.md (total lessons, patterns amended, recurring count)
- Amendment success rate concept

**What's missing:**
- **Pre/post-fix error counts** — Quantitative proof that a rule reduced mistakes
- **Mistake rate tracking over time** — Graph of error frequency per discipline per week
- **A/B comparison** — Compare agent performance with vs. without specific skills enabled
- **Automated metric reporting** — `scripts/metrics-report.sh` that generates a dashboard from lessons.md

**Proposed metrics-report.sh:**
```bash
#!/usr/bin/env bash
# Parse lessons.md and generate:
# - Total lessons by error_type (bar chart data)
# - Recurring patterns (3+) with trend
# - Amendment success rate
# - Time-to-resolution trends
# Output: markdown report or JSON for visualization
```

**Contribution opportunity:** Build the metrics-report script and define standard KPIs for agent performance.

---

### 3. Automated Amendment Proposals

**Status:** Basic pattern detection via lesson-updater.sh

**What exists:**
- Detects occurrences >= 3 and writes proposals

**What's missing:**
- **Automated rule drafting** — Currently just extracts the `rule` field. Could draft a fuller skill amendment with context.
- **Proposed/rollback workflow** — Cognee proposes changes and can roll them back. Current flow is detect → propose → manual merge. Add auto-apply with rollback.
- **Evaluation after apply** — After merging an amendment, track whether the pattern occurrence drops.

**Contribution opportunity:** Enhance lesson-updater.sh with rule drafting and add a `scripts/amendment-apply.sh` with rollback.

---

### 4. Additional Reusable Scripts

**Status:** Three core scripts exist

**What's missing:**

| Script | Purpose | Priority |
|--------|---------|----------|
| `scripts/metrics-report.sh` | Generate improvement dashboards | High |
| `scripts/skill-lint.sh` | Validate SKILL.md files against the spec | Medium |
| `scripts/lesson-graph.sh` | Export lessons to queryable graph | Medium |
| `scripts/amendment-apply.sh` | Auto-apply proposed amendments with rollback | Medium |
| `scripts/context-budget.sh` | Estimate context window usage of active skills | Low |
| `scripts/skill-test.sh` | Automated skill effectiveness testing | Low |

**Contribution opportunity:** Pick any script and implement it.

---

### 5. More Language/Stack Examples

**Status:** TS, Python, Java, Go, .NET covered

**What's missing:**
- **Rust** — cargo test, clippy, Rust-specific patterns
- **Ruby** — RSpec, RuboCop, Rails conventions
- **Kotlin** — JUnit 5, Spring Boot with Kotlin idioms
- **Swift** — XCTest, SwiftUI patterns
- **PHP** — PHPUnit, Laravel conventions
- **Elixir** — ExUnit, Phoenix patterns

**Contribution opportunity:** Add your stack's fighting style to copilot-instructions.md and this wiki.

---

### 6. Production-Grade GitHub Actions

**Status:** Basic enforcement exists

**What's planned:**
- **Full test runner integration** — Run project tests in CI, not just check file existence
- **Skill linting** — Validate all SKILL.md files match the spec on every PR
- **Lesson metrics CI** — Post a comment on PRs with lesson metrics (new patterns, amendments due)
- **Auto-labeling** — Label PRs based on disciplines involved (e.g., "needs-plan", "needs-tests")

---

## Architectural Decisions

### Why YAML in Markdown (not a database)?

**Decision:** Lessons are stored as YAML entries in `tasks/lessons.md`, not in a database.

**Rationale:**
- Zero dependencies — works in any repo
- Human-readable — anyone can review lessons
- Git-trackable — full commit history of the agent's learning
- Good enough for most teams — sophisticated graph queries are a future enhancement
- Agents can read/write markdown natively

**When to upgrade:** If you have 100+ lessons and need cross-session querying, migrate to the graph structure (see Gap #1).

### Why Scripts, Not a CLI Tool?

**Decision:** Simple bash scripts, not an installable CLI package.

**Rationale:**
- Zero install friction — bash is everywhere
- Easy to customize — edit the script for your needs
- Transparent — no hidden behavior, read the 50-line script
- Composable — pipe, chain, integrate into any CI system

**When to upgrade:** If the dojo grows to 10+ scripts with shared logic, consider packaging as a CLI tool.

---

## How to Contribute

See **[Contributing](Contributing)** for guidelines. Focus areas:

1. **Scripts** — Any of the planned scripts above
2. **Stack examples** — Add your language/framework
3. **Skill refinements** — Real-world lessons from using the dojo
4. **Automation** — GitHub Actions, linters, or tooling
5. **Documentation** — Wiki improvements, tutorials, worked examples

The goal: make this repo **the go-to reference** for every GitHub Copilot user setting up skills.md-based agent governance.
