# Playbook: PR Readiness Checklist

A lightweight, reusable checklist to verify a pull request before merge.

**Can run in parallel:** `Reviewer` audit and `QA Tester` verification can run at the same time once the `Engineer` posts a working diff.

**Separation rule:** The author (`Engineer`) completes Section 1 only and must **not** self-certify Sections 2 or 3.

---

## 1. Scope & Hygiene (`Engineer`)

- [ ] Diff stays strictly within the requested scope (no drive-by refactors or dead code).
- [ ] New dependencies, if any, are justified and noted.
- [ ] No secrets, API keys, `.env` files, or debug artifacts are committed.
- [ ] Public API or breaking changes are explicitly documented in the PR description.
- [ ] All configured lint, typecheck, **and** build commands from [`AGENTS.md`](../AGENTS.md) pass cleanly (attach command, exit code, and concise summary output).

## 2. Code, Security & Shortcut Audit (`Reviewer` — Read-Only)

- [ ] Inspected full branch diff (`git diff <base>...HEAD` + `git status`), not just uncommitted files.
- [ ] Logic matches the goal and acceptance criteria.
- [ ] Edge cases are handled (empty inputs, nulls, boundaries, timeouts, partial failures).
- [ ] No security regressions (injection, auth/authz bypass, unsafe I/O, secret leakage).
- [ ] No shortcut/gaming patterns (hardcoded fixture returns, swallowed errors, `@skip`/`xfail` workarounds, mocking the unit under test, narrowed assertions).
- [ ] Matches `AGENTS.md` guardrail #8 ("Respect repo conventions") and sibling files/templates when adding or modifying files in parallel/templated sets (`adapters/*/`, `roles/`, `features/`, `playbooks/`, `docs/`, `examples/`)—including matching heading skeleton, frontmatter keys, standard warnings/cross-links, and index links in `AGENTS.md`/`README.md`.
- [ ] Error handling is explicit and does not swallow actionable failures.
- [ ] No **Blocker** findings remain open.

## 3. Verification & Regression (`QA Tester`)

- [ ] Automated tests cover the happy path and key failure/boundary cases (and bug/regression tests failed before the fix).
- [ ] **Full** configured test command from `AGENTS.md` passes (exact command, exit code, and executed vs. skipped count attached — not a cherry-picked subset).
- [ ] User-facing changes were verified in the UI/browser (attach route/result, or state explicit `N/A` reason).
- [ ] High-risk items flagged by `Reviewer` have corresponding test coverage or documented manual verification.

## 4. Merge Sign-Off (Human Lead)

- [ ] Open questions and trade-offs are resolved.
- [ ] Risks accepted for follow-up are tracked as issues/notes.
- [ ] *(Optional features)* If optional features are enabled in `AGENTS.md`, also verify their gates (`ATDD Receipt` & `tests/acceptance/` untouched for ATDD; shadow-verify + fallback test + Human Lead sign-off for Self-Optimization).
- [ ] Ready to merge.

---

## Verdict
`READY` | `NOT READY`
*(Any unchecked item in Sections 1–3 without an explicit Human Lead waiver forces `NOT READY`.)*
