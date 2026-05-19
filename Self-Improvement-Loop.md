# Self-Improvement Loop — Deep Dive

> 💡 **v1.1 update.** The autonomic side of the loop — usage tracking, state machine, backups, idle trigger — is documented separately on the **[Self-Improving Curator](Self-Improving-Curator)** page. This page covers the human-readable side: how lessons get captured, promoted, and amended.

The Self-Improvement Loop is the dojo's memory system. Without it, agents repeat the same mistakes forever. This page expands on the core discipline with cognee-inspired automation, metrics tracking, and the full observe → store → amend → evaluate → rollback cycle.

---

## The Problem

Standard AI coding agents are **stateless** — they forget every lesson between sessions. A correction you gave today gets repeated tomorrow. Multiply this across weeks of development, and you're burning tokens re-teaching the same lessons.

The Self-Improvement Loop solves this with **persistent, structured memory** that feeds back into the agent's behavior.

---

## The Five-Phase Loop

```
┌────────────────────────────────────────────────────────┐
│                                                        │
│   ┌─────────┐   ┌─────────┐   ┌─────────┐            │
│   │ Observe │──▶│  Store  │──▶│  Amend  │            │
│   └─────────┘   └─────────┘   └─────────┘            │
│        ▲                           │                   │
│        │                           ▼                   │
│   ┌──────────┐              ┌──────────┐              │
│   │ Rollback │◀────────────│ Evaluate │              │
│   └──────────┘              └──────────┘              │
│                                                        │
└────────────────────────────────────────────────────────┘
```

### Phase 1: Observe

**Trigger:** User corrects the agent, a fix fails, or the agent notices a pattern.

After ANY correction:
1. Pause implementation
2. Identify what went wrong and why
3. Determine the root cause (not just the symptom)
4. Prepare a structured lesson entry

### Phase 2: Store

**Write a structured entry to `tasks/lessons.md`:**

```yaml
- date: 2026-03-15
  error_type: security-gap        # category tag
  trigger: "Implemented POST /api/preferences without validating request body"
  root_cause: "Jumped straight to handler logic without considering input boundaries"
  fix: "Added Zod schema validation at the route handler entry point"
  rule: "Every new API endpoint must have input validation before any business logic runs"
  occurrences: 1
  status: active                  # active | resolved | amended-to-skill
  tags:
    - api
    - validation
    - security
  discipline: plan-before-code    # which discipline was violated
```

**What makes a good entry:**
- **Specific trigger** — Not "forgot validation" but exactly *which* endpoint, *which* validation
- **Root cause goes deeper** — The real issue was skipping the planning step where input boundaries would have been considered
- **Actionable rule** — Clear enough that the agent can check this before every similar operation
- **Tagged for discovery** — Future sessions working on APIs will surface this lesson
- **Linked to a discipline** — Traces back to the relevant core discipline

### Phase 3: Amend

**When a pattern hits 3+ occurrences, it graduates from lesson to rule.**

The amendment cycle:

1. **Detect the pattern** — Same error type, same root cause category, 3+ times
2. **Draft a rule** — Write a concrete, actionable rule
3. **Run `scripts/lesson-updater.sh`** — Automated pattern scanning
4. **Propose the amendment** — Suggest update to `skills.md` or relevant SKILL.md
5. **Apply the amendment** — Add the rule to the appropriate skill

**Example evolution:**

```
Occurrence 1 (2026-01-10): "Forgot to run tests before marking task complete"
Occurrence 2 (2026-01-12): "Submitted code that broke existing tests"
Occurrence 3 (2026-01-14): "Missed a regression in the auth module"

Pattern: Verification gaps before completion
Amendment: Added "Run full test suite" as mandatory step in verify-before-done skill
Status: amended-to-skill
```

### Phase 4: Evaluate

**Measure whether amendments actually work.**

After adding a rule:
- **Track occurrences** — Does the same pattern keep appearing?
- **Measure pre/post rates** — Compare mistake rates before and after the rule
- **Check for side effects** — Did the rule cause over-engineering elsewhere?
- **Update metrics** in `tasks/lessons.md`

### Phase 5: Rollback

**Failed rules get revised or removed.**

If an amendment:
- Doesn't reduce the pattern occurrence → **Revise** with a different approach
- Causes new problems (over-engineering, false triggers) → **Remove** and try again
- Has been irrelevant for 3+ months → **Archive** it

---

## Session-Start Lesson Review

**This is mandatory at the start of every session.**

The workflow in `copilot-instructions.md` includes:

