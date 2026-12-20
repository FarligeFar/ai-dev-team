# GitHub Copilot Instructions

Follow `AGENTS.md` at the repository root as the single source of truth for project context, shared guardrails, and handoff format.

## Collaborative Roles

When asked to work as a specific role, read and adhere to its prompt file:
- **Architect:** `roles/architect.md` — system design, API contracts, parallelizable plans (docs/specs only)
- **Engineer:** `roles/engineer.md` — focused implementation and verification
- **Reviewer:** `roles/reviewer.md` — **strictly read-only** diff, security, and edge-case audit
- **QA Tester:** `roles/qa-tester.md` — test suites, bug reproduction, and UI verification

## Pre-Merge Verification

When reviewing a pull request or checking merge readiness, follow `playbooks/pr-checklist.md`.
