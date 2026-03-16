# Subagent Strategy — Deep Dive

The Subagent Strategy is one of the Six Disciplines. This page provides the expanded guide for effectively delegating work across subagents — a critical capability as GitHub Copilot's 2026 agent features support multi-agent coordination.

---

## Why Subagents Matter

As coding tasks grow complex, a single agent context becomes a bottleneck:
- **Context window pollution** — Research artifacts clutter the working context
- **Serial execution** — Investigation and implementation happen sequentially instead of in parallel
- **Cognitive overload** — The agent tries to hold too many threads at once

Subagents solve this by delegation: **one task per subagent, clean main context, parallel execution**.

---

## The Five Subagent Roles

### 1. Research Subagent

**Mission:** Gather information before implementation begins.

**Deploy when:**
- Implementing unfamiliar features
- Evaluating library options
- Understanding third-party APIs or documentation

**Example prompt:**
```
"Research how WebSocket connections are handled in this codebase.
Check: (1) existing WebSocket dependencies in package.json,
(2) any existing WebSocket implementations in src/,
(3) the connection lifecycle pattern used.
Return: summary of findings with file locations."
```

**Deliverable:** Findings report with file paths and recommendations.

### 2. Analysis Subagent

**Mission:** Analyze data to support decision-making.

**Deploy when:**
- Debugging complex issues (analyze logs, stack traces)
- Profiling performance (identify bottlenecks)
- Evaluating code quality (complexity metrics, smell detection)

**Example prompt:**
```
"Analyze the error logs in logs/api-errors.log from the last 24 hours.
Identify: (1) the top 3 most frequent error types,
(2) whether they correlate with specific endpoints,
(3) any patterns in timing or request parameters.
Return: ranked list of findings with evidence."
```

**Deliverable:** Analysis with evidence and ranked findings.

### 3. Refactor Subagent

**Mission:** Explore alternative implementations.

**Deploy when:**
- The Demand Elegance discipline triggers
- Multiple implementation approaches exist
- Code smell identified, best restructuring unclear

**Example prompt:**
```
"The UserService class (src/services/UserService.ts) has grown to 400 lines.
Explore: (1) which methods are cohesive groups,
(2) propose a split into 2-3 smaller services,
(3) identify which tests in tests/services/ would be affected.
Return: proposed service boundaries with method listings."
```

**Deliverable:** Refactoring proposal with affected files and test impact.

### 4. Test Subagent

**Mission:** Write and run tests in parallel with implementation.

**Deploy when:**
- During the verification phase
- When test coverage gaps are identified
- For TDD workflows (write tests first)

**Example prompt:**
```
"Write tests for the new rate-limiting middleware in src/middleware/rateLimit.ts.
Cover: (1) requests under the limit pass through,
(2) requests at the limit are throttled with 429,
(3) rate limits reset after the window expires,
(4) different rate limits for authenticated vs anonymous users.
Framework: Vitest. Pattern: match existing tests in tests/middleware/."
```

**Deliverable:** Test files ready to commit.

### 5. Review Subagent

**Mission:** Audit changes before they're marked complete.

**Deploy when:**
- Before marking any task complete
- Before creating a pull request
- When self-review objectivity is needed

**Example prompt:**
```
"Review the changes in the current branch against main.
Check: (1) do changes match the plan in tasks/todo.md,
(2) any regressions or missing edge cases,
(3) are there debug artifacts (console.log, TODO comments),
(4) does the code follow existing conventions.
Return: review findings using the 🔴/🟡/🟢 severity format."
```

**Deliverable:** Structured review using the code-review skill format.

---

## Delegation Best Practices

### Writing Good Subagent Instructions

**Be specific about:**
1. **The mission** — What exactly should the subagent investigate or produce?
2. **The boundaries** — Which files, APIs, or resources to focus on
3. **The deliverable** — What format should the results take?
4. **The constraints** — Time budget, scope limits, what NOT to do

**Bad delegation:**
> "Look into the performance issue"

**Good delegation:**
> "Profile the `/api/users` endpoint. Check: (1) database query count and duration, (2) middleware chain overhead, (3) response serialization time. Return: ranked list of bottlenecks with evidence."

### Parallel vs. Sequential

| Use Parallel | Use Sequential |
|-------------|----------------|
| Independent investigations | Each step depends on previous results |
| Multiple hypotheses to test | Sequential decision points |
| Research + implementation prep | Discovery → plan → execute |

**Parallel example:**
```
Simultaneously spawn:
  - Subagent A: Profile database queries for /api/users
  - Subagent B: Profile middleware chain for /api/users
  - Subagent C: Check if caching is configured for this endpoint
Compare findings → identify the real bottleneck
```

**Sequential example:**
```
Step 1: Research subagent → identify the tech stack and patterns
Step 2: Analysis subagent → evaluate the specific problem area (using Step 1 findings)
Step 3: Implementation → fix the issue (using Step 2 analysis)
```

---

## Multi-Agent Coordination Protocol

When multiple subagents work on related problems:

### Conflict Resolution

1. **Detection:** Compare subagent reports for contradictions
2. **Re-run with specifics:** If results conflict, spawn a new subagent with more targeted instructions
3. **Majority consensus:** If 2 of 3 subagents agree, weight toward the majority
4. **Escalate:** If all approaches fail, log the conflict in `tasks/lessons.md` and present options to the user

### Reporting Structure

```
Main Agent (coordinator)
    ├── Research Subagent → findings report
    ├── Analysis Subagent → diagnosis report
    ├── Test Subagent → test results
    └── Review Subagent → quality audit
         │
         ↓
   Main Agent integrates all reports
   Makes implementation decisions
   Executes with full context
```

### Avoiding Subagent Waste

- **Don't spawn subagents for trivial tasks** — Reading one file doesn't need delegation
- **Don't spawn overlapping subagents** — Clear mission boundaries prevent duplicate work
- **Set scope limits** — "Focus only on files in `src/auth/`" prevents context sprawl
- **Review output critically** — Subagents can make mistakes too

---

## Real-World Patterns

### Pattern: Bug Investigation

```
User: "The search results page is slow"

Main Agent:
  → Spawn Research Subagent: "Find search-related code, DB queries, and caching config"
  → Spawn Analysis Subagent: "Profile the /api/search endpoint response time breakdown"

Research returns: "Search uses Elasticsearch, queries in src/search/query.ts, no caching layer"
Analysis returns: "95% of response time is in DB query, N+1 loading related items"

Main Agent: Root cause identified — N+1 query in search results.
  → Fix: batch load related items
  → Spawn Test Subagent: "Write tests for the optimized search query"
  → Spawn Review Subagent: "Verify fix doesn't change result ordering or content"
```

### Pattern: Feature Implementation

```
User: "Add OAuth2 login with Google"

Main Agent plans:
  → Spawn Research Subagent: "Check existing auth patterns, dependencies, OAuth libraries in use"

Research returns: "Using passport.js, existing local auth in src/auth/, Google OAuth not configured"

Main Agent implements OAuth integration
  → Spawn Test Subagent: "Write tests for OAuth flow — success, failure, token refresh"
  → Spawn Review Subagent: "Security audit — check token handling, CSRF, redirect validation"
```

### Pattern: Codebase Exploration

```
User: "Understand this monorepo and add a new microservice"

Main Agent:
  → Spawn 3 Research Subagents in parallel:
    A: "Map the top-level structure — packages, shared libs, configs"
    B: "Identify the build system, CI pipeline, deployment patterns"
    C: "Find an existing microservice to use as a template"

All return → Main Agent has full context to scaffold the new service correctly
```
