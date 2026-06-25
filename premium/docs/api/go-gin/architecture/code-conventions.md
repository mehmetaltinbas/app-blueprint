# Code conventions

Cross-cutting rules for how code is shaped inside `internal/`. These apply to every feature.

## Service method return types

### `ResponseBase`

`ResponseBase` is the shared envelope every service response embeds — the **one fixed type these docs define**. It lives in `internal/shared/` and carries nothing domain-specific:

```go
// internal/shared/response_base.go
type ResponseBase struct {
    IsSuccess bool   `json:"isSuccess"`
    Message   string `json:"message"`
}
```

- `IsSuccess` — whether the operation succeeded; the handler branches on it without per-method type assertions.
- `Message` — a human-readable result; logging and the error middleware read the same field everywhere.

### Rule

Every public service method returns either `ResponseBase` or a struct that **embeds** it and adds the operation's data fields, paired with an `error`.

```go
type Create<Model>Response struct {
    shared.ResponseBase
    Created<Model> <Model>Dto `json:"created<Model>"`
}

func (s *<Feature>Service) Create(ctx context.Context, dto Create<Model>Dto) (Create<Model>Response, error) {
    <model>, err := s.<feature>Repo.Create(ctx, /* ... */)
    if err != nil {
        return Create<Model>Response{}, err
    }
    return Create<Model>Response{
        ResponseBase:  shared.ResponseBase{IsSuccess: true, Message: "<Model> created."},
        Created<Model>: to<Model>Dto(*<model>),
    }, nil
}
```

Embedding (not a named field) flattens `isSuccess`/`message` onto the JSON, so every response shares the envelope shape.

## Thin handlers + centralized error middleware

### Rule

A handler parses/validates input, calls one service method, maps the `ResponseBase` to a status + JSON, and returns. Errors are not handled per-handler: return the error to Gin (`c.Error(err)` then `return`) and let a **single error-handling middleware** translate errors to responses.

```go
func (h *<Feature>Handler) Create(c *gin.Context) {
    var dto Create<Model>Dto
    if err := c.ShouldBindJSON(&dto); err != nil {
        c.Error(err)
        return
    }
    result, err := h.<feature>Svc.Create(c.Request.Context(), dto)
    if err != nil {
        c.Error(err)
        return
    }
    status := http.StatusCreated
    if !result.IsSuccess {
        status = http.StatusBadRequest
    }
    c.JSON(status, result)
}
```

## Dependency injection via the composition root

### Rule

Wire dependencies by **constructor injection**, assembled in one **composition root** (`cmd/api/main.go`). Services and repositories declare their dependencies as constructor parameters typed to **interfaces**; nothing constructs its own collaborators or reaches for a package-level singleton inside business logic. A `New<X>Service(repo)` constructor takes the deps and returns the struct.

### Why

- The composition root is the Go stand-in for a DI container: one place to see and swap every binding, and to inject fakes in tests.
- Interface-typed constructor params keep services persistence- and provider-agnostic (DIP).

## Imports

### Rule

Import by full module path rooted at the module name (e.g. `myorg/api/internal/features/<feature>`); rely on the package layout, not relative paths. Go has no relative imports — the package path is always explicit.

```go
import "myorg/api/internal/shared"
```

## Exceptions

- A strategy registry's `Resolve(...)` returns a strategy interface, not a `ResponseBase` — internal plumbing, not an operation result. See [strategy-pattern.md](strategy-pattern.md).
