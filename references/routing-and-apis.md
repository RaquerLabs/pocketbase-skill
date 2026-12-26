# PocketBase Go Routing, Middlewares & API Helpers Reference

PocketBase routing is built on Go's standard `net/http.ServeMux` (Go 1.22+ patterns). Access the router inside `app.OnServe()`.

## Registering Routes & Groups

```go
app.OnServe().BindFunc(func(se *core.ServeEvent) error {
	// Individual routes (uppercase HTTP methods)
	se.Router.GET("/hello/{name}", func(e *core.RequestEvent) error {
		return e.String(http.StatusOK, "Hello "+e.Request.PathValue("name"))
	})
	se.Router.POST("/api/myapp/items", createItem).Bind(apis.RequireAuth())
	// Also: PUT, PATCH, DELETE, Any(pattern, action) (e.g. "/example" or "TRACE /example")

	// Route groups & nested groups
	g := se.Router.Group("/api/myapp")
	g.Bind(apis.RequireAuth())
	g.GET("", listItems)
	g.GET("/example/{id}", getItem)
	g.PATCH("/example/{id}", updateItem).BindFunc(customMiddleware)

	sub := g.Group("/sub")
	sub.GET("/sub1", subAction)

	return se.Next()
})
```

### Pattern Matching Rules (`net/http.ServeMux`)
- Format: `[METHOD ][HOST]/[PATH]` (`GET()`, `POST()`, etc. add the method automatically).
- Single-segment param: `{name}` → read via `e.Request.PathValue("name")`.
- Multi-segment wildcard param: `{path...}` (must be at end).
- Trailing slash `/static/` matches prefix wildcard; `/static/{$}` matches exact trailing slash only.
- **Namespace custom API paths** as `/api/<yourapp>/...` to avoid colliding with builtin PocketBase endpoints.

---

## Working with `*core.RequestEvent`

### Reading Inputs
```go
// Path param
id := e.Request.PathValue("id")

// Auth state (loaded by default auth middleware)
authRecord := e.Auth // *core.Record or nil
isGuest := e.Auth == nil
isSuperuser := e.HasSuperuserAuth()

// Summarized RequestInfo (also available in OnRecordEnrich where RequestEvent isn't)
info, err := e.RequestInfo()
// info.Auth, info.HasSuperuserAuth(), info.Query["search"], info.Headers["some_header"], info.Body["title"]

// Query params
search := e.Request.URL.Query().Get("search")
arr := e.Request.URL.Query()["search"] // []string

// Request headers
token := e.Request.Header.Get("Some-Header")
// Note: info.Headers keys are normalized (lowercase, underscores) per @request.headers.* format.

// Uploaded files
files, err := e.FindUploadedFiles("document") // []*filesystem.File
mf, mh, err := e.Request.FormFile("document") // raw multipart

// Request body (supports json, xml, form tags depending on Content-Type)
// Security: keep non-bindable fields unexported or use a dedicated DTO struct!
data := struct {
	privateField string
	Title        string `json:"title" form:"title"`
	Active       bool   `json:"active" form:"active"`
}{}
if err := e.BindBody(&data); err != nil {
	return e.BadRequestError("Failed to read request data", err)
}

// Client IP
directIP := e.RemoteIP() // socket peer IP (always trustworthy; proxy IP behind reverse proxy)
realIP := e.RealIP()     // honors Settings.TrustedProxy headers; falls back to RemoteIP()

// Per-request local store (share values between middlewares and handler)
e.Set("someKey", 123)
val := e.Get("someKey").(int)
```

### Writing Responses
```go
e.Response.Header().Set("X-Custom", "123")

e.JSON(http.StatusOK, payload) // supports ?fields= filtering automatically
e.String(http.StatusOK, "plain text")
e.HTML(http.StatusOK, "<h1>Hello</h1>")
e.Redirect(http.StatusTemporaryRedirect, "https://example.com")
e.NoContent(http.StatusNoContent)
e.FileFS(os.DirFS("/path"), "example.txt")
e.Stream(http.StatusOK, "application/octet-stream", reader)
e.Blob(http.StatusOK, "application/octet-stream", []byte("..."))
```

---

## Middlewares

Middlewares have signature `func(e *core.RequestEvent) error` and must call `e.Next()` to continue. Attach globally (`se.Router`), on a group (`g`), or on a route (`g.GET(...)`) via `Bind(&hook.Handler[*core.RequestEvent]{Id, Priority, Func})` or `BindFunc(fn)`.

### Execution Order & Removal
- Middlewares across router → group → route are merged and sorted by `Priority` (lower runs first; `0` preserves registration order).
- Remove a named middleware on a group or route with `.Unbind("middlewareId")` (requires a non-empty `Id`).

### Builtin Middlewares (`apis` package)
```go
apis.RequireGuestOnly()
apis.RequireAuth(optCollectionNames...)              // any auth collection if empty
apis.RequireSuperuserAuth()                          // alias for RequireAuth(core.CollectionNameSuperusers)
apis.RequireSuperuserOrOwnerAuth(ownerIdParam)       // defaults to "id" if ""
apis.BodyLimit(limitBytes)                           // overrides 32MB default; 0 = unlimited
apis.Gzip()
apis.SkipSuccessActivityLog()                        // log only failed requests
apis.CORS(apis.CORSConfig{...})                      // replaces default CORS middleware
```

