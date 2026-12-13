# 0022: How pages and API routes are written

**Status:** accepted
**Date:** 2026-12-13
**Related:** decisions 0003, 0007 and 0010; the fresh-eyes review (findings 3.3, 3.4, 4.4 and part of 3.10)

## Context
Nothing said how a page declares its loaders, layout, middleware, route rule, head and parameter list, or how an API route is written.

How Nuxt does it:
- **Pages:** one file per route, such as `pages/countries/[code].vue`. `definePageMeta({ layout, middleware })` sets the page's options, `useFetch` loads data inside the component, `useHead` sets the head, and route rules usually live in `nuxt.config` (`routeRules`).
- **API routes:** one file per route, such as `server/api/countries.get.ts`, exporting `defineEventHandler(...)`. The HTTP method is a file name suffix, the return value becomes JSON, and `$fetch` in the browser is typed from it.

Two Go limits shape the answer. Both were tested with Go 1.24:
- **Go rejects `[` in file and folder names.** `[code].go` fails with "invalid input file name", a `[code]` folder can't be imported, and an embedded `[code].html` fails too. Names starting with `@`, `+` or `-` are rejected, and names starting with `_` are silently ignored.
- **All Go files in a folder share one package**, so two pages in one folder can't both declare a value with the same name.

## Decision

### One file per route, as in Nuxt
- Each page is **one Go file** in `app/pages/`, with its view file next to it under the same base name (for example `detail.go` and `detail.vue`, or `detail.html` for the Go templates adapter).
- Each API route is **one Go file** in `server/api/`, with the HTTP method as a file name suffix: `countries.get.go`, `countries.post.go`. A file without a method suffix handles every method.
- `index` is the folder's root, as in Nuxt.

### Dynamic segments use a Go-safe spelling
| Nuxt | Ours | Route |
|---|---|---|
| `[code].vue` | `code_.go` (one trailing underscore) | `/countries/[code]` |
| `[...slug].vue` | `slug___.go` (three trailing underscores) | `/about/[...slug]` |
| `[region]/` folder | `region_/` folder | `/regions/[region]/...` |

- The same spelling is used for view files (`code_.vue`) and folders.
- In docs, URLs and route patterns are still written with Nuxt's brackets (`/countries/[code]`). Only file and folder names use the Go-safe spelling.
- The code generator rejects names it can't map, and two files that map to the same route, with a clear error.

### Names are derived from the file name
- A page file declares **one page value** whose name comes from its file name plus `Page`: `detail.go` declares `DetailPage`, and `index.go` declares `IndexPage`. A dynamic segment adds `Param` (`code_.go` declares `CodeParamPage`), and a catch-all adds `Rest` (`slug___.go` declares `SlugRestPage`).
- An API route file declares **one handler** whose name comes from its method and file name: `countries.get.go` declares `GetCountries`, and `code_.get.go` declares `GetCodeParam`. A file without a method suffix declares `HandleCountries`.
- The code generator checks each name and fails clearly if it's missing or wrong.
- Folder names become package names without the underscores (the `region_/` folder is package `region`).

### A page is one typed declaration
The page value is a typed declaration that holds everything about the page, checked by the compiler and read by the code generator:
- **Component:** the view's name. It defaults to the file's path.
- **Layout:** `default` unless set, or none.
- **Middleware:** an ordered list of named route middleware.
- **Loaders:** an ordered list, each with a name, a function and the flags **required** or **deferred**. **The order of this list is the "declared order"** used when ranking stops (decision 0021). Loader functions are ordinary functions in the same package.
- **Actions:** named form actions (decision 0024).
- **Route rule:** how the page renders and is cached, and optionally its adapter. It lives in the page, not in a central file.
- **Head:** either fixed values, or a function of the loaders' results that runs after the loaders. That's how a country page gets its title from its data.
- **Parameter list:** the parameters to generate at build time when no link reaches them (decision 0015).

Layouts are declared the same way in `app/layouts/` (`default.go` declares `DefaultLayout`), with their own loaders.

### API routes are typed handlers
- The handler is a **typed Go function**: it receives the request context and a typed input struct (filled from the path parameters, query string and JSON body), and returns a typed output struct or an error. The output is sent as JSON; an error carries its status code.
- **The code generator makes TypeScript types** for the input and output, and a **typed fetch helper** for the browser, like Nuxt's typed `$fetch`.
- A plain `http.Handler` is allowed too, for files, streaming or anything unusual. It gets no generated types.
- API routes run **after server middleware**. Route middleware is for pages only.

## Why
- **One file per route** is what Nuxt developers know, and what decision 0007 promised.
- **The Go-safe spelling** keeps the folder structure the whole API (principle 1). `go build`, `go vet` and editors all work on the files as they are (principle 7: Go idioms win).
- **Derived names** solve Go's one-package-per-folder rule without extra folders, and the code generator turns mistakes into clear errors.
- **One typed declaration** puts everything about a page in one place, checked by the compiler (principles 2 and 4), and gives "declared order" a precise meaning.
- **Typed API handlers** let the code generator produce TypeScript types and a typed fetch helper, as Nuxt does, while a plain `http.Handler` stays available.

## Consequences
- **The Nuxt 4 layout is followed except for dynamic segments.** `code_.go` is new to Nuxt developers, so the "Coming from Nuxt" guide must cover it early. Decision 0007 is amended.
- The naming rules (`CodeParamPage`, `GetCodeParam`) are more to learn. The code generator's errors must name the expected identifier.
- Route rules live in pages, so there's no single overview of all routes' caching. The code generator should be able to print one.
- In phase 1, pages are registered by hand (decision 0020), but they're still written as page declarations, so nothing changes when the code generator arrives.

## Alternatives considered
- **The route pattern written in the declaration,** with plain file names: works with every Go tool, but the folder no longer shows the route.
- **Keeping `[code].go` and having the code generator rename the files before compiling:** identical to Nuxt, but `go build`, `go vet` and editors fail on the original files.
- **One folder per route** (like Next.js's app router and SvelteKit), with `page.go` and `get.go`: no naming rules, but further from Nuxt and many more folders.
- **Folders for pages, files for API routes:** a mix of both.
- **Name conventions** (functions named `LoadCountry` become loaders) **or a central routes file** (like Laravel): less to write, or more explicit, but either more to know or no file-based routing.
- **Plain `http.Handler` only, or a central routes file, for API routes:** familiar, but no types to generate TypeScript from, or not file-based.
