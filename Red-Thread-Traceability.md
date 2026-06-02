# 🧵 Red-Thread Traceability (TOGAF)

Implements the red-thread pattern from [*Keeping the TOGAF Red Thread Unbroken*](https://wasita.net/blog/red-thread-togaf-traceability) — **as an enforced framework, not prose**. Landed in [PR #8](https://github.com/andreaswasita/copilot-agents-dojo/pull/8), merged 2026-05-26.

---

## The Contract

> **No artifact at layer N+1 may persist unless it carries a verified link to a parent at layer N.**

Frontmatter is the schema. `scripts/verify-traceability.sh` is the gate. `docs/rtm-*.md` is the byproduct.

---

## The Cascade

```
BR  (Business Requirement)        ← TOGAF Phase A/B — business-architect (eliciting)
 │
 ▼
FR  (Functional Requirement)      ← TOGAF Phase C — solution-architect (deriving)
NFR (Non-Functional Requirement)  ← TOGAF Phase C — solution-architect (deriving)
SR  (Security Requirement)        ← cross-cutting B–E — security-engineer (deriving)
 │
 ▼
IR  (Integration Requirement)     ← TOGAF Phase D/E — platform-architect (deriving)
TR  (Technology Requirement)      ← TOGAF Phase D/E — platform-architect (deriving)
```

Each artifact is a YAML-front-mattered markdown file with a `parent_ids` list, an `owner`, a `ratified` flag, and a **measurable** `target`. The persona that *elicits* a layer can never be the one that *derives* the layer above — the cascade enforces role separation.

---

## What it adds to the dojo

| Area | Files |
|---|---|
| **Schema** | [`spec/artifact-schema.md`](https://github.com/andreaswasita/copilot-agents-dojo/blob/main/spec/artifact-schema.md) — BR/FR/NFR/SR/IR/TR YAML with `parent_ids`, ratification, measurability hardlines |
| **Skills** | [`derive-nfr-from-driver`](https://github.com/andreaswasita/copilot-agents-dojo/tree/main/skills/derive-nfr-from-driver), [`derive-security-from-risk`](https://github.com/andreaswasita/copilot-agents-dojo/tree/main/skills/derive-security-from-risk), [`traceability-gate`](https://github.com/andreaswasita/copilot-agents-dojo/tree/main/skills/traceability-gate) |
| **Personas** | [`business-architect`](https://github.com/andreaswasita/copilot-agents-dojo/blob/main/agents/business-architect.md) (Phase A/B), [`solution-architect`](https://github.com/andreaswasita/copilot-agents-dojo/blob/main/agents/solution-architect.md) (Phase C), [`platform-architect`](https://github.com/andreaswasita/copilot-agents-dojo/blob/main/agents/platform-architect.md) (Phase D/E). The existing `architect` stays for back-compat; `security-engineer` was rewired to own SR derivation. |
| **Scripts** | `scripts/verify-traceability.sh` (parent-link gate, layer-cascade validation, cycle detection, `--strict` for CI); `scripts/gen-rtm.sh` (RTM as gate byproduct). Both hooked into `scripts/verify.sh`. |
| **Sample cascade** | [`requirements/sample/`](https://github.com/andreaswasita/copilot-agents-dojo/tree/main/requirements/sample) — the full BR → FR → NFR×2 → SR → IR → TR cascade from the blog (bilingual mining-docs engagement) |
| **Generated artifact** | [`docs/rtm-sample.md`](https://github.com/andreaswasita/copilot-agents-dojo/blob/main/docs/rtm-sample.md) — auto-emitted Requirements Traceability Matrix |

---

## The Gate

```bash
# Permissive (warns on unratified leaves, exits 0)
bash scripts/verify-traceability.sh requirements/sample

# Strict (CI mode — fails on any unratified artifact)
bash scripts/verify-traceability.sh --strict requirements/sample

# Side-effect: regenerate the RTM
bash scripts/gen-rtm.sh requirements/sample
```

The gate enforces:

- **Parent links exist** — every non-root artifact resolves its `parent_ids` to real artifacts
- **Layer cascade is legal** — an FR can't parent a BR, a TR can't parent an NFR, and so on
- **No cycles** — uses a proper "node reachable as its own ancestor" check (a naïve cycle-detector was caught flagging diamond DAGs as cycles during development)
- **Ratification** — `--strict` rejects any unratified artifact (signed-off `ratified` field with an ARB ID)
- **Measurability** — `target` must be present and quantitative on NFRs, SRs, and TRs

---

## Why this matters

Most "traceability" lives in Confluence spreadsheets that drift the moment code lands. The dojo treats the requirement cascade as **versioned artifacts under the same CI gate as the code that satisfies them**. When the gate runs in `--strict`, an unsourced NFR breaks the build the same way an unmocked external call would.

The framework is also **anti-shortcut by design**:

- The eliciting persona (`business-architect`) is **kept naïve of learned derivation patterns** — it cannot peek at `memory/patterns/` while authoring BRs, because that would smuggle solution-layer thinking into the business layer.
- The traceability gate runs **before** the spec-checker in `scripts/verify.sh`, so red-thread breaks block PRs before style nits do.

---

## See Also

- 📝 The original blog post: [Keeping the TOGAF Red Thread Unbroken](https://wasita.net/blog/red-thread-togaf-traceability)
- [PR #8](https://github.com/andreaswasita/copilot-agents-dojo/pull/8) — the merged implementation
- [`spec/artifact-schema.md`](https://github.com/andreaswasita/copilot-agents-dojo/blob/main/spec/artifact-schema.md) — the full schema
- **[Roadmap & Gaps](Roadmap-and-Gaps)** — open follow-ups (e.g. wire the curator to require a traceability-gate pass before promoting a learned derivation skill)
