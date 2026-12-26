---
name: pocketbase-go
description: >-
  Build, extend, debug, and test Go applications powered by PocketBase as a Go framework.
  Use this skill whenever the user works with PocketBase in Go — including event hooks,
  custom HTTP routes and middlewares, dbx database queries and transactions, Record and
  Collection operations, Record proxies, Go migrations, cron jobs, emails, HTML templates,
  console commands, realtime messaging, filesystem storage, logging, integration tests,
  custom SQLite drivers, or inspecting PocketBase source code for undocumented APIs.
---

# PocketBase (Go Framework) Skill

Use this skill to implement, extend, debug, and test Go applications that embed PocketBase.

## 1. Always Check the Project's Module Path First

Before writing imports or running commands, inspect the project's `go.mod`:

- **Recent PocketBase (current docs & upstream):**
  - Module: `ganigeorgiev.com/pocketbase/pocketbase`
  - Companion packages: `ganigeorgiev.com/pocketbase/dbx` (or `github.com/pocketbase/dbx`), `ganigeorgiev.com/pocketbase/ozzo-validation/v4` (or `github.com/go-ozzo/ozzo-validation/v4`)
- **Older PocketBase projects:**
  - Module: `github.com/pocketbase/pocketbase`

Always match the exact module path already declared in the user's `go.mod`. For new projects, follow the current official path (`ganigeorgiev.com/pocketbase/pocketbase`) unless the user specifies otherwise.

## 2. Minimal App Bootstrap

```go
package main

import (
	"log"
	"os"

	"ganigeorgiev.com/pocketbase/pocketbase"
	"ganigeorgiev.com/pocketbase/pocketbase/apis"
	"ganigeorgiev.com/pocketbase/pocketbase/core"
)

func main() {
	app := pocketbase.New() // or pocketbase.NewWithConfig(pocketbase.Config{...})

	app.OnServe().BindFunc(func(se *core.ServeEvent) error {
		se.Router.GET("/{path...}", apis.Static(os.DirFS("./pb_public"), false))
		return se.Next()
	})

	if err := app.Start(); err != nil {
		log.Fatal(err)
	}
}
```

Common commands:
- Init: `go mod init myapp && go mod tidy`
- Run: `go run . serve`
- Build static binary: `go build && ./myapp serve`
- Reference prebuilt executable: `examples/base/main.go` in the PocketBase source.

## 3. Non-Negotiable Rules & Gotchas

Follow these rules in every PocketBase Go change to avoid deadlocks, data leaks, and subtle bugs:

1. **Always call `e.Next()`** in event hooks and middlewares to continue the execution chain (unless intentionally short-circuiting with an error or custom response).
2. **Use `e.App`, never outer `app`, inside hooks and routes** — hooks may run inside a DB transaction; calling the outer `app` can deadlock SQLite's single writer.
3. **Use `txApp`, never outer `app`, inside `app.RunInTransaction(func(txApp core.App) error)`** — same single-writer deadlock rule. Keep slow network/email work outside transactions.
4. **Never acquire global mutex locks inside model/record hooks** — hooks can fire recursively (e.g., cascade deletes) and deadlock.
5. **Distinguish pre-commit vs post-commit hooks** — `OnRecordCreate`/`Update`/`Delete` (and `*Execute`) run before a wrapping transaction commits. Use `OnRecordAfterCreateSuccess` / `AfterUpdateSuccess` / `AfterDeleteSuccess` (or `*Error`) for actions that must only happen after commit (emails, webhooks, external side effects).
6. **Model hooks have no HTTP request context** — `OnRecord*` / `OnCollection*` / `OnModel*` can fire from CLI commands, cron jobs, or migrations. Use `OnRecord*Request` hooks to access headers, body, query params, or `e.Auth`, and use `OnRecordEnrich` to hide/add fields dynamically across all API & realtime responses.
7. **Expose custom record fields explicitly** — non-schema fields set via `record.Set(...)` are omitted from JSON serialization unless you call `record.WithCustomData(true)`.
8. **Namespace custom `/api/...` routes** — prefer `/api/myapp/...` to avoid colliding with builtin PocketBase routes.
9. **Always `defer Close()`** on both `app.NewFilesystem()` instances and `fsys.GetReader(key)` readers.
10. **Do not clobber internal namespaces** — avoid modifying `__pb*__` cron jobs or `pb*` keys in `app.Store()`, and avoid calling `RemoveAll()`/`Reset()`/`Stop()` on `app.Cron()` or `app.Store()`.
11. **Use parameterized queries everywhere** — bind untrusted input with `{:param}` + `dbx.Params{...}` in both `NewQuery` and `Find*ByFilter`.
12. **Don't access DB before `e.Next()` in `OnBootstrap` or after `e.Next()` in `OnBootstrapClear`**.

