# Google Antigravity Adapter (Optional)

Thin `.agents/` workspace configuration that wires [`AGENTS.md`](../../AGENTS.md), [`roles/`](../../roles/), and [`playbooks/`](../../playbooks/) into Google Antigravity's native discovery.

## Quick Enable

Copy the contents of `adapters/antigravity/.agents/` into `.agents/` at your repository root (creating `.agents/` if it does not exist yet).

> **Warning:** Do **not** blindly overwrite an existing `.agents/` folder or its files (and keep ATDD's `.github/CODEOWNERS` and workflows intact if enabled)—merge manually if you already have custom `.agents/` files. On Windows PowerShell, unguarded recursive copy commands (such as `cp -r`) can error or overwrite existing files when the target folder already exists.

## What's Included

| Item / Role | Source | Tool / Enforcement | Notes |
| :--- | :--- | :--- | :--- |
| `architect` (`.agents/agents/architect.md`) | [`roles/architect.md`](../../roles/architect.md) | **Prompt-level** (workspace subagent wrapper) | Docs, specs, API contracts, and parallelizable plans only; no hard tool allowlist in the wrapper. |
| `engineer` (`.agents/agents/engineer.md`) | [`roles/engineer.md`](../../roles/engineer.md) | **Prompt-level** (workspace subagent wrapper) | Focused feature implementation, bug fixes, and running `AGENTS.md` verification commands. |
| `reviewer` (`.agents/agents/reviewer.md`) | [`roles/reviewer.md`](../../roles/reviewer.md) | **Prompt-level** (**read-only** by instruction; pair with runner permissions if available) | Diff, security, correctness, and edge-case audit with `file:line` evidence. |
| `qa-tester` (`.agents/agents/qa-tester.md`) | [`roles/qa-tester.md`](../../roles/qa-tester.md) | **Prompt-level** (workspace subagent wrapper) | Test execution, boundary/regression tests, bug reproduction, and UI/browser verification; production code stays untouched by prompt rule. |
| `team-protocol.md` (`.agents/rules/team-protocol.md`) | [`AGENTS.md`](../../AGENTS.md), [`roles/`](../../roles/) | **Prompt-level** (workspace rule) | Reinforces single source of truth, parallel collaboration, role write boundaries, optional-feature limits, shared handoff format, and verification gate. |
| `pr-checklist` (`.agents/skills/pr-checklist/SKILL.md`) | [`playbooks/pr-checklist.md`](../../playbooks/pr-checklist.md) | **Prompt-level** (on-demand skill) | Runs scope hygiene, parallel `Reviewer` + `QA Tester` checks, and `AGENTS.md` verification commands to return a `READY` / `NOT READY` verdict. |

## Notes

- Because these wrappers point directly to the plain-Markdown files, updating `AGENTS.md`, `roles/`, or `playbooks/` updates your Antigravity setup automatically.
- All role boundaries (including Reviewer staying strictly read-only) are prompt-level unless reinforced by runner permissions or Git branch/CODEOWNERS protections.
- Once enabled, host slash commands work smoothly with this setup: `/teamwork` (coordinated multi-role execution), `/swarm` (parallel peer workers on a shared board), `/boost` (deep planning and multi-perspective verification), and `/run-workflow` (structured fan-out/fan-in workflows).

See [`docs/orchestration-guide.md`](../../docs/orchestration-guide.md) and [`docs/quota-tips.md`](../../docs/quota-tips.md) for parallel workflow and quota tips.
