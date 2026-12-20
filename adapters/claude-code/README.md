# Claude Code Adapter (Optional)

Thin `.claude/agents/` subagent definitions that wire [`AGENTS.md`](../../AGENTS.md) and [`roles/`](../../roles/) into Claude Code's project subagent discovery.

## Quick Enable

Copy the four `.md` files from `adapters/claude-code/.claude/agents/` into `.claude/agents/` at your repository root (creating `.claude/agents/` if it does not exist yet).

> **Warning:** Do **not** blindly overwrite an existing `.claude/` folder, `settings.json`, or custom `.claude/agents/` files (and keep ATDD's `.github/CODEOWNERS` and workflows intact if enabled)—merge manually and copy only the agent files you need. On Windows PowerShell, unguarded recursive copy commands (such as `cp -r`) can error or overwrite existing files when the target folder already exists.

## What's Included

| Item / Role | Source | Tool / Enforcement | Notes |
| :--- | :--- | :--- | :--- |
| `architect` (`.claude/agents/architect.md`) | [`roles/architect.md`](../../roles/architect.md) | **Hard `tools` allowlist:** `Read, Grep, Glob, Edit, Write` (no `Bash`) | `Edit, Write` enabled for docs, specs, and ADRs; restricting edits to docs/specs remains prompt-enforced. |
| `engineer` (`.claude/agents/engineer.md`) | [`roles/engineer.md`](../../roles/engineer.md) | **Hard `tools` allowlist:** `Read, Grep, Glob, Edit, Write, Bash` | Full repository write and command access for focused implementation and configured verification commands. |
| `reviewer` (`.claude/agents/reviewer.md`) | [`roles/reviewer.md`](../../roles/reviewer.md) | **Hard `tools` allowlist:** `Read, Grep, Glob` (**hard read-only**; no `Edit`, `Write`, or `Bash`) | Since `Bash` is omitted, the parent session must pass `git diff <base>...HEAD` and `git status` output (target file paths are supplemental context only). |
| `qa-tester` (`.claude/agents/qa-tester.md`) | [`roles/qa-tester.md`](../../roles/qa-tester.md) | **Hard `tools` allowlist:** `Read, Grep, Glob, Edit, Write, Bash` | `Bash` enabled to run test suites; keeping production code untouched remains prompt-enforced via `roles/qa-tester.md` and `git diff` checks. |

## Notes

- The repository root already includes [`CLAUDE.md`](../../CLAUDE.md) (`@AGENTS.md`), so Claude Code automatically imports `AGENTS.md` (covering [`playbooks/pr-checklist.md`](../../playbooks/pr-checklist.md)) even without `.claude/agents/`.
- Because the wrappers point directly to [`AGENTS.md`](../../AGENTS.md) and [`roles/`](../../roles/), upstream prompt updates apply without re-copying `.claude/agents/`.
- If newly copied subagents do not appear immediately in Claude Code, reload or restart your Claude Code session so it rescans `.claude/agents/`.

See [`docs/orchestration-guide.md`](../../docs/orchestration-guide.md) and [`docs/quota-tips.md`](../../docs/quota-tips.md) for parallel workflow and quota tips.
