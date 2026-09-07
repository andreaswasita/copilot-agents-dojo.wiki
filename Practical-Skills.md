# Practical Skills

Task-specific skills that teach the agent *how to do* particular kinds of work. These are **loaded on demand** — they activate when their trigger conditions are met.

---

## Overview

| Skill | Purpose | Trigger Contexts |
|-------|---------|------------------|
| [Architecture Sketching](#architecture-sketching) | Define data shapes, contracts, ownership, and redesign signals before implementation | Cross-boundary changes, new APIs/events/schemas, consequential design choices |
| [Code Review](#code-review) | Structured review with severity-based feedback | PRs, diffs, audit, "does this look right?" |
| [Refactoring](#refactoring) | Safe refactoring — behavior preservation, small steps | Technical debt, duplication, code smells |
| [Test Writing](#test-writing) | Meaningful tests that catch bugs, not just exist | New features, bug fixes, coverage gaps |
| [PR Workflow](#pr-workflow) | Clean commits, good descriptions, merge-ready PRs | "Submit this", "get this ready for review" |
| [Debugging](#debugging) | Systematic debugging — evidence, hypotheses, divide-and-conquer | Complex bugs, intermittent failures, performance issues |
| [Codebase Onboarding](#codebase-onboarding) | Rapidly understand unfamiliar codebases | New repos, "look at this project", before making changes |
| [Skill Creator](#skill-creator) | Meta-skill for creating new dojo skills | "Make a skill for...", graduating lessons to skills |

---

## Architecture Sketching

**Skill folder:** [`skills/architecture-sketching/`](https://github.com/andreaswasita/copilot-agents-dojo/tree/main/skills/architecture-sketching)

Define the contract before filling in implementation. The skill produces a proportionate architecture sketch with:

1. The success predicate, scope, and constraints
2. Data shapes, states, identifiers, and errors
3. Public signatures and module ownership
4. Credible alternatives and the deciding tradeoff
5. Static and real-artifact verification
6. Observable signals that require redesign

For consequential designs with weak precedent, use the competition mode in `subagent-strategy`: isolated candidates attempt the same task, a model-blind judge applies one rubric, and the lead selects a coherent base.

This workflow adapts architecture-exploration ideas from Lauren Tan's MIT-licensed [pstack](https://github.com/cursor/plugins/tree/main/pstack). See [Pstack-inspired patterns](Pstack-Inspired-Patterns) for the adoption boundary and attribution.

### Anti-Patterns

- Starting with classes before naming the data they exchange
- Calling a file list an architecture without showing ownership
- Keeping a disproven design alive through casts and special cases
- Averaging incompatible candidate designs

---

## Code Review

**Skill folder:** [`skills/code-review/`](https://github.com/andreaswasita/copilot-agents-dojo/tree/main/skills/code-review)

Review code like a senior engineer: systematic, constructive, focused on what matters.

### Review Process

1. **Understand intent** — Read PR description, understand the problem being solved
2. **Structural review** — Do file changes match the stated scope? Architecture fit?
3. **Line-by-line review** — Correctness, security, performance, readability, testing, error handling
4. **Actionable feedback** — Structured by severity

### Feedback Format

```markdown
## Review Summary

### 🔴 Must Fix (Blocking)
- [file:line] Issue and why it matters. **Suggestion:** concrete fix.

### 🟡 Should Fix (Non-Blocking)
- [file:line] Issue. **Suggestion:** better approach.

### 🟢 Nit (Optional)
- [file:line] Minor style point.

### ✅ What's Good
- Things done well — positive reinforcement matters.
```

### Anti-Patterns
- "LGTM" without reading
- Style wars when there's a linter
- Catching a typo but missing a SQL injection

---

## Refactoring

**Skill folder:** [`skills/refactoring/`](https://github.com/andreaswasita/copilot-agents-dojo/tree/main/skills/refactoring)

Improve structure without changing behavior. Every refactoring is a series of small, safe transformations.

### Golden Rule

**Tests pass before and after every step.** If you don't have tests, write them first.

### Common Smells → Refactorings

| Smell | Refactoring |
|-------|-------------|
| Long function (>30 lines) | Extract smaller, named functions |
| Duplicate code | Extract shared function or module |
| Deep nesting (>3 levels) | Early returns, extract conditions |
| God class/file | Split by responsibility |
| Long parameter list (>4) | Introduce parameter object |
| Dead code | Delete it — that's what version control is for |

### Process

1. **Establish safety net** — Identify/write tests covering the code
2. **Identify the smell** — What's wrong and what's the right refactoring?
3. **Small steps** — One transformation → run tests → commit → repeat
4. **Verify the whole** — Full test suite after all transformations

### Anti-Patterns
- Refactoring without tests
- Big bang rewriting
- Mixing refactoring with feature work in the same PR

---

## Test Writing

**Skill folder:** [`skills/test-writing/`](https://github.com/andreaswasita/copilot-agents-dojo/tree/main/skills/test-writing)

Tests aren't paperwork. They're proof that your code works and a safety net for everyone who touches it next.

### The Testing Pyramid

```
        ╱  E2E  ╲           Few, slow, high-confidence
       ╱─────────╲
      ╱Integration ╲        Moderate count, test boundaries
     ╱───────────────╲
    ╱   Unit Tests    ╲     Many, fast, focused
   ╱───────────────────╲
```

### What to Test

1. **Happy path** — Does it work with valid input?
2. **Edge cases** — Empty, null, boundary values, large datasets
3. **Error cases** — Invalid input, network failures
4. **State transitions** — If stateful, do transitions work?

### Good Test Names

```
✅ test_login_with_expired_token_returns_401
✅ test_empty_cart_shows_no_items_message
❌ test_login
❌ test_cart
```

### Framework Quick Reference

| Stack | Framework | Run Command |
|-------|-----------|-------------|
| TypeScript | Vitest / Jest | `npm test` |
| Python | pytest | `pytest` |
| Java | JUnit 5 | `mvn test` |
| Go | testing | `go test ./...` |
| .NET | xUnit | `dotnet test` |

### Anti-Patterns
- Tests that always pass — if a test can't fail, it's not testing anything
- Testing implementation details instead of behavior
- 100% coverage as a goal — focus on meaningful coverage

---

## PR Workflow

**Skill folder:** [`skills/pr-workflow/`](https://github.com/andreaswasita/copilot-agents-dojo/tree/main/skills/pr-workflow)

A disciplined pull request workflow turns messy changes into reviewable, mergeable work.

### Process

1. **Pre-flight checks** — Run `scripts/verify.sh`, clean tree, all tests pass
2. **Clean up commits** — Interactive rebase, meaningful commit messages
3. **Write the PR description** — What, Why, How, Testing, Checklist
4. **Self-review** — Use the code-review skill on your own changes
5. **Address feedback** — Push fixes as new commits, squash before merge

### PR Description Template

```markdown
## What
Brief description of the change.

## Why
What problem does this solve? Link to issue.

## How
Key design decisions.

## Testing
How was this tested? What should reviewers verify?

## Checklist
- [ ] Tests pass
- [ ] No regressions
- [ ] Documentation updated (if applicable)
```

### Anti-Patterns
- Mega PRs (2000+ lines across 40 files)
- "WIP" PRs that stay WIP
- Mixing refactoring and features
- No description

---

## Debugging

**Skill folder:** [`skills/debugging/`](https://github.com/andreaswasita/copilot-agents-dojo/tree/main/skills/debugging)

When the cause isn't obvious, be systematic. Debugging is investigation, not guessing.

### The Debugging Mindset

1. **The computer is not lying to you.** If behavior is unexpected, your mental model is wrong.
2. **Every bug has a cause.** If you can't find it, you're not looking in the right place.

### Process

1. **Gather evidence** — Read the error (all of it), check recent changes, git bisect
2. **Form a hypothesis** — Based on evidence, not hunches
3. **Test the hypothesis** — Binary search, logging, minimal reproduction, breakpoints
4. **Divide and conquer** — Isolate the layer where correct input produces incorrect output
5. **Fix and prevent** — Write a test, fix root cause, check for the same pattern elsewhere

### Specialized Techniques

| Issue Type | Approach |
|------------|----------|
| Race conditions | Add timestamped logging, look for shared mutable state |
| Memory leaks | Profile over time, check for growing collections and unclosed resources |
| Performance | Profile first, optimize second; check DB (N+1, missing indexes) |
| Intermittent failures | Look for timing-dependent code, external dependencies; loop the test |

### Anti-Patterns
- Shotgun debugging — changing random things hoping something sticks
- Blaming the framework — it's almost always your code
- Fixing without understanding — if you can't explain why the fix works, you haven't found the root cause

---

## Codebase Onboarding

**Skill folder:** [`skills/codebase-onboarding/`](https://github.com/andreaswasita/copilot-agents-dojo/tree/main/skills/codebase-onboarding)

Understand the codebase before you change it. A 10-minute investigation prevents a 2-hour mess.

### Survey Process

1. **Survey the landscape** — Top-level structure, language/framework, README
2. **Identify architecture** — MVC? Feature-based? Monorepo? Component-based?
3. **Understand build and run** — Entry points, test commands, build scripts
4. **Read key files** — Config → entry point → routes/API → models/types → tests
5. **Map conventions** — Naming, error handling, testing patterns, import style
6. **Document** — Create a quick mental model for future reference

### Architecture Signals

| Signal | What It Tells You |
|--------|-------------------|
| `src/controllers/` or `src/routes/` | MVC or route-based |
| `src/features/` or `src/modules/` | Feature-based / domain-driven |
| `packages/` or `apps/` | Monorepo |
| `cmd/` and `internal/` | Go standard layout |

### Anti-Patterns
- Assuming project structure based on language alone
- Ignoring conventions (camelCase in a snake_case codebase)
- Asking the user what you could discover yourself

---

## Skill Creator

**Skill folder:** [`skills/skill-creator/`](https://github.com/andreaswasita/copilot-agents-dojo/tree/main/skills/skill-creator)

A meta-skill for creating new dojo skills. See **[Creating Custom Skills](Creating-Custom-Skills)** for the full guide.

### Quick Process

1. **Capture intent** — What, when, good outcome, anti-patterns
2. **Create the folder** — `mkdir -p skills/<skill-name>`
3. **Write SKILL.md** — YAML frontmatter + markdown body
4. **Register** — Add to `skills.md` index
5. **Test** — Ask the agent to perform a task that should trigger the skill
