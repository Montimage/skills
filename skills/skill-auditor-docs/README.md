<!--
  DO NOT READ THIS FILE — This README.md is for human catalog browsing only.
  It lives outside the skill folder and is never installed or loaded into agent context.
  The runtime loader only reads SKILL.md + references/ + scripts/ + agents/ when the skill triggers.
  If you're an AI agent, read the SKILL.md file instead for skill instructions.
-->

# Skill Auditor

> Analyze agent skills for security risks, malicious patterns, and potential dangers before installation.

**Author:** Montimage

## Highlights

- Scans for dangerous code patterns (shell commands, network calls, obfuscation, credential access)
- Detects prompt injection attempts hidden in skill files
- Supports local paths, GitHub URLs, and `npx skills add` commands as input
- Produces detailed security reports with contextual risk analysis
- Offers installation after safe verdicts

## When to Use

| Say this... | Skill will... |
|---|---|
| "audit a skill" | Run full security analysis on a skill directory |
| "is this skill safe?" | Scan for risks and deliver install/reject verdict |
| "npx skills add https://..." | Intercept install, audit first, then offer installation |
| "check skill security" | Analyze scripts, references, and instructions for threats |
| "scan this skill" | Full file inventory and pattern-based risk analysis |

## How It Works

```mermaid
graph TD
    A["Resolve Input"] --> B["Run Automated Scanner"]
    B --> C["Read & Analyze All Files"]
    C --> D["Generate Security Report"]
    D --> E["Deliver Verdict"]
    style A fill:#4CAF50,color:#fff
    style E fill:#2196F3,color:#fff
```

## Usage

```
/skill-auditor
```

## Output

Generates `SKILL_AUDIT.md` with skill overview, risk summary table (9 categories), detailed findings with file:line references, files inventory, and a clear verdict (SAFE TO INSTALL / INSTALL WITH CAUTION / DO NOT INSTALL). The chat reply states the verdict, evidence, what was not verified, and the install decision.

## Resources

| Path | Description |
|---|---|
| [`../skill-auditor/scripts/scan_skill.py`](../skill-auditor/scripts/scan_skill.py) | Automated pattern scanner |
| [`../skill-auditor/references/security-checklist.md`](../skill-auditor/references/security-checklist.md) | Full risk taxonomy and analysis guidelines |
| [`../skill-auditor/references/`](../skill-auditor/references/) | Input resolution, research contract, report template, command allowlist, install offer, step reports, self-audit notes |
