# Creating Custom Skills

How to build your own skills — from scratch, from lessons, or for team-specific workflows. This page expands on the `skill-creator` meta-skill.

---

## When to Create a Skill

| Signal | Action |
|--------|--------|
| A lesson pattern hits 3+ occurrences | Graduate the lesson to a skill |
| Your team has a recurring workflow agents mess up | Codify it as a skill |
| A new technology or convention needs agent guidance | Create a skill for it |
| You notice agents consistently making the same type of error | Formalize the prevention |

**When NOT to create a skill:**
- A pattern only appeared once — that's a lesson, not a skill
- The behavior is already covered by an existing skill — amend, don't duplicate
- The instruction is too vague to test — "write good code" isn't a skill

---

## Quick Start: From Template

```bash
# 1. Create the skill folder
mkdir -p skills/my-new-skill

# 2. Copy the template
cp template/SKILL.md skills/my-new-skill/SKILL.md

# 3. Edit the SKILL.md
# - Set name to match folder name
# - Write the description (trigger mechanism)
# - Fill in instructions, examples, anti-patterns

# 4. Register in skills.md
# Add the skill to the index
```

---

## Step-by-Step Guide

### Step 1: Capture Intent

Before writing anything, clarify:

1. **What should this skill teach the agent to do?**
2. **When should it activate?** (trigger phrases, contexts, conditions)
3. **What does a good outcome look like?** (expected behavior)
4. **What are the common mistakes?** (anti-patterns to prevent)

If creating from lessons, review relevant entries in `tasks/lessons.md`:
```bash
# Find lessons related to your pattern
grep -A 5 "error_type: security-gap" tasks/lessons.md
```

### Step 2: Write the SKILL.md

#### YAML Frontmatter (Critical)

```yaml
---
name: api-input-validation       # lowercase, hyphens, matches folder name
description: >-
  Ensures every new API endpoint has input validation before business logic runs.
  Use when creating new endpoints, adding request handlers, modifying API routes,
  or when the agent is about to write a controller action. Also triggers when
  reviewing PR diffs that include new route definitions.
---
```

**Description tips:**
- Be slightly pushy — agents undertrigger more than they overtrigger
- Include specific trigger phrases the user might say
- Mention the contexts where this matters
- Describe both the *what* and the *when*

#### Markdown Body

```markdown
# API Input Validation

Every API endpoint validates input before executing business logic. No exceptions.

## When to Use
- Creating a new API endpoint or route handler
- Adding parameters to an existing endpoint
- Reviewing code that includes new routes
- Any time request data flows into business logic

## When to Skip
- Internal-only endpoints with trusted callers (document why)
- Health check endpoints with no input

## How to Use

### Step 1: Identify Inputs
List all inputs: path params, query params, request body, headers.

### Step 2: Define Validation Schema
Write the schema BEFORE the handler:

```typescript
// TypeScript with Zod
const createUserSchema = z.object({
  email: z.string().email(),
  name: z.string().min(1).max(100),
  role: z.enum(["user", "admin"]),
});
```

```python
# Python with Pydantic
class CreateUserRequest(BaseModel):
    email: EmailStr
    name: str = Field(min_length=1, max_length=100)
    role: Literal["user", "admin"]
```

### Step 3: Validate at Entry Point
Apply validation as the first operation in the handler.

### Step 4: Handle Validation Errors
Return clear error messages with appropriate HTTP status codes (400/422).

## Examples

**Bad — No validation:**
```python
@app.post("/api/users")
async def create_user(request: Request):
    data = await request.json()
    # Business logic with raw, unvalidated data
    user = User(**data)  # 💥 Anything could be in data
```

**Good — Validated:**
```python
@app.post("/api/users")
async def create_user(payload: CreateUserRequest):
    # Pydantic already validated; safe to use
    user = User(email=payload.email, name=payload.name)
```

## Guidelines
- Schema goes BEFORE handler logic, not after
- Validate at the boundary, trust internally
- Return helpful error messages (field name + what's wrong)
- The validation layer is a security boundary — treat it seriously

## Anti-Patterns
- Validating inside business logic instead of at the boundary
- Catching validation errors and silently using defaults
- Skipping validation because "the frontend validates"
- Copy-pasting validation logic instead of using a schema library
```

### Step 3: Add Supporting Resources (Optional)

```
skills/api-input-validation/
├── SKILL.md                    # Required
├── examples/
│   ├── express-example.md      # Express.js + Zod worked example
│   └── fastapi-example.md      # FastAPI + Pydantic worked example
├── references/
│   └── common-schemas.md       # Reusable schema patterns
└── scripts/
    └── check-validation.sh     # Script to grep for unvalidated endpoints
```

### Step 4: Register the Skill

Add to `skills.md`:

```markdown
### [`skills/api-input-validation`](skills/api-input-validation/SKILL.md) — API Input Validation
Ensures every new API endpoint has input validation before business logic runs.
```

Add to `.github/copilot-instructions.md` if it should be listed as a practical skill:

```markdown
- **[API input validation](../skills/api-input-validation/SKILL.md)**: For creating or modifying API endpoints
```

### Step 5: Test the Skill

Ask the agent to perform tasks that should trigger the skill:

| Test | What to Check |
|------|--------------|
| "Add a POST /api/users endpoint" | Does the agent include validation? |
| "Create a new API route for orders" | Does it follow the schema-first workflow? |
| "I need a handler for file uploads" | Does validation trigger even for non-JSON? |
| "Fix the bug in the login endpoint" | Does it NOT trigger for bug fixes? (unless relevant) |

Iterate until the skill produces consistent, high-quality results.

---

## Creating Skills from Lessons

The most reliable path to useful skills:

### 1. Identify the Pattern

Look for lessons with 3+ occurrences in `tasks/lessons.md`:

```bash
bash scripts/lesson-updater.sh
```

Or manually search:
```bash
grep "occurrences: [3-9]" tasks/lessons.md
```

### 2. Extract the Common Thread

From multiple lesson entries, identify:
- What error type do they share?
- What's the common root cause pattern?
- What rule would have prevented all of them?

### 3. Draft the Skill

Use the pattern:
```
Lesson: "Forgot validation on POST /api/preferences"
Lesson: "No input check on PUT /api/settings"
Lesson: "Raw user input passed to SQL query in /api/search"

Common thread: No input validation at API boundaries
Skill: api-input-validation
```

### 4. Update the Lesson Entries

After the skill is created, update the source lessons:

```yaml
- date: 2026-03-15
  error_type: security-gap
  trigger: "No input validation on POST /api/preferences"
  occurrences: 3
  status: amended-to-skill    # ← changed from "active"
  amendment: "Created skills/api-input-validation"
```

---

## Skill Quality Checklist

Before considering a skill complete:

- [ ] **Name** matches folder name (lowercase, hyphens)
- [ ] **Description** is specific about what and when
- [ ] **When to Use** includes concrete trigger conditions
- [ ] **How to Use** has step-by-step workflow
- [ ] **Examples** show good and bad approaches
- [ ] **Anti-Patterns** list common mistakes
- [ ] **Registered** in `skills.md` index
- [ ] **Tested** with at least 3 different trigger scenarios
- [ ] **Under 500 lines** (extract to references/ if longer)

---

## Sharing Skills

Skills are designed to be portable:

1. **Same repo:** Drop into the `skills/` directory
2. **Different repo:** Copy the skill folder and reference in that repo's `skills.md`
3. **Community:** Submit a PR to the dojo repo — see [Contributing](Contributing)

The dojo is built to be **the meta-repository** for Copilot skills. Your custom skills could help thousands of other users.
