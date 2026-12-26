# Reading PocketBase Source Code for Undocumented Features

PocketBase's codebase is intentionally small, clean, flat, and heavily tested. When a method, struct field, constant, hook detail, or internal behavior is not in the website docs — or when docs have drifted from your installed version — **read the Go source code directly instead of guessing.**

---

## Step 1: Locate the Exact Installed Source Code

Always inspect the **exact version pinned in the current project's `go.mod`**, not an arbitrary version from memory.

```bash
# Detect the PocketBase module path from go.mod and print its local cache directory:
PB_MOD=$(go list -m all | awk '$1 ~ /pocketbase\/pocketbase$/ {print $1; exit}')
PB_DIR=$(go list -m -f '{{.Dir}}' "$PB_MOD")
echo "Module: $PB_MOD"
echo "Source: $PB_DIR"
```

- If the module isn't downloaded yet: run `go mod download "$PB_MOD"`.
- If you are not inside a Go project yet (e.g., greenfield exploration):
  - Check local Go module cache: `ls -d "$(go env GOMODCACHE)"/*/pocketbase/pocketbase@*`
  - Or shallow-clone upstream to a temporary directory:
    - Current upstream: `git clone --depth 1 https://ganigeorgiev.com/git/pocketbase/pocketbase /tmp/pb-src`
    - Legacy mirror: `git clone --depth 1 https://github.com/pocketbase/pocketbase /tmp/pb-src`

---

## Step 2: Fast Exploration with `go doc` and `rg`/`grep`

Use `go doc` from inside the user's project directory for instant, version-exact signatures and doc comments:

```bash
# Overview of a package
go doc "$PB_MOD/core"
go doc "$PB_MOD/apis"
go doc "$PB_MOD/tools/filesystem"

# Full interface or struct definition + all methods
go doc "$PB_MOD/core.App"
go doc "$PB_MOD/core.Record"
go doc "$PB_MOD/core.FileField"
go doc "$PB_MOD/core.Settings"
go doc "$PB_MOD/tests.ApiScenario"

# Specific method or constant
go doc "$PB_MOD/apis.CORS"
go doc "$PB_MOD/core.BaseApp.ExpandRecord"
```

When you need implementation details (not just signatures), search and read files directly in `$PB_DIR`:

```bash
# Find where a symbol is defined or used
rg -n "type FileField struct" "$PB_DIR/core"
rg -n "OnRecordAuthWithOAuth2Request" "$PB_DIR"
```

---

## Step 3: PocketBase Package & File Architecture Map

Every top-level directory has a clear, single responsibility:

| Directory / File | What Lives There |
|---|---|
| `pocketbase.go` | Root `PocketBase` struct, `Config`, `New()`, `NewWithConfig()`, CLI flags, `Start()`, `Bootstrap()` |
| `examples/base/main.go` | **The exact prebuilt executable entry point** — shows canonical plugin registration (`migratecmd`, `jsvm`, `ghupdate`), static dir serving, and flags |
| `core/` | Heart of PocketBase: `App` interface (`app.go`), `BaseApp` (`base.go`), DB & transactions (`db*.go`), `Record` (`record_*.go`), `Collection` (`collection_*.go`), all 14 field types (`field_*.go`), all events (`events.go`, `event_request*.go`), `Settings` (`settings_*.go`), `Log` (`log_*.go`), `MFA`/`OTP`/`ExternalAuth`/`AuthOrigin` models & queries, backups (`backup*.go`), views (`view.go`), migrations runner (`migrations_*.go`), filter/rule resolver (`record_field_resolver*.go`) |
| `apis/` | All builtin HTTP routes, middlewares, and helpers: `serve.go`, `base.go` (router wiring, `Static`, `WrapStd*`), `middlewares*.go`, `api_error_aliases.go`, `record_crud.go`, `record_helpers.go` (`EnrichRecord`, `RecordAuthResponse`), `record_auth_*.go`, `collection*.go`, `file.go`, `realtime.go`, `batch.go`, `settings.go`, `logs.go`, `backup*.go`, `cron.go`, `health.go` |
| `tools/` | Reusable standalone utilities: `auth/` (all OAuth2 providers), `cron/`, `dbutils/`, `filesystem/`, `hook/`, `inflector/`, `list/`, `logger/`, `mailer/`, `osutils/`, `picker/`, `router/`, `routine/`, `search/`, `security/`, `store/`, `subscriptions/`, `template/`, `tokenizer/`, `types/`, `archive/` |
| `plugins/` | Official optional plugins: `migratecmd/`, `jsvm/`, `ghupdate/`, `update/` |
| `tests/` | Testing harness: `app.go` (`TestApp`, `NewTestApp`), `api.go` (`ApiScenario`), `request.go` (`MockMultipartData`), `mailer.go` (`TestMailer`), `validation_errors.go`, `data/` |
| `mails/` | Builtin record email builders (`record.go`, `base.go`, `templates/`) |
| `forms/` | Complex form/action objects (`record_upsert.go`, `test_email_send.go`, `test_s3_filesystem.go`, `apple_client_secret_create.go`) |
| `cmd/` | Builtin Cobra commands (`serve.go`, `superuser.go`) |
| `migrations/` | System migrations + `AppMigrations` registry (`migrations.Register`) |
| `CHANGELOG*.md` | Authoritative breaking-change history per release |

---

## Step 4: Task-to-File Lookup Table

Use this table to jump straight to the right source file when something isn't documented:

