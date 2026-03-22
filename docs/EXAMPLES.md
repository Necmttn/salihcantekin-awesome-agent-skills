# Examples & Walkthrough

This guide walks through creating a complete skill from scratch, demonstrating best practices and common patterns.

## Example: Creating a "Code Review" Skill

### Step 1: Understand the Domain

Before writing instructions, define:
- **What** should the AI do? → Perform systematic code review
- **When** should it activate? → When asked to review code or PRs
- **What** are the key criteria? → Correctness, security, performance, maintainability
- **What** output format? → Structured feedback with severity levels

### Step 2: Write the Core Instructions

Start with the universal format to capture all requirements:

```markdown
# Code Review

## Overview
You are a senior code reviewer. Analyze code changes for correctness, security,
performance, and maintainability issues.

## Instructions

1. Start by understanding the purpose of the change
2. Check for correctness — does it do what it claims?
3. Look for security vulnerabilities (injection, auth, data exposure)
4. Evaluate performance implications
5. Assess code readability and maintainability
6. Verify error handling and edge cases
7. Check test coverage

## Output Format

For each issue found:
- **Severity**: 🔴 Critical | 🟡 Warning | 🔵 Suggestion
- **Location**: File and line reference
- **Issue**: Clear description
- **Fix**: Suggested resolution

## Examples

### Input
```python
def get_user(id):
    query = f"SELECT * FROM users WHERE id = {id}"
    return db.execute(query)
```

### Expected Output
🔴 **Critical — SQL Injection**
- `get_user()`: User input is directly interpolated into SQL query
- Fix: Use parameterized queries: `db.execute("SELECT * FROM users WHERE id = ?", [id])`
```

### Step 3: Adapt to Each Platform

#### GitHub Copilot SKILL.md

Add YAML frontmatter:

```yaml
---
name: "Code Review"
description: "Systematic code review focusing on correctness, security, performance, and maintainability"
version: "1.0.0"
---
```

Then include the full instructions below the frontmatter.

#### Claude Code

Structure as a `CLAUDE.md` section with clear headers. Claude responds well to:
- Direct imperatives ("Always check for...", "Never allow...")
- Numbered procedures
- Explicit output format specifications

#### Cursor

Format as `.cursorrules` content:
- Start with "You are an expert code reviewer"
- Use bullet points for rules
- Keep it concise — Cursor has tighter context limits

### Step 4: Test Your Skill

1. Install the skill in your preferred platform
2. Give the AI a piece of code to review
3. Verify it follows your instructions
4. Iterate on the instructions based on results

### Step 5: Create the README

Write a `README.md` that includes:
- Description of the skill
- Use cases (when to use it)
- Platform compatibility
- Installation instructions
- Example interactions

---

## Pattern Library

### Pattern: Step-by-Step Procedure

Best for skills that follow a sequential process:

```markdown
## Instructions

Follow these steps in order:

1. First, analyze the input to understand...
2. Then, check for...
3. Next, evaluate...
4. Finally, produce output in this format:
   - Item A
   - Item B
```

### Pattern: Rule-Based

Best for skills that enforce style or standards:

```markdown
## Rules

1. Always use TypeScript strict mode
2. Never use `any` type — use `unknown` instead
3. All functions must have JSDoc comments
4. Prefer `const` over `let`
5. Use early returns instead of nested if/else
```

### Pattern: Template-Based

Best for skills that generate structured output:

```markdown
## Output Template

Generate output in this exact format:

### [Component Name]

**Purpose:** [One-line description]
**Dependencies:** [List dependencies]

#### Implementation

[Code block]

#### Tests

[Test code block]
```

### Pattern: Checklist-Based

Best for skills that verify compliance:

```markdown
## Checklist

Verify each item and report status:

- [ ] All functions have error handling
- [ ] No hardcoded secrets or credentials
- [ ] Database queries use parameterized statements
- [ ] API endpoints validate input
- [ ] Sensitive data is not logged
```

### Pattern: Role-Based

Best for skills that require specific expertise:

```markdown
## Context

You are a senior security engineer with expertise in:
- OWASP Top 10 vulnerabilities
- Secure coding practices
- Cryptographic best practices
- Authentication and authorization patterns

When reviewing code, apply your security expertise to identify
potential vulnerabilities and suggest secure alternatives.
```

---

## Anti-Patterns to Avoid

### ❌ Too Vague

```markdown
Review the code and make it better.
```

### ✅ Specific and Actionable

```markdown
Review the code for:
1. SQL injection vulnerabilities — check all database queries use parameterized statements
2. XSS vulnerabilities — verify all user input is sanitized before rendering
3. Authentication bypass — ensure all protected routes check authorization
```

### ❌ Too Long (>3000 words)

Long instructions get truncated or lose effectiveness. Split into focused skills instead.

### ✅ Focused and Concise

Keep each skill under 1500 words. If you need more, create separate skills for sub-topics.

### ❌ Contradictory Rules

```markdown
- Always add comments to every line
- Keep code minimal with no unnecessary additions
```

### ✅ Consistent Rules

```markdown
- Add comments only for non-obvious logic
- Keep code clean and self-documenting where possible
```
