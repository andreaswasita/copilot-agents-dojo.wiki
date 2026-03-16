# Contributing

Welcome to the dojo. Contributions that sharpen the disciplines are always welcome.

---

## How to Contribute

1. **Fork the repo** and create a feature branch
2. **Follow the dojo rules**: use `tasks/todo.md` to plan your change, run `scripts/verify.sh` before submitting
3. **Open a PR** with a clear description of what you changed and why

---

## What We're Looking For

| Area | Examples |
|------|----------|
| **New skills** | Team-specific workflows, domain knowledge, new disciplines |
| **Skill refinements** | Improved instructions from real-world agent training |
| **Stack examples** | Rust, Ruby, Kotlin, Swift, PHP, Elixir standards for copilot-instructions.md |
| **Helper scripts** | metrics-report.sh, skill-lint.sh, lesson-graph.sh, or your own |
| **GitHub Actions** | Better enforcement, auto-labeling, lesson metrics in PR comments |
| **Real-world lessons** | If you've trained agents with the dojo and learned something, share it |
| **Wiki improvements** | Tutorials, worked examples, diagrams, clarifications |

See **[Roadmap & Gaps](Roadmap-and-Gaps)** for the full list of planned work.

---

## Guidelines

- **One concern per PR** — Don't bundle unrelated changes
- **Test locally** — Run scripts, verify skills trigger correctly
- **Don't over-engineer** — The dojo values simplicity
- **Match existing style** — Follow the conventions in existing SKILL.md files and scripts
- **Be respectful** — We're all here to learn

---

## Creating a New Skill

If you're adding a new skill, follow the structure:

```
skills/your-skill-name/
├── SKILL.md          # Required — YAML frontmatter + markdown instructions
├── examples/         # Optional — worked examples
├── references/       # Optional — docs loaded on demand
└── scripts/          # Optional — executable helpers
```

Use the [Skill Specification](Skill-Specification) and [Creating Custom Skills](Creating-Custom-Skills) as your guide.

**Checklist for skill PRs:**
- [ ] Folder name is lowercase with hyphens
- [ ] `name` in frontmatter matches folder name
- [ ] Description is specific about *what* and *when*
- [ ] Has When to Use, How to Use, Examples, and Anti-Patterns sections
- [ ] Under 500 lines
- [ ] Registered in `skills.md` index
- [ ] Tested with at least 3 trigger scenarios

---

## Adding a Helper Script

Scripts go in `scripts/` and should:

- Have a clear header comment explaining purpose and usage
- Use `set -euo pipefail` for safety
- Be self-contained (no external dependencies beyond standard tools)
- Be idempotent when possible (safe to run multiple times)
- Include helpful output (✅ ❌ ⚠️ status indicators)

---

## Reporting Issues

Open an issue with:
- What you expected
- What happened
- Steps to reproduce (if applicable)
- Which skill/script is involved

---

## License

By contributing, you agree that your contributions will be licensed under the [MIT License](https://github.com/andreaswasita/copilot-agents-dojo/blob/main/LICENSE).
