# Platform Adaptation Guide

This guide explains how to install and configure skills for each supported AI coding platform.

## Quick Reference

| Platform | Config File | Location | Merge Strategy |
|----------|------------|----------|---------------|
| GitHub Copilot (SKILL) | `SKILL.md` / `.instructions.md` | `.instructions/` directory | One file per skill |
| GitHub Copilot (Global) | `copilot-instructions.md` | `.github/copilot-instructions.md` | Append to file |
| Claude Code | `CLAUDE.md` | Project root | Append to file |
| Cursor | `.cursorrules` | Project root | Append to file |
| Windsurf | `.windsurfrules` | Project root | Append to file |
| Cline | `.clinerules` | Project root | Append to file |
| Aider | `CONVENTIONS.md` | Project root | Append to file |
| Continue.dev | `.continuerules` | `.continue/` directory | Config file |
| JetBrains AI | IDE Settings | AI Assistant settings | Paste in settings |
| Amazon Q | `.md` rules | `.amazonq/rules/` directory | One file per skill |
| Zed AI | `settings.json` | `.zed/settings.json` | JSON config |
| Sourcegraph Cody | Custom instructions | `.cody/` directory | Config file |

---

## GitHub Copilot (VS Code)

GitHub Copilot supports two modes of custom instructions:

### SKILL.md (On-Demand Skills)

Skills are invoked explicitly and provide domain-specific expertise.

```bash
# Create the instructions directory
mkdir -p .instructions

# Copy a skill
cp skills/software-development/code-review/skill.md .instructions/code-review.md
```

The YAML frontmatter controls behavior:

```yaml
---
name: "Code Review"
description: "Performs systematic code review"
version: "1.0.0"
applyTo: "**/*"
---
```

- `applyTo: "**/*"` — Auto-applies to all files
- `applyTo: "**/*.py"` — Auto-applies only to Python files
- Remove `applyTo` — Skill must be explicitly invoked

### copilot-instructions.md (Workspace-Wide)

These instructions apply to every Copilot interaction in the workspace:

```bash
# Create or append to workspace instructions
mkdir -p .github
cat skills/software-development/code-review/copilot-instructions.md >> .github/copilot-instructions.md
```

### Tips for GitHub Copilot

- Keep total instructions under 8,000 tokens for best results
- Use `.instructions/` for skill-specific rules you want to toggle
- Use `.github/copilot-instructions.md` for always-on workspace rules
- Skills in `.instructions/` can have `applyTo` patterns for automatic activation

---

## Claude Code

Claude Code reads instructions from `CLAUDE.md` files:

```bash
# Append skill to project root CLAUDE.md
cat skills/software-development/code-review/claude.md >> CLAUDE.md
```

### Scoped Instructions

Claude Code supports directory-scoped instructions:

```
project/
├── CLAUDE.md              # Project-wide instructions
├── src/
│   └── CLAUDE.md          # Instructions for src/ only
└── tests/
    └── CLAUDE.md          # Instructions for tests/ only
```

### Tips for Claude Code

- Keep `CLAUDE.md` focused — too many instructions dilute effectiveness
- Use directory-scoped `CLAUDE.md` for context-specific rules
- Claude Code supports markdown with headers for organization
- You can reference files with relative paths in instructions

---

## Cursor

Cursor uses `.cursorrules` in the project root:

```bash
# Copy skill to .cursorrules
cat skills/software-development/code-review/cursor.md >> .cursorrules
```

### Tips for Cursor

- `.cursorrules` supports plain markdown
- Use clear, imperative language ("Always do X", "Never do Y")
- Cursor also supports `cursor.rules` directory for multiple rule files
- Keep rules concise — Cursor works best with focused instructions

---

## Windsurf (Codeium)

Windsurf uses `.windsurfrules` in the project root:

```bash
# Copy skill
cat skills/software-development/code-review/windsurf.md >> .windsurfrules
```

### Tips for Windsurf

- Similar format to Cursor rules
- Supports markdown formatting
- Keep instructions direct and actionable

---

## Cline

Cline uses `.clinerules` in the project root:

```bash
# Copy skill
cat skills/software-development/code-review/cline.md >> .clinerules
```

### Tips for Cline

- Cline also supports `.clinerules/` as a directory for multiple rule files
- Clear, numbered instructions work best
- Include file path patterns when rules are language-specific

---

## Aider

Aider reads conventions from `CONVENTIONS.md` or via the `--read` flag:

```bash
# As conventions file
cat skills/software-development/code-review/universal.md >> CONVENTIONS.md

# Or pass directly
aider --read skills/software-development/code-review/universal.md
```

### Tips for Aider

- Aider works well with the `universal.md` format
- Use `--read` for temporary skill loading
- `CONVENTIONS.md` is read automatically by Aider

---

## Continue.dev

Continue.dev uses a configuration in `.continue/`:

```bash
mkdir -p .continue
# Add rules from the universal format
cat skills/software-development/code-review/universal.md >> .continue/rules.md
```

### Tips for Continue.dev

- Configure in `.continue/config.json` for model-specific settings
- `.continuerules` file is supported for project-level rules
- Use the universal format as a base

---

## JetBrains AI Assistant

JetBrains AI uses custom prompts configured in IDE settings:

1. Open **Settings** → **Tools** → **AI Assistant**
2. Navigate to **Custom Prompts** or **Project-level prompts**
3. Paste the content from `universal.md`

### Tips for JetBrains AI

- Keep prompts focused on specific tasks
- Use the IDE's built-in prompt library for common operations
- Project-level prompts can be shared via `.idea/` directory

---

## Amazon Q Developer

Amazon Q uses rules files in `.amazonq/rules/`:

```bash
mkdir -p .amazonq/rules
cp skills/software-development/code-review/universal.md .amazonq/rules/code-review.md
```

### Tips for Amazon Q

- Supports multiple rule files in the `.amazonq/rules/` directory
- Each file acts as a separate instruction set
- Use clear markdown formatting

---

## Zed AI

Zed AI uses settings in `.zed/settings.json`:

```json
{
  "assistant": {
    "custom_instructions": "Your instructions here..."
  }
}
```

### Tips for Zed AI

- Instructions must be a single string in JSON
- Convert markdown to plain text or escaped string
- Keep instructions concise due to JSON format constraints

---

## Sourcegraph Cody

Cody reads custom instructions from configuration:

```bash
mkdir -p .cody
cat skills/software-development/code-review/universal.md >> .cody/instructions.md
```

### Tips for Sourcegraph Cody

- Supports markdown format
- Use the universal format as a starting point
- Can be configured at user and workspace level

---

## Gemini Code Assist

Google's Gemini Code Assist supports custom instructions:

1. Open Gemini Code Assist settings in your IDE
2. Paste the content from `universal.md` into custom instructions
3. Save and restart the assistant

### Tips for Gemini Code Assist

- Works with Google Cloud Workstations and VS Code
- Supports standard markdown instructions
- Use the universal format as a base

---

## Multi-Platform Setup

To use the same skill across multiple platforms:

```bash
# Set up code-review skill for all platforms at once
SKILL="skills/software-development/code-review"

# GitHub Copilot
mkdir -p .instructions
cp "$SKILL/skill.md" .instructions/code-review.md

# Claude Code
cat "$SKILL/claude.md" >> CLAUDE.md

# Cursor
cat "$SKILL/cursor.md" >> .cursorrules

# Windsurf
cat "$SKILL/windsurf.md" >> .windsurfrules

# Cline
cat "$SKILL/cline.md" >> .clinerules
```

This ensures consistent AI behavior regardless of which tool team members use.
