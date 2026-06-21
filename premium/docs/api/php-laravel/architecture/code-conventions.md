# Code conventions

Cross-cutting rules for how code is shaped. These apply to every feature.

## Service method return types

### `ResponseBase`

`ResponseBase` is the shared envelope every service result implements — the **one fixed type these docs define**. It lives in the `Shared/` namespace and carries nothing domain-specific:

```php
// App\Shared\ResponseBase
interface ResponseBase
{
    public function isSuccess(): bool;
    public function message(): string;
}
```

- `isSuccess()` — whether the operation succeeded; the controller branches on it without per-method type checks.
- `message()` — a human-readable result; logging and the exception handler read the same accessor everywhere.

### Rule

Every public service method that performs an operation returns either a `ResponseBase` (a small readonly class for the no-data case) or a `readonly` class that **implements `ResponseBase`** and adds the operation's data.

```php
final readonly class Create<Model>Result implements ResponseBase
{
    public function __construct(
        public bool $isSuccess,
        public string $message,
        public <Model>Dto $created<Model>,
    ) {}
    public function isSuccess(): bool { return $this->isSuccess; }
    public function message(): string { return $this->message; }
}
```

### Why

- The controller always finds `isSuccess()`/`message()` on any service result.
- A consistent envelope makes cross-service composition predictable; callers read domain data off a known shape.

## Constructor injection; bind interfaces in a provider

### Rule

Inject dependencies through the **constructor** into `private readonly` properties — never resolve from the container with `app(...)` inside methods, and never use facades for your own services. Type-hint **interfaces** and bind them to implementations in a `ServiceProvider`.

```php
// App\Providers\<App>ServiceProvider::register()
$this->app->bind(PaymentClient::class, StripePaymentClient::class);

// service
public function __construct(private readonly PaymentClient $client) {}
```

### Why

- Constructor injection makes dependencies explicit and resolvable/stub-able; binding interfaces in one provider is the single source for "which implementation is wired."
- Reaching for `app(...)`/facades inside methods hides dependencies and defeats testing.

## Strict types and declarations

### Rule

Use `declare(strict_types=1);`, type every parameter, return, and property, and prefer `readonly` classes for DTOs. Avoid arrays-as-objects for domain data — use typed DTOs.

## Exceptions

- A strategy factory's `resolve(...)` returns a strategy interface, not a `ResponseBase` — it's internal plumbing, not an operation result. See [strategy-pattern.md](strategy-pattern.md).
