# Copilot Agents Dojo 🥋

**Your AI agents are untrained. Time to put them through the dojo.**

Most teams using GitHub Copilot agents let them run wild — no discipline, no form, no kata. Drop a prompt, hope for the best, clean up the wreckage. That's not engineering. That's sparring with a blindfold on.

**Copilot Agents Dojo** is a meta-framework of **modular skills**, helper scripts, and automation that turn reckless AI coding agents into disciplined black belts. Each skill is a self-contained folder with a `SKILL.md` file — portable, composable, and easy to extend to *any* repository, *any* language, *any* stack.

> This is the **reference repository** for anyone setting up `skills.md`-based agent governance with GitHub Copilot. Fork it, copy what you need, train your agents.

> **⚠️ This is NOT a Python package or library.** It's a drop-in framework of markdown files, shell scripts, and templates. You adopt it by **copying files into your repo** — no `pip install`, no `npm install`, no build step. Copilot agents auto-discover the skills from your repo's filesystem. An optional [CLI Skill Marketplace](CLI-Skill-Marketplace) is available inside `cli/` for interactive skill selection.

---

## Wiki Navigation

| Page | Description |
|------|-------------|
| **[Getting Started](Getting-Started)** | Install the dojo in your repo in 5 minutes |
| **[CLI Skill Marketplace](CLI-Skill-Marketplace)** | Interactive CLI to browse, select, and install skills |
| **[The Six Disciplines](The-Six-Disciplines)** | Core behavioral kata — plan, verify, delegate, learn, demand elegance, fix autonomously |
| **[Practical Skills](Practical-Skills)** | Task-specific skills — code review, debugging, testing, PRs, refactoring, onboarding |
| **[Subagent Strategy](Subagent-Strategy)** | Detailed guide to delegating work across subagents |
| **[Self-Improvement Loop](Self-Improvement-Loop)** | Cognee-inspired continuous learning — observe, store, amend, evaluate, rollback |
| **[Scripts & Automation](Scripts-and-Automation)** | Helper scripts, GitHub Actions, and enforcement tooling |
| **[Multi-Stack Examples](Multi-Stack-Examples)** | Code standards for TypeScript, Python, Java, Go, and .NET |
| **[Skill Specification](Skill-Specification)** | The formal spec for creating portable skills |
| **[Creating Custom Skills](Creating-Custom-Skills)** | How to build your own skills from scratch or from lessons |
| **[Core Principles](Core-Principles)** | The non-negotiable foundations — simplicity, no laziness, zero hand-holding, continuous evolution |
| **[Roadmap & Gaps](Roadmap-and-Gaps)** | What's planned, what's missing, how to contribute |
| **[Contributing](Contributing)** | Guidelines for contributing to the dojo |

---

## Repo Structure at a Glance

```
your-repo/
├── skills.md                          # Skills index (auto-discovered by Copilot)
├── skills/
│   ├── plan-before-code/SKILL.md      # 🥋 Core Discipline
│   ├── subagent-strategy/SKILL.md     # 🥋 Core Discipline
│   ├── self-improvement/SKILL.md      # 🥋 Core Discipline
│   ├── verify-before-done/SKILL.md    # 🥋 Core Discipline
│   ├── demand-elegance/SKILL.md       # 🥋 Core Discipline
│   ├── autonomous-bug-fix/SKILL.md    # 🥋 Core Discipline
│   ├── code-review/SKILL.md           # Practical Skill
│   ├── refactoring/SKILL.md           # Practical Skill
│   ├── test-writing/SKILL.md          # Practical Skill
│   ├── pr-workflow/SKILL.md           # Practical Skill
│   ├── debugging/SKILL.md             # Practical Skill
│   ├── codebase-onboarding/SKILL.md   # Practical Skill
│   └── skill-creator/SKILL.md         # Meta Skill
├── spec/copilot-skills-spec.md        # Skill format specification
├── template/SKILL.md                  # Starter template
├── .github/
│   ├── copilot-instructions.md        # The Dojo Rules
│   └── workflows/dojo-enforce.yml     # PR enforcement
├── scripts/
│   ├── init.sh                        # Dojo initialization
│   ├── lesson-updater.sh              # Pattern scanner & amendment proposer
│   └── verify.sh                      # Pre-PR verification
└── tasks/
    ├── todo.md                        # Battle plan
    └── lessons.md                     # Defeat log, metrics & prevention rules
```

---

## Why Train Your Agents?

| Untrained Agent | Trained Agent |
|-----------------|---------------|
| Rushes in without a plan | Plans multi-step work before touching code |
| Never learns from losses | Captures lessons, tracks patterns, evolves skills |
| Throws sloppy patches | Finds root causes with senior developer standards |
| Declares victory without proof | Verifies with tests, logs, and diffs |
| Floods the context window | Delegates to subagents, keeps context clean |

Trained agents operate like **seasoned black belts** — plan the approach, execute with precision, verify the outcome, learn from every round.

---

## Quick Start

```bash
# 1. Copy skills into your repo
cp -r skills/ your-repo/skills/
cp skills.md your-repo/skills.md

# 2. Add copilot-instructions.md
cp .github/copilot-instructions.md your-repo/.github/copilot-instructions.md

# 3. Initialize task tracking
bash scripts/init.sh

# 4. Start coding with trained agents
```

See **[Getting Started](Getting-Started)** for the full walkthrough.
