---
name: go-fiber
description: Use when a Go service already uses gofiber/fiber, when migrating between Fiber v2 and v3, or when deciding whether a measured throughput requirement justifies leaving net/http.
user-invocable: false
---

# Fiber

Fiber is the escape hatch from `net/http.ServeMux`, not the default. Reach for it when **high performance is a stated, measured requirement** — a profiled hot path, or a service whose entire job is shovelling many small requests.

## The Cost You Are Paying

Fiber is built on fasthttp, not `net/http`. That means:

- `fiber.Ctx` is not `http.ResponseWriter` + `*http.Request`. v3 route methods accept `http.Handler`, `http.HandlerFunc` and `func(http.ResponseWriter, *http.Request)` directly, and the `middleware/adaptor` package converts `func(http.Handler) http.Handler` middleware. Both convert every request between fasthttp and `net/http`, which costs the throughput Fiber was chosen for. Use them for low-traffic routes (an internal admin handler, an existing auth layer during migration), not on the hot path. Fiber ships its own `pprof`, `healthcheck` and `requestid` middleware, so those need no adaptor.
- `httptest.NewRecorder` does not apply. Testing goes through `app.Test(req)` instead.
- OTel instrumentation, oauth middleware and similar libraries need a Fiber-specific port (check `gofiber/contrib`) or the adaptor, with the cost above.
- fasthttp reuses request objects. **A `[]byte` or string from the context is only valid for that request**; retaining one past the handler gives you another request's data. Copy with `utils.CopyString` (`github.com/gofiber/utils/v2`) or `c.Bind()` into a struct when holding on to anything. `fiber.Config{Immutable: true}` makes every context value safe to retain, at an allocation per access.

That last one is a real data-leak class of bug, not a style note. It is the main reason this is not the house default.

Do not run a Fiber app and a `net/http` server side by side in one binary. Mount adapted `net/http` handlers into the Fiber app instead.

## v3, Not v2

New services use v3. Differences that bite when copying v2 examples or snippets off the internet:

| v2 | v3 |
|---|---|
| `func(c *fiber.Ctx) error` | `func(c fiber.Ctx) error` — an **interface**, no pointer |
| `c.BodyParser(&v)` | `c.Bind().JSON(&v)` / `c.Bind().Body(&v)` |
| `app.Listen(addr)` | `app.Listen(addr, ...ListenConfig)` |
| `c.Params("id")` | unchanged |

## Shape

```go
app := fiber.New(fiber.Config{
    ErrorHandler: func(c fiber.Ctx, err error) error {
        // one place that turns an error into a response
        return c.Status(http.StatusInternalServerError).JSON(errResponse{Error: "internal"})
    },
})

app.Use(func(c fiber.Ctx) error {
    // middleware is a handler that calls Next
    return c.Next()
})

app.Get("/v1/repositories/:id", func(c fiber.Ctx) error {
    id := c.Params("id")
    repo, ok := store.Get(id)
    if !ok {
        return c.SendStatus(http.StatusNotFound)
    }
    return c.JSON(repo)
})
```

Set a central `ErrorHandler` in `fiber.Config` and have handlers `return err` rather than writing error responses inline. That is the one Fiber idiom worth adopting wholesale.

## With fx

`Listen` blocks, so it goes in a goroutine — same split as the stdlib server, and the same rule applies: fallible setup synchronously, blocking work in the goroutine.

```go
func NewFiberServer(lc fx.Lifecycle, shutdown fx.Shutdowner, app *fiber.App, cfg *Config, log *slog.Logger) {
    lc.Append(fx.Hook{
        OnStart: func(ctx context.Context) error {
            ln, err := net.Listen("tcp", cfg.ListenAddr)
            if err != nil {
                return err // port clash aborts startup
            }
            log.Info("listening", "addr", ln.Addr().String())

            go func() {
                if err := app.Listener(ln, fiber.ListenConfig{DisableStartupMessage: true}); err != nil {
                    log.Error("server stopped", "error", err)
                    _ = shutdown.Shutdown()
                }
            }()
            return nil
        },
        OnStop: func(ctx context.Context) error {
            return app.ShutdownWithContext(ctx)
        },
    })
}
```

`DisableStartupMessage` matters — the ASCII banner is noise in structured logs. See [go-fx](../go-fx/SKILL.md) for the surrounding wiring and [go-slog](../go-slog/SKILL.md) for logging.

## Testing

`httptest.NewRecorder` is out; build the request with `httptest.NewRequest` and pass it to `app.Test`:

```go
req := httptest.NewRequest(http.MethodGet, "/v1/repositories/1", nil)
resp, err := app.Test(req)
require.NoError(t, err)
assert.Equal(t, http.StatusOK, resp.StatusCode)
```

`app.Test` takes an optional `fiber.TestConfig` for timeouts. Everything else from [go-testing](../go-testing/SKILL.md) applies unchanged.
