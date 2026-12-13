# 0022: How pages and API routes are written: the view files decide the route

**Status:** accepted
**Date:** 2026-12-13
**Related:** decisions [0003](0003-codegen-over-reflection.md), [0007](0007-primary-audience.md) and [0010](0010-page-data-model.md); the [first fresh-eyes review](../reviews/0001-fresh-eyes-review.md) (findings 3.3, 3.4, 4.4 and part of 3.10)

## Context
Nothing said how a page declares its loaders, layout, middleware, route rule, head and parameter list, or how an API route is written.

How Nuxt does it:
- **Pages:** one view file per route, such as `pages/countries/[code].vue`. `definePageMeta({ layout, middleware })` sets the page's options, `useFetch` loads data inside the component, `useHead` sets the head, and route rules usually live in `nuxt.config` (`routeRules`).
- **API routes:** one file per route, such as `server/api/countries/[code].get.ts`, exporting `defineEventHandler(...)`. The return value becomes JSON, and `$fetch` in the browser is typed from it.

Go sets two limits. Both were tested with Go 1.24:
- **Go rejects `[` in the names of Go files and of folders that hold Go code.** `[code].go` fails with "invalid input file name", a `[code]` folder with Go code can't be imported, and `go:embed` rejects `[code].html`. Names starting with `@`, `+` or `-` are rejected, and names starting with `_` are silently ignored.
- **All Go files in a folder share one package**, so two pages in one folder can't both declare a value with the same name.

Other files are fine: `[code].vue` next to Go code, and a `[region]/` folder holding only views, both build and pass `go vet`.

A first version of this decision encoded dynamic segments in Go file names (`code_.go`, `slug___.go`) and derived each value's name from its file name (`CodeParamPage`, `GetCodeParam`). It was replaced before merging: too many rules, and neither Nuxt nor Go developers would find it intuitive.

## Decision

### The rule
**Brackets go where Go allows them: in view file names and in strings. Never in the names of Go files or of folders that hold Go code.**

### The view files decide the route
- **`app/pages/` is laid out exactly like Nuxt's**, with the same file names, brackets and folders: `index.vue`, `countries/[code].vue`, `about/[...slug].vue`, `regions/[region]/index.vue`.
- The Go templates adapter uses the same names with its own extension (`countries/[code].html`). Because `go:embed` rejects brackets, the code generator packs the templates into the generated code. In phase 1, before the code generator exists, they're read from disk at runtime (decision 0034).
- **A page without data needs no Go code at all**, like a static page in Nuxt.
- **The view file's extension must match the adapter the route uses:** `.vue` for the Vue adapter, `.html` for the Go templates adapter. Each adapter declares its extension.
- **Two view files for the same route** (for example `[code].vue` and `[code].html`) are a build error, unless the route's rule overrides the adapter (decision 0011); then the view matching that adapter is used.

### Views written in Go code
- Some adapters may write views as Go code instead of template files, for example the LiveView-style adapter, or a future adapter for templ or gomponents. Then there's no view file to carry the route. (templ doesn't help: `[code].templ` generates `[code]_templ.go`, which Go rejects.)
- **Such a page states its path in its declaration instead**, relative to its folder, in Nuxt syntax: `Path: "[code]"`. This is the same as API handlers, and keeps the rule: brackets only appear in view file names and strings.
- A declaration has either `View` or `Path`, never both. The code generator checks that no two pages end up with the same route.

### Go files hold the data and point to their view
- A page's **page declaration** is a typed value in an **ordinary Go file with any name**, for example `countries/countries.go`. The value can have **any name** too (`var Country = ...`); Go already makes sure names are unique in a package.
- The declaration lives in the **nearest folder, starting with the view's own, whose path contains no brackets.** For `regions/[region]/index.vue`, that's `regions/`; for `regions/[region]/stats/index.vue`, it's `regions/` too. A page needs a declaration as soon as it has anything besides its view (loaders, actions, route middleware, a non-default layout, a route rule, head or a parameter list).
- The declaration **points to its view**, relative to its folder: `View: "[code]"` or `View: "[region]/index"`.
- **The code generator checks both directions.** A declaration that points to a missing view, two declarations for one view, or a declaration in the wrong folder is a clear build error.
- One Go file can hold the declarations for several pages in the same folder.

