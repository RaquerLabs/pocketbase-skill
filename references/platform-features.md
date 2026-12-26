# PocketBase Go Platform Features Reference

Covers cron jobs, email, HTML templates, console commands, realtime messaging, filesystem, logging, testing, `Store`, `security`, and custom SQLite drivers.

---

## Jobs Scheduling (`app.Cron()`)

Starts automatically on `serve`. Each job runs in its own goroutine. Supports numeric lists, steps, ranges, and macros (`@daily`, `@hourly`, etc.).

```go
// Add returns error on invalid expression; MustAdd panics on invalid expression
app.Cron().MustAdd("hello", "*/2 * * * *", func() {
	log.Println("Hello!")
})
app.Cron().Remove("hello")
```

- All app cron jobs are visible and manually triggerable in *Dashboard > Settings > Crons*.
- **Warning:** System jobs use `__pb*__` IDs (e.g., logs cleanup, auto-backups, DB optimize). Never overwrite them or call `RemoveAll()`/`Stop()` on `app.Cron()`. For full control, create an independent `cron.New()`.

---

## Sending Emails (`app.NewMailClient()`)

Uses `sendmail` or SMTP based on *Dashboard > Settings > Mail settings*.

```go
message := &mailer.Message{
	From: mail.Address{
		Address: e.App.Settings().Meta.SenderAddress,
		Name:    e.App.Settings().Meta.SenderName,
	},
	To:      []mail.Address{{Address: e.Record.Email()}},
	Subject: "Welcome",
	HTML:    "<p>Hello!</p>",
	// Also supports Bcc, Cc, Text, Headers, Attachments, InlineAttachments
}
if err := e.App.NewMailClient().Send(message); err != nil {
	return err
}
```

To customize system emails (password reset, verification, OTP, email change, auth alert), edit the collection's email templates in the Dashboard or bind the corresponding `OnMailerRecord*Send` hook (see [event-hooks.md](./event-hooks.md)).

---

## Rendering HTML Templates (`tools/template`)

Thin, goroutine-safe caching wrapper around Go's `html/template` (contextual auto-escaping enabled; use `{{.content|raw}}` for trusted HTML):

```go
app.OnServe().BindFunc(func(se *core.ServeEvent) error {
	registry := template.NewRegistry() // safe across goroutines

	se.Router.GET("/hello/{name}", func(e *core.RequestEvent) error {
		html, err := registry.LoadFiles(
			"views/layout.html", // defines {{block "title" .}}...{{end}} and {{block "body" .}}...{{end}}
			"views/hello.html",  // defines {{define "title"}}...{{end}} and {{define "body"}}...{{end}}
		).Render(map[string]any{
			"name": e.Request.PathValue("name"),
		})
		if err != nil {
			return e.NotFoundError("", err)
		}
		return e.HTML(http.StatusOK, html)
	})

	return se.Next()
})
```
*(Also supports `LoadFS(fsys, filenames...)` and `LoadString(text)` — check `$PB_DIR/tools/template/registry.go`.)*

---

## Console Commands (`app.RootCmd`)

Register custom Cobra commands:

```go
app.RootCmd.AddCommand(&cobra.Command{
	Use: "hello",
	Run: func(cmd *cobra.Command, args []string) {
		log.Println("Hello world!")
	},
})
```
Run with `go run . hello` or `./myapp hello`.

**Important:** Console commands run in a **separate OS process** from `serve` — hooks and realtime events are not shared across processes.

---

## Realtime Messaging (`app.SubscriptionsBroker()`)

PocketBase automatically publishes Record CRUD realtime events. Publish custom topics via `app.SubscriptionsBroker()`:

