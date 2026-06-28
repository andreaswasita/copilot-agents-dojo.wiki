# Getting Started

Get the dojo running in your repository in 5 minutes.

> **⚠️ Important:** This is NOT a Python package. There is no `pip install` or `setup.py` for the dojo itself. It's a **drop-in framework** — you adopt it by **copying markdown files, scripts, and templates into your repo**. Copilot agents auto-discover the skills from your filesystem. No build step. No dependencies.
>
> An optional [CLI Skill Marketplace](CLI-Skill-Marketplace) (inside `cli/`) provides an interactive installer if you prefer a guided experience.

---

## Prerequisites

- A GitHub repository (any language, any framework)
- GitHub Copilot enabled (agent mode recommended)
- Bash shell for helper scripts (Git Bash on Windows works)
- **No Python/Node/package manager required** — the dojo is pure markdown + shell scripts

## Installation

Pick the option that fits your workflow.

### Option 0: One-command installer (recommended)

The fastest path — drop the whole framework into the current repo with **no clone and no Python**. The root `install.sh` / `install.ps1` (added in PR #30) fetches a tarball/zip and merge-copies the dojo-owned trees (`skills/ optional-skills/ agents/ scripts/ spec/ template/ mcp/`, `skills.md`, and the committed `.dojo/` files).

```bash
# macOS / Linux
curl -fsSL https://raw.githubusercontent.com/andreaswasita/copilot-agents-dojo/main/install.sh | bash
```

```powershell
# Windows (PowerShell)
irm https://raw.githubusercontent.com/andreaswasita/copilot-agents-dojo/main/install.ps1 | iex
```

The installer is **idempotent and provenance-aware.** A `.dojo/install-manifest.txt` records what it owns; genuine collisions (files not from a prior install) are backed up under `.dojo/backups/<UTC>/` before overwrite. Re-runs refresh the bundle while preserving `tasks/`, the seed-only `memory/` vault, user-authored skills, and an edited `.github/copilot-instructions.md` (a differing dojo version is written to `.github/copilot-instructions.dojo.md` to merge by hand). It finishes by running `scripts/verify.sh spec` as a health gate.

Pin a release and pass options as needed:

```bash
# bash flags: --ref <branch|tag>  --dir <path>  --source <local-checkout>  --force  --no-verify
curl -fsSL https://raw.githubusercontent.com/andreaswasita/copilot-agents-dojo/main/install.sh | bash -s -- --ref v1.3.0
```

```powershell
# PowerShell params: -Ref  -Dir  -Source  -Force  -NoVerify
# When piping (irm | iex) set env vars instead: $env:DOJO_REF='v1.3.0'; irm .../install.ps1 | iex
```

> The PowerShell path locates Git-for-Windows bash to run the health gate and **warns** (rather than failing) if it is absent.

### Option 0b: `npx copilot-dojo init`

A zero-install Node bootstrap that picks a preset, fetches the matching skills + agents from this repo, and writes them into your project. Any file it would overwrite is first snapshotted under `.dojo/installer-backups/<utc-ts>/`, so re-runs are reversible.

```bash
# In the project you want to bootstrap
npx copilot-dojo init                 # interactive
npx copilot-dojo init --preset lean   # one-shot
npx copilot-dojo init --preset tdd-focus --ref v1.3.0
npx copilot-dojo init --dry-run       # show what would happen
```

Presets ship today: `lean` (8 skills + 1 agent — daily-driver minimum), `tdd-focus`, `code-review-focus`, `onboarding`, `requirements-first`, `full-dojo` (everything). Pin `--ref` to a tag for reproducible installs.

> **Live on npm.** `copilot-dojo` is published to the **npm registry** (since v1.3.0 "Green-Belt Dojo") with sigstore provenance — `npx copilot-dojo init` runs straight from the registry, no `github:` ref required. Verify the artefact with `npm audit signatures`. The publish workflow (`.github/workflows/release-copilot-dojo.yml`) cuts a release on every `copilot-dojo-v*.*.*` tag. To pin or fetch from source instead, use `npx github:andreaswasita/copilot-agents-dojo`.

### Option 1: Full Dojo (manual copy)

Copy the entire framework into your repo:

```bash
# Clone the dojo
git clone https://github.com/andreaswasita/copilot-agents-dojo.git

# Copy into your project
cp -r copilot-agents-dojo/skills/ your-repo/skills/
cp -r copilot-agents-dojo/optional-skills/ your-repo/optional-skills/
cp -r copilot-agents-dojo/agents/ your-repo/agents/
cp copilot-agents-dojo/skills.md your-repo/skills.md
cp -r copilot-agents-dojo/spec/ your-repo/spec/
cp -r copilot-agents-dojo/template/ your-repo/template/
cp -r copilot-agents-dojo/scripts/ your-repo/scripts/
cp -r copilot-agents-dojo/.github/ your-repo/.github/

# Initialize task tracking + curator manifest
cd your-repo
bash scripts/init.sh
bash scripts/regen-skills-index.sh   # writes skills.md + .dojo/bundled-manifest.txt
bash scripts/verify.sh spec          # sanity check
```

### Option 2: Cherry-Pick Skills

If you only want specific skills:

```bash
# Copy just the skills index
cp copilot-agents-dojo/skills.md your-repo/skills.md

# Copy individual skills you need
mkdir -p your-repo/skills
cp -r copilot-agents-dojo/skills/plan-before-code your-repo/skills/
cp -r copilot-agents-dojo/skills/verify-before-done your-repo/skills/
# ... add more as needed

# Update skills.md to only reference the skills you copied
```

### Option 3: CLI Skill Marketplace (Interactive, Optional)

> **Note:** The CLI is an **optional helper tool** inside the `cli/` subdirectory. It's the only part of the dojo that uses `pip install`. The dojo itself has zero dependencies.

If you want a guided experience instead of manual file copying, the CLI marketplace lets you browse, select, and install skills interactively:

```bash
# The CLI lives inside cli/ — this is the ONLY part that needs pip
cd copilot-agents-dojo/cli
pip install -e .

# Launch the interactive marketplace
dojo

# Or use the step-by-step wizard
dojo select
dojo install ~/your-repo
```

The CLI lets you:
- **Browse** all 32 skills organized by tier (core / practical / optional)
- **Select** skills, agents, and code standards via checkbox menus
- **Use presets** (Full Dojo, Lean, TDD Focus, Code Review, Onboarding, Requirements First)
- **Generate** a tailored `copilot-instructions.md` with only your selections
- **Save profiles** as `.dojo-profile.yml` for team sharing

See the full [CLI Skill Marketplace](CLI-Skill-Marketplace) guide for details.

> **Don't want to install anything?** Use Option 1 or 2 above — just copy the files you need. The CLI is purely a convenience tool.

### Option 4: Fork and Customize

```bash
# Fork on GitHub, then clone your fork
git clone https://github.com/YOUR-USERNAME/copilot-agents-dojo.git

# Customize for your team's stack and workflows
# Delete code standards you don't use from .github/copilot-instructions.md
# Add team-specific skills
```

## Post-Installation

### 1. Customize Code Standards

Edit `.github/copilot-instructions.md` for your stack:

- **TypeScript project?** Keep the TypeScript section, delete Python/Java/Go/.NET
- **Python project?** Keep Python, delete the rest
- **Multi-language monorepo?** Keep all relevant sections

See [Multi-Stack Examples](Multi-Stack-Examples) for detailed per-language guidance.

### 2. Initialize Task Tracking + Curator Manifest

```bash
bash scripts/init.sh
bash scripts/regen-skills-index.sh
```

This creates:
- `tasks/todo.md` — Your battle plan for every task
- `tasks/lessons.md` — The agent's memory / defeat log
- `skills.md` — Regenerated skill index (single source of truth)
- `.dojo/bundled-manifest.txt` — Provenance guard so the curator never auto-archives the bundled skills

### 3. (Optional) Wire the Idle Curator

The v1.1 curator can self-maintain on a schedule. Pick one of these:

```bash
# Cron (Linux/macOS) — run daily at 4am
echo "0 4 * * * cd $(pwd) && bash scripts/curator-tick.sh >> .dojo/curator.log 2>&1" | crontab -

# Pre-commit hook — run whenever you commit
echo "bash scripts/curator-tick.sh || true" >> .git/hooks/pre-commit && chmod +x .git/hooks/pre-commit

# Windows Task Scheduler — see Self-Improving Curator wiki page
```

The tick is gated: by default it only runs if the last curator run is > 168h ago AND no skill has been touched in the last 2h. Tune in `.dojo/curator.env`. Full guide: **[Self-Improving Curator](Self-Improving-Curator)**.

### 4. Run Your First Session

Open your repo in VS Code with Copilot agent mode. The agent will:

1. Auto-discover `skills.md` at the repo root
2. Load `.github/copilot-instructions.md` for house rules
3. Follow the Six Disciplines when working on tasks

### 5. Verify Setup

```bash
bash scripts/verify.sh spec
```

This confirms spec invariants, persona drift, path hygiene, and the curator manifest. Expected: `✅ N passed`.

## How It Works

```
┌─────────────────────────────────────────────────────┐
│  GitHub Copilot Agent                               │
│                                                     │
│  1. Reads skills.md → discovers all available skills│
│  2. Reads .github/copilot-instructions.md → rules  │
│  3. Activates relevant skills per task context      │
│  4. Follows discipline workflows                    │
│  5. Writes plans to tasks/todo.md                   │
│  6. Logs lessons to tasks/lessons.md                │
│  7. Delegates to subagents when needed              │
│  8. Verifies before declaring done                  │
└─────────────────────────────────────────────────────┘
```

### Skill Discovery

Copilot discovers skills through a three-level system:

1. **Metadata** (name + description in YAML frontmatter) — Always in context. Determines whether a skill triggers.
2. **SKILL.md body** — Loaded when the skill activates. Contains the full instructions.
3. **Bundled resources** (examples/, references/, scripts/) — Loaded on demand to save context window budget.

### Session Workflow

Every coding session follows this flow:

```
Session Start
    ↓
Review tasks/lessons.md (self-improvement skill)
    ↓
Plan the task → tasks/todo.md (plan-before-code skill)
    ↓
Execute with discipline (core skills active)
    ↓
Delegate complex sub-tasks (subagent-strategy skill)
    ↓
Verify before done → scripts/verify.sh (verify-before-done skill)
    ↓
Log lessons if corrections occurred (self-improvement skill)
    ↓
Session End
```

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Agent doesn't follow skills | Ensure `skills.md` is at repo root, not in a subdirectory |
| Skills don't trigger | Check that SKILL.md descriptions include relevant trigger phrases |
| Scripts don't run | Make scripts executable: `chmod +x scripts/*.sh` |
| Tasks directory missing | Run `bash scripts/init.sh` |
| Agent asks too many questions | The `autonomous-bug-fix` skill should be active — check skills.md references it |

## Next Steps

- Read **[The Six Disciplines](The-Six-Disciplines)** to understand the core kata
- Explore **[Practical Skills](Practical-Skills)** for task-specific guidance
- Set up **[Scripts & Automation](Scripts-and-Automation)** for enforcement
- Create **[Custom Skills](Creating-Custom-Skills)** for your team's workflows