### Default Global Middlewares (in Execution Priority Order)

Use `apis.Default*MiddlewarePriority +/- N` to plug custom middlewares before/after specific defaults (e.g., custom auth loader at `apis.DefaultRateLimitMiddlewarePriority - 1`), or `.Unbind(apis.Default*MiddlewareId)` to disable one on a route:

| Order | Purpose | ID Constant | Priority Constant |
|---|---|---|---|
| 1 | WWW → non-WWW redirect | `apis.DefaultWWWRedirectMiddlewareId` | `apis.DefaultWWWRedirectMiddlewarePriority` |
| 2 | CORS (all origins allowed by default) | `apis.DefaultCorsMiddlewareId` | `apis.DefaultCorsMiddlewarePriority` |
| 3 | Activity logger (`auxiliary.db`) | `apis.DefaultActivityLoggerMiddlewareId` | `apis.DefaultActivityLoggerMiddlewarePriority` |
| 4 | Panic recovery | `apis.DefaultPanicRecoverMiddlewareId` | `apis.DefaultPanicRecoverMiddlewarePriority` |
| 5 | Load auth token into `e.Auth` | `apis.DefaultLoadAuthTokenMiddlewareId` | `apis.DefaultLoadAuthTokenMiddlewarePriority` |
| 6 | Reject unknown/expired `Authorization` (401) | `apis.DefaultRejectUnknownTokenMiddlewareId` | `apis.DefaultRejectUnknownTokenMiddlewarePriority` |
| 7 | Superuser IP whitelist check | `apis.DefaultSuperuserIPsWhitelistMiddlewareId` | `apis.DefaultSuperuserIPsWhitelistMiddlewarePriority` |
| 8 | Security headers (`X-XSS-Protection`, `X-Content-Type-Options`, `X-Frame-Options`) | `apis.DefaultSecurityHeadersMiddlewareId` | `apis.DefaultSecurityHeadersMiddlewarePriority` |
| 9 | Rate limiter | `apis.DefaultRateLimitMiddlewareId` | `apis.DefaultRateLimitMiddlewarePriority` |
| 10 | Body limit (~32MB default for custom routes) | `apis.DefaultBodyLimitMiddlewareId` | `apis.DefaultBodyLimitMiddlewarePriority` |

---

## Error Responses (`ApiError`)

Any error returned by a route/middleware is converted by PocketBase's global error handler into a safe JSON `ApiError` (raw internal errors are only exposed in Dashboard Logs or `--dev` mode).

`data` is serialized in the JSON response **only** when it is a map of `router.SafeErrorItem` / `validation.Error` items:

```go
// Inside RequestEvent handlers (empty message uses HTTP status default):
return e.Error(http.StatusInternalServerError, "something went wrong", map[string]validation.Error{
	"title": validation.NewError("invalid_title", "Invalid or missing title"),
})
return e.BadRequestError(optMessage, optData)      // 400
return e.UnauthorizedError(optMessage, optData)    // 401
return e.ForbiddenError(optMessage, optData)       // 403
return e.NotFoundError(optMessage, optData)        // 404
return e.TooManyRequestsError(optMessage, optData) // 429
return e.InternalServerError(optMessage, optData)  // 500

// Outside RequestEvent (e.g. inside OnRecordCreate model hooks):
return apis.NewApiError(status, message, data)
return apis.NewBadRequestError(optMessage, optData)
return apis.NewUnauthorizedError(optMessage, optData)
return apis.NewForbiddenError(optMessage, optData)
return apis.NewNotFoundError(optMessage, optData)
return apis.NewTooManyRequestsError(optMessage, optData)
return apis.NewInternalServerError(optMessage, optData)
```

---

## Builtin Route Helpers (`apis` package)

- **Static files:** `se.Router.GET("/{path...}", apis.Static(os.DirFS("./pb_public"), indexFallback))` (requires `{path...}` wildcard).
- **Standard auth JSON response (token + record):**
  ```go
  return apis.RecordAuthResponse(e, record, "phone", nil)
  ```
- **Enrich record(s) (applies `?expand`, default expands, email visibility rules, and `OnRecordEnrich`):**
  ```go
  if err := apis.EnrichRecords(e, records, "categories"); err != nil {
      return err
  }
  return e.JSON(http.StatusOK, records)
  // Single record: apis.EnrichRecord(e, record, defaultExpands...)
  ```
- **Standard `net/http` interop:**
  - `apis.WrapStdHandler(httpHandler)` → PocketBase route handler
  - `apis.WrapStdMiddleware(func(http.Handler) http.Handler)` → PocketBase middleware handler

### Calling Custom Routes from Official SDKs
- JS SDK: `await pb.send("/api/myapp/hello", { method: "GET", query: { abc: 123 } })`
- Dart SDK: `await pb.send("/api/myapp/hello", query: {"abc": 123})`
