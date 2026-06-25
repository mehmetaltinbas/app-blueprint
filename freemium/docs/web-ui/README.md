# Web UI docs

Conventions for the **web** frontend — a **component-based UI** organized as **one module per feature**. The docs are **framework-agnostic** — the rules apply whether components are written in React, Vue, Svelte, or Angular. "Component" means a UI unit; "hook" means a reusable unit of stateful logic (a hook, composable, or store). Styling examples use **Tailwind CSS**.

## Placeholders

Examples use **slots in angle brackets** that you replace with real names from your codebase. The casing of the slot tells you the casing of the replacement.

| Slot | Replace with | Example replacement |
| --- | --- | --- |
| `<feature>` | a feature folder | `billing`, `auth` |
| `<Component>` | a component | `CountrySelect` |
| `<hook>` / `use<Name>` | a hook (composable/store) | `usePaymentMethod` |
| `<model>` / `<Model>` | a data model/entity (field vs type) | `paymentMethod` / `PaymentMethod` |
| `<name>` / `<Name>` / `<NAME>` | a generic identifier (kebab / Pascal / SCREAMING) | `billing-address` / `BillingAddress` / `EMPTY_ADDRESS` |

Fixed, non-slot names are only framework primitives you don't own — framework hooks, Tailwind utility classes, CSS properties.

## Document structure

Convention docs follow a standard skeleton: a title + one-paragraph intro, then one `## <Topic>` section per rule, each with **`### Rule` → `### Why` → `### How to apply` → `### Exceptions`** (omit a part when it doesn't apply). Principle/overview docs are lists by nature and don't use this skeleton.

## Contents

- [design-principles.md](architecture/design-principles.md) — SOLID and architectural principles for component-based UIs.
- [component-conventions.md](architecture/component-conventions.md) — How a component is authored: one return statement, no hardcoded values, when to extract logic.
- [file-conventions.md](architecture/file-conventions.md) — One artifact per file (and nothing else), where each kind lives, and naming.
- [testing.md](testing.md) — minimal, critical-operations-only UI testing (one e2e per critical flow + a few unit tests).
