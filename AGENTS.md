# AGENTS.md

Core collaboration contract for the **ai-dev-team** template repository.

This file is the **single source of truth** for human and AI contributors working in this repository. It is intentionally written in plain, tool-agnostic Markdown so any IDE, CLI, or multi-agent runner (Google Antigravity, Cursor, Claude Code, GitHub Copilot, OpenAI Codex, Zed, JetBrains, VS Code, Neovim, etc.) can read and follow it directly.

> **Template Notice:** Replace the placeholders in **Project Context** below when you click **Use this template** on GitHub.

---

## Project Context

- **Project Name:** `<your-project-name>`
- **Primary Stack:** `<e.g., TypeScript / Node.js, Python / FastAPI, Go, Rust>`
- **Test Command:** `<e.g., npm test | pytest | go test ./...>`
- **Lint / Typecheck Command:** `<e.g., npm run check | ruff check .>`
- **Build Command:** `<e.g., npm run build | cargo build>`

---

## Team Philosophy: Collaborative, Not Waterfall

Agents operate as a **peer engineering team** orbiting this contract—not a rigid linear assembly line.

- **Parallel by default:** Independent tasks (e.g., drafting tests, reviewing a diff, auditing API contracts, and implementing UI) should run concurrently when safe.
- **Bidirectional feedback loops:** Any role may push back, ask clarifying questions, or return work with concrete evidence.
  - `Engineer` ↔ `Architect`: challenge ambiguous specs or propose simpler designs.
  - `Reviewer` ↔ `Engineer`: flag security risks, edge cases, and regressions early—not just at the end.
  - `QA Tester` ↔ `Engineer` & `Architect`: report failing scenarios, missing acceptance criteria, and reproduction steps.
- **Minimal ceremony:** Skip roles that a tiny change does not need. A 3-line typo fix does not require an Architect RFC.

---

## Role Map

Full role definitions live in [`roles/`](./roles/) as plain Markdown prompts.

| Role | Prompt File | Primary Scope | Write Access |
| :--- | :--- | :--- | :--- |
| **Architect** | [`roles/architect.md`](./roles/architect.md) | System design, API contracts, data models, implementation plans, trade-off analysis | Docs / plans / specs only (switch to `Engineer` only if Human Lead asks) |
| **Engineer** | [`roles/engineer.md`](./roles/engineer.md) | Focused feature implementation, bug fixes, refactoring within agreed scope | Full repository write access |
| **Reviewer** | [`roles/reviewer.md`](./roles/reviewer.md) | Diff review, security audit, shortcut/gaming audit, edge cases, maintainability checks | **Read-only** (reports findings; switch roles only if Human Lead asks) |
| **QA Tester** | [`roles/qa-tester.md`](./roles/qa-tester.md) | Test suites, reproduction cases, regression checks, UI / browser verification | Test files & QA reports (never edits production code inside this role) |

---

## Shared Guardrails

Every role MUST follow these rules:

1. **Stay in scope.** Do not refactor unrelated code, rename public APIs, or add unrequested dependencies.
2. **Verify before claiming done.** Run **all** configured test, lint/typecheck, **and** build commands from **Project Context** and report exact commands, exit codes, and concise results (or explicitly state why a command could not run). Never say "should work" when you can verify.
3. **Never touch secrets.** Do not commit API keys, tokens, credentials, `.env` files, or hard-coded secrets.
4. **No destructive git commands** (`push --force`, `reset --hard`, branch deletion) without explicit human approval.
5. **Surface assumptions clearly.** If a requirement is ambiguous, state the assumption or ask before implementing.
6. **Keep changes reviewable.** Prefer small, focused diffs over sweeping multi-file rewrites.
7. **Evidence-based feedback.** When reviewing or reporting bugs, cite exact file paths, line numbers, reproduction steps, and concrete risk—avoid vague nitpicks.
8. **Respect repo conventions.** Match existing naming, formatting, error-handling, and architectural patterns.

> **Defense-in-Depth Note:** Plain-Markdown role boundaries (`read-only`, `no secrets`, `no destructive git`) are **prompt-level conventions**, not hard security locks. For technical enforcement, pair this repo with host-runner tool permissions, `.gitignore`, secret scanning, and Git branch protections.

---

## Shared Artifacts & Handoff Format

When passing work between roles (or summarizing a task for a human), use this concise structure. Role-specific output templates in `roles/*.md` extend this shared baseline with role-specific fields:

```markdown
### Summary
<1–3 lines: what was done or found>

### Changed / Inspected Files
- `path/to/file` — <reason>

### Verification
- Command / check run: `<command or manual step>`
- Result: `<pass / fail / skipped + reason>`

### Risks & Open Questions
- <blocking issues, edge cases, or assumptions needing sign-off>
```

---

## Reusable Playbooks

- [`playbooks/bootstrap.md`](./playbooks/bootstrap.md) — Safe, low-token checklist for adopting `ai-dev-team` in an existing repository.
- [`playbooks/pr-checklist.md`](./playbooks/pr-checklist.md) — Pre-merge readiness checklist across Engineer, Reviewer, and QA Tester.

---

## Optional Tool Adapters

Core prompts never depend on a specific IDE or agent harness. Optional, thin wiring lives in [`adapters/`](./adapters/):

- [`adapters/antigravity/`](./adapters/antigravity/) — Drop-in `.agents/` layout for Google Antigravity (`agents/`, `rules/`, `skills/`)
- [`adapters/claude-code/`](./adapters/claude-code/) — Optional `.claude/agents/` subagents for Claude Code (alongside root `CLAUDE.md`)
- [`adapters/cursor/`](./adapters/cursor/) — `.cursor/rules/` bridge for Cursor
- [`adapters/copilot/`](./adapters/copilot/) — `.github/copilot-instructions.md` bridge for GitHub Copilot

See [`docs/orchestration-guide.md`](./docs/orchestration-guide.md) for parallel collaboration patterns and [`docs/quota-tips.md`](./docs/quota-tips.md) for keeping token/quota usage lean.

---

## Optional Features (Disabled by Default)

Decoupled, opt-in modules live in `features/`:

- [`features/self-optimization/`](./features/self-optimization/) — Cuts recurring token usage by turning repeated tasks into verified, reusable scripts or playbooks, with shadow-verification and a fallback-on-drift design pattern.
- [`features/acceptance-driven-dev/`](./features/acceptance-driven-dev/) — Opt-in ATDD workflow where `QA Tester` writes locked black-box acceptance tests **before** `Engineer` writes production code, verified red-on-base → green-on-change.
