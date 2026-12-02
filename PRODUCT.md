# resolvr: product

What Resolvr is, who it's for and the rules it must keep. Facts are inferred from the README, docs and code unless marked as confirmed by the owner.

## What it does

Resolvr is code review inside VS Code. It opens a branch's diff, lets you leave threaded comments on any line (VS Code's native Comments API), and hands the open threads to your AI coding agent ("Resolve with AI") to work through. The same review sessions can also be filled from a terminal (`resolvr comment`) and from a locally running web page (click an element, leave a comment) through a `resolvr/vite` plugin or a localhost capture endpoint. Sessions are JSON files in `.review/sessions/` on your machine; no account and no server. (Inferred; README.)

## Users

Developers who work with AI coding agents (Claude, Codex, Gemini) on a feature branch and want to review the agent's changes, or their own, as threaded comments and have the agent act on them. They work in VS Code on a desktop, often with a Vite dev server open in a browser. (Inferred.)

## Must

- Keep one file-based session format that every capture surface writes (VS Code comments, CLI, browser, agents), so the agent flow is the same wherever feedback came from.
- Live-update the UI when session files change on disk.
- Show changed files with diff stats and per-file hunks, with hunk-to-hunk navigation.
- Let the user pick the coding agent (`resolvr.codingAgent`) and the target branch.
- Write `.review/AGENTS.md` and `diff-structure.json` so a spawned agent can read the threads.
- Ship as a `.vsix` (Marketplace) and an npm package (`@ugudlado1/resolvr` with the CLI and Vite plugin).

## Must not

- Require an account, a hosted service or an always-on server.
- Send review data anywhere but the local machine and the agent the user configured.
- Expose the capture endpoint beyond localhost: keep the localhost bind, Origin-checked CORS and the `Host` check (DNS-rebinding defense).
- Import `vscode` in the CLI and Vite bundles.

## Not now

- The earlier server, dashboard and spec-review designs (kept under `specs/archived/` as history).
- Anything that needs a backend.
