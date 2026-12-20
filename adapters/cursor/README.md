# Cursor Adapter (Optional)

Thin `.cursor/rules/` bridge that points Cursor back to [`AGENTS.md`](../../AGENTS.md), [`roles/`](../../roles/), and [`playbooks/`](../../playbooks/), keeping plain Markdown as the single source of truth.

## Quick Enable

Ensure `AGENTS.md`, `roles/`, and `playbooks/` **exist at your repository root** (otherwise the paths referenced in `agents.mdc` will dangle). Then copy `adapters/cursor/.cursor/rules/agents.mdc` into `.cursor\rules\` at your repository root only if `.cursor\rules\agents.mdc` does not already exist:

```powershell
New-Item -ItemType Directory -Force -Path .cursor\rules | Out-Null
if (Test-Path .cursor\rules\agents.mdc) {
    Write-Warning ".cursor\rules\agents.mdc already exists; merge manually instead of overwriting."
} else {
    Copy-Item adapters\cursor\.cursor\rules\agents.mdc .cursor\rules\agents.mdc
}
```

> **Warning:** If `.cursor/` or `.cursor/rules/` already exists, merge manually (never silently overwrite); see [`README.md`](../../README.md#how-tools-connect-to-agentsmd) for Windows PowerShell `cp -r` and ATDD `.github/` caveats.

## What's Included

| Item / Role | Source | Tool / Enforcement | Notes |
| :--- | :--- | :--- | :--- |
| `agents.mdc` (`.cursor/rules/agents.mdc`) | [`AGENTS.md`](../../AGENTS.md), [`roles/`](../../roles/), [`playbooks/pr-checklist.md`](../../playbooks/pr-checklist.md) | **Prompt-level** (`alwaysApply: true` rule; no hard per-role tool limits unless backed by runner or Git settings) | Always-applied bridge instructing Cursor to read `AGENTS.md` first, enforce core guardrails inline, adopt `roles/architect.md`, `roles/engineer.md`, `roles/reviewer.md` (read-only unless the Human Lead authorizes a role switch), or `roles/qa-tester.md` when asked, and follow `playbooks/pr-checklist.md` for pre-merge checks. |

## Notes

- **Quick verification:** Ask Cursor *"Which roles exist in this repo?"* to verify it loaded the rule.
- See [`AGENTS.md`](../../AGENTS.md#shared-guardrails) (Defense-in-Depth Note) for pairing prompt-level boundaries with runner permissions or Git branch/`CODEOWNERS` protections.

See [`docs/orchestration-guide.md`](../../docs/orchestration-guide.md) and [`docs/quota-tips.md`](../../docs/quota-tips.md) for parallel workflow and quota tips.
