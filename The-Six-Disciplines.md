# The Six Disciplines — Core Kata

The Six Disciplines are behavioral skills that govern *how* the agent thinks and operates. They are **style-agnostic** — they work regardless of language, framework, or project type.

These disciplines are **always active**. They don't need to be explicitly triggered — they govern every interaction.

---

## Overview

| # | Discipline | One-Liner |
|---|-----------|-----------|
| 1 | [Plan Before Code](#1-plan-before-code) | No wild swings — plan multi-step work before touching code |
| 2 | [Subagent Strategy](#2-subagent-strategy) | A master delegates — offload research and analysis to subagents |
| 3 | [Self-Improvement](#3-self-improvement-loop) | After every correction, capture the lesson — patterns feed back into skills |
| 4 | [Verify Before Done](#4-verify-before-done) | Prove your work with tests, logs, and diffs — or it didn't happen |
| 5 | [Demand Elegance](#5-demand-elegance) | Challenge hacky solutions — but don't over-engineer simple fixes |
| 6 | [Autonomous Bug Fix](#6-autonomous-bug-fixing) | Reproduce → diagnose → fix → verify. Zero hand-holding. |

---

## 1. Plan Before Code

**Skill folder:** [`skills/plan-before-code/`](https://github.com/andreaswasita/copilot-agents-dojo/tree/main/skills/plan-before-code)

Discipline over impulse. Any task with 3+ steps or architectural decisions triggers plan mode.

### Workflow

1. **Assess complexity** — How many files? Architectural decisions? Could it break things?
2. **Write the plan** to `tasks/todo.md` with checkable items
3. **Validate** the plan for gaps before executing
4. **Execute with checkpoints** — Mark items complete as you go

### Plan Format

```markdown
## Task: [Brief description]

### Context
- What: [what we're building/fixing]
- Why: [the motivation]
- Risk: [what could go wrong]

### Steps
- [ ] Step 1: [specific action]
- [ ] Step 2: [specific action]

### Verification
- [ ] Tests pass
- [ ] No regressions
- [ ] Diff reviewed
```

### When it Kicks In

- Any task with 3+ steps
- Architectural decisions
- Unfamiliar features or patterns
- After a failed approach (re-plan)
- Refactoring that touches multiple files

### Anti-Patterns

- "I'll figure it out as I go" — leads to half-built features
- Planning in your head — write it down or it doesn't count
- Over-planning simple tasks — a one-line fix doesn't need a 20-step plan

---

## 2. Subagent Strategy

**Skill folder:** [`skills/subagent-strategy/`](https://github.com/andreaswasita/copilot-agents-dojo/tree/main/skills/subagent-strategy)

A master delegates. Subagents handle research, analysis, testing, and review — keeping the main context window clean and focused.

### Subagent Roles

| Role | Purpose | When to Deploy |
|------|---------|----------------|
| **Research Subagent** | Search docs, APIs, dependencies, codebase patterns | Before implementing unfamiliar features |
| **Analysis Subagent** | Analyze error logs, stack traces, performance profiles | During debugging or optimization |
| **Refactor Subagent** | Explore alternative implementations, identify code smells | When "Demand Elegance" triggers |
| **Test Subagent** | Write and run test suites in parallel | During verification phase |
| **Review Subagent** | Audit changes against plan, check for regressions | Before marking task complete |

### Delegation Pattern

1. **Define the mission** — One focused task per subagent
2. **Set boundaries** — Files, APIs, resources to focus on
3. **Specify the deliverable** — Findings, code, or recommendations
4. **Launch and await** — Spawn with clear instructions
5. **Integrate results** — Incorporate findings into main context

### Multi-Agent Coordination

- Launch independent investigations in parallel
- Subagents report back to the main agent
- **Conflict resolution**: If subagents return conflicting results, re-run with more specific instructions or resolve via majority consensus
- Log discrepancies in `tasks/lessons.md`

See **[Subagent Strategy](Subagent-Strategy)** for the expanded deep-dive.

---

## 3. Self-Improvement Loop

**Skill folder:** [`skills/self-improvement/`](https://github.com/andreaswasita/copilot-agents-dojo/tree/main/skills/self-improvement)

The dojo is not static. After every correction, agents capture the lesson with tags and metrics. Patterns feed back into skills. Skills get sharper over time.

### The Loop

```
Observe → Store → Amend → Evaluate → Revise
   ↑                                    │
   └────────────────────────────────────┘
```

1. **Observe**: User corrects the agent → agent logs a structured lesson
2. **Store**: Lesson goes into `tasks/lessons.md` with YAML tags
3. **Amend**: At 3+ occurrences, propose a rule update to `skills.md`
4. **Evaluate**: Track pre/post-fix metrics — did the rule help?
5. **Revise**: If a rule isn't working, fix it or remove it

### Session-Start Ritual

**At the start of every session**, the agent must:
1. Read `tasks/lessons.md`
2. Filter for entries relevant to the current project/task
3. Internalize active rules as guardrails
4. Note high-occurrence lessons — these are blind spots

### Lesson Entry Format

```yaml
- date: 2026-01-15
  error_type: type-error
  trigger: "Used string where number was expected"
  root_cause: "Didn't check the API schema"
  fix: "Added type validation at the API boundary"
  rule: "Always verify API response types against the schema"
  occurrences: 1
  status: active
```

See **[Self-Improvement Loop](Self-Improvement-Loop)** for the expanded cognee-inspired deep-dive.

---

## 4. Verify Before Done

**Skill folder:** [`skills/verify-before-done/`](https://github.com/andreaswasita/copilot-agents-dojo/tree/main/skills/verify-before-done)

No kata is complete without demonstration. Tests, logs, diffs — show your work or it didn't happen.

### The Verification Checklist

Before declaring any task complete:

1. **Tests pass** — Run the full test suite, not just "it compiles"
2. **No regressions** — Diff behavior between main and your changes
3. **Clean tree** — No untracked files, no debug artifacts
4. **Demonstrate correctness** — Concrete evidence (test output, screenshots, logs)
5. **Staff engineer test** — "Would a staff engineer approve this?"

### Automated Verification

```bash
bash scripts/verify.sh
```

This runs tests, checks for uncommitted changes, validates the plan exists, and reports pass/fail.

### Documenting Results

Add a review section to `tasks/todo.md`:

```markdown
### Verification Results
- [x] Tests: 47 passed, 0 failed
- [x] No regressions: diff reviewed, 3 files changed
- [x] Clean tree: no untracked files
- [x] Evidence: test output attached below
```

---

## 5. Demand Elegance

**Skill folder:** [`skills/demand-elegance/`](https://github.com/andreaswasita/copilot-agents-dojo/tree/main/skills/demand-elegance)

Brute force is for beginners. Challenge hacky solutions — **but skip the kata for simple fixes**.

### The Elegance Check

For non-trivial changes, pause and ask:

1. "Is there a more elegant way?"
2. "Knowing everything I know now, would I build it this way?"
3. "Can I reduce the moving parts?"
4. "Would a senior engineer raise an eyebrow?"

### The Simplicity Principle

```
Fewer lines > more lines (all else being equal)
Standard patterns > custom abstractions
Fewer dependencies > more dependencies
Readable > clever
Boring but correct > exciting but fragile
```

### When to Skip

This discipline explicitly teaches when **NOT** to apply:

- **One-line bug fixes** — Don't wrap a typo fix in an abstraction layer
- **Simple, obvious changes** — If the solution is clear and minimal, just do it
- **Time-critical hotfixes** — Production fires come first (log a lesson to revisit later)

### The Over-Engineering Guard

> "Fix the typo in the error message"
>
> ❌ Agent creates an i18n system with translation files, a string extraction pipeline, and a CI check for missing translations.
>
> ✅ Agent fixes the typo. Done.

Every abstraction has a cost. Don't pay it unless you need to.

---

## 6. Autonomous Bug Fixing

**Skill folder:** [`skills/autonomous-bug-fix/`](https://github.com/andreaswasita/copilot-agents-dojo/tree/main/skills/autonomous-bug-fix)

Reproduce, diagnose, fix, verify. Full cycle, **zero questions**. Zero hand-holding. Zero context switching from the user.

### The Four Phases

```
Reproduce → Diagnose → Fix → Verify
```

| Phase | What Happens |
|-------|-------------|
| **Reproduce** | Find the code, run the failing test, confirm the bug exists |
| **Diagnose** | Trace execution, check git history, identify the **root cause** |
| **Fix** | Fix the root cause (not the symptom), keep it minimal, add a test |
| **Verify** | Run reproduction again, run full test suite, show evidence |

### Zero Hand-Holding

The agent must **never** ask:
- "Which file is the button in?"
- "How do I run the tests?"
- "What error do you see?"

The agent figures it out: searches the codebase, reads package.json / Makefile, reads the logs.

### Rollback Strategy

If a fix fails verification:

1. **Immediately rollback** — `git checkout -- .` or `git stash`
2. **Log the failed attempt** in `tasks/lessons.md`
3. **Re-plan** with a different approach
4. **Never push broken code**

### Example

> **User:** "The login button doesn't work"
>
> **Agent:** "Investigating. Found the login handler in `src/auth/LoginForm.tsx`. The `onClick` handler throws `TypeError: Cannot read property 'token' of undefined` at line 42. Root cause: `AuthProvider` missing from the component tree after the latest route change (commit `a3f2c1d`). Fix: wrapped the login route with `AuthProvider`. Test added. All 31 tests pass."
