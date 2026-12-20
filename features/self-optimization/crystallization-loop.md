# The 5-Step Crystallization Loop

A practical, vendor-neutral workflow for reducing recurring token consumption over time while preserving reliability.

---

## The Loop

### 1. Solve (Frontier Model)
Solve unfamiliar, complex, or judgment-heavy tasks normally using the frontier model and the core team (`AGENTS.md`, `roles/`).

### 2. Detect Repetition
Flag a task type as a **candidate** only when it meets **all** criteria:
- It has appeared repeatedly (or runs automatically in CI/local hooks).
- Inputs and expected outputs are reasonably consistent.
- The cost of automating & verifying it is clearly lower than continuing to run the frontier model (**break-even check**).

### 3. Crystallize into the Cheapest Reliable Tier
Build the simplest, most inspectable artifact that handles the task reliably:

| Tier | Artifact Type | Token Cost | Speed | Best For | Human Reviewability |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tier 1 (Default)** | Deterministic script, linter rule, regex, AST transform, JSON schema | **0 tokens** | Milliseconds | Formatting, validation, parsing, scaffolding, mechanical checks | High (plain code diff) |
| **Tier 2** | Concise on-demand playbook or skill (progressive disclosure) | **Low** | Seconds | Repeatable multi-step procedures requiring light judgment | High (plain Markdown diff) |
| **Tier 3 (Optional / Research)** | Local tiny classifier / distilled model / future **Weight Space Programming** module | **0 API tokens** | Milliseconds | High-volume fuzzy classification or routing where rules fall short | Low (requires strong evals & fallback) |

> **Why Tier 1 comes first:** Today's frontier models are far more reliable at writing reviewable code and rules than hand-authoring raw neural network weights. Tier 3 leaves the door open for local distilled models or weight-space approaches as they mature—without locking the repo into any runtime.

### 4. Shadow-Verify
Never promote a shortcut blindly:
- Run the crystallized artifact **in parallel** with the frontier model on real inputs.
- Only use the **frontier model's** output while in shadow mode.
- Compare results; feed disagreements back to step 3 to refine the artifact.
- **Concrete promotion bar:** Exit shadow mode only after testing a meaningful sample of real inputs (recommended: `>= 20` representative cases plus explicit adversarial/edge cases), passing a **negative fallback test** proving that malformed, unknown, or out-of-scope input triggers the fallback path (non-zero exit or structured error—never silent empty/corrupt output), **and** receiving **Human Lead sign-off** (see Governance below).

### 5. Promote, Reuse & Fall Back on Uncertainty
- Record the promoted artifact in your library (see [`registry-template.md`](./registry-template.md)).
- Let the cheap artifact handle matching tasks directly.
- **Fallback design pattern:** Any wrapper/router running a promoted artifact should route back to the frontier model when input falls outside known patterns, confidence is low, schema validation fails, or a test breaks. *(Plain Markdown does not execute this automatically—your script, hook, or wrapper must implement and test it.)*

---

## Governance & Guardrails

- **No silent replacements:** Promoting any artifact to `active` requires **Human Lead sign-off** (assisted by read-only `Reviewer` audit, not LLM approval alone).
- **Prefer reversible changes:** Every crystallized artifact must be version-controlled and easy to disable or delete.
- **Track retirement too:** Stale shortcuts are technical debt. If a task stops repeating or drifts constantly, retire the artifact instead of endlessly patching it.
