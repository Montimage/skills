# Setup File Contents

Detail for Steps 1, 2 and 4 of `oss-ready`. Read the section for the step you are running; each sub-agent needs only its own section.

## Step 1 — Discovery sub-agents

- **Agent 1 — Stack detection**: Scan for `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `pom.xml`, and identify the primary language(s), build tools, and package manager. Return a structured summary.
- **Agent 2 — Existing docs inventory**: List all existing documentation files (README, CONTRIBUTING, LICENSE, docs/, .github/) and summarize their current state — present, missing, or outdated. Return a checklist.
- **Agent 3 — Project purpose**: Read the main entry point, existing README, and any project description fields to determine the project's purpose and key features. Return a short project summary.

## Step 2 — Core file contents

Agent A (README.md) and Agent B (CONTRIBUTING.md) cover these sections. Preserve existing content; add only missing sections. Copy LICENSE, CODE_OF_CONDUCT.md and SECURITY.md with `cp` as SKILL.md Step 2 shows — never read and re-write them.

**README.md** - Enhance with:
- Project overview and motivation
- Key features list
- Quick start (< 5 min setup)
- Prerequisites and installation
- Usage examples with code
- Project structure
- Technology stack
- Contributing link
- License badge

**CONTRIBUTING.md** - Include:
- How to contribute overview
- Development setup
- Branching strategy (feature branches from main)
- Commit conventions (Conventional Commits)
- PR process and review expectations
- Coding standards
- Testing requirements

**LICENSE** - Default to MIT unless specified.

**CODE_OF_CONDUCT.md** - Contributor Covenant.

**SECURITY.md** - Vulnerability reporting process.

## Step 3 — GitHub template copy loop

Run from the target repo root with `SKILL_ASSETS` set as in SKILL.md Step 2. Copies only absent templates; an existing template needs the user's approval before overwrite.

```bash
mkdir -p .github/ISSUE_TEMPLATE
for rel in ISSUE_TEMPLATE/bug_report.md ISSUE_TEMPLATE/feature_request.md PULL_REQUEST_TEMPLATE.md; do
  dst=".github/$rel"
  if [ ! -f "$dst" ]; then
    cp "$SKILL_ASSETS/.github/$rel" "$dst"
  else
    echo "Existing $dst found — ask user before overwriting"
  fi
done
```

## Step 4 — Documentation, metadata and .gitignore sub-agents

- **Agent D — Documentation structure**: Create the `docs/` directory and populate the relevant files based on the project type identified in Step 1. Target structure:
  ```
  docs/
  ├── ARCHITECTURE.md    # System design, components
  ├── DEVELOPMENT.md     # Dev setup, debugging
  ├── DEPLOYMENT.md      # Production deployment
  └── CHANGELOG.md       # Version history
  ```
- **Agent E — Project metadata**: Update the package file with OSS-standard fields based on the tech stack:
  - **Node.js**: `package.json` — name, description, keywords, repository, license
  - **Python**: `pyproject.toml` or `setup.py`
  - **Rust**: `Cargo.toml`
  - **Go**: `go.mod` + README badges
- **Agent F — .gitignore**: Verify and update `.gitignore` with comprehensive patterns for the detected tech stack.

Each agent returns a summary of what it created or updated.

Readiness checklist drop-in (preserves existing checklist progress):

```bash
mkdir -p docs
[ -f docs/OSS_READINESS_CHECKLIST.md ] || cp "$SKILL_ASSETS/OSS_READINESS_CHECKLIST.md" docs/OSS_READINESS_CHECKLIST.md
```

## Skill assets

Templates in `assets/`:
- `LICENSE-MIT` — MIT license template
- `CODE_OF_CONDUCT.md` — Contributor Covenant
- `SECURITY.md` — Security policy template
- `OSS_READINESS_CHECKLIST.md` — Drop-in checklist for the target repo
- `.github/ISSUE_TEMPLATE/bug_report.md`
- `.github/ISSUE_TEMPLATE/feature_request.md`
- `.github/PULL_REQUEST_TEMPLATE.md`
