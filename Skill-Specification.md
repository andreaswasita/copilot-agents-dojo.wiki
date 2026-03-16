# Skill Specification

The formal specification for creating portable, modular skills that teach AI coding agents behavioral disciplines and practical workflows.

---

## Overview

Skills are self-contained folders of instructions, examples, and resources that GitHub Copilot agents (and other AI coding assistants) load to improve performance on specialized tasks. Each skill teaches the agent *how* to approach a category of work.

This specification defines the format used across the Copilot Agents Dojo. The full spec lives at [`spec/copilot-skills-spec.md`](https://github.com/andreaswasita/copilot-agents-dojo/blob/main/spec/copilot-skills-spec.md) in the repo.

---

## Skill Anatomy

```
skill-name/
├── SKILL.md          (required)  — YAML frontmatter + markdown instructions
├── examples/         (optional)  — Concrete examples, sample inputs/outputs
├── references/       (optional)  — Docs loaded into context as needed
├── scripts/          (optional)  — Executable code for deterministic tasks
└── assets/           (optional)  — Templates, icons, config snippets
```

---

## SKILL.md Structure

Every skill **must** have a `SKILL.md` with YAML frontmatter:

```yaml
---
name: skill-name            # Lowercase, hyphens for spaces. Must match folder name.
description: >-             # What the skill does AND when to use it.
  Concise description of the skill's purpose and the contexts
  that should trigger it. Be slightly pushy — agents undertrigger
  more than they overtrigger.
---
```

The markdown body below the frontmatter contains the agent's instructions.

### Recommended Sections

| Section | Purpose | Required? |
|---------|---------|-----------|
| **Overview** | What this skill does, in 1–2 sentences | Recommended |
| **When to Use** | Specific triggers, keywords, and contexts | Recommended |
| **How to Use** | Step-by-step workflow the agent follows | Required |
| **Examples** | Concrete before/after or input/output demonstrations | Recommended |
| **Guidelines** | Rules and principles to follow | Optional |
| **Anti-Patterns** | Common mistakes this skill prevents | Recommended |
| **References** | Links to bundled reference files, if any | Optional |

---

## Progressive Disclosure

Skills use a three-level loading system to manage context window budget:

| Level | What Loads | When | Budget |
|-------|-----------|------|--------|
| **1. Metadata** | name + description | Always in context | ~100 words |
| **2. SKILL.md body** | Full instructions | When skill activates | < 500 lines |
| **3. Bundled resources** | examples/, references/, scripts/ | On demand | Varies |

### Why This Matters

- **Level 1** determines whether the skill triggers. Make descriptions *slightly pushy* — agents undertrigger more than they overtrigger.
- **Level 2** is the working context. Keep it under 500 lines to leave room for code.
- **Level 3** is reference material. Scripts can execute without being read into context.

---

## Naming Conventions

| Element | Convention | Example |
|---------|-----------|---------|
| Folder name | lowercase, hyphens | `plan-before-code` |
| `name` in frontmatter | Must match folder name | `plan-before-code` |
| Description | Present tense, action-oriented | "Guides the agent to plan multi-step work before writing code" |

---

## Skill Categories

### Core Disciplines (The Six Kata)
Behavioral skills governing *how* the agent thinks. Always active. Style-agnostic.

### Practical Skills
Task-specific skills teaching *how to do* particular work. Loaded on demand.

### Custom Skills
Team-specific skills for your unique workflows, conventions, or domain knowledge.

---

## Writing Effective Descriptions

The `description` field is the primary trigger mechanism. It determines whether Copilot activates the skill for a given task.

### Good Description Characteristics

- **Specific** about what the skill does
- **Lists trigger contexts** — when should this activate?
- **Includes trigger phrases** — what might the user say?
- **Slightly pushy** — agents undertrigger, so cast a wider net

### Examples

**Too vague:**
```yaml
description: Helps with code quality.
```

**Too narrow:**
```yaml
description: Use when the user types "review my PR."
```

**Just right:**
```yaml
description: >-
  Guides the agent through structured code review — reading diffs, identifying issues,
  and providing actionable feedback. Use this skill when asked to review a PR, diff, or
  set of changes, when auditing code quality before merge, when checking for security
  issues or anti-patterns, or when the agent needs to evaluate its own output before
  presenting it to the user.
```

---

## Writing Effective Instructions

### Principles

1. **Imperative form** — "Do X", not "You should consider doing X"
2. **Concrete examples** — Show both good and bad approaches
3. **Explain the *why*** — Agents perform better when they understand intent
4. **Practical over theoretical** — Workflows over philosophy

### Structure Tips

- Use numbered steps for workflows
- Use tables for reference data
- Use code blocks for concrete examples
- Use "When to Use" / "When to Skip" for clear activation boundaries
- Include anti-patterns — they prevent as many mistakes as guidelines create

---

## Testing a Skill

After creating a skill:

1. **Trigger test:** Ask the agent to perform a task that should activate the skill. Does it activate?
2. **Instruction following:** Does the agent follow the step-by-step workflow?
3. **Quality test:** Is the output better with this skill than without?
4. **Gap test:** Are there instructions the agent misinterprets or ignores?
5. **Iterate:** Refine based on testing — skills improve through use.

---

## Integration with GitHub Copilot

- `skills.md` at repo root → auto-discovered as the behavioral framework
- `.github/copilot-instructions.md` → repo-wide conventions, links to skills
- Individual skill folders → referenced by the index, loaded on demand
- Skill activation → triggered by description match against the current task context

---

## Versioning

Skills evolve through the [Self-Improvement Loop](Self-Improvement-Loop):
- Lessons become patterns → patterns become amendments → amendments become skill rules
- Track changes in git commit history — skills are code, treat them with the same rigor
- Use `scripts/lesson-updater.sh` to detect patterns that should become skill amendments

---

## Starter Template

Use [`template/SKILL.md`](https://github.com/andreaswasita/copilot-agents-dojo/blob/main/template/SKILL.md) to create new skills:

```yaml
---
name: template-skill
description: Replace with a clear description of what this skill teaches
  the agent and when it should activate.
---

# Skill Title

Brief overview.

## When to Use
- Trigger condition 1
- Trigger condition 2

## How to Use
Step-by-step instructions.

## Examples
Concrete input → expected behavior.

## Guidelines
- Guideline 1

## Anti-Patterns
What NOT to do.
```

See **[Creating Custom Skills](Creating-Custom-Skills)** for the complete guide.
