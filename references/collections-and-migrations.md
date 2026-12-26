# PocketBase Go Collections & Migrations Reference

## Collection Operations

### Fetching Collections
```go
// Single (returns nil, sql.ErrNoRows if not found)
collection, err := app.FindCollectionByNameOrId("example")

// Multiple (returns empty slice, nil if none)
all, err := app.FindAllCollections()
authAndView, err := app.FindAllCollections(core.CollectionTypeAuth, core.CollectionTypeView)

// Custom query
var systemCols []*core.Collection
err := app.CollectionQuery().
	AndWhere(dbx.HashExp{"system": true}).
	OrderBy("created DESC").
	All(&systemCols)
```

### Collection Properties
Common fields on `*core.Collection`:
- `Id`, `Name`, `Type` (`"base"`, `"view"`, `"auth"`), `System` (`bool`)
- `Fields` (`core.FieldsList`), `Indexes` (`types.JSONArray[string]`), `Created`, `Updated`
- CRUD API Rules (`*string` — `nil` = superuser-only, `""` = public, non-empty = filter rule):
  - `ListRule`, `ViewRule`, `CreateRule`, `UpdateRule`, `DeleteRule`
- View options (`core/collection_model_view_options.go`):
  - `ViewQuery` (`string`)
- Auth options (`core/collection_model_auth_options.go`):
  - `AuthRule`, `ManageRule`
  - `AuthAlert` (`core.AuthAlertConfig`), `OAuth2` (`core.OAuth2Config`), `PasswordAuth` (`core.PasswordAuthConfig`), `MFA` (`core.MFAConfig`), `OTP` (`core.OTPConfig`)
  - `AuthToken`, `PasswordResetToken`, `EmailChangeToken`, `VerificationToken`, `FileToken` (`core.TokenConfig`)
  - `VerificationTemplate`, `ResetPasswordTemplate`, `ConfirmEmailChangeTemplate` (`core.EmailTemplate`)

### All Field Types (`core/field_*.go`)
- `&core.BoolField{}`
- `&core.NumberField{}`
- `&core.TextField{}`
- `&core.EmailField{}`
- `&core.URLField{}`
- `&core.EditorField{}`
- `&core.DateField{}`
- `&core.AutodateField{}` (`OnCreate`, `OnUpdate`)
- `&core.SelectField{}` (`Values`, `MaxSelect`)
- `&core.FileField{}` (`MaxSelect`, `MaxSize`, `MimeTypes`, `Thumbs`, `Protected`)
- `&core.RelationField{}` (`CollectionId`, `CascadeDelete`, `MinSelect`, `MaxSelect` — *note: website docs have a typo `Max`, the real field is `MaxSelect`*)
- `&core.JSONField{}` (`MaxSize`)
- `&core.GeoPointField{}`
- `&core.PasswordField{}` (system auth collections or custom hashed fields)

*(For all options on any field struct, read `$PB_DIR/core/field_<type>.go`.)*

### Creating, Updating & Deleting Collections
```go
// Constructors: core.NewBaseCollection, core.NewAuthCollection, core.NewViewCollection
collection := core.NewBaseCollection("example")

collection.ViewRule = types.Pointer("@request.auth.id != ''")
collection.CreateRule = types.Pointer("@request.auth.id != '' && @request.body.user = @request.auth.id")
collection.UpdateRule = types.Pointer(`
	@request.auth.id != '' &&
	user = @request.auth.id &&
	(@request.body.user:isset = false || @request.body.user = @request.auth.id)
