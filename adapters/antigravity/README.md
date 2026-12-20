# Google Antigravity Adapter (Optional)

Thin `.agents/` workspace configuration that wires [`AGENTS.md`](../../AGENTS.md), [`roles/`](../../roles/), and [`playbooks/`](../../playbooks/) into Google Antigravity's native discovery.

## Quick Enable

Copy the contents of `adapters/antigravity/.agents/` into `.agents/` at your repository root (creating `.agents/` if it does not exist yet).

> **Warning:** If `.agents/` already exists, merge manually (do not blindly overwrite); see [`README.md`](../../README.md#how-tools-connect-to-agentsmd) for Windows PowerShell `cp -r` and ATDD `.github/` caveats.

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

- Host Antigravity slash commands (such as `/teamwork`, `/swarm`, `/boost`, and `/run-workflow`) pair with this setup—see the canonical list in [`docs/orchestration-guide.md`](../../docs/orchestration-guide.md#optional-runner-mapping-google-antigravity).
- See [`AGENTS.md`](../../AGENTS.md#shared-guardrails) (Defense-in-Depth Note) for pairing prompt-level boundaries with runner permissions or Git branch/`CODEOWNERS` protections.

See [`docs/orchestration-guide.md`](../../docs/orchestration-guide.md) and [`docs/quota-tips.md`](../../docs/quota-tips.md) for parallel workflow and quota tips.