> "At session start, review relevant entries in `tasks/lessons.md`."

### What the agent does:

1. **Read `tasks/lessons.md`** — Full scan of all entries
2. **Filter for relevance** — Match entries by:
   - Current project/language
   - Task type (bug fix, feature, refactoring)
   - Error types seen in the codebase
3. **Internalize active rules** — These are guardrails for this session
4. **Note high-occurrence items** — These are blind spots to watch for
5. **Check for pending amendments** — Any patterns at 3+ that haven't been formalized?

---

## Metrics Tracking

The bottom of `tasks/lessons.md` contains a metrics section:

```markdown
## Metrics

| Metric | Value |
|--------|-------|
| Total lessons logged | 12 |
| Patterns amended to skills | 3 |
| Recurring patterns (3+) | 1 |
| Sessions since last new lesson | 2 |
| Amendment success rate | 67% (2/3 rules reduced occurrences) |
```

### What to track:

| Metric | Why It Matters |
|--------|---------------|
| **Total lessons logged** | Volume of learning — should grow over time |
| **Patterns amended to skills** | Lessons graduating to rules — shows maturation |
| **Recurring patterns (3+)** | If > 0, run `lesson-updater.sh` — these need to become rules |
| **Sessions since last new lesson** | If high, agents may not be logging — check the process |
| **Amendment success rate** | Do rules actually prevent recurrence? |
| **Pre/post-fix error counts** | Quantitative proof of improvement |

---

## Memory/Storage Architecture

### Current: YAML in Markdown

The default approach uses YAML entries in `tasks/lessons.md`. This is:
- ✅ Simple — no external dependencies
- ✅ Human-readable — anyone can review lessons
- ✅ Git-trackable — full history of the agent's learning
- ✅ Queryable — `grep`, `awk`, and `lesson-updater.sh` can scan patterns
- ⚠️ Limited — no graph relationships, no automated cross-session querying

### Advanced: Graph Structure (Optional)

For teams that outgrow plain YAML, structure lessons as a queryable graph:

```yaml
# lessons-graph.yaml
nodes:
  - id: lesson-001
    type: lesson
    error_type: security-gap
    tags: [api, validation, security]
    linked_discipline: plan-before-code
    occurrences: 3
    status: amended-to-skill

  - id: rule-001
    type: rule
    source: lesson-001
    text: "Every new API endpoint must have input validation"
    added_to: skills/plan-before-code/SKILL.md
    effectiveness: 0.85

edges:
  - from: lesson-001
    to: rule-001
    relationship: graduated-to
```

This enables:
- Querying all lessons related to a specific discipline
- Tracking which lessons produced which rules
- Measuring effectiveness across the dependency chain

### Future: Cognee-Style Automation

Inspired by [cognee](https://github.com/topoteretes/cognee):

1. **Automatic observation** — Agent automatically scans output/errors after each run
2. **Graph-based storage** — Lessons stored as linked nodes with relationships
3. **Pattern matching** — Automated detection of recurring patterns (not just occurrence count)
4. **Proposed amendments** — System generates rule proposals, not just detection
5. **Evaluation/rollback** — Automated A/B testing of rule effectiveness

See **[Roadmap & Gaps](Roadmap-and-Gaps)** for implementation plans.

---

## The lesson-updater.sh Script

The `scripts/lesson-updater.sh` script automates pattern detection:

```bash
bash scripts/lesson-updater.sh
```

**What it does:**
1. Parses `tasks/lessons.md` for entries with `occurrences >= 3`
2. Groups by `error_type`
3. Outputs proposed rule amendments
4. Writes proposals to `tasks/proposed-amendments.md` for human review

**Output example:**
```
🥋 Copilot Agents Dojo — Lesson Updater
   Scanning tasks/lessons.md for recurring patterns...

⚠️  Recurring patterns detected:
   error_type: security-gap
   rule: "Every new API endpoint must have input validation before any business logic runs"
   ---

📝 Proposals written to tasks/proposed-amendments.md
   Review and merge approved rules into skills.md.
```

See **[Scripts & Automation](Scripts-and-Automation)** for the full scripts reference.

---

## Worked Example

See the complete worked example at [`skills/self-improvement/examples/lesson-entry.md`](https://github.com/andreaswasita/copilot-agents-dojo/blob/main/skills/self-improvement/examples/lesson-entry.md), which walks through:

1. A real scenario (agent forgets input validation on a new endpoint)
2. The complete YAML lesson entry
3. What makes the entry effective
4. How the lesson evolves from occurrence 1 → 2 → 3 → amendment
