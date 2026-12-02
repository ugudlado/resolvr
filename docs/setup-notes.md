# Setup notes

Decisions about resolvr's tooling and checks, the upkeep log, and gaps that are known but not yet fixed. Newest first.

## 2026-12-02: agent docs

- `AGENTS.md` (repo facts plus the synced shared rules, the only agent instruction file) and this file follow Hawkeye's agent-files standard; `.tmp/` is git-ignored for worktrees.
- Added `PRODUCT.md` (from the README, inferred). `AGENTS.md` is now the short own part; the source map, settings, packaging notes and gotchas moved to `docs/reference.md`, and `docs/architecture.md` gained Data, Integrations and Decisions. Dropped the old agentmemory/cc-profile text.
- Skills are pinned per repo in `skills-lock.json`. The sync reported the skills restore as failed; re-running `npx -y skills@1.10.0 install -a claude-code codex -y` succeeds and every lock entry is installed. `.claude/skills/github` and `vscode-ext` are the repo's own and left alone.

## Known gaps

- No CI for pull requests (only the tag-triggered release workflow), and no linter beyond Prettier and `tsc`.
- `docs/architecture.md` is long and its mermaid diagram needs checking by hand when modules move.
- `specs/archived/` describes an earlier, since-removed server design; treat it as history.