`)

collection.Fields.Add(&core.TextField{
	Name:     "title",
	Required: true,
	Max:      100,
})

usersCol, err := app.FindCollectionByNameOrId("users")
if err != nil {
	return err
}
collection.Fields.Add(&core.RelationField{
	Name:          "user",
	Required:      true,
	MaxSelect:     1,
	CascadeDelete: true,
	CollectionId:  usersCol.Id,
})

collection.Fields.Add(
	&core.AutodateField{Name: "created", OnCreate: true},
	&core.AutodateField{Name: "updated", OnCreate: true, OnUpdate: true},
)

// AddIndex(name, unique, columnsExpr, optWhere)
collection.AddIndex("idx_example_user", true, "user", "")

// Validate and persist (or app.SaveNoValidate(collection))
if err := app.Save(collection); err != nil {
	return err
}

// Update existing collection & field in place (GetByName returns pointer):
col, _ := app.FindCollectionByNameOrId("example")
col.DeleteRule = types.Pointer("@request.auth.id != ''")
titleField := col.Fields.GetByName("title").(*core.TextField)
titleField.Min = 10
if err := app.Save(col); err != nil {
	return err
}

// Delete collection:
if err := app.Delete(col); err != nil {
	return err
}
```

---

## Go Migrations (`migratecmd`)

Go migrations are compiled into the final binary and run automatically on `serve`.

### 1. Register `migratecmd` in `main.go`
```go
package main

import (
	"log"

	"ganigeorgiev.com/pocketbase/pocketbase"
	"ganigeorgiev.com/pocketbase/pocketbase/plugins/migratecmd"
	"ganigeorgiev.com/pocketbase/pocketbase/tools/osutils"

	// Blank-import your migrations package once at least one migration file exists:
	_ "yourmodule/migrations"
)

func main() {
	app := pocketbase.New()

	migratecmd.MustRegister(app, app.RootCmd, migratecmd.Config{
		// Auto-generate migration files when editing collections in Dashboard (dev only)
		Automigrate: osutils.IsProbablyGoRun(),
	})

	if err := app.Start(); err != nil {
		log.Fatal(err)
	}
}
```

### 2. CLI Commands
```bash
# Create a blank migration file in ./migrations/
go run . migrate create "your_new_migration"

# Generate a full snapshot migration of all current collections
go run . migrate collections

# Manually apply / revert migrations (restart running `serve` afterward to refresh cache)
go run . migrate up
go run . migrate down 1

# After manually deleting or squashing dev migration files, sync the _migrations table:
go run . migrate history-sync
```

**Snapshot extend vs delete mode:** Generated `migrate collections` files call `app.ImportCollectionsByMarshaledJSON(jsonData, false)` (*extend* mode — preserves extra collections/fields). Change the second argument to `true` to delete collections/fields absent from the snapshot.

### 3. Migration File Structure
Each migration file makes a single `m.Register(upFunc, downFunc)` call. Both callbacks receive a **transactional** `core.App` instance (`downFunc` may be `nil`):

```go
// migrations/1687801090_example.go
package migrations

import (
	"ganigeorgiev.com/pocketbase/pocketbase/core"
	m "ganigeorgiev.com/pocketbase/pocketbase/migrations"
)

func init() {
	m.Register(func(app core.App) error {
		// upgrade queries / collections / settings / records
		return nil
	}, func(app core.App) error {
		// optional downgrade
		return nil
	})
}
```

### Common Migration Patterns

**Raw SQL data backfill:**
```go
_, err := app.DB().NewQuery("UPDATE articles SET status = 'pending' WHERE status = ''").Execute()
return err
```

**Initialize default settings** *(all fields in `core/settings_model.go`)*:
```go
settings := app.Settings()
settings.Meta.AppName = "MyApp"
settings.Meta.AppURL = "https://example.com"
settings.Logs.MaxDays = 7
settings.Logs.LogAuthId = true
settings.Logs.LogIP = false
return app.Save(settings)
```

**Seed initial superuser** *(or run `./myapp superuser create EMAIL PASS`)*:
```go
superusers, err := app.FindCollectionByNameOrId(core.CollectionNameSuperusers)
if err != nil {
	return err
}
record := core.NewRecord(superusers)
record.Set("email", "admin@example.com")
record.Set("password", "1234567890")
return app.Save(record)
```
*(In `downFunc`, look up via `app.FindAuthRecordByEmail(core.CollectionNameSuperusers, ...)` and call `app.Delete(record)` if non-nil.)*
