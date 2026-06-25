# File conventions

How files are organized in a Next.js App Router backend. Two zones: framework **routing files** under `app/` (names dictated by Next.js), and your **library code** under `src/` (where the one-export-per-file rule applies).

## Routing files (`app/`) keep framework names

### Rule

`app/` files use the names Next.js requires — `route.ts`, `page.tsx`, `layout.tsx`, server actions — and stay thin (see [project-structure.md](project-structure.md)). They are exempt from the suffix scheme below.

## Library code: one export per file

### Rule

Everything under `src/features/<feature>/` (and `src/shared/`) holds **one export per file**:

- `<feature>.service.ts` — the feature's service functions (its data/business logic)
- `<feature>.repository.ts` — the feature's repository
- `*.util.ts` — one utility function
- `*.constant.ts` — one constant
- `*.type.ts` / `*.interface.ts` — one type / interface
- `*.enum.ts` — one enum
- `*.dto.ts` — one DTO

No barrel `index.ts` — **except** the strategy registry array, whose job is to be the one list (see [strategy-pattern.md](strategy-pattern.md)).

### How to apply

```
src/features/<feature>/
  <feature>.service.ts
  <feature>.repository.ts
  utils/<name>.util.ts
  constants/<name>.constant.ts
  enums/<enum>.enum.ts
  types/<name>.interface.ts
  dto/<name>.dto.ts
```

## Imports

### Rule

Use the absolute `@/` path alias, never deep `../../`.

## Naming

- Library files: kebab-case slug + suffix (`<name>.util.ts`); the slug describes the export's identity, not its kind.
- Constants SCREAMING_SNAKE_CASE; types/interfaces/enums PascalCase; functions camelCase.

## Exceptions

- `app/`'s framework files are exempt from the suffix scheme.
- A type meaningless without its sibling may share a file. When in doubt, split.