## 4. Detailed Topic References

Read only the reference file(s) relevant to the current task:

| Topic | Reference File |
|---|---|
| All event hooks, lifecycle order, event fields, transaction timing | [event-hooks.md](./references/event-hooks.md) |
| Routing, `ServeMux` patterns, `RequestEvent`, middlewares & priorities, `ApiError`, helpers | [routing-and-apis.md](./references/routing-and-apis.md) |
| `dbx` query builder, transactions, Record CRUD, auth/tokens, relations, `RecordProxy`, timeouts | [database-and-records.md](./references/database-and-records.md) |
| Collections CRUD, all Field structs, Go migrations (`migratecmd`), snapshots, history sync | [collections-and-migrations.md](./references/collections-and-migrations.md) |
| Cron jobs, mailer, templates, CLI commands, realtime, filesystem, logging, testing, `Store`, `security`, custom SQLite drivers | [platform-features.md](./references/platform-features.md) |
| **Finding & reading PocketBase Go source code** for undocumented APIs, internals, and version differences | [reading-source-code.md](./references/reading-source-code.md) |

## 5. Handling Undocumented Features

The official docs cover the most common 80% of PocketBase, while the Go packages expose many additional methods, struct options, middlewares, and helpers (e.g., `core.App` MFA/OTP/ExternalAuth/AuthOrigin/Backup methods, exact `core.Field` options, `core.Settings` nested structs, `apis` internal handler patterns, `tools/*` utilities, and `tests.ApiScenario` options).

Whenever you need an API, struct field, constant, or behavior that is not explicitly covered in the references above:

1. **Do NOT guess method names, struct fields, or signatures.**
2. **Locate the exact installed PocketBase source** in the local Go module cache:
   ```bash
   PB_DIR=$(go list -m -f '{{.Dir}}' ganigeorgiev.com/pocketbase/pocketbase 2>/dev/null || go list -m -f '{{.Dir}}' github.com/pocketbase/pocketbase)
   ```
3. **Inspect signatures with `go doc`** or search/read files directly in `$PB_DIR` using the package map and lookup tables in [reading-source-code.md](./references/reading-source-code.md).
4. **Read the sibling `*_test.go` files** in `$PB_DIR` — they serve as authoritative, up-to-date usage examples for every exported type and method.
5. **Check `CHANGELOG.md`** in `$PB_DIR` if a signature differs from older docs or examples (e.g., v0.43 `app.WithContext(ctx)` and `ExpandFetchFunc` changes).

## 6. Verification Checklist

Before concluding any PocketBase Go task:
- Run `go build ./...` (or `go vet ./...`) to confirm all imports, event types, and field names compile against the project's pinned PocketBase version.
- Run `go test ./...` for affected packages (using `tests.NewTestApp` / `tests.ApiScenario` for routes and hooks).
- Verify any new migrations are blank-imported (`_ "<module>/migrations"`) in `main`.
- Double-check that hooks use `e.App` and call `e.Next()`, and transactions use `txApp`.
