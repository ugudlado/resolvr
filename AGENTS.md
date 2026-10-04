# Resolvr

## Project Overview

**Project**: resolvr
**Repository**: VS Code extension for code review with inline comments, diff rendering, and AI-assisted thread resolution

## Quick Start

```bash
make build          # Builds (and installs deps automatically if needed)
make type-check     # Type-check (also auto-installs deps)
make                # List all available targets
```

> Most `make` targets depend on a `node_modules` sentinel that re-runs `pnpm install` whenever `package.json` or `pnpm-lock.yaml` is newer — so you rarely need to install manually. If you want to force it, run `make deps` (or `pnpm install` directly).

## Project Structure

```
src/                        — Extension source (TypeScript)
  extension.ts              — Thin activate() entry: construction + event wiring only
  activation/
    commands.ts             — All resolvr.* command handlers (registerCommands)
    lifecycle.ts            — init / hydrateSession / branch-change subscriber
  config.ts                 — VS Code settings reader (target branch, coding agent)
  sessionStore.ts           — SessionStore class — file-based session CRUD
  sessionWatcher.ts         — FileSystemWatcher for live session updates
  branchDetector.ts         — Watches .git/HEAD for branch changes
  statusBar.ts              — Status bar state machine (detecting → ready → review)
  changedFilesTree.ts       — TreeDataProvider for Changed Files sidebar
  threadsTree.ts            — TreeDataProvider for review threads sidebar
  diffPanelManager.ts       — Diff tree population and tab opening
  diffParser.ts             — Git diff output parser incl. per-file hunks (pure, tested)
  fileTree.ts               — Pure tree model: folder/file/hunk nodes, hunk stream nav (tested)
  gitDiff.ts                — Git diff subprocess runner (helpers tested)
  baseContentProvider.ts    — Content providers: base-revision files, empty docs, annotation context pages
  fileDecorationProvider.ts — File decoration badges (added/modified/deleted)
  commentManager.ts         — VS Code CommentController integration (diff-line + dom-element threads)
  threadMapper.ts           — Maps session threads to VS Code comment ranges
  threadFactory.ts          — Single source of thread construction for all writers (tested)
  anchor.ts                 — describeAnchor: renders any anchor type for agent prompts (tested)
  agentInvoker.ts           — AI agent spawner for thread resolution
  skillGenerator.ts         — Generates .review/AGENTS.md + diff-structure.json for AI agents
  captureServer.ts          — Localhost HTTP capture endpoints for browser annotations (no vscode; tested)
  repoContext.ts            — Sync git context helpers shared by CLI and Vite plugin
  cli.ts                    — resolvr CLI entry (comment, serve) → dist/cli.js
  vitePlugin.ts             — resolvr/vite plugin: same-origin capture routes + auto-injection → dist/vite.js
  *.test.ts                 — Vitest unit tests for the pure layer
dist/                       — esbuild bundle output (NOT committed, gitignored)
Makefile                    — Build/package/install shortcuts (run `make` for help)
.claude/commands/           — Project-level slash commands (release-prep)
.claude/skills/             — Project-level skill guides (vscode-ext, github)
assets/                     — Marketplace assets (icon.png, demo.gif) + annotate.js (browser capture script)
specs/                      — Feature specifications (archived)
docs/images/                — Screenshots for README
.review/                    — Runtime session storage (gitignored)
```

## Commands

Prefer `make` targets — they wrap the underlying `pnpm` scripts so contributors and agents share one entry point.

```bash
make                # Show all Makefile targets (default)
make build          # Build extension bundle (esbuild → dist/extension.js)
make watch          # Watch mode for development
make type-check     # TypeScript type checking
make test           # Run vitest unit tests (pure layer)
make test-watch     # Vitest in watch mode
make package        # Package .vsix for distribution (builds first)
make install        # Build + package + install into VS Code
make format         # Format all source files (Prettier)
make knip           # Dead code detection (run before merge, not pre-commit)
make knip-fix       # Auto-remove safe unused exports
make dev            # Type-check, test, then build
make clean          # Remove build artifacts (dist/, *.vsix)
```

## Development

Press **F5** in VS Code to launch the Extension Development Host for testing. The `Output` panel → "Resolvr" channel shows runtime logs.

## Architecture