```go
func notify(app core.App, subscription string, data any) error {
	rawData, err := json.Marshal(data)
	if err != nil {
		return err
	}

	message := subscriptions.Message{
		Name: subscription,
		Data: rawData,
	}

	group := new(errgroup.Group)
	for _, chunk := range app.SubscriptionsBroker().ChunkedClients(300) {
		group.Go(func() error {
			for _, client := range chunk {
				if !client.HasSubscription(subscription) {
					continue
				}
				// Access client's auth record (if any):
				// authRecord, _ := client.Get(apis.RealtimeClientAuthKey).(*core.Record)
				client.Send(message)
			}
			return nil
		})
	}
	return group.Wait()
}
```
- A single user may have **multiple** active clients (tabs/devices).
- Client SDK subscription: `await pb.realtime.subscribe('example', (e) => console.log(e))`.

---

## Filesystem (`app.NewFilesystem()`)

Transparent abstraction over local storage and S3 (*Dashboard > Settings > Files storage*).

**Always `defer Close()` on both `fsys` and file readers.**

```go
// Reading a record file (key format: collectionId/recordId/filename)
avatarKey := record.BaseFilesPath() + "/" + record.GetString("avatar")

fsys, err := app.NewFilesystem()
if err != nil {
	return err
}
defer fsys.Close()

r, err := fsys.GetReader(avatarKey)
if err != nil {
	return err
}
defer r.Close()

var buf bytes.Buffer
if _, err := io.Copy(&buf, r); err != nil {
	return err
}
```

Direct low-level methods: `fsys.List(prefix)`, `fsys.Upload([]byte, key)`, `fsys.UploadFile(*filesystem.File, key)`, `fsys.UploadMultipart(*multipart.FileHeader, key)`, `fsys.Delete(key)`.

**For record files, prefer modifying the record model** instead of calling `Upload`/`Delete` directly (handles DB references, cleanup, size & MIME validation automatically):
- Replace/set: `record.Set("fileField", f)` or `[]*filesystem.File{...}`
- Append: `record.Set("fileField+", f)`
- Delete single/multiple: `record.Set("fileField-", "old_abc.txt")`
- Clear all: `record.Set("fileField", nil)`
- File factories: `filesystem.NewFileFromPath`, `NewFileFromBytes([]byte("..."), name)`, `NewFileFromURL(ctx, url)`, `NewFileFromMultipart(mh)`.

---

## Logging (`app.Logger()`)

Returns a standard `*slog.Logger` that persists logs into `auxiliary.db` (`_logs` table) for *Dashboard > Logs*.

- Standard methods: `Debug`, `Info`, `Warn`, `Error`, `With(attrs...)`, `WithGroup(name)`.
- **Batching/debounce:** Logs flush 3s after last write, when batch hits 200 entries, or on shutdown.
- **Query logs programmatically:**
  ```go
  var logs []*core.Log
  err := app.LogQuery().
      AndWhere(dbx.In("level", -4, 0)).
      AndWhere(dbx.NewExp("json_extract(data, '$.type') = 'request'")).
      OrderBy("created DESC").
      Limit(100).
      All(&logs)
  ```
- **Intercept/forward logs before save:**
  ```go
  app.OnModelCreate(core.LogsTableName).BindFunc(func(e *core.ModelEvent) error {
      l := e.Model.(*core.Log)
      // inspect/forward l.Id, l.Created, l.Level, l.Message, l.Data
      return e.Next()
  })
  ```

---

## Testing (`tests` package)

Extract hook registration into a helper (`func bindAppHooks(app core.App)`) so both `main()` and tests share identical setup.

Prepare fixture data (optional): `./myapp serve --dir="./test_pb_data" --automigrate=0`, seed via Dashboard, stop, and optionally commit `test_pb_data`.

