# Cursor Adapter (Optional)

Thin `.cursor/rules/` bridge that points Cursor back to [`AGENTS.md`](../../AGENTS.md), [`roles/`](../../roles/), and [`playbooks/`](../../playbooks/), keeping plain Markdown as the single source of truth.

## Quick Enable

Copy `adapters/cursor/.cursor/rules/agents.mdc` into `.cursor/rules/` at your repository root (creating `.cursor/rules/` if it does not exist yet).

> **Warning:** Do **not** blindly overwrite an existing `.cursor/` folder or existing `.cursor/rules/` files (and keep ATDD's `.github/CODEOWNERS` and workflows intact if enabled)—merge manually if you already have custom rules. On Windows PowerShell, unguarded recursive copy commands (such as `cp -r`) can error or overwrite existing files when the target folder already exists.

## What's Included

| Item / Role | Source | Tool / Enforcement | Notes |
| :--- | :--- | :--- | :--- |
| `agents.mdc` (`.cursor/rules/agents.mdc`) | [`AGENTS.md`](../../AGENTS.md), [`roles/`](../../roles/), [`playbooks/pr-checklist.md`](../../playbooks/pr-checklist.md) | **Prompt-level** (`alwaysApply: true` rule; no hard per-role tool limits unless backed by runner or Git settings) | Always-applied bridge instructing Cursor to follow `AGENTS.md`, adopt `roles/architect.md`, `roles/engineer.md`, `roles/reviewer.md` (read-only), or `roles/qa-tester.md` when asked, and use `playbooks/pr-checklist.md` for pre-merge checks. |

## Notes

- Single-file pointer: `.cursor/rules/agents.mdc` delegates directly to `AGENTS.md`, `roles/*.md`, and `playbooks/pr-checklist.md`, so upstream prompt updates apply without re-copying.
- All role boundaries (including `Reviewer` staying strictly read-only) are prompt-level unless reinforced by runner permissions or Git branch/`CODEOWNERS` protections.

See [`docs/orchestration-guide.md`](../../docs/orchestration-guide.md) and [`docs/quota-tips.md`](../../docs/quota-tips.md) for parallel workflow and quota tips.
