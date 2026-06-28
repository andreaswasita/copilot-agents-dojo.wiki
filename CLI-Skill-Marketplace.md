# CLI Skill Marketplace

> **⚠️ The CLI is an optional convenience tool.** The dojo itself is a drop-in framework of markdown files — no package manager needed. You can always install the dojo by [copying files manually](Getting-Started). The CLI just makes browsing and selecting skills easier.

The Dojo CLI is an interactive marketplace for browsing, selecting, and installing skills into any project. Instead of manually copying folders and editing `copilot-instructions.md`, you pick what you need from a menu and the CLI handles the rest.

---

## Installation

The CLI is the **only part** of the dojo that requires Python. The dojo framework itself has zero dependencies.

### Requirements

- Python 3.10+
- The dojo repo cloned locally

### Install

```bash
# Clone the dojo (if you haven't already)
git clone https://github.com/andreaswasita/copilot-agents-dojo.git
cd copilot-agents-dojo/cli

# Install the CLI
pip install -e .
```

**Windows (PowerShell):**

```powershell
cd copilot-agents-dojo\cli
.\install.ps1
```

**macOS / Linux:**

```bash
cd copilot-agents-dojo/cli
bash install.sh
```

After installation, the `dojo` command is available system-wide.

> **⚠️ `dojo` command not found after install?** This is the most common issue. `pip install` puts `dojo.exe` (or `dojo`) in Python's Scripts directory, which may not be on your system PATH. See [Troubleshooting: PATH setup](#path-setup) below.

---

## Quick Start

```bash
# Interactive marketplace — full menu
dojo

# Browse all 32 skills
dojo skills

# Browse all agents
dojo agents

# Step-by-step selection wizard
dojo select

# Install selected skills to your project
dojo install ~/my-project
```

---

## Commands

| Command | Description |
|---------|-------------|
| `dojo` | Interactive marketplace menu — browse, select, preview, install |
| `dojo skills` | List all available skills in a categorized table |
| `dojo agents` | List all available agents |
| `dojo select` | Step-by-step skill/agent/instruction picker |
| `dojo install [path]` | Copy selected skills + generate `copilot-instructions.md` |
| `dojo preview [path]` | Preview what `copilot-instructions.md` will look like |
| `dojo profile [path]` | View the saved profile for a directory |
| `dojo help` | Show all available commands |

---

## Interactive Marketplace

Running `dojo` with no arguments launches the interactive menu:

```
🏯 Copilot Agents Dojo — Skill Marketplace
Browse, select, and install skills for your project

▸ 🛒 Browse & Select Skills          (0 selected)
  👤 Browse & Select Agents          (0 selected)
  📋 Select Code Standards
  📦 Use a Preset Profile
  👁️  View Current Selections
  👁️  Preview copilot-instructions.md
  🚀 Install to Project
  💾 Save Profile
  ❌ Exit
```

### Selection Flow

1. **Choose a preset** or go custom
2. **Browse skills by category** — checkbox selection for each group (Kata → Waza → Kumite → Dō)
3. **Select agents** — pick which agent personas to include
4. **Select code standards** — choose language-specific standards (TypeScript, Python, Java, Go, .NET)
5. **Preview** — see the generated `copilot-instructions.md` before installing
6. **Install** — copies only your selected skills and agents to the target project

### Skill Categories

When selecting skills, you walk through each category:

```
🥋 Core Kata — 基本型 — select skills:
  ✓ plan-before-code — Guides the agent to plan multi-step work before writing any code
  ○ subagent-strategy — Teaches agents to delegate work to subagents
  ✓ self-improvement — Drives the agent's continuous learning loop
  ✓ verify-before-done — Ensures the agent proves its work
  ○ demand-elegance — Challenges the agent to find elegant solutions
  ✓ autonomous-bug-fix — Full bug-fix cycle: reproduce → diagnose → fix → verify
```

---

## Preset Profiles

Skip individual selection — start with a battle-tested preset and customize from there:

| Preset | Skills | Agents | Best for |
|--------|--------|--------|----------|
| 🏯 **Full Dojo** | All 32 skills | All 8 agents | Teams wanting the complete framework |
| ⚡ **Lean** | 7 core skills | Software Engineer | Solo devs, small tasks |
| 🧪 **TDD Focus** | 5 testing skills | Software Engineer + Test Engineer | Test-driven development workflows |
| 🔍 **Code Review** | 7 review skills | Software Engineer + Security Engineer | Quality-focused teams |
| 📖 **Onboarding** | 4 exploration skills | Software Engineer + Architect | Joining a new codebase |
| 📋 **Requirements First** | Requirements + planning skills | Business Architect + Solution Architect | TOGAF / red-thread, requirements-led teams |

