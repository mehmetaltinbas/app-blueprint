# File conventions

How small, reusable artifacts — components, hooks, constants, utility functions, types, interfaces, enums — are split into files and where those files live in the UI source tree.

> "Hook" means a reusable unit of stateful logic (hook / composable / store). Filenames use a `<name>.<kind>` convention plus your framework's source extension; the suffix scheme is the portable part.

## Granularity

### Rule

**One artifact per file — and nothing else in the file.** Each file holds exactly one of: one component, one hook, one constant, one utility function, one type alias, one interface, one enum. The file's body contains only that artifact (a component file has no stray constants or helpers; a constant file has only that constant).

Concretely, every file in the list below contains exactly one top-level export:

- component file — one component
- `*.hook` — one hook
- `*.constant` — one constant
- `*.util` — one utility function
- `*.type` — one type alias
- `*.interface` — one interface
- `*.enum` — one enum

Multiple highly-related artifacts of the same kind may be grouped under a sub-folder, with each in its own file. No barrel/index re-export file.

### Why

- A search for the symbol lands on the file that owns it, not on a 200-line aggregate.
- Renaming, deleting, or moving a single artifact doesn't touch unrelated neighbors.
- Skipping barrels keeps import paths explicit and avoids accidental "import everything" churn when one item in the barrel changes.
- It removes the constant judgment call about "should this go in its own file or be tacked on to the existing one" — the answer is always "its own file."

### Counter-examples (do not do this)

```
// BAD: <name>.util holding an interface, a constant, and a function
interface <Name> { ... }
const <DEFAULT_NAME>: <Name> = { ... }
is<Name>Valid(value) -> boolean { ... }
```

Split into three files:

```
types/<name>.interface
constants/<default-name>.constant
utils/is-<name>-valid.util
```

```
// BAD: two components in one file
component <ComponentA>(...) { ... }
component <ComponentB>(...) { ... }
```

Split into two component files: `<ComponentA>` and `<ComponentB>`.

A duplicated helper function across two component files is NOT a reason to merge the components — extract the helper into its own `*.util` (e.g. `<helper-name>.util`) and import it from both.

### How to apply

```
features/<feature>/
  components/
    <ComponentA>                      # one component
    <ComponentB>                      # one component
  hooks/
    use-<name>.hook                   # one hook: use<Name>
  utils/
    is-<name>-valid.util              # one function
    <other-name>.util                 # one function
  constants/
    <default-name>.constant           # one constant: <DEFAULT_NAME>
    <other-name>.constant             # one constant
  enums/
    <enum-a>.enum                      # one enum
    <enum-b>.enum                      # one enum
  types/
    <name>.interface                  # one interface
    <name>.type                       # one type
```

## Placement

### Rule

Each kind of artifact lives in its own dedicated directory inside the feature that owns it. Cross-feature artifacts live under a shared root (`shared/`) mirroring the same layout.

| Kind | Directory | Filename pattern |
| --- | --- | --- |
| Component | `components/` | `PascalCase` |
| Hook | `hooks/` | `use-<name>.hook` |
| Constant | `constants/` | `<name>.constant` |
| Utility function | `utils/` | `<name>.util` |
| Type alias | `types/` | `<name>.type` |
| Interface | `types/` | `<name>.interface` |
| Enum | `enums/` | `<name>.enum` |

### Why

- A predictable layout means a contributor can find any artifact in seconds without searching.
- Splitting by *kind* (components/, utils/, etc.) then *feature* keeps imports unambiguous: `features/<feature>/utils/...` always means a util in that feature.
- Dedicated directories make it trivial to enforce conventions with tooling (e.g. a lint rule banning multiple exports in `*.util`).

## Naming

- **Components**: PascalCase filename matching the export (`<Component>` exports `<Component>`).
- **Everything else**: kebab-case slug + the suffix above (e.g. `<name>.constant`, `use-<name>.hook`).
- The filename slug describes the export's identity, NOT its kind. `<DEFAULT_NAME>` lives in `<default-name>.constant`, not `<default-name>-constant.constant` — the suffix already signals what it is.
- **Casing of identifiers**: constants in SCREAMING_SNAKE_CASE; types/interfaces/enums/components in PascalCase; utils/hooks in camelCase. (Adapt to your language's idiomatic casing; the point is one consistent casing per kind.)

## When to extract vs. when to inline

The rule is *one export per file*, not *every helper must be exported*. Two small rules of thumb:

- If a helper function is used inside a single file and is purely a private implementation detail, it can stay inside that file — but it must NOT be exported. The file still has exactly one export.
- The moment a helper is duplicated across two files, or needs to be referenced from a sibling file, extract it to its own `*.util`.

(For when to pull logic out of a *component* in the first place, see [component-conventions.md](component-conventions.md#extracting-logic-out-of-a-component).)

## Exceptions

- Localization/translation data tables are exempt — they are data tables, not modules.
- A type that is *meaningless* without its sibling (e.g. a discriminator literal-union that only one interface ever uses) is the only acceptable case for two exports in one file. When in doubt, split.
