# Copilot Agents Dojo 🏯

**A discipline framework for your GitHub Copilot agents.**

<p align="center">

![spec v1](https://img.shields.io/badge/spec-v1-1f6feb?style=flat-square)
![32 skills](https://img.shields.io/badge/skills-32-1f6feb?style=flat-square)
![tiers core / practical / optional](https://img.shields.io/badge/tiers-core%20%2F%20practical%20%2F%20optional-8b5cf6?style=flat-square)
![8 personas](https://img.shields.io/badge/personas-8-14b8a6?style=flat-square)
![curator self-improving](https://img.shields.io/badge/curator-self--improving-f59e0b?style=flat-square)
![enforcement verify.sh](https://img.shields.io/badge/enforcement-verify.sh-3fb950?style=flat-square)
![version 1.3](https://img.shields.io/badge/version-1.3-3fb950?style=flat-square)
![npm copilot-dojo](https://img.shields.io/badge/npm-copilot--dojo-cb3837?style=flat-square)

</p>

End-to-end framework to take AI agents from improvised assistants to disciplined, measurable, repeatable engineering partners. Drop `skills/` + `optional-skills/` + `.github/copilot-instructions.md` into any repo — Copilot auto-discovers the index and enforces the workflow. Run `bash scripts/verify.sh` as the single gate in CI or pre-PR.

> Spec **v1** · **32 skills** across three tiers (28 always-on + 4 optional) · **8 personas** · **self-improving curator** (state machine + backups + idle tick) · **one-command `curl … | bash` installer** (no clone, no Python) · **`npx copilot-dojo init`** — now live on the **npm registry** with sigstore provenance · **MCP Memory Server** + **Time Machine** + **TOGAF red-thread traceability** · **11 required CI checks** on `main`, gate fully green end-to-end.

```bash
# Zero-install bootstrap from the npm registry (signed, provenance-verifiable)
npx copilot-dojo init

# …or drop the whole framework into the current repo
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
- [Pstack-inspired patterns](Pstack-Inspired-Patterns) — architecture sketches, competitive design exploration, and real-artifact verdicts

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

## What's new in v1.3 — "Green-Belt Dojo"

The first release published to the **npm registry**, with the verify gate fully green end-to-end. `npx copilot-dojo init` now runs straight from the registry — no `github:` tarball ref required — and the artefact carries [sigstore provenance](https://slsa.dev/) you can verify with `npm audit signatures`. Completes the roadmap **NOW** cycle (N1–N5).

| Area | What shipped |
|---|---|
| **Registry release** | `copilot-dojo` 0.1.0 published to npm with sigstore provenance; tag-driven publish (`copilot-dojo-v*.*.*` → `release-copilot-dojo.yml`), asserting the tag suffix matches `package.json` before publishing. (**N1**) |
| **Installer bin fix** | Dropped the `./` prefix from `bin.copilot-dojo` — npm@11 silently strips `./`-prefixed bin values from the published manifest, which would have left `npx copilot-dojo` unable to resolve its binary despite a valid tarball. (**N1**) |
| **Gate fail-closed (N2/N3)** | Traceability strict-mode green again (teaching fixture exempted via `.teaching-fixture`); `verify.sh` now discovers and runs the top-level `tests/` suite (previously globbed only `skills/*/tests`, so the 107-test suite *false-skipped*). |
| **Dependabot triage (N4)** | Adopted pytest `8.3.3 → 9.0.3`; full 107-test suite passes. |
| **Doc & badge hygiene (N5)** | README, CLI-plugin metadata and badges reconciled to the generated `skills.md` (**32 skills = 28 core + 4 optional**); broken `--ref v1.1` install examples corrected. |

The deep practitioner writeup of this release — npm `bin` sanitisation, SLSA/Sigstore provenance via OIDC, fail-closed gates, single-source-of-truth docs, and release automation — is on the author's blog: [**Bokken to Shinken**](https://wasita.net/blog/bokken-to-shinken/).

```bash
# Verify the published blade yourself
npx copilot-dojo init           # runs from the npm registry
npm audit signatures            # confirms registry signature + provenance
```

---

## What's new in v1.2 — "Open-Door Dojo"

Lowers the barrier to entry with a single front door to the workflow.

- **One-command bootstrap installer** — `install.sh` (bash) + `install.ps1` (PowerShell): drop the entire framework into any repo with `curl … | bash` or `irm … | iex` — no clone, no Python, no `pip install`. Idempotent and provenance-aware via `.dojo/install-manifest.txt`; finishes by running `scripts/verify.sh spec` as a health gate.
- **Copilot CLI plugin marketplace** — `plugin.json` + `.github/plugin/marketplace.json` turn the repo into a [GitHub Copilot CLI](https://docs.github.com/copilot/how-tos/use-copilot-agents/use-copilot-cli) plugin source: `copilot plugin marketplace add andreaswasita/copilot-agents-dojo` then `copilot plugin install dojo@copilot-agents-dojo`.

See the full [CHANGELOG](https://github.com/andreaswasita/copilot-agents-dojo/blob/main/CHANGELOG.md) for details.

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