### Using a preset

```bash
dojo select
# → Choose "⚡ Lean — Core kata + essential waza only"
# → Optionally customize further
# → Install to your project
```

Presets can be refined — after loading a preset, the CLI asks if you want to customize it further.

---

## Profiles

Your selections are saved as `.dojo-profile.yml` in the target project directory:

```yaml
skills:
  core-kata:
  - plan-before-code
  - verify-before-done
  - self-improvement
  - autonomous-bug-fix
  flow-waza:
  - brainstorming
  - executing-plans
  - finishing-a-development-branch
agents:
- software-engineer
instructions: []
```

### Sharing profiles

Commit `.dojo-profile.yml` to your repo so teammates can reproduce the same setup:

```bash
# Team member installs the dojo CLI, then:
dojo install .
# → Reads .dojo-profile.yml and installs the selected skills
```

---

## What Gets Installed

When you run `dojo install ~/my-project`, the CLI copies only what you selected:

```
your-project/
├── .github/
│   └── copilot-instructions.md   ← Generated from your selections
├── skills/
│   ├── plan-before-code/         ← Only selected skills
│   ├── verify-before-done/
│   └── test-writing/
├── agents/
│   └── software-engineer.md      ← Only selected agents
├── tasks/
│   ├── todo.md                   ← Task plan template
│   └── lessons.md                ← Self-improvement log
├── scripts/
│   ├── init.sh
│   ├── verify.sh
│   └── lesson-updater.sh
├── skills.md                     ← Master skills index
└── .dojo-profile.yml             ← Your saved selections
```

The generated `copilot-instructions.md` references only the skills you selected — no dead links, no unused rules.

---

## Example Workflows

### New project — quick setup

```bash
cd ~/my-new-project
dojo select
# Pick "⚡ Lean" preset
# Add Python code standards
dojo install .
git add skills/ agents/ .github/ tasks/ scripts/ skills.md .dojo-profile.yml
git commit -m "Add Copilot Agents Dojo (lean profile)"
```

### Existing project — add specific skills

```bash
cd ~/existing-project
dojo
# Interactive menu → Browse & Select Skills
# Pick just: test-writing, debugging, code-review
# Install to current directory
```

### Team standardization

```bash
# Tech lead creates the profile
dojo select
dojo install ~/team-template

# Commit .dojo-profile.yml to a shared repo
# Teammates run:
cd their-project
dojo install .
```

---

## Troubleshooting

### PATH Setup

The most common issue: `pip install -e .` installs `dojo` into Python's `Scripts/` directory, but that directory is often **not on your system PATH** — especially on Windows.

**How to tell:** If you see this warning during install:
```
WARNING: The script dojo.exe is installed in '...' which is not on PATH.
```

**Quick workaround** — run without PATH:
```bash
# Works on all platforms, no PATH changes needed
python -m dojo_cli skills
python -m dojo_cli select
python -m dojo_cli install ~/my-project
```

**Windows — fix PATH permanently (PowerShell):**
```powershell
# Find where pip installed it
python -c "import sysconfig; print(sysconfig.get_path('scripts'))"

# Add that path permanently (replace with your actual path)
$scriptsPath = python -c "import sysconfig; print(sysconfig.get_path('scripts'))"
[Environment]::SetEnvironmentVariable("PATH", "$([Environment]::GetEnvironmentVariable('PATH', 'User'));$scriptsPath", "User")

# Restart your terminal, then:
dojo help
```

**Windows — fix PATH for current session only (cmd):**
```cmd
for /f "tokens=*" %i in ('python -c "import sysconfig; print(sysconfig.get_path('scripts'))"') do set PATH=%PATH%;%i
dojo help
```

**macOS / Linux — fix PATH:**
```bash
# Usually ~/.local/bin — add to your shell profile
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc

# Or for zsh:
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

### Other Issues

| Problem | Solution |
|---------|----------|
| `dojo` command not found | See [PATH Setup](#path-setup) above, or use `python -m dojo_cli` |
| No skills found | Run from the dojo repo root, or set `DOJO_ROOT` environment variable |
| Profile not loading | Check that `.dojo-profile.yml` exists in the target directory |
| Permission error on install | Ensure you have write access to the target project directory |
| Python version error | Requires Python 3.10+. Check with `python --version` |
