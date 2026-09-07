# Pstack-inspired patterns

The dojo has adopted a focused set of ideas from [pstack](https://github.com/cursor/plugins/tree/main/pstack), created by **Lauren Tan** and released under the MIT license.

This is an adaptation, not a vendored copy. The dojo keeps its own skill specification, tier model, verification gate, memory vault, platform-neutral tool names, and sub-agent limits.

**Implementation:** [Pull request #75](https://github.com/andreaswasita/copilot-agents-dojo/pull/75)

---

## What we adopted

### Architecture sketching

The new `architecture-sketching` practical skill asks agents to define the contract before implementation:

- Data shapes, identifiers, valid states, and errors
- Public signatures, commands, events, or endpoints
- Module ownership and dependency direction
- Credible alternatives and the deciding tradeoff
- Static and real-artifact verification
- Observable signals that invalidate the design

The sketch is treated as a hypothesis. Repeated casts, escape hatches, hidden caller knowledge, shared-state surprises, or recurring special cases trigger redesign instead of more patches.

### Two kinds of parallel work

`subagent-strategy` now distinguishes:

| Mode | Purpose |
|---|---|
| **Decomposition** | Different agents own independent files, layers, or research questions. |
| **Competition** | Isolated agents attempt the same high-risk design; a model-blind judge scores them against one rubric; the lead selects a coherent base. |

Competition is reserved for consequential, weak-precedent decisions. Routine work continues to use decomposition or a single owner.

### Evidence-based completion

`verify-before-done` now requires an explicit verdict:

| Verdict | Meaning |
|---|---|
| `VERIFIED` | Evidence proves the success predicate on the real artifact. |
| `NOT VERIFIED` | Evidence proves the result is wrong or regressed. |
| `INCONCLUSIVE` | The check was unavailable or could not distinguish success from failure. |

Unit tests and the dojo gate remain mandatory, but they no longer substitute for checking the affected browser flow, CLI, API, package, migration, or performance measurement.

---

## What we deliberately did not adopt

- Hard-coded model names or provider-specific agent primitives
- Mandatory multi-agent competition for ordinary features
- One skill for every engineering principle
- Shared candidate workspaces
- Treating sub-agent summaries as proof

The dojo folds small principles into existing disciplines and validates portable frontmatter, platform support, generated indexes, and command shims through `scripts/verify.sh`.

---

## Attribution

Lauren Tan's pstack supplied the source ideas for architecture-first sketches, competitive design exploration, and stronger real-artifact verification. The dojo implementation rewrites those ideas for GitHub Copilot agents and acknowledges pstack's MIT license and authorship.

See also:

- [Practical Skills](Practical-Skills)
- [Subagent Strategy](Subagent-Strategy)
- [Scripts and Automation](Scripts-and-Automation)
- [Skill Specification](Skill-Specification)
