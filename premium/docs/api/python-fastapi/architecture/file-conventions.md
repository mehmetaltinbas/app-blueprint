# File conventions

How modules and small artifacts are organized in a FastAPI codebase. Each feature is a package; each kind of artifact has its own module.

## One artifact per module

### Rule

Each module file holds **one primary public artifact** — one service, one router, one repository, one Pydantic schema, one enum, one strategy. Don't pile unrelated classes into a single `models.py`/`utils.py` grab-bag.

```
app/<feature>/
  router.py
  service.py
  repository.py
  models.py                 # the ORM model(s) for the feature
  schemas/<name>.py         # one Pydantic schema (request/response)
  enums.py
  strategies/<name>.py      # one strategy
  utils/<name>.py           # one utility function
```

### Why

- A symbol search lands on the module that owns it, not a 300-line file; diffs stay small.

## Keep `__init__.py` minimal — the "no-barrel" rule

### Rule

`__init__.py` files stay (near-)empty. Do **not** turn them into re-export barrels (`from .x import *`) that import the whole package on first touch — they create import cycles and hidden costs, the same churn a TS `index.ts` barrel causes.

## Imports

### Rule

Use **absolute imports from the application root package** (`from app.<feature>... import ...`), never relative `..` hops.

## Naming

- **Modules/packages**: `snake_case` (`payment_method.py`).
- **Classes** (services, schemas, enums, models): `PascalCase`.
- **Functions/variables**: `snake_case`. **Constants**: `SCREAMING_SNAKE_CASE`.
- The filename describes the artifact's identity, not its kind (`retry_policy.py`, not `retry_policy_constant.py`).

## Exceptions

- A tiny enum and the schema that's meaningless without it may share a module. When in doubt, split.
- Framework entrypoints (`main.py`) are infrastructure, not feature artifacts.
