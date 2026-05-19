# Self-Improving Curator (v1.1)

> **Status:** Shipped in v1.1. Ports the [hermes-agent](https://github.com/andreaswasita/hermes-agent) self-improvement pattern to the dojo — without adding a daemon.

The curator is the dojo's autonomic system. It watches skill usage, ages out skills nobody touches, snapshots state before every change, and writes an audit trail you can read back. v1.1 turns it into a real self-maintaining system: a state machine, durable backups, per-run reports, a provenance manifest, and an idle-based trigger.

If you've used hermes-agent's curator, this is the same shape — but driven by shell + Copilot-as-agent instead of a background Python process.

---

## TL;DR

```bash
# Once: regenerate manifest + skills.md
bash scripts/regen-skills-index.sh

# Daily / on idle: gated tick
bash scripts/curator-tick.sh

# Manual: explicit operations
bash scripts/curator.sh status
bash scripts/curator.sh transition --dry-run
bash scripts/curator.sh backup --reason "pre-edit"
bash scripts/curator.sh rollback --list
bash scripts/curator.sh report
```

`verify.sh` now warns if `.dojo/bundled-manifest.txt` is missing — your single gate covers the curator too.

---

## What's new in v1.1

| Capability | Where |
|---|---|
| State machine: `active → stale (30d) → archived (90d)` | `curator.sh transition` |
| Tarball backup before every mutating run | `.dojo/curator-backups/<UTC>/skills.tgz` (keeps 5) |
| Reversible rollback | `curator.sh rollback <stamp>` (backs up current state first) |
| Per-run markdown report | `.dojo/logs/curator/<UTC>-transition/REPORT.md` (keeps 20) |
| Provenance manifest (third archive guard) | `.dojo/bundled-manifest.txt` |
| Idle-based trigger | `curator-tick.sh` / `curator-tick.ps1` |
| Gate-level check | `verify.sh` `[curator]` section |

Hermes parity: the dojo deliberately omits the in-process LLM review pass. The dojo's "smart" curator is Copilot itself driving `curator.sh` as a tool. Everything else is matched.

---

## The state machine

Each skill in `.dojo/skill-usage.json` carries a `state` field that drives auto-archive:

```
active  ── no use for STALE_DAYS (default 30) ──▶  stale
stale   ── no use for ARCHIVE_DAYS (default 90) ─▶ archived  → skills/.archive/<name>/
```

Any `record` or `view` snaps a skill back to `active`. The manifest, pin, and `created_by: human` guards (see [Provenance](#provenance)) exempt skills from auto-transition.

**Inspect:**
```bash
bash scripts/curator.sh status
```

Output columns: `state · last_used · use_count · pin · bundled`.

**Run a transition:**
```bash
bash scripts/curator.sh transition --dry-run   # preview
bash scripts/curator.sh transition             # apply
```

Legacy: `prune` is still accepted as an alias for `transition`.

**Tune the thresholds:** set environment variables (or put them in `.dojo/curator.env`, see [Configuration](#configuration)):

```bash
export DOJO_CURATOR_STALE_DAYS=14
export DOJO_CURATOR_ARCHIVE_DAYS=60
```

---

## Backups + rollback

Every mutating curator run takes a tarball backup first. You also get `backup` / `rollback` as first-class verbs for ad-hoc snapshots.

```bash
bash scripts/curator.sh backup --reason "pre big refactor"
# 📦 backup: .dojo/curator-backups/20260520T021530Z/skills.tgz

bash scripts/curator.sh rollback --list
# Available backups (newest first):
#   20260520T021530Z   size=46083   reason=pre big refactor

bash scripts/curator.sh rollback 20260520T021530Z
```

**Rollback is itself reversible.** Before extracting the chosen backup, the curator takes a fresh backup of the *current* state with reason `pre-rollback to <stamp>`. You can always roll forward again.

**Retention.** Keeps the 5 newest backups by default. Tune with `DOJO_CURATOR_BACKUP_KEEP`.

**What's in a backup:** tar.gz of `skills/`, `optional-skills/`, `.dojo/skill-usage.json`, and `.dojo/bundled-manifest.txt`, plus a sibling `manifest.json` with `{created_at, reason, size_bytes}`.

---

## Per-run reports

Every `transition` writes a self-contained audit folder:

```
.dojo/logs/curator/20260520T021900Z-transition/
├── REPORT.md      # human-readable summary
└── run.json       # machine-readable
```

```bash
bash scripts/curator.sh report   # prints the most recent REPORT.md
```

Keeps 20 by default. Tune with `DOJO_CURATOR_REPORT_KEEP`.

---

## Provenance

Three layers protect skills from auto-archive. Any one is enough to make a skill **untouchable** by `transition`:

1. **Frontmatter** — `created_by: human` in `SKILL.md`.
2. **Bundled manifest** — folder name is listed in `.dojo/bundled-manifest.txt`.
3. **Pin** — `pinned: true` in `.dojo/skill-usage.json` (set with `curator.sh pin <name>`).

The manifest is the new one in v1.1. It's regenerated whenever you run `regen-skills-index.sh` (write mode), and is a simple sorted, deduplicated list of every skill folder under `skills/` and `optional-skills/` (excluding `.archive`).

**Why three layers?** Each catches a different mistake:
- Frontmatter — defends skills the **author** marked as canonical.
- Manifest — defends skills that **ship with the dojo** regardless of frontmatter.
- Pin — defends skills the **operator** wants always-on for this clone.

Only agent-authored, unpinned, un-bundled skills can ever reach `archived` — and even then, "archived" means moved to `skills/.archive/`. The curator **never deletes**. Restore with `curator.sh restore <name>` or `rollback <stamp>`.

**The verify gate enforces the manifest is present:**

```bash
bash scripts/verify.sh spec
# [curator] Checking .dojo provenance manifest…
#   ✅ .dojo/bundled-manifest.txt has 26 entries
```

---

## Idle-based trigger

Don't run the curator on every prompt. Run it when the agent is quiet for a while — same pattern hermes uses.

```bash
bash scripts/curator-tick.sh                # gated by interval AND min-idle
bash scripts/curator-tick.sh --force        # bypass gates
bash scripts/curator-tick.sh --dry-run      # preview without writing
pwsh scripts/curator-tick.ps1               # Windows wrapper (auto-resolves jq)
```

**Two gates** (both must pass):

| Gate | Default | Env knob |
|---|---|---|
| Time since last curator run | 168h (7 days) | `DOJO_CURATOR_INTERVAL_HOURS` |
| Time since most recent skill use | 2h | `DOJO_CURATOR_MIN_IDLE_HOURS` |

This means the curator only fires when (a) a week has passed *and* (b) you're not actively working with skills right now.

### Wiring options

Pick one. All four work.

**Shell rc** (zsh / bash, async):

```bash
# ~/.zshrc
(bash ~/repos/your-repo/scripts/curator-tick.sh &) 2>/dev/null
```

**Pre-commit hook** (runs only when you actually commit):

```bash
# .git/hooks/pre-commit
bash scripts/curator-tick.sh || true
```

**cron (Linux/macOS):**

```cron
0 4 * * * cd /path/to/repo && bash scripts/curator-tick.sh >> .dojo/curator.log 2>&1
```

**Windows Task Scheduler:**

```powershell
$action  = New-ScheduledTaskAction -Execute 'pwsh' -Argument '-NoProfile -File C:\path\to\repo\scripts\curator-tick.ps1'
$trigger = New-ScheduledTaskTrigger -Daily -At 4am
Register-ScheduledTask -TaskName "DojoCuratorTick" -Action $action -Trigger $trigger
```

---

## Configuration

All knobs are environment variables. Put per-clone overrides in **`.dojo/curator.env`** (sourced by `curator-tick.sh` if present, gitignored):

```bash
# .dojo/curator.env
DOJO_CURATOR_STALE_DAYS=14         # active → stale threshold
DOJO_CURATOR_ARCHIVE_DAYS=60       # stale → archived threshold
DOJO_CURATOR_BACKUP_KEEP=10        # keep N tarball backups
DOJO_CURATOR_REPORT_KEEP=30        # keep N per-run reports
DOJO_CURATOR_INTERVAL_HOURS=72     # tick gate: hours between runs
DOJO_CURATOR_MIN_IDLE_HOURS=4      # tick gate: hours of inactivity required
```

---

## Verb reference

| Verb | Purpose |
|---|---|
| `status` | Show usage counts + state + pin + bundled per skill |
| `record <name>` | Increment use count, refresh `last_used`, snap state to `active` |
| `pin <name>` | Mark skill always-on; exempt from auto-transition |
| `unpin <name>` | Remove pin |
| `archive <name>` | Manual move to `skills/.archive/<name>/` (refuses bundled skills) |
| `restore <name>` | Move back from `.archive/` |
| `transition [--dry-run]` | Age-based auto-transitions (alias: `prune`) |
| `backup [--reason "..."]` | Tarball snapshot, returns stamp |
| `rollback --list` | Show available backups |
| `rollback <stamp>` | Restore from a backup (takes fresh backup first) |
| `report` | Print the most recent transition report |

---

## How this compares to hermes-agent

| Capability | Hermes | Dojo v1.1 |
|---|---|---|
| State machine (active / stale / archived) | ✅ in-process | ✅ shell + jq |
| Pre-mutation backup, keep N | ✅ | ✅ |
| Reversible rollback | ✅ | ✅ |
| Per-run report (markdown + JSON) | ✅ | ✅ |
| Provenance manifest | ✅ `.bundled_manifest` | ✅ `.dojo/bundled-manifest.txt` |
| Idle-based trigger (interval + min-idle) | ✅ in-process tick | ✅ `curator-tick.sh` |
| LLM review pass during transition | ✅ forked sub-agent | ❌ — Copilot itself drives `curator.sh` as a tool |
| First-run deferral | ✅ | ✅ (via interval gate) |
| Background daemon required | yes (Python process) | **no** — bash + cron / hook / shell rc |

The dojo's deliberate omission is the in-process LLM review pass. The idiomatic dojo "smart" curator is Copilot reading the per-run report and deciding whether to propose changes via standard skills — no new daemon to operate.

---

## See also

- [Self-Improvement Loop](Self-Improvement-Loop) — the broader observe → store → amend cycle this plugs into
- [Scripts and Automation](Scripts-and-Automation) — all helper scripts in one place
- [Skill Specification](Skill-Specification) — what `created_by: human` means
- Repo: [CHANGELOG.md → 1.1.0](https://github.com/andreaswasita/copilot-agents-dojo/blob/main/CHANGELOG.md)
- Repo: [scripts/curator.sh](https://github.com/andreaswasita/copilot-agents-dojo/blob/main/scripts/curator.sh) · [scripts/curator-tick.sh](https://github.com/andreaswasita/copilot-agents-dojo/blob/main/scripts/curator-tick.sh)
