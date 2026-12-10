<!--
  DO NOT READ THIS FILE — This README.md is for human catalog browsing only.
  It lives outside the skill folder and is never installed or loaded into agent context.
  The runtime loader only reads SKILL.md + references/ + scripts/ + agents/ when the skill triggers.
  If you're an AI agent, read the SKILL.md file instead for skill instructions.
-->

# OSS Ready

> Transform projects into professional open-source repositories with standard components, GitHub templates, and an 8-section OSS readiness audit.

**Author:** Montimage

## Highlights

- Creates README, CONTRIBUTING, LICENSE, CODE_OF_CONDUCT, and SECURITY files
- Adds GitHub issue and PR templates
- Sets up documentation structure (architecture, development, deployment, changelog)
- Updates package metadata for the project's tech stack
- Runs an 8-section OSS readiness audit (license, cleanup, repo setup, docs, testing, GitHub policies, packaging, polish) plus bonus "great" items
- Drops a `docs/OSS_READINESS_CHECKLIST.md` into the target repo so maintainers can track progress
- Preserves and enhances existing content

## When to Use

| Say this... | Skill will... |
|---|---|
| "make this open source" | Add all standard OSS files and templates |
| "OSS readiness audit" | Run the 8-section checklist read-only and report status |
| "prepare for public release" | Full OSS readiness package + audit |
| "add open source files" | Create LICENSE, CONTRIBUTING, CODE_OF_CONDUCT, SECURITY |
| "setup GitHub templates" | Add issue templates and PR template |
| "create contributing guide" | Generate CONTRIBUTING.md with dev setup, PR process, and standards |

## How It Works

```mermaid
graph TD
    A["Analyze Project Stack"] --> B["Create Core Files"]
    B --> C["Add GitHub Templates"]
    C --> D["Setup docs/ Structure"]
    D --> E["OSS Readiness Audit"]
    E --> F["Step Completion Report"]
    style A fill:#4CAF50,color:#fff
    style E fill:#FF9800,color:#fff
    style F fill:#2196F3,color:#fff
```

## Usage

```
/oss-ready
```

## Output

Creates or updates: `README.md`, `CONTRIBUTING.md`, `LICENSE` (MIT default), `CODE_OF_CONDUCT.md`, `SECURITY.md`, GitHub issue/PR templates, a `docs/` directory with architecture/development/deployment/changelog files, and a `docs/OSS_READINESS_CHECKLIST.md`. Ends with a per-section audit report listing what's done, what's missing, and the exact remediation step.

## Resources

| Path | Description |
|---|---|
| `references/checklist.md` | Full 8-section readiness checklist, verification commands, and bonus items |
| `references/setup-files.md` | Discovery sub-agent scopes, README/CONTRIBUTING section lists, template copy loop, docs/metadata/.gitignore details, asset list |
| `references/edge-cases.md` | Handling for private repos, repos with no source code, existing non-MIT licenses, and monorepos |
| `assets/LICENSE-MIT` | MIT license template |
| `assets/CODE_OF_CONDUCT.md` | Contributor Covenant template |
| `assets/SECURITY.md` | Security policy template |
| `assets/OSS_READINESS_CHECKLIST.md` | Drop-in 8-section readiness checklist |
| `assets/.github/` | Issue and PR templates |
