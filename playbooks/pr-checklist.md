# Playbook: PR Readiness Checklist

A lightweight, reusable checklist to verify a pull request before merge.

**Can run in parallel:** Reviewer audit and QA verification can run at the same time once the Engineer posts a working diff.

---

## 1. Scope & Hygiene (Engineer)

- [ ] Diff stays strictly within the requested scope (no drive-by refactors or dead code).
- [ ] New dependencies, if any, are justified and noted.
- [ ] No secrets, API keys, `.env` files, or debug artifacts are committed.
- [ ] Public API or breaking changes are explicitly documented in the PR description.
- [ ] Lint, typecheck, and build commands from [`AGENTS.md`](../AGENTS.md) pass cleanly.

## 2. Code & Security Audit (Reviewer — Read-Only)

- [ ] Logic matches the goal and acceptance criteria.
- [ ] Edge cases are handled (empty inputs, nulls, boundaries, timeouts, partial failures).
- [ ] No security regressions (injection, auth/authz bypass, unsafe I/O, secret leakage).
- [ ] Error handling is explicit and does not swallow actionable failures.
- [ ] No **Blocker** findings remain open.

## 3. Verification & Regression (QA Tester)

- [ ] Automated tests cover the happy path and key failure/boundary cases.
- [ ] Full relevant test command passes (exact output attached).
- [ ] User-facing changes were verified in the UI/browser (if applicable).
- [ ] High-risk items flagged by the Reviewer have corresponding test coverage or documented manual verification.

## 4. Merge Sign-Off (Human Lead)

- [ ] Open questions and trade-offs are resolved.
- [ ] Risks accepted for follow-up are tracked as issues/notes.
- [ ] Ready to merge.
