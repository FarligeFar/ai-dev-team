# Cursor Adapter (Optional)

Thin `.cursor/rules/` bridge that points Cursor back to [`AGENTS.md`](../../AGENTS.md), [`roles/`](../../roles/), and [`playbooks/`](../../playbooks/)—keeping plain Markdown as the single source of truth.

## Quick Enable

Copy `adapters/cursor/.cursor/rules/agents.mdc` into `.cursor/rules/` at your repository root (creating `.cursor/rules/` if it does not exist yet).

> **Warning:** Do **not** blindly overwrite an existing `.cursor/` folder or existing rules (and keep ATDD's `.github/CODEOWNERS`/workflows intact if enabled)—merge manually if you already have `.cursor/rules/` files. On Windows PowerShell, `cp -r` can also error or overwrite existing files when the target folder already exists.

## What's Included

- `.cursor/rules/agents.mdc` — Always-applied rule instructing Cursor to follow `AGENTS.md` and consult the matching role file in `roles/` when asked to act as Architect, Engineer, Reviewer, or QA Tester.
