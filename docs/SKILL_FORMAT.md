# Skill Format Reference

This document explains the structure and format of skill definition files used in this repository.

## File Structure

Each skill resides in its own folder under a category directory:

```
skills/<category>/<skill-name>/
├── README.md              # Human-readable overview
├── skill.md               # GitHub Copilot SKILL.md format
├── copilot-instructions.md # GitHub Copilot instructions format
├── claude.md              # Claude Code format
├── cursor.md              # Cursor format
├── windsurf.md            # Windsurf format
├── cline.md               # Cline format
└── universal.md           # Platform-agnostic format
```

## Platform-Specific Formats

### GitHub Copilot — `skill.md`

Uses YAML frontmatter with specific metadata fields:

```yaml
---
name: "Skill Name"
description: "Brief description of what this skill does"
version: "1.0.0"
applyTo: "**/*"  # Glob pattern for applicable files
---

# Skill Name

## Instructions

Your detailed instructions here...

## Examples

### Example 1: [Description]
...
```

**Key fields:**
- `name` — Display name for the skill
- `description` — Brief summary (used in tool descriptions)
- `version` — Semantic version
- `applyTo` — Glob pattern to auto-apply (e.g., `**/*.py` for Python files)

### GitHub Copilot — `copilot-instructions.md`

This format is intended for `.github/copilot-instructions.md` or `.instructions/*.md` files that apply workspace-wide:

```markdown
# Skill Name

Instructions that will be applied to all Copilot interactions in this workspace.

## Rules

1. Rule one
2. Rule two

## Examples

...
```

No YAML frontmatter required for `copilot-instructions.md` placed in `.github/`.

### Claude Code — `claude.md`

Follows the `CLAUDE.md` convention used by Claude Code:

```markdown
# Skill Name

## Context
Brief context about when these instructions apply.

## Instructions

Detailed instructions...

## Guidelines

- Guideline 1
- Guideline 2

## Examples

...
```

Claude Code reads `CLAUDE.md` from the project root. You can also place instructions in `CLAUDE.md` files in subdirectories for path-scoped instructions.

### Cursor — `cursor.md`

Follows the `.cursorrules` format:

```markdown
# Skill Name

You are an expert in [domain]. Follow these rules:

## Rules

1. Always...
2. Never...
3. When...

## Code Style

- Preference 1
- Preference 2
```

Copy this content directly into your `.cursorrules` file. Cursor supports plain markdown with clear, imperative instructions.

### Windsurf — `windsurf.md`

Follows the `.windsurfrules` format:

```markdown
# Skill Name

## Rules

- Rule 1
- Rule 2

## Patterns

Describe patterns to follow...
```

### Cline — `cline.md`

Follows the `.clinerules` format:

```markdown
# Skill Name

## Instructions

Clear instructions for Cline to follow...

## Constraints

- Constraint 1
- Constraint 2
```

### Universal — `universal.md`

Platform-agnostic format that can be adapted to any AI assistant:

```markdown
# Skill Name

## Overview
What this skill does and when to use it.

## Instructions
Step-by-step instructions for the AI to follow.

## Rules
Numbered list of rules to always follow.

## Examples
Input/output examples demonstrating expected behavior.

## Anti-patterns
What NOT to do.
```

## Writing Effective Instructions

### Do's

- **Be specific** — "Add JSDoc comments with @param and @returns tags" not "Add documentation"
- **Use examples** — Show expected input and output
- **Number your rules** — Ordered lists are easier for AI models to follow
- **Cover edge cases** — "If no tests exist, create a new test file at `__tests__/<filename>.test.ts`"
- **Set boundaries** — "Only modify the specified function, do not refactor surrounding code"

### Don'ts

- **Avoid vague language** — "Write good code" is not actionable
- **Don't be too long** — Instructions over 2000 words lose effectiveness
- **Don't contradict** — Ensure rules don't conflict with each other
- **Don't assume context** — Each file should be self-contained
- **Don't include platform-specific syntax in the wrong file** — Keep formats clean

## Content Sections

Every skill should include these conceptual sections (naming may vary by platform):

1. **Context/Overview** — What the skill does, when to activate it
2. **Core Instructions** — The main rules and procedures
3. **Guidelines/Preferences** — Soft preferences and style choices
4. **Examples** — At least 2-3 concrete examples
5. **Anti-patterns** — Common mistakes to avoid
6. **Edge Cases** — How to handle unusual situations
