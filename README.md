# ai-dev-team

A public, vendor-neutral **GitHub Template Repository** for running a collaborative multi-agent software development team—powered by plain Markdown.

Works with **Google Antigravity**, **Cursor**, **Claude Code**, **GitHub Copilot**, **OpenAI Codex**, **Zed**, **JetBrains**, **VS Code**, **Neovim**, and any tool that can read Markdown files (natively via `AGENTS.md`/`CLAUDE.md`, or via optional one-step adapters).

---

## Why This Exists

Most multi-agent setups either lock you into one proprietary IDE/framework or force a slow, rigid waterfall (`A → B → C → D`).

`ai-dev-team` takes a simpler approach:
- **Plain Markdown is the single source of truth.** Core roles, guardrails, and playbooks live in `AGENTS.md`, `roles/`, and `playbooks/`.
- **Collaborative, not waterfall.** Agents work in parallel and exchange bidirectional feedback around `AGENTS.md`.
- **Thin, optional adapters.** Tool-specific wiring (Antigravity `.agents/`, Claude Code `.claude/agents/`, Cursor `.cursor/rules/`, Copilot `.github/copilot-instructions.md`) sits cleanly in `adapters/` so you only copy what you use.
- **Stack-agnostic starter.** Click **Use this template**, fill in 5 lines in `AGENTS.md`, and start shipping.

---

## Collaborative Team Model

Instead of a one-way handoff chain, roles collaborate around shared context in `AGENTS.md`:

```mermaid
flowchart TB
    Human(["Human Lead<br/>(Goals & Final Approval)"])
    Contract["AGENTS.md<br/>(Shared Contract, Scope & Guardrails)"]

    Architect["Architect<br/>Design, APIs & Plans"]
    Engineer["Engineer<br/>Focused Implementation"]
    Reviewer["Reviewer (Read-Only)<br/>Diff, Security & Edge Cases"]
    QA["QA Tester<br/>Test Suites & UI Verification"]

    Human <--> Contract
    Contract --- Architect
    Contract --- Engineer
    Contract --- Reviewer
    Contract --- QA

    Architect <-->|"Spec feedback & trade-offs"| Engineer
    Engineer <-->|"Review findings & fixes"| Reviewer
    Engineer <-->|"Repro steps & test gaps"| QA
    Architect <-->|"Acceptance criteria & edge cases"| QA
    Reviewer <-.->|"Early security / API audit"| Architect
```

---

## 60-Second Quickstart