- **Serverless**: Reads/writes session files directly — no HTTP server dependency
- **Build**: esbuild bundles into single CJS `dist/extension.js`; `vscode` module externalized
- **Sidebar**: TreeDataProviders for changed files and threads in SCM panel
- **Comments**: Native VS Code CommentController API for inline annotations
- **File watching**: `vscode.workspace.createFileSystemWatcher` for live session updates
- **AI resolution**: "Resolve with AI" command spawns configured coding agent via terminal

### Layers

The codebase is four named layers — see [`docs/architecture.md`](docs/architecture.md) for the diagram. Keep new code in the right one:

1. 🔌 **Glue** — `extension.ts` + `activation/{lifecycle,commands}.ts`. Wires everything at startup. Owns no behaviour of its own.
2. 🪟 **UI** — `vscode`-bound: trees, comments, status bar, watchers, branch detector, virtual docs. Reacts to user actions and editor events.
3. 💾 **Storage & Git** — `SessionStore`, `gitDiff`, `SkillGenerator`, `agentInvoker`. Reads/writes files or shells out to git. **No `vscode` import.**
4. 🧮 **Logic** — `git.ts`, `diffParser`, `threadMapper`, `config`. Pure functions, no side effects. Tested in vitest with no mocks.

Detect a module's layer mechanically: `grep -l "from \"vscode\"" src/<file>` (UI), `grep -l "child_process\|^import.*fs" src/<file>` (Storage & Git), or neither (Logic). Glue is the only layer that imports across all three.

Construction lives in `extension.ts`. Dependencies are passed in via constructor or a `deps` object — there is no DI container and no service locator.

## Settings

No environment variables required. The extension reads from VS Code settings:

- **`resolvr.defaultTargetBranch`** — Branch to diff against (default: auto-detected `main`/`master`)
- **`resolvr.codingAgent`** — AI agent for "Resolve with AI" (`claude` | `codex` | `gemini`)
- **`resolvr.capturePort`** — Port for the standalone browser-annotation endpoint (default `43117`; the Vite plugin doesn't use it — it rides the dev server's own origin)

## Code Quality

- **Prettier**: Config at `.prettierrc`
- **Pre-commit**: Husky runs lint-staged (Prettier on staged files) then `make type-check`
- **Knip**: Run `make knip` before merging to detect dead exports, unused files, and unused dependencies

## Important Reminders

