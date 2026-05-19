# Copilot Agents Dojo 🏯

**A discipline framework for your GitHub Copilot agents.**

End-to-end framework to take AI agents from improvised assistants to disciplined, measurable, repeatable engineering partners. Drop `skills/` + `.github/copilot-instructions.md` into any repo — Copilot auto-discovers the index and enforces the workflow. Run `bash scripts/verify.sh` as the single gate in CI or pre-PR.

> Spec **v1** · **26 skills** across three tiers · **5 personas** · single source of truth for skills, personas, and CLI commands · cache-aware self-improvement.

## Quick links

- [Getting Started](Getting-Started) — clone, copy `skills/`, run `verify.sh`
- [Core Principles](Core-Principles) — the discipline philosophy
- [The Six Disciplines](The-Six-Disciplines) — pipeline overview
- [Skill Specification](Skill-Specification) — spec v1 format
- [Creating Custom Skills](Creating-Custom-Skills) — author your own
- [Practical Skills](Practical-Skills) — task-specific kumite
- [Subagent Strategy](Subagent-Strategy) — delegation knobs (`.dojo/delegation.yaml`)
- [Self-Improvement Loop](Self-Improvement-Loop) — lessons → amendments → cache safety
- [Scripts and Automation](Scripts-and-Automation) — `verify.sh`, `curator.sh`, `board.sh`, …
- [Multi-Stack Examples](Multi-Stack-Examples) — TS / Python / Java / Go / .NET
- [CLI / Skill Marketplace](CLI-Skill-Marketplace) — `dojo` CLI + multi-instance profiles
- [Roadmap and Gaps](Roadmap-and-Gaps) — what's planned
- [Contributing](Contributing) — workflow for PRs

## What's new in v1.0

See [`CHANGELOG.md`](https://github.com/andreaswasita/copilot-agents-dojo/blob/main/CHANGELOG.md) for the full record. Highlights:

- **Tier-based taxonomy** — every skill carries `tier: core | practical | optional`. `skills.md` is regenerated from the filesystem; no more hand-editing.
- **Single gate** — `scripts/verify.sh` checks spec invariants, skill-index freshness, persona drift (vs. `agents/registry.yaml`), and `DOJO_ROOT` hygiene across all scripts.
- **Durable work board** — `tasks/board/` + `scripts/board.sh` for cross-turn work that should outlive a single session.
- **Curator + telemetry** — `.dojo/skill-usage.json` + `scripts/curator.sh` for pin/archive/report over real usage data.
- **Cache-aware updater** — `scripts/lesson-updater.sh` defers amendments to `.dojo/pending-amendments.md` by default so the prompt cache stays valid mid-session.
- **Multi-instance profiles** — `dojo --profile <name>` swaps in `~/.dojo/profiles/<name>` as `DOJO_ROOT` for parallel project work.
- **New core skill** — [`durable-work`](https://github.com/andreaswasita/copilot-agents-dojo/blob/main/skills/durable-work/SKILL.md): pick the board over sub-agents for work that must survive context boundaries.
- **Retired** — `skill-creator` (folded into `writing-skills`, now in `optional-skills/`).

Upgrading? Run [`bash scripts/migrate-v1.sh`](https://github.com/andreaswasita/copilot-agents-dojo/blob/main/scripts/migrate-v1.sh).

## The Mandatory Workflow

```
BRAINSTORM → WORKTREE → PLAN → EXECUTE → TEST → REVIEW → FINISH → LEARN
```

Each arrow is enforced by a skill in the *core* or *practical* tier. See [The Six Disciplines](The-Six-Disciplines).

## The single gate

```bash
bash scripts/verify.sh           # spec (default)
bash scripts/verify.sh all       # spec + plan + tests
pwsh scripts/run-checks.ps1      # Windows parity wrapper
```

Modes: `spec`, `plan`, `tests`, `all`. The `spec` mode runs:

1. SKILL.md frontmatter + body invariants per [Skill Specification](Skill-Specification).
2. `skills.md` matches the filesystem (run `scripts/regen-skills-index.sh` if it drifts).
3. `agents/registry.yaml` matches `agents/*.md` briefs.
4. All `scripts/*.{sh,ps1}` honor `DOJO_ROOT`.

## Star, fork, train

⭐ If you're done babysitting your agents — star the repo, fork the dojo, train your agents, earn your belt.