1. **Create your repo:** Click **Use this template** on GitHub (or clone `https://github.com/FarligeFar/ai-dev-team`).
2. **Fill in Project Context:** Open [`AGENTS.md`](./AGENTS.md) and update the 5 placeholders (name, stack, test/lint/build commands).
3. **Optional — enable an adapter** if your tool uses its own config folder (see [How Tools Connect to `AGENTS.md`](#how-tools-connect-to-agentsmd) below).
4. **Run your first team task:** Pick a copy-paste prompt from [`examples/demo-prompts.md`](./examples/demo-prompts.md).

> **Adding to an existing repo?** Follow the [Brownfield Bootstrap Playbook](./playbooks/bootstrap.md) to copy `AGENTS.md`, `roles/`, `playbooks/`, `docs/`, and only the adapter(s) you use without clobbering existing configs.

---

## How Tools Connect to `AGENTS.md`

`AGENTS.md` is the single source of truth. Everything else is a **thin, optional bridge** that points back to it—so rules are never duplicated and upstream updates to `AGENTS.md`, `roles/`, or `playbooks/` apply without re-copying adapters:

| Tool | How It Connects | Setup (Optional) |
| :--- | :--- | :--- |
| **OpenAI Codex / Zed / others** | Reads `AGENTS.md` natively | None |
| **Claude Code** | Looks for `CLAUDE.md` at the repo root—the included 1-line `@AGENTS.md` file imports `AGENTS.md` automatically (safe to delete if unused) | Optional: copy `.claude/agents/` for subagents ([guide](./adapters/claude-code/README.md)) |
| **Google Antigravity** | Reads `AGENTS.md` natively; optional `.agents/` adapter adds custom agents, rules, and skills | Copy `.agents/` to repo root ([guide](./adapters/antigravity/README.md)) |
| **Cursor** | Optional `.cursor/rules/` bridge referencing `AGENTS.md`, `roles/`, and `playbooks/` | Copy `.cursor/` to repo root ([guide](./adapters/cursor/README.md)) |
| **GitHub Copilot** | Optional `.github/copilot-instructions.md` bridge referencing `AGENTS.md`, `roles/`, and `playbooks/` | Merge `copilot-instructions.md` into `.github/` ([guide](./adapters/copilot/README.md)) |

*(Do not blindly overwrite an existing `.github/copilot-instructions.md`, `.claude/`, `.cursor/`, or `.agents/` folder—merge manually if you already have one, and keep ATDD's `.github/CODEOWNERS` and `.github/workflows/` intact if enabled. On Windows PowerShell, `cp -r` can also error or overwrite existing files when the target folder already exists.)*

*(You can safely ignore or delete any bridge/adapter for tools you don't use—the core contract lives solely in `AGENTS.md`, `roles/`, and `playbooks/`.)*

---

## Repository Structure

```text
ai-dev-team/
├── AGENTS.md                        # Open-standard core contract, role map & guardrails
├── CLAUDE.md                        # 1-line compatibility bridge: @AGENTS.md
├── README.md                        # Overview, team diagram, and quickstart
├── LICENSE                          # MIT
├── roles/                           # Tool-agnostic plain Markdown role prompts
│   ├── architect.md                 # System design, APIs, implementation plan
│   ├── engineer.md                  # Focused feature implementation
│   ├── reviewer.md                  # Read-only diff, security & edge-case audit
│   └── qa-tester.md                 # Test suites & UI/browser verification
├── playbooks/                       # Reusable multi-step workflows
│   ├── bootstrap.md
│   └── pr-checklist.md
├── adapters/                        # Thin, optional tool-specific wiring
│   ├── antigravity/                 # Drop-in .agents/agents/, .agents/rules/, .agents/skills/
│   ├── claude-code/                 # Optional .claude/agents/ subagent definitions
│   ├── cursor/                      # .cursor/rules/ bridge
│   └── copilot/                     # .github/copilot-instructions.md bridge
├── features/                        # Optional, decoupled modules (disabled by default)
│   ├── self-optimization/           # Opt-in pattern crystallization loop & Optimizer role
│   └── acceptance-driven-dev/       # Opt-in ATDD workflow + optional GitHub enforcement templates
├── docs/
│   ├── orchestration-guide.md       # Collaborative patterns & optional runner commands
│   └── quota-tips.md                # Practical tips for keeping multi-agent token/quota lean
└── examples/
    └── demo-prompts.md              # Copy-paste prompts to test the team immediately
```

---

## Core Roles

| Role | Focus | Write Scope |
| :--- | :--- | :--- |
| [Architect](./roles/architect.md) | System design, APIs, data models, implementation plans | Docs / specs only |
| [Engineer](./roles/engineer.md) | Focused, idiomatic feature & bugfix implementation | Full repo |
| [Reviewer](./roles/reviewer.md) | Diff, security, correctness & edge-case audit | Read-only |
| [QA Tester](./roles/qa-tester.md) | Test suites, repro cases & UI/browser verification | Tests / QA reports |

> **Note:** Markdown role limits (including `Read-Only`) are prompt-level rules—pair them with your editor/runner permissions or Git branch protections for hard enforcement (see [`AGENTS.md`](./AGENTS.md)).

---

## Docs & Guides

- [Orchestration Guide](./docs/orchestration-guide.md) — Parallel patterns, bidirectional feedback loops, and optional runner mappings.
- [Quota & Token Tips](./docs/quota-tips.md) — Keeping multi-agent runs fast, focused, and lean on subscription quotas.
- [Brownfield Bootstrap Playbook](./playbooks/bootstrap.md) — Safe, low-token checklist for adopting `ai-dev-team` in an existing repo.
- [PR Checklist Playbook](./playbooks/pr-checklist.md) — Reusable pre-merge checklist.
- [Demo Prompts](./examples/demo-prompts.md) — Ready-to-paste prompts for testing the team right away.

---

## Optional Features (Disabled by Default)

- [Self-Optimization (`features/self-optimization/`)](./features/self-optimization/README.md) — Decoupled, opt-in module that cuts recurring token usage by turning repeated tasks into verified, reusable scripts or playbooks (plus optional local models), with shadow-verification and a fallback-on-drift design pattern.
- [Acceptance-Driven Development (`features/acceptance-driven-dev/`)](./features/acceptance-driven-dev/README.md) — Decoupled, opt-in ATDD workflow where `QA Tester` writes locked black-box acceptance tests **before** `Engineer` implements, with red-on-base proof and optional `CODEOWNERS` / GitHub Actions templates.

---

## License

[MIT](./LICENSE)
