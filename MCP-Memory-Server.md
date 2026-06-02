# 🔌 MCP Memory Server

The dojo ships an MCP (Model Context Protocol) server — **`@dojo/mcp-memory`** — that exposes the [Memory Vault](Memory-Vault) to any MCP-capable agent: Claude Code, Copilot CLI, Cursor, VS Code, or anything else that speaks MCP over stdio.

Agents read and write the vault through **10 tools and 2 resource types** instead of parsing files directly.

---

## Setup

```bash
cd control-plane
pnpm install
pnpm --filter @dojo/mcp-memory build
```

Output: `control-plane/packages/mcp-memory/dist/index.js` (the stdio binary).

Wire it into your `.mcp.json` (or use the Control Plane's **🔌 Wire MCP memory server** toggle on the Install page). Sample configs ship under `control-plane/packages/mcp-memory/examples/`.

---

## The 10 Tools

| Tool | What it does |
|---|---|
| `memory_list` | List entries with filters (`type`, `tag`, `since`, `q`) |
| `memory_search` | Full-text search across title + body |
| `memory_get` | Read one entry (frontmatter + body + backlinks) |
| `memory_create` | Create a new entry (auto-slugs, writes frontmatter, runs link-index) |
| `memory_link` | Add a bidirectional `[text](path)` link between two entries |
| `memory_supersede` | Mark one decision as superseded by another |
| `memory_history` | Per-entry git log (sha, date, author, message, optional session-id) |
| `memory_recent_sessions` | Last *N* session entries (used by the auto-boot prompt) |
| `memory_decisions_active` | All non-superseded decisions (used by the auto-boot prompt) |
| `memory_patterns_for_context` | Patterns matching current language / task context |

## The 2 Resource Types

| URI | Returns |
|---|---|
| `memory://INDEX` | The Map of Content |
| `memory://{type}/{slug}` | A single entry (one resource per file in the vault) |

---

## Session Auto-Resume

The installed `.github/copilot-instructions.md` instructs agents to call these on every session start:

1. `memory_recent_sessions` — "what was I last working on?"
2. `memory_decisions_active` — "what architectural constraints am I still bound by?"

And on session completion:

3. `memory_create({ type: 'session' })` — "what just happened, in 5 bullets?"

The result: a Copilot/Claude/Cursor session opens with the right context already loaded, and closes by writing a record so the next session can continue. No human-in-the-loop required.

---

## Why MCP and not a direct file API?

- **Multi-agent uniformity** — Claude Code, Copilot CLI, Cursor all speak MCP; one server serves all of them
- **Tool-call hygiene** — the agent calls `memory_link(a, b)` rather than parsing markdown and computing relative paths, so there's no "agent rewrote my whole file to add one wikilink" failure mode
- **Auditable** — every mutation goes through a typed surface; the server is the gate, not a happy-path

---

## See Also

- **[Memory Vault](Memory-Vault)** — what the server exposes
- **[Time Machine](Time-Machine)** — paired UI for git-history restore
- `docs/memory-mcp.md` — full wire-protocol reference with examples
- `control-plane/packages/mcp-memory/README.md` — package-level setup
