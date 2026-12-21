# Google Antigravity Adapter (Optional)

Thin `.agents/` workspace configuration that wires [`AGENTS.md`](../../AGENTS.md), [`roles/`](../../roles/), and [`playbooks/`](../../playbooks/) into Google Antigravity's native discovery.

## Quick Enable

Copy the contents of `adapters/antigravity/.agents/` into `.agents/` at your repository root (creating `.agents/` if it does not exist yet).

> **Warning:** If `.agents/` already exists, merge manually (do not blindly overwrite); see [`README.md`](../../README.md#how-tools-connect-to-agentsmd) for Windows PowerShell `cp -r` and ATDD `.github/` caveats.

## What's Included

| Item / Role | Source | Tool / Enforcement | Notes |
| :--- | :--- | :--- | :--- |
| `architect` (`.agents/agents/architect.md`) | [`roles/architect.md`](../../roles/architect.md) | **Prompt-level** (direct invoke is **read-only**; no documented write/exec frontmatter key in `agy-customizations`) | Docs, specs, API contracts, and parallelizable plans only; use `define_subagent` with `EnableWriteTools: true` only when persisting specs/ADRs. |
| `engineer` (`.agents/agents/engineer.md`) | [`roles/engineer.md`](../../roles/engineer.md) | **Prompt-level** (direct invoke is **read-only**; no documented write/exec frontmatter key in `agy-customizations`) | Focused feature implementation, bug fixes, and verification commands; register via `define_subagent` (`EnableWriteTools: true`) or run in the main session. |
| `reviewer` (`.agents/agents/reviewer.md`) | [`roles/reviewer.md`](../../roles/reviewer.md) | **Read-only** (direct invoke or `define_subagent` with `EnableWriteTools: false`) | Diff, security, correctness, and edge-case audit with `file:line` evidence; parent supplies `git diff <base>...HEAD` and `git status`. |
| `qa-tester` (`.agents/agents/qa-tester.md`) | [`roles/qa-tester.md`](../../roles/qa-tester.md) | **Prompt-level** (direct invoke is **read-only**; no documented write/exec frontmatter key in `agy-customizations`) | Test execution, boundary/regression tests, bug reproduction, and UI/browser checks; register via `define_subagent` (`EnableWriteTools: true`). |
| `team-protocol.md` (`.agents/rules/team-protocol.md`) | [`AGENTS.md`](../../AGENTS.md), [`roles/`](../../roles/) | **Prompt-level** (workspace rule) | Reinforces single source of truth, parallel collaboration, role write boundaries, `define_subagent` runtime wiring, handoff format, and verification gate. |
| `pr-checklist` (`.agents/skills/pr-checklist/SKILL.md`) | [`playbooks/pr-checklist.md`](../../playbooks/pr-checklist.md) | **Prompt-level** (on-demand skill) | Runs scope hygiene, parallel `Reviewer` + `QA Tester` checks, and `AGENTS.md` verification commands to return a `READY` / `NOT READY` verdict. |

### Runtime Tool Wiring (`define_subagent`)

Because Antigravity spawns direct `.agents/agents/*.md` invocations read-only, coordinators should register subagents at runtime with `define_subagent`:

| Role | `EnableWriteTools` | `EnableMCPTools` | `EnableSubagentTools` |
| :--- | :--- | :--- | :--- |
| `engineer` | `true` *(or main session for solo edits)* | `false` | `false` |
| `qa-tester` | `true` | `true` *(only when UI/browser MCP checks are needed)* | `false` |
| `reviewer` | `false` *(true read-only; parent passes `git diff <base>...HEAD` & `git status`)* | `false` | `false` |
| `architect` | `false` *(`true` only when persisting specs/ADRs)* | `false` | `false` *(`true` only when explicitly designated Team Lead)* |

> **Trade-off Note:** `EnableWriteTools: true` is a coarse boolean that bundles file writes and shell execution—always check `git diff`/`git status` after `qa-tester` or doc-writing `architect` runs. Re-check this adapter if a future Antigravity release documents a write/exec frontmatter schema for `.agents/agents/*.md`.

## Notes

- Host Antigravity slash commands (such as `/teamwork`, `/swarm`, `/boost`, and `/run-workflow`) pair with this setup—see the canonical list in [`docs/orchestration-guide.md`](../../docs/orchestration-guide.md#optional-runner-mapping-google-antigravity).
- See [`AGENTS.md`](../../AGENTS.md#shared-guardrails) (Defense-in-Depth Note) for pairing prompt-level boundaries with runner permissions or Git branch/`CODEOWNERS` protections.

See [`docs/orchestration-guide.md`](../../docs/orchestration-guide.md) and [`docs/quota-tips.md`](../../docs/quota-tips.md) for parallel workflow and quota tips.
