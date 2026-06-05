# Copilot Agents Dojo 🏯

**A discipline framework for your GitHub Copilot agents.**

<p align="center">

![spec v1](https://img.shields.io/badge/spec-v1-1f6feb?style=flat-square)
![29 skills](https://img.shields.io/badge/skills-29-1f6feb?style=flat-square)
![tiers core / practical / optional](https://img.shields.io/badge/tiers-core%20%2F%20practical%20%2F%20optional-8b5cf6?style=flat-square)
![8 personas](https://img.shields.io/badge/personas-8-14b8a6?style=flat-square)
![curator self-improving](https://img.shields.io/badge/curator-self--improving-f59e0b?style=flat-square)
![enforcement verify.sh](https://img.shields.io/badge/enforcement-verify.sh-3fb950?style=flat-square)
![version 1.1](https://img.shields.io/badge/version-1.1-3fb950?style=flat-square)

</p>

End-to-end framework to take AI agents from improvised assistants to disciplined, measurable, repeatable engineering partners. Drop `skills/` + `optional-skills/` + `.github/copilot-instructions.md` into any repo — Copilot auto-discovers the index and enforces the workflow. Run `bash scripts/verify.sh` as the single gate in CI or pre-PR.

> Spec **v1** · **29 skills** across three tiers (25 always-on + 4 optional) · **8 personas** · **self-improving curator** (state machine + backups + idle tick) · **one-command `curl … | bash` installer** (no clone, no Python) · **`npx copilot-dojo init`** zero-install bootstrap · **MCP Memory Server** + **Time Machine** + **TOGAF red-thread traceability** · **11 required CI checks** on `main`.

```bash
# Drop the whole framework into the current repo
curl -fsSL https://raw.githubusercontent.com/andreaswasita/copilot-agents-dojo/main/install.sh | bash
# Windows: irm https://raw.githubusercontent.com/andreaswasita/copilot-agents-dojo/main/install.ps1 | iex
```

Sister project for AI **coworkers** (vs. AI **builders** here): [Copilot Cowork Dojo](https://github.com/andreaswasita/copilot-cowork-dojo).

---

## Quick links

### Setup

- **[Getting Started](Getting-Started)** — one-command `curl … | bash` installer, `npx copilot-dojo init`, or copy `skills/` manually
- [CLI Skill Marketplace](CLI-Skill-Marketplace) — interactive Python installer + multi-instance profiles
- [Multi-Stack Examples](Multi-Stack-Examples) — TS / Python / Java / Go / .NET

### Disciplines & skills

- [Core Principles](Core-Principles) — the philosophy
- [The Six Disciplines](The-Six-Disciplines) — pipeline overview
- [Skill Specification](Skill-Specification) — spec v1 format
- [Creating Custom Skills](Creating-Custom-Skills) — author your own
- [Practical Skills](Practical-Skills) — task-specific kumite

### Deep dives

- **[Self-Improving Curator](Self-Improving-Curator) — v1.1**: state machine, backups, rollback, idle trigger
- [Self-Improvement Loop](Self-Improvement-Loop) — lessons → amendments → cache safety
- [Subagent Strategy](Subagent-Strategy) — delegation knobs (`.dojo/delegation.yaml`)
- [Scripts and Automation](Scripts-and-Automation) — `verify.sh`, `curator.sh`, `board.sh`, …

### Project

- [Roadmap and Gaps](Roadmap-and-Gaps) — what's planned
- [Contributing](Contributing) — workflow for PRs
- [CHANGELOG](https://github.com/andreaswasita/copilot-agents-dojo/blob/main/CHANGELOG.md) — full version history

---

## What's new in v1.1 — "Self-Improving Dojo"

v1.1 closes the self-improvement gap with [hermes-agent](https://github.com/andreaswasita/hermes-agent) — without adding a daemon. See [Self-Improving Curator](Self-Improving-Curator) for the full guide.

| Capability | What |
|---|---|
| **State machine** | `active → stale (30d) → archived (90d)` per skill in `.dojo/skill-usage.json`. Any use snaps back to `active`. |
| **Backups** | Tarball snapshot to `.dojo/curator-backups/<UTC>/skills.tgz` before every mutating run. Keeps last 5. |
| **Reversible rollback** | `curator.sh rollback <stamp>` — itself takes a fresh backup first. |
| **Per-run reports** | `.dojo/logs/curator/<UTC>-transition/REPORT.md` + `run.json`. Keeps last 20. |
| **Provenance manifest** | `.dojo/bundled-manifest.txt` — third archive guard alongside `created_by: human` and `pinned`. Bundled skills can never auto-archive. |
| **Idle-based trigger** | `curator-tick.sh` / `.ps1` — 168h interval + 2h idle gates. Wire into shell / cron / hook / Task Scheduler. |
| **Gate-level check** | `verify.sh` `[curator]` section ensures the manifest is present. |

```bash
# v1.1 in one block
bash scripts/regen-skills-index.sh         # generates skills.md + bundled-manifest.txt
bash scripts/curator.sh status              # see state per skill
bash scripts/curator-tick.sh                # gated idle trigger
bash scripts/verify.sh spec                 # gate now includes [curator] check
```

---

## What's in v1.0 — "Hardened Dojo"

The foundation v1.1 builds on:

- **Tier-based taxonomy** — every skill carries `tier: core | practical | optional`. `skills.md` is regenerated from the filesystem; no more hand-editing.
- **Single gate** — `scripts/verify.sh` checks spec invariants, skill-index freshness, persona drift (vs. `agents/registry.yaml`), and `DOJO_ROOT` hygiene across all scripts.
- **Durable work board** — `tasks/board/` + `scripts/board.sh` for cross-turn work that should outlive a single session.
- **Curator + telemetry** — `.dojo/skill-usage.json` + `scripts/curator.sh` (greatly expanded in v1.1).
- **Cache-aware updater** — `scripts/lesson-updater.sh` defers amendments to `.dojo/pending-amendments.md` by default so the prompt cache stays valid mid-session.
- **Multi-instance profiles** — `dojo --profile <name>` swaps in `~/.dojo/profiles/<name>` as `DOJO_ROOT` for parallel project work.
- **Memory vault** — persistent linked knowledge graph (Obsidian-compatible) with MCP memory server for any MCP-capable agent.

Upgrading from pre-v1? Run [`bash scripts/migrate-v1.sh`](https://github.com/andreaswasita/copilot-agents-dojo/blob/main/scripts/migrate-v1.sh).

---

## The Mandatory Workflow

```
BRAINSTORM → WORKTREE → PLAN → EXECUTE → TEST → REVIEW → FINISH → LEARN
```

Each arrow is enforced by a skill in the *core* or *practical* tier. See [The Six Disciplines](The-Six-Disciplines).

---

## The single gate

```bash
bash scripts/verify.sh           # full gate (default = all)
bash scripts/verify.sh all       # full gate (spec, plan, actions, traceability, tests)
pwsh scripts/run-checks.ps1      # Windows parity wrapper
```

Modes: `spec`, `plan`, `tests`, `actions`, `traceability`, `all` (default). The default `all` mode runs:

1. SKILL.md frontmatter + body invariants per [Skill Specification](Skill-Specification).
2. `skills.md` matches the filesystem (run `scripts/regen-skills-index.sh` if it drifts).
3. `agents/registry.yaml` matches `agents/*.md` briefs.
4. All `scripts/*.{sh,ps1}` honor `DOJO_ROOT`.
5. `.dojo/bundled-manifest.txt` exists and is non-empty (curator guard).
6. `tasks/todo.md` plan sanity (canonical-scaffold aware).
7. GitHub Actions SHA-pinning audit.
8. Red-thread BR→FR/NFR→IR→TR→SR traceability lineage.
9. The pytest suite.

---

## Star, fork, train

⭐ If you're done babysitting your agents — star the repo, fork the dojo, train your agents, earn your belt.
