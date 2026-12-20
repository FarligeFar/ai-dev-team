# Playbook: Brownfield Bootstrap

A lightweight, low-token checklist for safely adopting `ai-dev-team` in an existing repository.

**Core rule:** Never clobber existing project files, tool configs, or CI—inspect first, merge carefully, keep `AGENTS.md` lean, and verify every command before saving.

---

## 1. Pre-Flight Check (No Clobbering)

- [ ] Never overwrite an existing `README.md` or `LICENSE`.
- [ ] Detect existing AI, GitHub, and workflow configs before copying anything:
  - `AGENTS.md` and `CLAUDE.md`
  - `.agents/`, `.claude/`, `.cursor/`
  - `.github/copilot-instructions.md`, `.github/CODEOWNERS`, `.github/workflows/`
- [ ] Merge manually instead of blind-overwriting any existing file or folder.
  - On Windows PowerShell, check targets with `Test-Path` before copying because `cp -r` can error or overwrite files inside existing directories (see [`README.md#how-tools-connect-to-agentsmd`](../README.md#how-tools-connect-to-agentsmd)).
- [ ] Copy or create only missing core files at the repo root: `AGENTS.md`, `roles/`, and `playbooks/` (if `AGENTS.md` already exists, append/merge `Project Context`, `Role Map`, `Shared Guardrails`, `Shared Artifacts & Handoff Format`, and `Reusable Playbooks` without deleting existing project rules).
- [ ] Skip `CLAUDE.md` unless the team uses Claude Code; if `CLAUDE.md` already exists, merge `@AGENTS.md` into it rather than replacing it.

## 2. Discover Stack & Commands (Hard-Capped Project Context)

- [ ] Inspect **only** build manifests and CI configs (`package.json`, `pyproject.toml`, `requirements*.txt`, `go.mod`, `Cargo.toml`, `Makefile`, `justfile`, `.github/workflows/*`)—do not crawl the codebase.
- [ ] Remove the `Template Notice` callout in [`AGENTS.md`](../AGENTS.md) and fill **only** the 5 `Project Context` placeholders (`Project Name`, `Primary Stack`, `Test Command`, `Lint / Typecheck Command`, `Build Command`), reserving space under `Project Context` solely for Section 3's short `### Key Docs` bullet list.
- [ ] Keep each field to 1 line; write `N/A — <reason>` strictly when a command does not exist in the repo yet.
- [ ] Keep total `AGENTS.md` lean per [`docs/quota-tips.md`](../docs/quota-tips.md)—never paste directory trees, style essays, or dependency dumps inside `AGENTS.md`.

## 3. Preserve Domain Rules (Progressive Disclosure)

- [ ] Check for existing `docs/`, `CONTRIBUTING.md`, `SECURITY.md`, ADRs, lint/format configs, or legacy AI rules.
- [ ] Place high-signal doc links in a short `### Key Docs` bullet list under `Project Context` in `AGENTS.md`, 1 concise line each (`path/to/doc` — `1-phrase scope`, ~5–8 links max), instead of copying prose into `AGENTS.md`.
- [ ] Leave existing tool/linter configs as the source of truth rather than restating formatting rules in Markdown.

## 4. Optional Adapters & Features (Opt-In Only)

- [ ] Verify `AGENTS.md`, `roles/`, and `playbooks/` exist at the repo root before enabling any adapter.
- [ ] Copy only adapters for tools the team actively uses, following each adapter's `README.md` in [`adapters/`](../adapters/) (`Test-Path` check + manual merge if the target folder already exists).
- [ ] Keep all modules in [`features/`](../features/) **OFF** by default unless explicitly requested by the Human Lead.

## 5. Verification Gate

- [ ] Run every populated `Test Command`, `Lint / Typecheck Command`, and `Build Command` once; confirm exit code `0`.
- [ ] Never invent or leave guessed commands in `AGENTS.md`: if a manifest/CI-confirmed command fails or cannot run due to missing env/deps/services, **keep** the command and append an inline `(unverified in bootstrap env: <reason>)` note; reserve `N/A — <reason>` strictly for commands that do not exist in the repo.
- [ ] Run `git status` to verify no unintended overwrites to `README.md`, `LICENSE`, or existing `.github/` files.

---

## 6. Copy-Paste Bootstrap Prompt

Paste this prompt to have an agent bootstrap an existing repository safely:

```text
Bootstrap ai-dev-team in this existing repository following playbooks/bootstrap.md:
1. Run the Pre-Flight Check first (check existing files with Test-Path / ls; never overwrite README.md, LICENSE, or existing AGENTS.md, CLAUDE.md, .github/, .agents/, .claude/, or .cursor/ files—merge required sections without deleting existing rules).
2. Inspect only manifests and CI workflows to remove the Template Notice callout in AGENTS.md, fill the 5 Project Context lines (1 line each; N/A — <reason> strictly if absent from the repo), and add a short `### Key Docs` bullet list under Project Context with up to 5–8 one-line links to existing domain or contributing docs.
3. Keep adapters opt-in (confirm AGENTS.md, roles/, and playbooks/ exist first) and leave features/ disabled unless requested.
4. Run every populated Test, Lint/Typecheck, and Build command once (keep manifest/CI-confirmed commands that fail due to missing env/deps/services with an inline `(unverified in bootstrap env: <reason>)` note), verify git status has no unintended overwrites, and report using the Handoff Format in AGENTS.md.
```