### Planned: Go code inside the view file (optional, phase 4)
- Later, a page will be able to hold its Go code **inside its view file**, as a single-file component: a custom `<server lang="go">` block in `[code].vue` (Vue's SFCs officially support custom blocks), or at the top of `[code].html`.
- The code generator pulls the block out into a generated Go file, so the brackets problem disappears and no `View: "[code]"` link is needed.
- It's **optional**: separate Go files stay the base and keep working.
- It waits for **phase 4**, because it needs a language server for editor support (autocomplete and errors in the Go block), as templ has. Without one, `go build`, `go vet` and editors don't see the code until it's generated.
- Precedents: Astro (server code at the top of each `.astro` file), and Remix and Next.js (loaders in the same file as the view). Nuxt has no server code in SFCs; SvelteKit uses a separate `+page.server.ts`, like our base.

### What a page declaration holds
The code generator reads the declaration statically, without running it, so it must be a plain value ([decision 0031](0031-code-generator-reads-go.md)).

- **View:** the view file it belongs to, or **Path** for views written in Go code.
- **Layout:** `default` unless set, or none.
- **Middleware:** an ordered list of named route middleware.
- **Loaders:** an ordered list, each with a name, a function and the flags **required** or **deferred**. **The order of this list is the "declared order"** used when ranking stops (decision 0021). Loader functions are ordinary Go functions.
- **Actions:** named form actions (decision 0024).
- **Route rule:** how the page renders and is cached, and optionally its adapter. A page that only needs a route rule (or head) gets a declaration with just that.
- **Head:** either fixed values, or a function of the loaders' results that runs after the loaders. That's how a country page gets its title from its data.
- **Parameter list:** the parameters to generate at build time when no link reaches them (decision 0015).

Layouts work the same way: `app/layouts/default.vue`, with an optional declaration in a Go file in `app/layouts/` pointing to it (`View: "default"`).

### API routes follow the same rule
- API routes are **ordinary Go files with any name** in `server/api/`. **The folder gives the start of the path, and each handler states the method and the rest of the path** in Nuxt syntax: in `server/api/countries/`, `Get("", ...)` is `/api/countries` and `Get("[code]", ...)` is `/api/countries/[code]`.
- A handler is a **typed Go function**: it receives the request context and a typed input struct (filled from the path parameters, query string and JSON body), and returns a typed output struct or an error. The output is sent as JSON; an error carries its status code.
- **The code generator makes TypeScript types** for the input and output, and a **typed fetch helper** for the browser, like Nuxt's typed `$fetch`.
- A plain `http.Handler` is allowed too, for files, streaming or anything unusual. It gets no generated types.
- Two handlers for the same method and path are a build error.
- API routes run **after server middleware**. Route middleware is for pages only.

## Why
- **Everything a Nuxt developer sees looks like Nuxt:** the pages tree is identical (decision 0007, principle 1).
- **Everything a Go developer sees is ordinary Go:** free file names, free value names, no naming rules, and `go build`, `go vet` and editors work as usual (principle 7).
- **Only two rules:** routes come from view files, and Go files hold the data and point to their view.
- **Pages without data need no Go**, which keeps simple sites simple (principle 9).
- **One typed declaration** puts everything about a page in one place, checked by the compiler and the code generator (principles 2 and 4), and gives "declared order" a precise meaning.

## Consequences
- **A page's Go code is linked to its view by name** (`View: "[code]"`), not by sitting in a file with the same name. The code generator's checks make a wrong link a build error, never a silent mistake.
- Pages inside a bracket folder keep their Go code one level up, which a reader has to know. The "Coming from Nuxt" guide covers it.
- Route rules live in page declarations, so there's no single overview of all routes' caching. The code generator should be able to print one.
- In phase 1, pages are registered by hand (decision 0020), but they're still written as page declarations, so nothing changes when the code generator arrives.
- Decision 0007's Nuxt 4 layout holds fully for views; only Go files follow Go's naming rules.
- Adapters with views written in Go code get routes from `Path`, which is less visible in the folder tree.
- **This structure is untested in practice.** Phase 1 should start by trying it on the reference app's pages, and revisit this decision if it doesn't feel right.

## Alternatives considered
- **Go-safe spelling in Go file names** (`code_.go`, `slug___.go`, or `code.param.go`) **with names derived from the file name** (`CodeParamPage`): the first version of this decision. Too many rules, and unlike any framework.
- **One folder per route** (like Next.js's app router and SvelteKit), with `page.go` and `get.go`: no naming rules, but further from Nuxt and many more folders.
- **Keeping `[code].go` and having the code generator rename the files before compiling:** identical to Nuxt, but `go build`, `go vet` and editors fail on the original files.
- **Go code inside the view file as the main way** (like Astro): everything in one file, but Go tools don't see page code directly, which breaks "Go idioms always win". Planned instead as an optional style in phase 4.
- **The full route pattern written in each declaration,** with no file-based routing: works, but the folder no longer shows the route.
- **Name conventions** (functions named `LoadCountry` become loaders) **or a central routes file** (like Laravel): less to write, or more explicit, but either more to know or no file-based routing.
- **Plain `http.Handler` only for API routes:** familiar, but no types to generate TypeScript from.
