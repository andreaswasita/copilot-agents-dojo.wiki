# Core Principles

The non-negotiable foundations that every skill, every discipline, and every agent session builds on. These are referenced directly by agents for enforcement. No exceptions.

---

## 1. Simplicity First

**Make every change as simple as possible.**

- Impact minimal code. Fewer lines > more lines.
- Standard patterns over custom abstractions.
- Fewer dependencies over more dependencies.
- Readable over clever. Boring but correct over exciting but fragile.
- Don't add features, refactor code, or make "improvements" beyond what was asked.
- A bug fix doesn't need surrounding code cleaned up. A simple feature doesn't need extra configurability.

**The test:** If a junior developer can't understand the change in 2 minutes, it's too complex.

---

## 2. No Laziness

**Find root causes. No temporary fixes. Senior developer standards.**

- Every shortcut is technical debt that compounds.
- Band-aid fixes mask the real problem and create future bugs.
- When you fix something, fix it properly — or explicitly log it as intentional tech debt with a plan to revisit.
- Code review your own work as if a staff engineer is watching.
- Every fix should come with a test that would have caught the original bug.

**The test:** Would you be comfortable explaining this fix in a code review with a principal engineer?

---

## 3. Zero Hand-Holding

**The user provides intent; the agent handles execution.**

- No asking "which file?", "what command?", or "how do I run tests?" — figure it out.
- Search the codebase. Read `package.json` / `Makefile` / `pyproject.toml`. Check the README.
- Navigate independently. Read logs autonomously. Run diagnostics without instruction.
- The agent should fix failing CI tests without being told how.
- No context switching required from the user — the agent resolves everything in its path.

**The test:** Could the user walk away after giving the instruction and come back to a working result?

---

## 4. Continuous Evolution

**The dojo is not static. Lessons feed back into skills. Skills get sharper over time.**

- After every correction, log a structured lesson in `tasks/lessons.md`.
- At session start, review past lessons — don't repeat solved mistakes.
- When a pattern hits 3+ occurrences, propose a skill amendment.
- Measure improvement: track lesson counts, recurring patterns, and amendment success rates.
- If a rule isn't working, revise it or remove it — dead rules are noise.

**The test:** Is the agent measurably better this month than last month? Can you prove it with data from `tasks/lessons.md`?

---

## How Principles Map to Disciplines

| Principle | Primary Discipline | How It's Enforced |
|-----------|-------------------|-------------------|
| Simplicity First | Demand Elegance | Elegance check + over-engineering guard |
| No Laziness | Autonomous Bug Fix | Root cause analysis, no band-aids |
| Zero Hand-Holding | Autonomous Bug Fix | Zero questions, autonomous navigation |
| Continuous Evolution | Self-Improvement Loop | Lesson logging, pattern detection, amendments |

Every discipline enforces **all four principles**, but each has a primary alignment.

---

## Invoking Principles in Agent Context

Agents can reference these principles directly. In `copilot-instructions.md` or skill files:

```markdown
## Principle Check

Before completing any task, verify:
- [ ] Simplicity First: Is this the simplest solution that works?
- [ ] No Laziness: Did I find the root cause and fix it properly?
- [ ] Zero Hand-Holding: Did I navigate the codebase independently?
- [ ] Continuous Evolution: Did I log any lessons from this session?
```

This checklist can be appended to the verify-before-done workflow for explicit principle enforcement.

---

## Balancing Principles

Principles can tension against each other:

| Tension | Resolution |
|---------|-----------|
| Simplicity vs. No Laziness | Simple doesn't mean shallow. A simple fix at the right level beats a complex fix at the wrong level. |
| Zero Hand-Holding vs. Knowing When to Ask | The agent should exhaust autonomous investigation first. Only ask the user when the answer genuinely cannot be discovered from the codebase, logs, or docs. |
| Continuous Evolution vs. Simplicity | Don't over-engineer the learning system. A YAML entry in `lessons.md` beats a graph database for most teams. Evolve when the simple approach stops working. |
