# Contributing to ai-dev-team

Thanks for helping keep `ai-dev-team` clean, practical, and vendor-neutral!

## Core Principles

Before opening a PR, make sure your change respects these rules:

1. **Tool-agnostic core.** Never introduce vendor-specific commands, frontmatter, or proprietary concepts into `AGENTS.md`, `roles/`, or `playbooks/`. Those files must stay pure, readable Markdown.
2. **Thin adapters.** Tool-specific configuration belongs exclusively under `adapters/<tool-name>/`. Whenever possible, adapters should reference or point back to `AGENTS.md` and `roles/` instead of duplicating long instructions.
3. **Stack-agnostic.** Avoid hard-coding a specific programming language, framework, or package manager in core prompts.
4. **Collaborative mindset.** New roles and playbooks should emphasize parallel work and bidirectional feedback—not rigid waterfall gates.
5. **Stay lean.** Every line in a prompt or rule costs tokens across every agent run. Prefer crisp, actionable bullets over essays.

---

## Adding a New Role

1. Create `roles/<role-name>.md` following the structure of existing roles:
   - Role summary (1–2 sentences)
   - Primary responsibilities
   - Write scope & explicit non-goals
   - Bidirectional collaboration notes (who it pairs with and what it asks/shares)
   - Output format
2. Add a row to the Role Map in `AGENTS.md` and the table in `README.md`.
3. Optionally add a thin adapter wrapper under existing `adapters/*/` folders (e.g., `adapters/antigravity/.agents/agents/<role-name>.md`).

---

## Adding a New Tool Adapter

1. Create `adapters/<tool-name>/` mirroring the exact directory layout the tool expects inside a user's repo root (so users can copy it straight in).
2. Include a concise `adapters/<tool-name>/README.md` with:
   - One-command copy/install instructions
   - What gets bridged from `AGENTS.md` / `roles/`
   - Any tool-specific caveats (e.g., file size limits, read-only permissions)
3. Do **not** fork the full text of `AGENTS.md` or `roles/*.md` unless the tool strictly cannot reference other files—and note that explicitly in the adapter's `README.md`.
4. Link the new adapter from `AGENTS.md` and `README.md`.

---

## Adding a Playbook

1. Create `playbooks/<workflow-name>.md` describing:
   - When to use it
   - Which roles participate (and which can run in parallel)
   - Clear checklist / exit criteria
2. Keep it usable by both a solo developer and a multi-agent team.

---

## Pull Request Hygiene

- Keep PRs focused on one role, adapter, playbook, or doc improvement.
- Run through [`playbooks/pr-checklist.md`](./playbooks/pr-checklist.md) before submitting.
- Verify all internal Markdown links resolve cleanly.
