# Crystallized Artifact Library (Template)

Copy this file into your project (e.g., `docs/crystallized-library.md`) when enabling the optional `features/self-optimization/` module.

Track only artifacts that are **shadow-testing**, **promoted**, or **retired**.

| Artifact | Tier | Task Replaced | Status | Shadow Result | Fallback Trigger | Fallback Tested? | Owner / Review Date |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `<e.g., scripts/check-headers.sh>` | `Tier 1` | `<Verify license headers on new files>` | `shadow` / `active` / `retired` | `<e.g., 20/20 match + 4 edge cases>` | `<Non-zero exit or unknown file type → frontier model>` | `Yes (<evidence>)` / `No` | `<owner / YYYY-MM-DD>` |

## Notes on Status
- **`shadow`:** Running in parallel with the frontier model; only the frontier model's output is used.
- **`active`:** Promoted after passing shadow verification; handles matching inputs directly.
- **`retired`:** Disabled or removed due to drift, low usage, or high maintenance cost.
