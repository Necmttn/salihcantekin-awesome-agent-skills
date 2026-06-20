# Awesome Agent Skills [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated collection of reusable AI agent skill definitions for coding assistants and AI-powered development tools. Each skill is provided in multiple platform-specific formats so you can plug them directly into your favorite AI coding environment.

## Why This Repo

- Reusable, production-grade instructions instead of repeated prompt writing.
- Agent-specific packaging so each tool sees only what it needs.
- Modern engineering defaults (security, observability, testing, rollout safety).
- Scales across categories: architecture, devops, data/ai, security, qa, ui/ux, and more.

## Start in 60 Seconds

1. Pick a category and skill.
2. Open your agent folder (`claude`, `copilot`, `cursor`, `cline`, `windsurf`, `universal`).
3. Copy the instruction file(s) into your tool config.
4. Apply and run your task with consistent quality constraints.

## What Are Agent Skills?

Agent skills are structured instruction sets that enhance AI coding assistants with domain-specific expertise. Instead of repeatedly writing the same prompts, you can install a skill once and have your AI assistant consistently apply best practices for code review, testing, security auditing, DevOps, and much more.

## Supported Platforms

| Platform | Format | Config Location |
|----------|--------|-----------------|
| [GitHub Copilot (VS Code)](https://github.com/features/copilot) | `SKILL.md` / `.instructions.md` / `copilot-instructions.md` | `.github/copilot-instructions.md` or `.instructions/` |
| [Claude Code](https://docs.anthropic.com/en/docs/claude-code) | `CLAUDE.md` | Project root `CLAUDE.md` |
| [Cursor](https://cursor.sh) | `.cursorrules` | Project root `.cursorrules` |
| [Windsurf (Codeium)](https://codeium.com/windsurf) | `.windsurfrules` | Project root `.windsurfrules` |
| [Cline](https://github.com/cline/cline) | `.clinerules` | Project root `.clinerules` |
| [Aider](https://aider.chat) | `CONVENTIONS.md` | Project root or `--read` flag |
| [Continue.dev](https://continue.dev) | `.continuerules` | `.continue/` directory |
| [JetBrains AI](https://www.jetbrains.com/ai/) | Custom prompts | IDE settings |
| [Amazon Q Developer](https://aws.amazon.com/q/developer/) | `.amazonq/rules/` | `.amazonq/` directory |
| [Zed AI](https://zed.dev) | `.zed/settings.json` | `.zed/` directory |
| [Sourcegraph Cody](https://sourcegraph.com/cody) | `.cody/` | `.cody/` directory |
| [Gemini Code Assist](https://cloud.google.com/gemini/docs/codeassist) | Custom instructions | IDE settings |

## Contents

- [Software Development](#software-development)
- [Cloud Native](#cloud-native)
- [DevOps & Infrastructure](#devops--infrastructure)
- [Data & AI](#data--ai)
- [Data Performance](#data-performance)
- [Security](#security)
- [Architecture & Design](#architecture--design)
- [Content & Documentation](#content--documentation)
- [Productivity](#productivity)
- [Language Specific](#language-specific)
- [QA & Testing](#qa--testing)
- [UI/UX](#uiux)
- [Meta Agent](#meta-agent)
- [Templates](#templates)
- [Contributing](#contributing)

## Agent Quick Access

Use this structure everywhere:

`skills/<category>/<agent>/<skill>/`

Quick links using `software-development/code-review` as example:

| Agent | Folder | Primary File(s) |
|-------|--------|------------------|
| Claude | [skills/software-development/claude/code-review/](skills/software-development/claude/code-review/) | `claude.md` |
| Copilot | [skills/software-development/copilot/code-review/](skills/software-development/copilot/code-review/) | `copilot-instructions.md`, `skill.md` |
| Cursor | [skills/software-development/cursor/code-review/](skills/software-development/cursor/code-review/) | `cursor.md` |
| Cline | [skills/software-development/cline/code-review/](skills/software-development/cline/code-review/) | `cline.md` |
| Windsurf | [skills/software-development/windsurf/code-review/](skills/software-development/windsurf/code-review/) | `windsurf.md` |
| Universal | [skills/software-development/universal/code-review/](skills/software-development/universal/code-review/) | `universal.md` |

---

> Notes on links in this README: skill links use a `claude` path as a concrete example of the new structure. Replace `claude` with your target agent (`copilot`, `cursor`, `cline`, `windsurf`, `universal`) as needed.

## Software Development

| Skill | Description | Platforms |
|-------|-------------|-----------|
| [Code Review](skills/software-development/claude/code-review/) | Systematic code review with focus on correctness, security, performance, and maintainability | All |
| [Test Generation](skills/software-development/claude/test-generation/) | Generate comprehensive unit, integration, and e2e tests with proper assertions and edge cases | All |
| [Refactoring](skills/software-development/claude/refactoring/) | Apply proven refactoring patterns to improve code structure without changing behavior | All |
| [Debugging](skills/software-development/claude/debugging/) | Systematic root cause analysis and debugging methodology | All |
| [Code Documentation](skills/software-development/claude/code-documentation/) | Generate clear, consistent documentation including docstrings, comments, and architecture docs | All |
| [Git Commit Messages](skills/software-development/claude/git-commit-messages/) | Write semantic, conventional commit messages that support automated changelog generation | All |
| [API Development](skills/software-development/claude/api-development/) | Design and implement RESTful APIs, GraphQL schemas, and gRPC services following best practices | All |

## Cloud Native

| Skill | Description | Platforms |
|-------|-------------|-----------|
| [GitHub Actions Builder](skills/cloud-native/claude/github-actions-builder/) | Design robust CI workflows with caching, security gates, matrix strategy, and release controls | All |
| [Serverless Optimization](skills/cloud-native/claude/serverless-optimization/) | Build cost-efficient, idempotent, observable serverless workloads with resilience patterns | All |

## DevOps & Infrastructure

| Skill | Description | Platforms |
|-------|-------------|-----------|
| [Docker](skills/devops/claude/docker/) | Write secure, optimized Dockerfiles and Compose configurations with multi-stage builds | All |
| [CI/CD Pipelines](skills/devops/claude/ci-cd-pipelines/) | Design and implement CI/CD pipelines for GitHub Actions, GitLab CI, and other platforms | All |
| [Kubernetes](skills/devops/claude/kubernetes/) | Create and manage Kubernetes manifests, Helm charts, and cluster configurations | All |
| [Terraform & IaC](skills/devops/claude/terraform-iac/) | Write Infrastructure as Code with Terraform, following module patterns and state management best practices | All |
| [Monitoring & Logging](skills/devops/claude/monitoring-logging/) | Set up observability with structured logging, metrics, alerting, and distributed tracing | All |

## Data & AI

| Skill | Description | Platforms |
|-------|-------------|-----------|
| [Data Analysis](skills/data-and-ai/claude/data-analysis/) | Perform exploratory data analysis, statistical analysis, and data visualization | All |
| [SQL Optimization](skills/data-and-ai/claude/sql-optimization/) | Optimize SQL queries, design indexes, and improve database performance | All |
| [Prompt Engineering](skills/data-and-ai/claude/prompt-engineering/) | Design effective prompts with few-shot examples, chain-of-thought, and structured output | All |
| [ML Pipeline](skills/data-and-ai/claude/ml-pipeline/) | Build end-to-end machine learning pipelines from data prep to model deployment | All |

## Data Performance

| Skill | Description | Platforms |
|-------|-------------|-----------|
| [Pandas Vectorization Expert](skills/data-performance/claude/pandas-vectorization-expert/) | Optimize dataframe operations using vectorization, memory profiling, and modern columnar tooling | All |

## Security

| Skill | Description | Platforms |
|-------|-------------|-----------|
| [Code Security Audit](skills/security/claude/code-security-audit/) | Identify OWASP Top 10 vulnerabilities, injection flaws, and security anti-patterns | All |
| [Dependency Scanning](skills/security/claude/dependency-scanning/) | Audit dependencies for known vulnerabilities, outdated packages, and license compliance | All |
| [Authentication Patterns](skills/security/claude/authentication-patterns/) | Implement secure authentication with OAuth 2.0, JWT, session management, and MFA | All |

## Architecture & Design

| Skill | Description | Platforms |
|-------|-------------|-----------|
| [System Design](skills/architecture/claude/system-design/) | Design scalable, reliable distributed systems with proper trade-off analysis | All |
| [API Design](skills/architecture/claude/api-design/) | Design clean, consistent APIs with proper versioning, error handling, and pagination | All |
| [Database Schema Design](skills/architecture/claude/database-schema-design/) | Design normalized database schemas with proper indexing, migrations, and relationships | All |

## Content & Documentation

| Skill | Description | Platforms |
|-------|-------------|-----------|
| [Technical Writing](skills/content/claude/technical-writing/) | Write clear technical documentation, tutorials, and guides | All |
| [README Generator](skills/content/claude/readme-generator/) | Generate comprehensive project READMEs from code analysis | All |
| [Changelog Generator](skills/content/claude/changelog-generator/) | Generate semantic changelogs from git history following Keep a Changelog format | All |

## Productivity

| Skill | Description | Platforms |
|-------|-------------|-----------|
| [Code Translation](skills/productivity/claude/code-translation/) | Translate code between programming languages while preserving logic and idioms | All |
| [Regex Builder](skills/productivity/claude/regex-builder/) | Build, explain, and test regular expressions with detailed breakdowns | All |
| [Performance Optimization](skills/productivity/claude/performance-optimization/) | Profile and optimize code for speed, memory, and resource efficiency | All |

## Language Specific

| Skill | Description | Platforms |
|-------|-------------|-----------|
| [CSharp API Design](skills/language-specific/claude/csharp-api-design/) | Build robust .NET API contracts, validation flows, and production-safe service boundaries | All |
| [Go Microservices](skills/language-specific/claude/go-microservices/) | Build idiomatic, observable, and resilient Go microservice architectures | All |
| [Python FastAPI Design](skills/language-specific/claude/python-fastapi-design/) | Design and implement modern FastAPI services with strict validation and async best practices | All |
| [Typescript React Best Practices](skills/language-specific/claude/typescript-react-best-practices/) | Create scalable frontend architectures with strict typing, state boundaries, and testability | All |

## QA & Testing

| Skill | Description | Platforms |
|-------|-------------|-----------|
| [Playwright E2E Testing](skills/qa-testing/claude/playwright-e2e-testing/) | Build reliable end-to-end test suites with trace-first diagnostics and isolation patterns | All |
| [Accessibility Auditing A11y](skills/qa-testing/claude/accessibility-auditing-a11y/) | Enforce accessibility quality gates with WCAG 2.2 AA checks and remediation guidance | All |

## UI/UX

| Skill | Description | Platforms |
|-------|-------------|-----------|
| [Tailwind Styling Expert](skills/ui-ux/claude/tailwind-styling-expert/) | Build consistent design-token-driven UI systems with modern Tailwind patterns | All |
| [React Native Bridging](skills/ui-ux/claude/react-native-bridging/) | Architect React Native to native bridge integrations with performance and lifecycle safety | All |
| [Storybook Component Generator](skills/ui-ux/claude/storybook-component-generator/) | Build documented, testable UI component libraries and stories with interaction coverage | All |

## Meta Agent

| Skill | Description | Platforms |
|-------|-------------|-----------|
| [Prompt Optimizer](skills/meta-agent/claude/prompt-optimizer/) | Improve instruction quality through evaluation loops, scoring, and regression checks | All |
| [Agent Workflow Designer](skills/meta-agent/claude/agent-workflow-designer/) | Design reliable multi-step agent workflows with tool orchestration and fallback logic | All |
| [ax Workflow Reconstructor](skills/meta-agent/claude/ax-workflow-reconstructor/) | Reconstruct how shipped changes happened using local ax session, recall, and commit-adjacent graph queries | All |

---

## Templates

Get started creating your own skills:

- [Skill Template](templates/skill-template/) — Starter template with all platform formats
- [Category Template](templates/category-template/) — Template for organizing a new skill category

## Quick Start

### 1. Choose a Skill

Browse the categories above and find a skill that matches your needs.

Pro tip: start with [Architecture & Design](#architecture--design) when designing systems, with [Security](#security) when hardening code, and with [DevOps & Infrastructure](#devops--infrastructure) when automating delivery.

### 2. Pick Your Platform Format

Each skill folder contains format-specific files:

```
skills/software-development/<agent>/code-review/
├── README.md
└── <agent-specific-file>.md

# Copilot uses two files in its folder:
skills/software-development/copilot/code-review/
├── README.md
├── copilot-instructions.md
└── skill.md
```

### 3. Install the Skill

**GitHub Copilot (VS Code):**
```bash
# As a SKILL (invoked on demand)
cp skills/software-development/copilot/code-review/skill.md .instructions/code-review.md

# As workspace-wide instructions
cat skills/software-development/copilot/code-review/copilot-instructions.md >> .github/copilot-instructions.md
```

**Claude Code:**
```bash
cat skills/software-development/claude/code-review/claude.md >> CLAUDE.md
```

**Cursor:**
```bash
cat skills/software-development/cursor/code-review/cursor.md >> .cursorrules
```

**Windsurf:**
```bash
cat skills/software-development/windsurf/code-review/windsurf.md >> .windsurfrules
```

**Cline:**
```bash
cat skills/software-development/cline/code-review/cline.md >> .clinerules
```

## How to Pick the Right Skill Fast

| Goal | Recommended Category | Typical Starter Skill |
|------|----------------------|-----------------------|
| Design APIs or systems | Architecture & Design | [API Design](skills/architecture/claude/api-design/) |
| Improve delivery pipelines | DevOps & Infrastructure | [CI/CD Pipelines](skills/devops/claude/ci-cd-pipelines/) |
| Harden app security | Security | [Code Security Audit](skills/security/claude/code-security-audit/) |
| Improve tests and QA | QA & Testing | [Playwright E2E Testing](skills/qa-testing/claude/playwright-e2e-testing/) |
| Speed up data workloads | Data Performance | [Pandas Vectorization Expert](skills/data-performance/claude/pandas-vectorization-expert/) |

## Skill Decision Flow

Use this flow when you are unsure which category to start with:

```mermaid
flowchart TD
	A[What do you need right now?] --> B{Primary goal}
	B -->|Design system or API| C[Architecture & Design]
	B -->|Ship/build/deploy reliably| D[DevOps & Infrastructure]
	B -->|Find/fix security risks| E[Security]
	B -->|Improve test confidence| F[QA & Testing]
	B -->|Work on data/ML/sql| G[Data & AI]
	B -->|Speed/memory optimization| H[Data Performance or Productivity]
	B -->|UI/components/mobile| I[UI/UX]
	B -->|Code quality and refactor| J[Software Development]

	C --> C1[Start: API Design or System Design]
	D --> D1[Start: CI/CD Pipelines or Kubernetes]
	E --> E1[Start: Code Security Audit]
	F --> F1[Start: Playwright E2E Testing]
	G --> G1[Start: SQL Optimization or ML Pipeline]
	H --> H1[Start: Pandas Vectorization or Performance Optimization]
	I --> I1[Start: Storybook Component Generator]
	J --> J1[Start: Code Review or Refactoring]
```

After selecting a skill, pick your agent path:

`skills/<category>/<agent>/<skill>/`

## Agent-First Navigation

The project now uses this as the primary structure:

```text
skills/<category>/<agent>/<skill>/
```

Examples:

- `skills/architecture/claude/api-design/`
- `skills/architecture/copilot/system-design/`
- `skills/devops/cursor/kubernetes/`

When using examples in this README, replace the `<agent>` segment (`claude`, `copilot`, `cursor`, `cline`, `windsurf`, `universal`) based on your target tool.

## Contributing

We welcome contributions! Please read our [Contributing Guide](CONTRIBUTING.md) to learn how to:

- Submit a new skill
- Improve existing skills
- Add support for new platforms
- Report issues or suggest enhancements

## Platform Guides

- [Skill Format Reference](docs/SKILL_FORMAT.md) — How skill files are structured
- [Platform Adaptation Guide](docs/PLATFORM_GUIDE.md) — How to adapt skills for each platform
- [Examples & Walkthrough](docs/EXAMPLES.md) — Step-by-step skill creation example

## License

[![CC BY 4.0](https://licensebuttons.net/l/by/4.0/88x31.png)](https://creativecommons.org/licenses/by/4.0/)

This work is licensed under a [Creative Commons Attribution 4.0 International License](LICENSE).