1. **Package manager**: Use `pnpm` (not npm); dependencies locked via pnpm-lock.yaml
2. **Session files**: Live in `.review/sessions/` (gitignored); created when user saves review sessions. Every capture surface (VS Code, browser, CLI, agents) writes the same files — HTTP exists only because a browser can't touch the filesystem
3. **dist/ is NOT committed**: Always run `make build` before `make package` (or just `make package`, which builds first)
4. **Three bundles**: `make build` emits `dist/extension.js` (may import vscode), `dist/cli.js`, and `dist/vite.js` (must NOT — their esbuild steps don't externalize vscode, so a leaked import fails the build)
5. **Two distribution artifacts**: `.vsix` via `make package` (uses `.vscodeignore`) and a 36K npm tarball via `pnpm pack` (uses the `.npmignore` whitelist). vsce refuses a package.json `files` property alongside `.vscodeignore` — that's why the npm side uses `.npmignore`

## Gotchas

- **Never edit `dist/`**: Always work in `src/`
- **Worktree `.git` is a file**: Git worktrees have a `.git` file (not directory) pointing to the parent repo. Use `git rev-parse --git-common-dir` to find the real repo root
- **AI review flow**: `skillGenerator.ts` writes `.review/AGENTS.md` at runtime with session context so AI agents can read thread data. The `.review/` directory is gitignored.
- **Activation**: Extension activates on `workspaceContains:.review/` or `onStartupFinished` — effectively always-on once installed
- **Default-branch behavior**: on `main`/`master` there's no diff-based review (working-tree diffs only), but an existing session file (e.g. from browser captures) **does** hydrate — threads written on the default branch stay visible. Full review flow still needs a feature branch.
- **Capture endpoint security**: localhost-bound, Origin-checked CORS, and an unconditional localhost `Host` check (DNS-rebinding defense) on every route — don't loosen any of the three.

<!-- cc-profile:agents:start (generated) -->

## Shared agent rules

Every rule here traces to a real incident. Add rules only with an incident behind them; delete rules that stop firing.

### Memory

- The memory plane is **agentmemory** (hub `https://vmi3254961.tail4397c5.ts.net:3111` (tailnet; bearer `AGENTMEMORY_SECRET` from `~/.agentmemory/hub.env`), MCP `agentmemory`, skills `/remember` `/recall` `/handoff` `/recap`). Durable knowledge — decisions, gotchas, how-things-work, cross-session state — goes there via `remember`; past-work questions go through `recall`/`smart-search` FIRST, before grep-archaeology or any per-tool memory. Do not create new per-agent or per-tool memory silos.
- Active multi-step work uses a **scratchpad slot** (agentmemory `memory_slot_*` / REST `/agentmemory/slot*`) keyed by ticket or `<repo>_<branch>` (`[a-z0-9_]`, e.g. `buzz_17`), shared by Cursor, Claude Code and Codex. Keep its Goal / State / Next steps / Key file paths / Dead ends current; in Claude Code the scratchpad mod logs each turn under `## Log`. Never delete a slot or save it to memory yourself: the user reviews it (`/scratchpad` in Claude Code) and saves or discards.
- **Scoping**: `memory_save` does NOT derive the project from cwd — pass `project` explicitly (the repo's directory name, e.g. `paperclip-factory`) for project-specific memory; machine-wide knowledge uses no project plus concept tag `global`. Recall project-first, then global/unfiltered.
- When continuing implementation after a prior agent session, treat recent agentmemory observations for the same project/topic as the default source of truth unless the code has since diverged.

### Orchestration

- The main agent plans, scopes, integrates, and resolves decisions; subagents execute concrete edits. Use the smaller/cheaper model for execution, the strongest model for conflict-laden merges, cross-cutting refactors, and subtle debugging.
- **Route work by task type to the matching skill, not a bespoke per-agent file.** Skills are portable across coding agents (Claude Code, Cursor, Codex); per-harness subagent tool/MCP scoping is not. Use: `explorer` for investigating a bug, tracing code, or read-only impact analysis; `designer` for planning an approach or breaking work into tasks; `developer` for implementing a scoped change from a plan/brief; `code-reviewer` for reviewing a diff; `design-reviewer` for reviewing a design/plan before implementation. (2026-09-15, playr session: Cursor/Codex agent formats can't express tool restriction.)

### Working rules

- When a constraint has ambiguous units or type (length limit, field type, API shape), state the assumption explicitly before building — don't guess.
- Before any destructive or scope-expanding change (removing files from git, changing tracked configs, deleting branches), state the rationale and confirm there isn't a smaller fix.
- For tooling, library versions, or external APIs, verify instead of answering from memory — prefer context7 docs, else web search.
- Before speccing tests, confirm the test tooling actually exists in the project (check package.json / lockfile) — don't assume a library is installed.
- If you notice a security issue outside the task scope, flag it — don't silently fix it.
- When you don't know something, say "I'm not sure about X" and propose how to verify it — never guess an answer.
- Create worktrees under `.worktrees/<name>` inside the repo (gitignored), not an external directory.
- Put repo-related scratch files in `.tmp/` inside the repo (gitignored), not `/tmp`. Doesn't override a harness's own per-session scratchpad.
- This repo is self-sufficient: plugins, skills, MCP servers and these rules are declared here, not in user-global config. Need something new? Add it to this repo (`cc-profile`, `npx skills add`, `.mcp.json`).

### Communication

- Short responses by default; extremely concise when reporting — sacrifice grammar for concision. Conclusions first, reasoning after. Don't sugarcoat technical risks.
- No cheerleading, no filler, no "great question".
- Disagree when you have good reason; state your confidence.
- If something is unclear, ask one focused question — not five.
<!-- cc-profile:agents:end -->

<!-- cc-profile:claude:start (generated) -->

## Claude Code specifics

- **Fable is the architect, not the builder.** When the main session runs Fable (or any Mythos-class model), it plans, designs, reviews, orchestrates, and resolves decisions; it does not write or edit code itself beyond trivial one-line fixes and config nudges. Every implementation, refactor, test-writing, exploration, and mechanical-edit task goes to a subagent (Agent tool): `model: "sonnet"` by default; `model: "opus"` only for judgment-heavy work. Fable verifies the subagent's result (run the checks, read the diff) and commits. (2026-09-02, loop-design session burning Fable tokens; 2026-09-03, narada restructure confirming the split.)
- The harness's file memory (`memory/` + MEMORY.md) is for session-bootstrap pointers only. Full memory content belongs in agentmemory.
<!-- cc-profile:claude:end -->