| What You Need to Figure Out | Where to Read in `$PB_DIR` |
|---|---|
| All methods on `core.App` (including undocumented ones like `TruncateCollection`, `Vacuum`, `CreateBackup`, `FindAllExternalAuthsByRecord`, `FindAllMFAsByRecord`, `FindAllOTPsByRecord`, `FindAllAuthOriginsByRecord`, `AuxDB`, `WithContext`) | `core/app.go` |
| `pocketbase.Config` fields and default CLI flags (`--dir`, `--dev`, `--queryTimeout`, `--encryptionEnv`) | `pocketbase.go` and `cmd/serve.go` |
| All struct fields, JSON tags, validation rules, and `+`/`-`/`:modifier` behavior of a field type | `core/field_<type>.go` (e.g., `field_file.go`, `field_relation.go`, `field_select.go`, `field_text.go`, `field_password.go`) |
| All `core.Settings` nested structs (SMTP, S3, Backups, RateLimits, Batch, TrustedProxy, Logs, Meta) | `core/settings_model.go` |
| Exact fields on any hook event struct | `core/events.go`, `core/event_request.go`, `core/event_request_batch.go` |
| How PocketBase fires a specific hook & what happens before vs after `e.Next()` | Search `On<HookName>` in `core/` (model hooks) or `apis/` (request hooks) |
| How a builtin HTTP endpoint works so you can replicate, extend, or wrap it | `apis/record_crud.go`, `apis/record_auth_*.go`, `apis/file.go`, `apis/realtime.go`, `apis/batch.go` |
| Exact middleware IDs, priority numbers, and `CORS` / `RateLimit` / `BodyLimit` config structs | `apis/middlewares*.go` |
| How `e.BindBody`, `e.JSON`, `?fields=` picker, or `RouterGroup` works | `tools/router/event.go`, `tools/router/group.go`, `tools/router/unmarshal_request_data.go` |
| How API filter syntax, `@request.*`, `@collection.*`, and macros are parsed into SQL | `core/record_field_resolver.go` and `tools/search/` |
| Supported OAuth2 providers, config fields, and custom provider setup | `tools/auth/` (each provider has its own `.go` file + `auth.go` registry) |
| Custom `types.*` (`DateTime`, `JSONRaw`, `JSONArray`, `JSONMap`, `GeoPoint`, `Pointer`) | `tools/types/` |
| `filesystem.System` & `filesystem.File` methods (thumbnails, S3, copy, serve) | `tools/filesystem/filesystem.go`, `tools/filesystem/file.go` |
| `mailer.Message` fields (attachments, inline images, custom headers) & SMTP/Sendmail config | `tools/mailer/mailer.go`, `tools/mailer/smtp.go` |
| `tests.TestApp` / `tests.ApiScenario` / `tests.TestMailer` capabilities | `tests/app.go`, `tests/api.go`, `tests/mailer.go` |
| `migratecmd.Config` options (custom dir, template lang, automigrate) | `plugins/migratecmd/migratecmd.go` |
| How `apis.RecordAuthResponse`, `EnrichRecord`, or `RequestInfo` works internally | `apis/record_helpers.go`, `core/event_request.go` |
| What changed between PocketBase versions (breaking changes, renamed methods) | `CHANGELOG.md` (and `CHANGELOG_23_39.md`, etc.) |

---

## Step 5: Read `*_test.go` Files as Executable Examples

Almost every `.go` file in PocketBase has a sibling `*_test.go` file. When docs don't show how to use an API:

1. Open the implementation file (e.g., `apis/file.go` or `core/backup_create.go`).
2. Immediately open its sibling test file (`apis/file_test.go` or `core/backup_create_test.go`).
3. The tests show:
   - Exact setup and arguments required
   - Edge cases, error types, and expected `ApiError` responses
   - Exact hook firing expectations (`ExpectedEvents` in `ApiScenario`)
   - How `TestApp` and `TestMailer` assert side effects (e.g., `app.TestMailer.SentMessages()`)

---

## Step 6: Tracing an Undocumented Feature (Workflow)

Follow this 4-step pattern whenever you hit something undocumented:

### Example A: Finding all options for configuring OAuth2 in a migration
1. Check `core/collection_model_auth_options.go` for `type OAuth2Config struct` and `type OAuth2ProviderConfig struct`.
2. Check `tools/auth/auth.go` (`Providers` map) for exact valid provider `Name` strings (e.g., `"google"`, `"github"`, `"oidc"`).
3. Check `core/collection_validate.go` to see what validation rules apply to `OAuth2Config` on `app.Save(collection)`.

### Example B: Customizing or replicating a builtin endpoint (e.g., custom file download or auth flow)
1. Locate the handler in `apis/` (e.g., `apis/file.go` → `download`, or `apis/record_auth_with_password.go`).
2. Read the handler top-to-bottom to see which middlewares, `RequestInfo`, `CanAccessRecord`, `EnrichRecord`, and `RecordAuthResponse` helpers it invokes.
3. Reuse the exact same exported `apis.*` and `core.*` helpers in your custom route instead of reimplementing security checks by hand.

### Example C: Checking why a hook or rule behaves unexpectedly
1. Search `$PB_DIR` for the hook method name (e.g., `rg "OnRecordCreateExecute" "$PB_DIR/core"`).
2. Read the exact `Trigger(...)` call site — you will immediately see:
   - What happens before vs inside the `Trigger` callback (what `e.Next()` actually executes)
   - Whether `e.App` is a transaction app or regular app
   - What default system handlers are bound to the same hook (and their `Priority`!)
3. Check if your custom handler needs an explicit `Priority` (negative runs before default `0` handlers; positive runs after).

### Example D: Verifying version-specific APIs
If a snippet from online docs or a blog fails to compile:
1. Check `go.mod` for the project's exact PocketBase version.
2. Check `$PB_DIR/CHANGELOG.md` for that symbol name (e.g., `rg "ExpandRecord|SaveWithContext|WithContext" "$PB_DIR/CHANGELOG.md"`).
3. Use `go doc` against the project's pinned version to confirm the current signature.
