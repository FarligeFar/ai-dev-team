# Optional Feature: Self-Optimization (Pattern Crystallization)

> **Status:** Disabled by default · **Core Impact:** 0 tokens unless enabled · **Vendor-Neutral:** Plain Markdown

An **opt-in, fully decoupled** module that lets an AI dev team gradually reduce its own token usage by turning recurring tasks into cheap, verified, reusable artifacts—without modifying the core 4-role setup (`AGENTS.md`, `roles/`, `playbooks/`).

---

## Core Idea

Instead of paying frontier-model tokens to solve the same task hundreds of times, the team uses a **5-step crystallization loop** with shadow-testing and a fallback-on-drift design pattern:

```mermaid
flowchart LR
    S["1. Solve<br/>(Frontier model)"] --> D["2. Detect Pattern<br/>(Task repeats)"]
    D --> C["3. Crystallize<br/>(Cheapest reliable tier)"]
    C --> V["4. Shadow-Verify<br/>(Compare side-by-side)"]
    V -.->|"Mismatch: refine"| C
    V -->|"Reliable enough"| P["5. Promote to Library<br/>(Use cheap artifact)"]
    P -.->|"Low confidence / drift:<br/>fall back"| S
```

See [`crystallization-loop.md`](./crystallization-loop.md) for the full procedure, concrete promotion bar (sample size, negative fallback test, and Human Lead sign-off), and artifact tiers (including why deterministic scripts come first today, and where local small models / **Weight Space Programming** fit as an optional future tier).

---

## How to Enable (Opt-In)

1. **Copy the registry template** into your project (e.g., `docs/crystallized-library.md` or `.ai/crystallized-library.md`) from [`registry-template.md`](./registry-template.md).
2. **Add one opt-in line** to your `AGENTS.md` under `Optional Features (Disabled by Default)`:
   ```markdown
   - **Self-Optimization (enabled):** Follow `features/self-optimization/crystallization-loop.md` and track promoted artifacts in `docs/crystallized-library.md`.
   ```
3. *(Optional)* To treat the optimizer as a dedicated peer role, reference [`optimizer.md`](./optimizer.md) alongside `roles/*.md` (or copy it into `roles/optimizer.md`).

### How to Disable

Delete that single line from `AGENTS.md` (and optionally remove `features/self-optimization/`). Nothing in the core team depends on this module.

---

## What's Inside

| File | Purpose |
| :--- | :--- |
| [`crystallization-loop.md`](./crystallization-loop.md) | 5-step loop, 3 artifact tiers (Scripts → Playbooks/Skills → Local Models / Weight Space), shadow-verification, and drift fallback |
| [`optimizer.md`](./optimizer.md) | Optional **Optimizer** role prompt (proposes & shadow-tests candidates; never silently replaces core workflows) |
| [`registry-template.md`](./registry-template.md) | Lightweight table for tracking promoted artifacts, owners, fallback triggers, and verification status |

---

## When *Not* to Enable It

- One-off prototypes or short-lived repos where tasks rarely repeat.
- Very small teams where building and verifying shortcuts costs more tokens than just running the task directly.
