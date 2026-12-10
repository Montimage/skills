<!--
  DO NOT READ THIS FILE — This README.md is for human catalog browsing only.
  It lives outside the skill folder and is never installed or loaded into agent context.
  The runtime loader only reads SKILL.md + references/ + scripts/ + agents/ when the skill triggers.
  If you're an AI agent, read the SKILL.md file instead for skill instructions.
-->

# Install Script Generator

> Generate cross-platform installation scripts with automatic environment detection, verification, and documentation.

**Author:** Montimage

## Highlights

- Detects OS, architecture, package managers, and existing dependencies
- Generates ordered installation plans with verification and rollback steps
- Executes installations with real-time verification and error handling
- Produces usage documentation and troubleshooting guides
- Supports Windows, Linux, and macOS

## When to Use

| Say this... | Skill will... |
|---|---|
| "create an installer for X" | Generate a full installation pipeline for software X |
| "automate installation" | Build verified install scripts with rollback support |
| "install X on any OS" | Create cross-platform installation with OS detection |
| "write an install script" | Detect environment, plan steps, execute, and document |

## How It Works

```mermaid
graph TD
    A["Explore Environment"] --> B["Plan Installation"]
    B --> C["Execute with Verification"]
    C --> D["Generate Documentation"]
    style A fill:#4CAF50,color:#fff
    style D fill:#2196F3,color:#fff
```

## Usage

```
/install-script-generator
```

## Output

Generates four files: `env_info.json` (system analysis), `installation_plan.yaml` (step-by-step plan), `install_report.md` (execution log), and `USAGE_GUIDE.md` (user documentation with quickstart and troubleshooting).

## Resources

| Path | Description |
|---|---|
| [`../install-script-generator/scripts/env_explorer.py`](../install-script-generator/scripts/env_explorer.py) | System environment detection script |
| [`../install-script-generator/scripts/plan_generator.py`](../install-script-generator/scripts/plan_generator.py) | Installation plan generator |
| [`../install-script-generator/scripts/executor.py`](../install-script-generator/scripts/executor.py) | Plan executor with verification |
| [`../install-script-generator/scripts/doc_generator.py`](../install-script-generator/scripts/doc_generator.py) | Usage documentation generator |
| [`../install-script-generator/references/platform-notes.md`](../install-script-generator/references/platform-notes.md) | Windows, Linux, and macOS planning rules |
| [`../install-script-generator/references/reporting.md`](../install-script-generator/references/reporting.md) | Step reports, final response contract, and review criteria |
