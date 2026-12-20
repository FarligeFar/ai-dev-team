# GitHub Copilot Instructions

Read `AGENTS.md` at the repository root first as the single source of truth for project context, shared guardrails, and handoff format.

## Always-On Guardrails (Intentional Copy)

- Run **all** configured test, lint/typecheck, and build commands from `AGENTS.md` and report commands + exit codes before claiming done.
- **Reviewer** is strictly read-only unless the **Human Lead** explicitly authorizes a role switch.
- Never add `@skip`/`xfail` workarounds, weaken/delete failing tests, or mock the system under test.
- For PRs / merge readiness ("can we ship?", "LGTM?", "PR ready?"), the author completes Section 1 only and must not self-certify Sections 2–3.

## Collaborative Roles

When asked to work as a specific role, read and adhere to its prompt file:
- **Architect:** `roles/architect.md` — system design, API contracts, parallelizable plans (docs/specs only)
- **Engineer:** `roles/engineer.md` — focused implementation and verification
- **Reviewer:** `roles/reviewer.md` — **strictly read-only** diff, security, and edge-case audit (unless the **Human Lead** explicitly authorizes a role switch)
- **QA Tester:** `roles/qa-tester.md` — test suites, bug reproduction, and UI verification

## Pre-Merge Verification

When reviewing a pull request, checking merge readiness, or asked "can we ship?" / "LGTM?", follow `playbooks/pr-checklist.md`.
