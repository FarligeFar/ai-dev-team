# Google Antigravity Adapter (Optional)

Thin, drop-in `.agents/` configuration that wires [`AGENTS.md`](../../AGENTS.md), [`roles/`](../../roles/), and [`playbooks/`](../../playbooks/) into Google Antigravity's native workspace discovery.

Because these files point directly to the plain-Markdown single source of truth, updating a role or playbook automatically updates your Antigravity setup.

## Quick Enable

From your repository root:

```bash
cp -r adapters/antigravity/.agents .
```

## What's Included

```text
.agents/
├── agents/
│   ├── architect.md       # Thin wrapper → roles/architect.md
│   ├── engineer.md        # Thin wrapper → roles/engineer.md
│   ├── reviewer.md        # Thin wrapper → roles/reviewer.md (read-only)
│   └── qa-tester.md       # Thin wrapper → roles/qa-tester.md
├── rules/
│   └── team-protocol.md   # Concise workspace rule reinforcing AGENTS.md
└── skills/
    └── pr-checklist/
        └── SKILL.md       # On-demand skill → playbooks/pr-checklist.md
```

## Optional Orchestration Commands

Once enabled, Antigravity works smoothly with:
- **`/teamwork`** — Coordinated multi-role execution
- **`/swarm`** — Parallel peer workers sharing a board
- **`/boost`** — Deep planning and multi-perspective verification
- **`/run-workflow`** — Structured fan-out/fan-in workflows

See [`docs/orchestration-guide.md`](../../docs/orchestration-guide.md) and [`docs/quota-tips.md`](../../docs/quota-tips.md).