```go
func TestHelloEndpoint(t *testing.T) {
	setupTestApp := func(t testing.TB) *tests.TestApp {
		testApp, err := tests.NewTestApp("./test_pb_data") // clones into temp dir
		if err != nil {
			t.Fatal(err)
		}
		bindAppHooks(testApp)
		return testApp // scenario.Test(t) calls Cleanup() automatically
	}

	// Generate auth token helper (remember defer app.Cleanup() when using NewTestApp directly)
	tokenApp, err := tests.NewTestApp("./test_pb_data")
	if err != nil {
		t.Fatal(err)
	}
	defer tokenApp.Cleanup()
	su, _ := tokenApp.FindAuthRecordByEmail(core.CollectionNameSuperusers, "test@example.com")
	suToken, _ := su.NewAuthToken()

	scenarios := []tests.ApiScenario{
		{
			Name:            "guest unauthorized",
			Method:          http.MethodGet,
			URL:             "/my/hello",
			ExpectedStatus:  401,
			ExpectedContent: []string{`"data":{}`},
			TestAppFactory:  setupTestApp,
		},
		{
			Name:            "superuser succeeds",
			Method:          http.MethodGet,
			URL:             "/my/hello",
			Headers:         map[string]string{"Authorization": suToken},
			ExpectedStatus:  200,
			ExpectedContent: []string{"Hello world!"},
			TestAppFactory:  setupTestApp,
		},
	}

	for _, s := range scenarios {
		s.Test(t)
	}
}
```
Also see `tests.MockMultipartData` and `ApiScenario` fields (`Body`, `Delay`, `Timeout`, `NotExpectedContent`, `ExpectedEvents`, `BeforeTestFunc`, `AfterTestFunc`, `DisableTestAppCleanup`).

---

## Miscellaneous (`app.Store()` & `tools/security`)

### In-Memory Concurrent Store (`app.Store()`)
```go
app.Store().Set("example", 123)
v1 := app.Store().Get("example").(int)
v2 := app.Store().GetOrSet("singleton", func() any { return initResource() }).(MyType)
```
**Warning:** Internal cache uses `pb*` keys (e.g., `pbAppCachedCollections`). Don't mutate `pb*` keys or call `RemoveAll()`/`Reset()`. For an isolated store, use `store.New[K, T](nil)`.

### Security Helpers (`tools/security`)
```go
secret := security.RandomString(10)
code := security.RandomStringWithAlphabet(5, "1234567890")
isEqual := security.Equal(hash1, hash2) // constant-time comparison

// AES encrypt/decrypt (key must be 32 chars)
const key = "SY1nxGkg4AUmS5FLD5fjXV734Dz1ta0x"
encrypted, err := security.Encrypt([]byte("test"), key)
decrypted, err := security.Decrypt(encrypted, key) // returns ([]byte, error)
```

---

## Custom SQLite Drivers

Default PocketBase uses pure-Go `modernc.org/sqlite` (no CGO). Override via `pocketbase.Config.DBConnect` when you need ICU, FTS5, or custom SQLite builds:

- **`DBConnect` is called twice:** once for `pb_data/data.db` and once for `pb_data/auxiliary.db`.
- Fallback to builtin driver with `core.DefaultDBConnect(dbPath)`.
- Exclude builtin pure-Go driver to shrink binary (~4MB): `go build -tags no_default_driver`.

**`github.com/mattn/go-sqlite3` (requires `CGO_ENABLED=1`):** register a custom `sql.Register("pb_sqlite3", &sqlite3.SQLiteDriver{ConnectHook: ...})` executing the recommended PRAGMAs (`busy_timeout=10000`, `journal_mode=WAL`, `journal_size_limit=200000000`, `synchronous=NORMAL`, `foreign_keys=ON`, `temp_store=MEMORY`, `cache_size=-32000`), set `dbx.BuilderFuncMap["pb_sqlite3"] = dbx.BuilderFuncMap["sqlite3"]`, and open via `dbx.Open("pb_sqlite3", dbPath)` in `DBConnect`.

**`github.com/ncruces/go-sqlite3`:** blank-import `_ "github.com/ncruces/go-sqlite3/driver"` and pass PRAGMAs in the DSN query string: `dbx.Open("sqlite3", "file:"+dbPath+"?_pragma=busy_timeout(10000)&_pragma=journal_mode(WAL)&...")`.
