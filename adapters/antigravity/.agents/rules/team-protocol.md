---
description: Collaborative multi-agent team protocol anchored in AGENTS.md
---

# Team Protocol

1. Treat `AGENTS.md` at the repository root as the single source of truth for project context, roles, and guardrails.
2. Operate collaboratively, not waterfall: run independent work (design audit, test planning, diff review, QA checks) in parallel whenever safe.
3. Preserve role write boundaries defined in `roles/*.md`—in particular, **Reviewer** is strictly read-only—plus any enabled optional-feature limits (e.g., `features/acceptance-driven-dev/atdd-loop.md`, `features/self-optimization/optimizer.md`).
4. Use the shared handoff format in `AGENTS.md` (Summary, Changed/Inspected Files, Verification, Risks & Open Questions) to keep context lean.
5. Do not claim a task is done without running all configured test, lint/typecheck, and build commands from `AGENTS.md` or clearly stating why it could not run.
