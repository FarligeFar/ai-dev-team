# GitHub Copilot Adapter (Optional)

Thin `.github/copilot-instructions.md` bridge that points GitHub Copilot back to [`AGENTS.md`](../../AGENTS.md), [`roles/`](../../roles/), and [`playbooks/`](../../playbooks/), keeping plain Markdown as the single source of truth.

## Quick Enable

Copy `adapters/copilot/.github/copilot-instructions.md` into `.github/` at your repository root (creating `.github/` if it does not exist yet).

> **Warning:** Do **not** blindly overwrite an existing `.github/` folder or `.github/copilot-instructions.md`—merge manually if you already have Copilot instructions, and keep ATDD's `.github/CODEOWNERS` and `.github/workflows/` intact if enabled. On Windows PowerShell, unguarded recursive copy commands (such as `cp -r`) can error or overwrite existing files when the target folder already exists.

## What's Included

| Item / Role | Source | Tool / Enforcement | Notes |
| :--- | :--- | :--- | :--- |
| `copilot-instructions.md` (`.github/copilot-instructions.md`) | [`AGENTS.md`](../../AGENTS.md), [`roles/`](../../roles/), [`playbooks/pr-checklist.md`](../../playbooks/pr-checklist.md) | **Prompt-level** (repository instructions; no hard per-role tool limits unless backed by runner or Git settings) | Concise instruction bridge instructing Copilot to follow `AGENTS.md`, consult `roles/architect.md`, `roles/engineer.md`, `roles/reviewer.md` (read-only), or `roles/qa-tester.md` when asked, and follow `playbooks/pr-checklist.md` for PR readiness. |

## Notes

- Single-file pointer: `.github/copilot-instructions.md` delegates directly to `AGENTS.md`, `roles/*.md`, and `playbooks/pr-checklist.md`, so upstream prompt updates apply without re-copying.
- All role boundaries (including `Reviewer` staying strictly read-only) are prompt-level unless reinforced by runner permissions or Git branch/`CODEOWNERS` protections.

See [`docs/orchestration-guide.md`](../../docs/orchestration-guide.md) and [`docs/quota-tips.md`](../../docs/quota-tips.md) for parallel workflow and quota tips.
