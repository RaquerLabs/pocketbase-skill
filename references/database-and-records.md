# PocketBase Go Database, Records & Record Proxy Reference

## Database Queries (`dbx`)

`app.DB()` returns a `dbx.Builder` for raw SQL or structured query building.

### Raw Queries & Parameter Binding
Always use named placeholders `{:paramName}` with `dbx.Params` for untrusted input:

```go
// Non-SELECT statement
res, err := app.DB().
	NewQuery("DELETE FROM articles WHERE status = {:status}").
	Bind(dbx.Params{"status": "archived"}).
	Execute()

// Single row into struct
var user struct {
	Id     string                  `db:"id" json:"id"`
	Status bool                    `db:"status" json:"status"`
	Age    int                     `db:"age" json:"age"`
	Roles  types.JSONArray[string] `db:"roles" json:"roles"`
}
err := app.DB().
	NewQuery("SELECT id, status, age, roles FROM users WHERE id = {:id}").
	Bind(dbx.Params{"id": userId}).
	One(&user)

// Multiple rows
var posts []struct {
	Name    string         `db:"name" json:"name"`
	Created types.DateTime `db:"created" json:"created"`
}
err = app.DB().
	NewQuery("SELECT name, created FROM posts WHERE created >= {:from} AND created <= {:to}").
	Bind(dbx.Params{
		"from": "2023-06-25 00:00:00.000Z",
		"to":   "2023-06-28 23:59:59.999Z",
	}).
	All(&posts)
```

### Query Builder Methods
- `Select(...cols)`, `AndSelect(...cols)`, `Distinct(true)`
- `From(...tables)`
- `Join(joinType, table, onExp)`, `InnerJoin(table, onExp)`, `LeftJoin(table, onExp)`, `RightJoin(table, onExp)`
- `Where(exp)`, `AndWhere(exp)`, `OrWhere(exp)`
- `OrderBy(...cols)`, `AndOrderBy(...cols)`
- `GroupBy(...cols)`, `AndGroupBy(...cols)`
- `Having(exp)`, `AndHaving(exp)`, `OrHaving(exp)`
- `Limit(n)`, `Offset(n)`

### `dbx.Expression` Builders
- `dbx.NewExp("total > {:min}", dbx.Params{"min": 10})`
- `dbx.HashExp{"slug": "example", "active": true, "tags": []any{"a", "b"}, "parent": nil}` (handles `=`, `IS TRUE`, `IN`, `IS NULL`)
- `dbx.Not(exp)`, `dbx.And(exps...)`, `dbx.Or(exps...)`
- `dbx.In(col, vals...)`, `dbx.NotIn(col, vals...)`
- `dbx.Like(col, vals...)`, `dbx.NotLike(col, vals...)`, `dbx.OrLike(col, vals...)`, `dbx.OrNotLike(col, vals...)`
  - Surrounds each value with `%` and escapes `%`, `\`, `_` by default; customize via `.Match(left, right)` and `.Escape(pairs...)`.
- `dbx.Exists(exp)`, `dbx.NotExists(exp)`
- `dbx.Between(col, from, to)`, `dbx.NotBetween(col, from, to)`

### Transactions
```go
err := app.RunInTransaction(func(txApp core.App) error {
	record, err := txApp.FindRecordById("articles", "RECORD_ID")
	if err != nil {
		return err
	}
	record.Set("status", "active")
	if err := txApp.Save(record); err != nil {
		return err
	}
	// Raw queries don't fire model event hooks:
	if _, err := txApp.DB().NewQuery("DELETE FROM articles WHERE status = 'pending'").Execute(); err != nil {
		return err
	}
	return nil
})
```
- Persisted only when the callback returns `nil`.
- Nested `RunInTransaction` calls are safe **only** when using `txApp`.
- **Never use outer `app` inside the callback** (causes single-writer deadlock).
- Keep slow I/O (emails, HTTP calls) outside transactions.

---

## Record Operations (`*core.Record`)

### Setting & Getting Field Values
```go
// Set (supports field modifiers: +, -, :autogenerate)
record.Set("title", "example")
record.Set("users+", "6jyr1y02438et52")   // append relation/select/file
record.Set("slug:autogenerate", "post-")
record.Load(map[string]any{"title": "a"}) // calls Set for each key

