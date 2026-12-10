# Edge Cases

Branch-specific handling for `oss-ready`. SKILL.md Step 1 points here when analysis finds a private repo, an existing non-MIT `LICENSE`, a monorepo, or no source code. The remaining cases repeat rules already stated in SKILL.md and are listed here for completeness.

- **Existing files preserved**: if a `LICENSE`, `README.md`, or other root file already exists with non-default content, the skill must enhance, not overwrite. Diff the current file against the asset template; only add missing sections. Ask the user before any destructive replacement.
- **Closed-source / private repo**: when the target repo is private and the user did not explicitly say "make this open source", warn and ask before proceeding — Section 3's "Public" check will always fail, which is expected.
- **Marketing-only repos with no source code**: not in scope. Refuse and route to a docs-site skill.
- **Non-MIT license already chosen**: do not overwrite. Detect existing `LICENSE` headers (Apache 2.0, GPLv3, etc.) and skip the LICENSE copy step; record `done` against Section 1 with the existing license name.
- **Monorepo / multi-package repos**: ask the user which package(s) to target — running the skill at the monorepo root vs. inside a sub-package gives different results. Default to the directory the user invoked from.
- **Asset content filtering**: if any agent attempts to read `CODE_OF_CONDUCT.md` or `SECURITY.md` content into context (vs. `cp`-ing it), the run must abort that sub-task with a clear error and re-issue the copy as a shell command.
- **`gh` not installed**: Sections 3 and 6 emit `n/a — gh CLI not available` for each gh-dependent item; rest of audit proceeds.
- **Dirty working tree at start**: stop and ask before any edit — never auto-stash without confirmation.
