<!--
  DO NOT READ THIS FILE — This README.md is for human catalog browsing only.
  It lives outside the skill folder and is never installed or loaded into agent context.
  The runtime loader only reads SKILL.md + references/ + scripts/ + agents/ when the skill triggers.
  If you're an AI agent, read the SKILL.md file instead for skill instructions.
-->

# Test Coverage

> Improve test coverage by targeting untested branches, edge cases, and error paths.

**Author:** Montimage

## Highlights

- Analyzes existing coverage reports to identify gaps
- Targets logical branches, error paths, and boundary values
- Adapts to the project's testing framework (Jest, Vitest, pytest, Go testing, Rust)
- Follows existing test patterns and naming conventions
- Verifies measurable coverage improvement with before/after comparison

## When to Use

| Say this... | Skill will... |
|---|---|
| "increase test coverage" | Identify gaps and write tests for untested code paths |
| "add more tests" | Generate tests for error handling, boundaries, and edge cases |
| "find untested code" | Run coverage report and highlight uncovered lines/branches |
| "what's not tested" | Analyze coverage gaps and prioritize by risk |
| "cover edge cases" | Write tests for null/empty inputs, min/max values, async issues |

## How It Works

```mermaid
graph TD
    A["Run Coverage Report"] --> B["Identify Test Gaps"]
    B --> C["Write Targeted Tests"]
    C --> D["Verify Improvement"]
    style A fill:#4CAF50,color:#fff
    style D fill:#2196F3,color:#fff
```

## Usage

```
/test-coverage
```

## Resources

| Path | Description |
|---|---|
| `references/coverage-commands.md` | Coverage commands per stack (Jest, Vitest, pytest, Go, Rust) |
| `references/report-format.md` | Step Completion Report block, final report format, and understanding checks |

## Output

Generates new test files or adds test cases to existing test files, targeting untested branches, error paths, boundary conditions, and edge cases. Ends with a concise report: status, before/after coverage table, uncovered gaps with reasons, and any decision needing approval.
