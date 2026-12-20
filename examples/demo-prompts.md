# Demo Prompts

Copy-paste any prompt below to test `ai-dev-team` immediately in **any** AI coding tool (Antigravity, Cursor, Claude Code, Copilot, Codex, etc.).

---

## 1. Quick Single-Role Check (Read-Only Review)

> Follow `AGENTS.md` and `roles/reviewer.md`. Review my current uncommitted changes (`git diff`) in read-only mode. Prioritize **Blocker** and **Important** findings with exact `file:line` references. Do not edit any files.

---

## 2. Parallel Design + Early Audit

> Read `AGENTS.md`. I want to add `<describe feature>` to this project.
> Run two perspectives in parallel:
> 1. **Architect** (`roles/architect.md`): propose a minimal design, API contract, and parallelizable implementation slices.
> 2. **QA Tester** (`roles/qa-tester.md`): list testable acceptance criteria, boundary cases, and failure modes.
> Flag any open questions for me before writing code.

---

## 3. Collaborative Feature Build (Bidirectional Loop)

> Using `AGENTS.md` as our shared contract, build `<describe feature>`:
> 1. Have **Engineer** (`roles/engineer.md`) implement the minimal working slice and run the verification commands from `AGENTS.md`.
> 2. In parallel once the diff is ready, have **Reviewer** (`roles/reviewer.md`, read-only) audit the diff and **QA Tester** (`roles/qa-tester.md`) verify acceptance criteria and add/run tests.
> 3. Feed any Blocker/Important findings or failing tests back to **Engineer** to fix, then re-verify.
> Summarize using the handoff format in `AGENTS.md`.

---

## 4. Pre-PR Readiness Pass

> Walk through `playbooks/pr-checklist.md` for the changes on this branch. Split the checks across **Reviewer** (read-only code & security audit) and **QA Tester** (test suite & edge cases) in parallel, then give me a single `READY` / `NOT READY` verdict with remaining blockers.

---

## 5. Bug Hunt (Repro First)

> We're seeing `<describe bug>`. Do not guess a fix yet.
> First have **QA Tester** (`roles/qa-tester.md`) create a minimal failing test or reproduction step.
> Then have **Engineer** (`roles/engineer.md`) implement the smallest fix, verify the repro passes, and ask **Reviewer** (`roles/reviewer.md`) to check the diff for regressions.

---

## 6. Optional: Google Antigravity Native Orchestration

If you copied `adapters/antigravity/.agents` into your repo root, you can also run:

- **`/teamwork`** + *"Build `<feature>` using our `.agents/agents/` team (Architect, Engineer, Reviewer, QA Tester) with parallel review and QA feedback loops."*
- **`/swarm`** + *"Split `<large task>` into independent slices for parallel Engineers, plus a read-only Reviewer and QA Tester sharing updates until verified."*
- **`/boost`** + *"Investigate and fix `<tricky bug>` using Architect trade-offs, minimal Engineer fix, and Reviewer verification."*

For structured fan-out/fan-in pipelines (such as **`/run-workflow`**) and full runner mappings, see [`docs/orchestration-guide.md`](../docs/orchestration-guide.md#optional-runner-mapping-google-antigravity).
