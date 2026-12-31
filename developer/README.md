# runner — developer guide

Status: draft. Generated for org-wide developer automation; review before turning this into a PR.

## Purpose

Application lifecycle launch phase in the omcrgnt pipeline: after `sdi.Resolve` delivers the resource lists, `Runner` executes the StandBy phase, starts starters in two waves, and on shutdown closes everything with rollback on failure. The `Gate` readiness flag is used by server middleware to check whether the service is ready to accept requests.

## Core types

| Entity | Role |
| --- | --- |
| `Starter` | `Start(ctx) (cleanup, err)`; ctx-driven lifecycle; must return quickly; cleanup (may be nil) is the single close path |
| `StandBy` | `StandBy() (cleanup, err)`; zero-I/O hook after Resolve, before Start; called once, sequentially in registration order |
| `Closer` | `Close(ctx) error`; for resources ready after Inject/Build (no Start/StandBy) |
| `LastStarter` | `Starter` + `LastStart()` marker; starts in wave 2 after all regular starters succeed |
| `Runner` | `Run(ctx) error` / `Stop(ctx) error`; drives StandBy → wave 1 → wave 2 → gate.Open |
| `Gate` | closed-channel + sync.Once; `Open()` idempotent, `Ready() bool` non-blocking check |
| `use` | blank-import package: `use` registers the default `Runner`; `Gate` registers itself via its own package `init()` |

## Usage

Blank-import at the composition root:

```go
import _ "github.com/omcrgnt/runner/use"
```

Starter: return fast from `Start`, run background work in a goroutine driven by ctx, hand back a cleanup func:

```go
type APIStarter struct{ srv *http.Server }

func (s *APIStarter) Start(ctx context.Context) (func(context.Context) error, error) {
    ln, err := net.Listen("tcp", addr)
    if err != nil {
        return nil, err
    }
    go s.srv.Serve(ln) // server bound before Shutdown, not to ctx
    return func(shutdownCtx context.Context) error {
        return s.srv.Shutdown(shutdownCtx)
    }, nil
}
```

StandBy: zero-I/O preparation after Resolve; nil cleanup is fine when there is nothing to unwind:

```go
func (c *OllamaClient) StandBy() (func(context.Context) error, error) {
    c.sdk = wrap(c.HTTPClient) // pure in-memory wiring
    return nil, nil             // nothing to clean up
}
```

Pure Closer for resources ready after Inject/Build (no Start/StandBy needed):

```go
func (db *SQLConn) Close(ctx context.Context) error {
    return db.conn.Close()
}
```

LastStarter: a readiness server that reads other starters' Start state after wave 1 succeeds:

```go
func (r *Readiness) Start(ctx context.Context) (func(context.Context) error, error) {
    go r.srv.ListenAndServe() // safe: all regular starters are up
    return r.srv.Shutdown, nil
}
func (r *Readiness) LastStart() {} // marker: wave 2
```

## Rules

1. Return from `Start` quickly; put long-running work in a goroutine driven by `ctx`.
2. Implement `Closer` only for resources with neither `Start` nor `StandBy`; everything else tears down via the cleanup returned from `Start`/`StandBy`.
3. Keep `StandBy` zero-I/O; it runs sequentially in registration order, once.
4. Read other resources' Inject state from `StandBy` (all Injects have completed); read other resources' Start state only from `LastStarter`; read your own state from `Inject` never; request handlers may read anything after the pipeline.
5. Include a `gateOpener` in every registry — required since v0.23. Real deployments get it from `Gate`'s `init()`; hand-built registries (tests) must add their own `gateOpener`.
6. Make `Closer.Close` idempotent: closers are invoked on every `Stop`; there is no once-guard — make `Close` idempotent.

## Integration

- `app.App.Serve` runs `runner.Runner.Run` in a goroutine, waits for `<-ctx.Done()` (SIGTERM) or the Run return, then calls `Stop` with the grace period from `ShutdownTimeout` (default 5 s).
- `sdi.Inject` populates `Runner`'s `Deps()` — three slice stubs (`[]Starter`, `[]StandBy`, `[]Closer`) and the `gateOpener` stub; `sdi.Resolve` calls `Inject` in registration order.
- Direct dependencies: `omcrgnt/res` (`res/unique` in gate.go/use) and `golang.org/x/sync` (errgroup).