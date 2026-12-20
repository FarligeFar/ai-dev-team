# GitHub Copilot Adapter (Optional)

Thin `.github/copilot-instructions.md` bridge that points GitHub Copilot back to [`AGENTS.md`](../../AGENTS.md), [`roles/`](../../roles/), and [`playbooks/`](../../playbooks/).

## Quick Enable

Copy `adapters/copilot/.github/copilot-instructions.md` into your repository's `.github/` directory (creating `.github/` if it does not exist yet).

> **Warning:** Do **not** blindly overwrite an existing `.github/` folder or `.github/copilot-instructions.md`—merge manually if you already have Copilot instructions, or if you have ATDD's `.github/CODEOWNERS` or `.github/workflows/` in place. On Windows PowerShell, `cp -r` can also error or overwrite existing files when the target `.github/` folder already exists.

## What's Included

- `.github/copilot-instructions.md` — Concise repository instruction bridge referencing `AGENTS.md`, `roles/*.md`, and `playbooks/pr-checklist.md`.
