# Contributing to Awesome Agent Skills

Thank you for your interest in contributing! This guide will help you understand how to add new skills, improve existing ones, and maintain quality across the repository.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How to Contribute](#how-to-contribute)
- [Adding a New Skill](#adding-a-new-skill)
- [Improving an Existing Skill](#improving-an-existing-skill)
- [Adding a New Platform](#adding-a-new-platform)
- [Quality Standards](#quality-standards)
- [Pull Request Process](#pull-request-process)

## Code of Conduct

Please read our [Code of Conduct](CODE_OF_CONDUCT.md) before contributing. We are committed to providing a welcoming and inclusive experience for everyone.

## How to Contribute

### Ways to Contribute

1. **Add a new skill** — Create a complete skill with all platform formats
2. **Improve an existing skill** — Enhance instructions, add examples, fix errors
3. **Add a new platform** — Add format support for a new AI coding assistant
4. **Fix documentation** — Correct typos, improve clarity, update links
5. **Report issues** — Open an issue for bugs, missing skills, or enhancements

### Getting Started

1. Fork this repository
2. Clone your fork: `git clone https://github.com/YOUR_USERNAME/awesome-agent-skills.git`
3. Create a branch: `git checkout -b feat/my-new-skill`
4. Make your changes
5. Test your skill definitions (see [Quality Standards](#quality-standards))
6. Commit with a descriptive message: `git commit -m "feat: add python-fastapi skill"`
7. Push: `git push origin feat/my-new-skill`
8. Open a Pull Request

## Adding a New Skill

### Step 1: Choose a Category

Skills are organized into these categories:

| Category | Path | Description |
|----------|------|-------------|
| Software Development | `skills/software-development/` | Core development practices |
| DevOps & Infrastructure | `skills/devops/` | CI/CD, containers, IaC |
| Data & AI | `skills/data-and-ai/` | Data science, ML, analytics |
| Security | `skills/security/` | Security auditing and patterns |
| Architecture & Design | `skills/architecture/` | System and API design |
| Content & Documentation | `skills/content/` | Writing and documentation |
| Productivity | `skills/productivity/` | Developer productivity tools |

If your skill doesn't fit any category, propose a new one in your PR.

### Step 2: Use the Template

Copy the skill template to get started:

```bash
cp -r templates/skill-template skills/<category>/<your-skill-name>
```

### Step 3: Create All Platform Files

Each skill **must** include these files:

| File | Purpose | Required |
|------|---------|----------|
| `README.md` | Skill description, use cases, examples | ✅ Yes |
| `skill.md` | GitHub Copilot SKILL.md format | ✅ Yes |
| `copilot-instructions.md` | GitHub Copilot instructions format | ✅ Yes |
| `claude.md` | Claude Code format | ✅ Yes |
| `cursor.md` | Cursor rules format | ✅ Yes |
| `windsurf.md` | Windsurf rules format | ✅ Yes |
| `cline.md` | Cline rules format | ✅ Yes |
| `universal.md` | Platform-agnostic format | ✅ Yes |

### Step 4: Write Quality Instructions

Good skill definitions should:

- **Be specific and actionable** — Tell the AI exactly what to do, not vague guidelines
- **Include examples** — Show input/output pairs where applicable
- **Cover edge cases** — Address common pitfalls and exceptions
- **Be self-contained** — Each platform file should work independently
- **Follow the platform's conventions** — Use proper frontmatter, formatting, etc.

### Step 5: Update the README

Add your skill to the main [README.md](README.md) table in the appropriate category section.

### Step 6: Submit a PR

Open a Pull Request with the title: `feat: add <skill-name> skill`

## Improving an Existing Skill

1. Identify the skill you want to improve
2. Make changes across **all platform files** to keep them in sync
3. Update the skill's `README.md` if the changes affect usage
4. Submit a PR with the title: `improve: enhance <skill-name> skill`

## Adding a New Platform

To add support for a new AI coding platform:

1. **Document the platform** — Add it to the platform table in the main README and `docs/PLATFORM_GUIDE.md`
2. **Create a template** — Add the platform file to `templates/skill-template/`
3. **Add to existing skills** — Create the platform-specific file for all existing skills
4. **Submit a PR** — Title: `platform: add <platform-name> support`

### Platform File Requirements

- File must be self-contained and directly usable by copy-paste
- Must follow the platform's native format/conventions
- Must include all instructions from the universal version
- Must be tested in the target platform

## Quality Standards

### Skill Content Standards

- [ ] Instructions are clear, specific, and actionable
- [ ] At least 3 concrete examples or use cases are included
- [ ] Edge cases and limitations are documented
- [ ] No placeholder text remains from the template
- [ ] Language is professional and inclusive
- [ ] All code examples are syntactically valid

### File Standards

- [ ] All 8 platform files are present and complete
- [ ] README.md includes description, use cases, compatibility table
- [ ] Each platform file is self-contained and directly usable
- [ ] YAML frontmatter (where applicable) is valid
- [ ] No broken links

### Naming Conventions

- **Skill folders:** lowercase kebab-case (e.g., `code-review`, `git-commit-messages`)
- **Category folders:** lowercase kebab-case (e.g., `software-development`, `data-and-ai`)
- **Files:** lowercase with appropriate extensions

## Pull Request Process

1. Ensure all [Quality Standards](#quality-standards) checkboxes are met
2. Fill out the PR template completely
3. Link any related issues
4. Wait for at least one maintainer review
5. Address any requested changes
6. Once approved, a maintainer will merge your PR

### Commit Message Format

We follow [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add new docker-compose skill
fix: correct YAML frontmatter in code-review skill
docs: update platform guide with Zed AI instructions
improve: enhance test-generation skill with property-based testing
platform: add Amazon Q Developer support
```

## Questions?

- Open a [Discussion](../../discussions) for general questions
- Open an [Issue](../../issues) for bugs or feature requests
- Check existing issues before creating new ones

Thank you for helping make AI coding assistants more capable! 🎯
