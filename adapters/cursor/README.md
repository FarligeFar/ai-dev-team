# Cursor Adapter (Optional)

Thin `.cursor/rules/` bridge that points Cursor back to [`AGENTS.md`](../../AGENTS.md), [`roles/`](../../roles/), and [`playbooks/`](../../playbooks/)—keeping plain Markdown as the single source of truth.

## Quick Enable

From your repository root:

```bash
cp -r adapters/cursor/.cursor .
```

## What's Included

- `.cursor/rules/agents.mdc` — Always-applied rule instructing Cursor to follow `AGENTS.md` and consult the matching role file in `roles/` when asked to act as Architect, Engineer, Reviewer, or QA Tester.
