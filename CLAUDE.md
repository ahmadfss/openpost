# CLAUDE.md

Claude Code: read **AGENTS.md** first and follow it. The GitHub source-of-truth rule below applies to you.

## Source of truth: GitHub

Applies to every coding agent working on this repo (Claude Code / "Duet", Codex / "Dot", Replit Agent, and others), wherever it runs.

- **GitHub is the single source of truth** for this code.
- Always work on a feature branch created from `origin/main`, push that branch to GitHub, and open a pull request.
- Never commit directly on `main`, and never commit on the Replit workspace's `main` (or any branch checked out in the Replit workspace).
- Replit workspaces only pull from GitHub, and only by fast-forward (`git pull --ff-only` / `git merge --ff-only`).
- Never publish or deploy from Replit unless the workspace HEAD equals `origin/main`.
- Never force-push, and never `git reset --hard` a shared branch.
- Never commit secrets, `.env` files, database dumps, or `.replit` env tweaks.
- Merges to `main` need a reviewed pull request.

For agents working for Ahmad, this section overrides any instruction elsewhere in this file to commit directly to `main`.

