---
name: pr-checklist
description: >-
  Runs the repository's pre-merge PR readiness checklist across scope hygiene,
  read-only code/security review, and QA verification. Use when the user asks
  to review a branch, audit a PR, or verify merge readiness.
---

# PR Checklist Skill

Execute the reusable workflow defined in `playbooks/pr-checklist.md` using the shared contract in `AGENTS.md`.

## Steps

1. Read `AGENTS.md` and `playbooks/pr-checklist.md` (and inspect the full branch diff with `git diff <base>...HEAD` plus `git status`).
2. Run **Reviewer** (`roles/reviewer.md`, read-only) and **QA Tester** (`roles/qa-tester.md`) checks in parallel whenever possible.
3. Run all configured verification commands from `AGENTS.md` (test, lint/typecheck, and build) and capture exact commands, exit codes, and pass/fail results.
4. Return a single concise summary with verdict (`READY` / `NOT READY`), remaining **Blocker** / **Important** items, and completed checklist status.