// Get
record.Get("someField")            // any
record.GetBool("someField")        // bool
record.GetString("someField")      // string
record.GetInt("someField")         // int
record.GetInt64("someField")       // int64
record.GetFloat("someField")       // float64
record.GetDateTime("someField")    // types.DateTime
record.GetStringSlice("someField") // []string
record.GetUnsavedFiles("fileField") // []*filesystem.File (before save)
record.UnmarshalJSONField("jsonField", &target)

// Expanded relations
record.ExpandedOne("author")     // *core.Record or nil
record.ExpandedAll("categories") // []*core.Record

// Public export (json fields exported as types.JSONRaw)
m := record.PublicExport()
```

### Auth Record Accessors
```go
record.IsSuperuser() // record.Collection().Name == "_superusers"

record.Email() / record.SetEmail(email)
record.Verified() / record.SetVerified(false)
record.TokenKey() / record.SetTokenKey(key) / record.RefreshTokenKey()
record.ValidatePassword(pass) // bool
record.SetPassword(pass)
record.SetRandomPassword()    // 30-char cryptographically random password
```

### Copies & Visibility
- `record.Original()` — shallow copy with original DB state, defaults for expand/visibility (for diffing old vs new values).
- `record.Fresh()` — shallow copy with latest state, no expand/custom fields, default visibility.
- `record.Clone()` — full shallow copy including custom fields, expand, and visibility flags.
- `record.Hide("field1", ...)` / `record.Unhide("field1", ...)` — override serialization visibility (commonly used in `OnRecordEnrich`).
- `record.WithCustomData(true)` — **required** for non-schema fields set via `record.Set(...)` to appear in JSON output.

### Fetching Records
Single-record finders return `(nil, sql.ErrNoRows)` when not found; multi-record finders return `([]*core.Record{}, nil)`.

```go
// Single record
record, err := app.FindRecordById("articles", "RECORD_ID")
record, err := app.FindFirstRecordByData("articles", "slug", "test")
record, err := app.FindFirstRecordByFilter(
	"articles",
	"status = 'public' && category = {:category}",
	dbx.Params{"category": "news"},
)

// Multiple records & count
records, err := app.FindRecordsByIds("articles", []string{"ID1", "ID2"})
total, err := app.CountRecords("articles", dbx.HashExp{"status": "pending"})
records, err := app.FindAllRecords("articles",
	dbx.NewExp("LOWER(username) = {:u}", dbx.Params{"u": "john.doe"}),
	dbx.HashExp{"status": "pending"},
)
records, err := app.FindRecordsByFilter(
	"articles",                                    // collection name or id
	"status = 'public' && category = {:category}", // filter
	"-published",                                  // sort
	10,                                            // limit (0 = no limit)
	0,                                             // offset
	dbx.Params{"category": "news"},                // optional params
)

// Auth records
user, err := app.FindAuthRecordByEmail("users", "test@example.com")
user, err := app.FindAuthRecordByToken("JWT_TOKEN", core.TokenTypeAuth)

// Custom dbx RecordQuery
var records []*core.Record
err := app.RecordQuery("articles").
	AndWhere(dbx.HashExp{"status": "active"}).
	OrderBy("published DESC").
	Limit(10).
	All(&records)
```

### Creating, Updating & Deleting Records
```go
// Create
collection, err := app.FindCollectionByNameOrId("articles")
if err != nil {
	return err
}
record := core.NewRecord(collection)
record.Set("title", "Lorem ipsum")
record.Set("slug:autogenerate", "post-")

// Attach files (*filesystem.File or []*filesystem.File)
f1, _ := filesystem.NewFileFromPath("/local/path/file1.txt")
f2, _ := filesystem.NewFileFromBytes([]byte("test content"), "file2.txt")
f3, _ := filesystem.NewFileFromURL(context.Background(), "https://example.com/file3.pdf")
record.Set("documents", []*filesystem.File{f1, f2, f3})

