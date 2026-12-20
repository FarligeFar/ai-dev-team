# GitHub Copilot Adapter (Optional)

Thin `.github/copilot-instructions.md` bridge that points GitHub Copilot back to [`AGENTS.md`](../../AGENTS.md), [`roles/`](../../roles/), and [`playbooks/`](../../playbooks/).

## Quick Enable

From your repository root:

```bash
cp -r adapters/copilot/.github .
```

> **Note:** If your repository already has a `.github/` folder (e.g., workflows or templates), copying merges `.github/copilot-instructions.md` without deleting existing files—just double-check you don't overwrite an existing `copilot-instructions.md`.

## What's Included

- `.github/copilot-instructions.md` — Concise repository instruction bridge referencing `AGENTS.md`, `roles/*.md`, and `playbooks/pr-checklist.md`.
