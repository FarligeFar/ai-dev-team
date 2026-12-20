# GitHub Copilot Adapter (Optional)

Thin `.github/copilot-instructions.md` bridge that points GitHub Copilot back to [`AGENTS.md`](../../AGENTS.md), [`roles/`](../../roles/), and [`playbooks/`](../../playbooks/), keeping plain Markdown as the single source of truth.

## Quick Enable

Ensure `AGENTS.md`, `roles/`, and `playbooks/` **exist at your repository root** (otherwise the paths referenced in `copilot-instructions.md` will dangle). Then copy `adapters/copilot/.github/copilot-instructions.md` into `.github\` at your repository root only if `.github\copilot-instructions.md` does not already exist:

```powershell
New-Item -ItemType Directory -Force -Path .github | Out-Null
if (Test-Path .github\copilot-instructions.md) {
    Write-Warning ".github\copilot-instructions.md already exists; merge manually instead of overwriting."
} else {
    Copy-Item adapters\copilot\.github\copilot-instructions.md .github\copilot-instructions.md
}
```

> **Warning:** If `.github/` or `.github/copilot-instructions.md` already exists, merge manually (never silently overwrite); see [`README.md`](../../README.md#how-tools-connect-to-agentsmd) for Windows PowerShell `cp -r` and ATDD `.github/` caveats.

## What's Included

| Item / Role | Source | Tool / Enforcement | Notes |
| :--- | :--- | :--- | :--- |
| `copilot-instructions.md` (`.github/copilot-instructions.md`) | [`AGENTS.md`](../../AGENTS.md), [`roles/`](../../roles/), [`playbooks/pr-checklist.md`](../../playbooks/pr-checklist.md) | **Prompt-level** (repository instructions; no hard per-role tool limits unless backed by runner or Git settings) | Concise instruction bridge instructing Copilot to read `AGENTS.md` first, enforce core guardrails inline, consult `roles/architect.md`, `roles/engineer.md`, `roles/reviewer.md` (read-only unless the Human Lead authorizes a role switch), or `roles/qa-tester.md` when asked, and follow `playbooks/pr-checklist.md` for PR readiness. |

## Notes

- Copilot also reads `AGENTS.md` natively in some modes (so this bridge is optional where native loading suffices), and role adherence is best-effort when Copilot does not open bare file paths.
- **Quick verification:** Ask Copilot *"Which roles exist in this repo?"* to verify it loaded the instructions.
- See [`AGENTS.md`](../../AGENTS.md#shared-guardrails) (Defense-in-Depth Note) for pairing prompt-level boundaries with runner permissions or Git branch/`CODEOWNERS` protections.

See [`docs/orchestration-guide.md`](../../docs/orchestration-guide.md) and [`docs/quota-tips.md`](../../docs/quota-tips.md) for parallel workflow and quota tips.