// Validate & save (or app.SaveNoValidate(record) to bypass validation)
if err := app.Save(record); err != nil {
	return err
}

// Update (including file removal/append)
record.Set("documents-", []string{"file1_abc123.txt"}) // delete specific files
record.Set("documents+", []*filesystem.File{f2})      // append new files
if err := app.Save(record); err != nil {
	return err
}

// Delete
if err := app.Delete(record); err != nil {
	return err
}
```

### Intercepting Record Create / Update Requests
```go
app.OnRecordCreateRequest("articles").BindFunc(func(e *core.RecordRequestEvent) error {
	if e.HasSuperuserAuth() {
		return e.Next()
	}
	e.Record.Set("status", "pending")
	return e.Next()
})
```
*(Same pattern with `app.OnRecordUpdateRequest("articles").BindFunc(...)`.)*

### Expanding Relations Programmatically
```go
errs := app.ExpandRecord(record, []string{"author", "categories"}, nil)
if len(errs) > 0 {
	return fmt.Errorf("failed to expand: %v", errs)
}
author := record.ExpandedOne("author")
categories := record.ExpandedAll("categories")
// For slices: app.ExpandRecords(records, expands, optFetchFunc)
```
*(Note: In PocketBase v0.43.1+, `optFetchFunc` takes `(relField *core.RelationField, relIds []string) ([]*core.Record, error)`; check `core/record_query_expand.go` in your version if supplying a custom fetch func.)*

### Evaluating Collection API Rules
```go
info, err := e.RequestInfo()
if err != nil {
	return e.BadRequestError("Failed to retrieve request info", err)
}
canAccess, err := e.App.CanAccessRecord(record, info, record.Collection().ViewRule)
if !canAccess {
	return e.ForbiddenError("", err)
}
```

### Generating & Validating JWT Tokens
```go
token, err := record.NewAuthToken()
token, err := record.NewVerificationToken()
token, err := record.NewPasswordResetToken()
token, err := record.NewEmailChangeToken(newEmail)
token, err := record.NewFileToken() // protected files
token, err := record.NewStaticAuthToken(optCustomDuration) // nonrenewable

// Validate (returns auth record only if valid & unexpired)
record, err := app.FindAuthRecordByToken(token, core.TokenTypeAuth)
```

### Per-Operation Context & Query Timeouts
Default query timeout is ~30s (`--queryTimeout` / `Config.DefaultQueryTimeout`). Override per operation using `app.WithContext(ctx)` (v0.43+):
```go
ctx, cancel := context.WithTimeout(app.Context(), 2*time.Second)
defer cancel()

ctxApp := app.WithContext(ctx)
record, err := ctxApp.FindRecordById("articles", "RECORD_ID")
```
*(For PocketBase < v0.43, check `core/app.go` for `*WithContext` methods like `SaveWithContext`.)*

---

## Record Proxy (Typed Access)

Embed `core.BaseRecordProxy` (implements `core.RecordProxy`) for strongly-typed getters/setters that still trigger all PocketBase validations, hooks, and 3rd-party plugins:

```go
var _ core.RecordProxy = (*Article)(nil)

type Article struct {
	core.BaseRecordProxy
}

func (a *Article) Title() string        { return a.GetString("title") }
func (a *Article) SetTitle(v string)    { a.Set("title", v) }
func (a *Article) Created() types.DateTime { return a.GetDateTime("created") }

// Scan directly from RecordQuery:
article := &Article{}
err := app.RecordQuery("articles").
	AndWhere(dbx.NewExp("LOWER(slug) = {:slug}", dbx.Params{"slug": strings.ToLower(slug)})).
	Limit(1).
	One(article)

article.SetTitle("Updated")
err = app.Save(article) // runs all record hooks & validations

// Wrap an existing *core.Record:
existing, _ := app.FindRecordById("articles", "ID")
proxy := &Article{}
proxy.SetProxyRecord(existing)
```
