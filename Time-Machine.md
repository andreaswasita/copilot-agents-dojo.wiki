# 🕰 Time Machine

The Dojo Control Plane treats **git history as a first-class UI** over the [Memory Vault](Memory-Vault). Every entry has a per-file Time Machine view, and the vault has a global Time Slider — both backed by the same `memory_history` MCP tool.

> Landed in PR #3 ("Phase 2: Obsidian compat + MCP memory server + Time Machine").

---

## Per-Entry Time Machine

On any memory entry in the Control Plane UI:

1. Click the **🕰 Time Machine** button on the entry header
2. Scrub through commits in a timeline
3. Preview the prior version side-by-side with the current one
4. Click **Restore** — the Control Plane writes the old content back and auto-commits with an audit-trail message

Restore is itself a commit. There's no "lose history" mode — every restore is reversible by restoring again.

## Vault-Wide Time Slider

In the Memory Browser, drag the **🕰 Time Slider** to a chosen commit. The cards view and the graph view both re-render to **the state of the vault at that commit**.

Use it to:

- Trace when a pattern was first promoted
- See which decisions were active at the time a bug was committed
- Show a teammate "this is what the architecture looked like when we made that call"

---

## Audit Trail

Every mutation via Time Machine writes a commit with:

- The triggering session ID (if available)
- The originating entry slug
- The action (`restore` / `supersede` / `link`)

These messages are queryable via the `memory_history` MCP tool, so an agent can reason about *why* an entry is in its current state, not just *what* it says.

---

## How it works under the hood

```
Control Plane UI
   │
   ├── REST: GET /api/memory/:id/history     ─┐
   │                                          │
   ├── REST: POST /api/memory/:id/restore     ├─→ git log + git show + git commit
   │                                          │   in the memory/ subtree
   └── MCP tool: memory_history              ─┘
```

`memory/` is a regular git subtree of the dojo checkout. No separate history store, no sidecar database — git **is** the history.

---

## See Also

- **[Memory Vault](Memory-Vault)** — the data Time Machine scrubs through
- **[MCP Memory Server](MCP-Memory-Server)** — programmatic access to the same history
- **[Self-Improving Curator](Self-Improving-Curator)** — a complementary "restore on demand" surface for `skills/` (separate from the vault but same instinct)
- `control-plane/README.md` — running the UI locally
