# Architecture overview

## The layers

The structure mirrors how Nuxt is built: Nitro (server engine) + Vue (view) + Nuxt (glue). Each layer below is a separate package with strict boundaries.

```
┌──────────────────────────────────────────────────────┐
│ Framework: conventions, code generator, CLI, defaults │
└──────────────┬──────────────────────────┬────────────┘
               │                          │
       ┌───────▼───────┐        ┌─────────▼─────────┐
       │    Engine     │        │ Renderer adapters │
       │ (like Nitro)  │        │ tmpl · vue · live │
       └───────┬───────┘        └─────────┬─────────┘
               │                          │
               └────────────┬─────────────┘
                     ┌──────▼──────┐
                     │  Contract   │
                     └─────────────┘

Modules: loaded by the framework; depend on the engine and the contract.
```

The adapters: **Go templates** (`tmpl`, no JavaScript, built first in phase 1), **Vue + Inertia** (`vue`, the default, phase 2) and **LiveView-style** (`live`, the experiment, phase 4). See [contracts/renderer.md](../contracts/renderer.md).

### Dependency rules
1. The **contract** depends on nothing except the standard library.
2. The **engine** depends only on the contract. It knows nothing about Vue or any other frontend.
3. **Adapters** depend only on the contract, never on each other or on the engine.
4. **Modules** depend only on the contract, the engine and the modules they declare as required, never on the framework or an adapter. The framework loads them ([decision 0033](../decisions/0033-module-dependencies.md)).
5. The **framework** may depend on everything.
6. These rules are enforced by a lint check, not just by convention.

## What each layer owns

| Layer | Owns | Useful on its own? |
|---|---|---|
| Contract | The definitions of page, loader result, renderer and module | Yes, for adapter authors |
| Engine | Routing, handlers, middleware, caching, storage, background tasks, route rules | Yes, for any `net/http` app |
| Adapters | Turning a page and its props into a response for one frontend technology | Yes |
| Framework | File conventions, code generation, CLI (`dev`, `build`, `generate`, and `add`, which creates files from templates like `nuxi add`), sensible defaults | No |

## Project conventions (first draft)

The layout follows Nuxt 4: the app lives in `app/`, while `server/`, `shared/`, `public/` and `modules/` stay at the root. A Nuxt developer should recognise the project at a glance (see [decisions/0007-primary-audience.md](../decisions/0007-primary-audience.md)).

| Folder | Meaning |
|---|---|
| `app/pages/` | Page routes, laid out exactly like Nuxt's: the view files decide the route (`index.vue`, `countries/[code].vue`, `about/[...slug].vue`). Pages with data have a page declaration in an ordinary Go file with any name, in the nearest folder, starting with the view's own, whose path contains no brackets, pointing to its view (`View: "[code]"`). Go rejects `[` in Go file and folder names, so brackets only appear in view files and strings. See [decision 0022](../decisions/0022-writing-pages-and-api-routes.md). |
| `app/layouts/` | Layouts, one file per adapter with the same name (`default.vue`, `default.html`); `default` is used unless a page chooses another ([decision 0038](../decisions/0038-layouts-per-adapter-and-unmatched-routes.md)). |
| `app/error.vue` | The error page, used for unmatched URLs and other errors of the default adapter (`app/error.html` for Go templates). |
| `app/middleware/` | Named route middleware. |
| `app/components/` | Shared view components used by the adapter (for example Vue components). |
| `server/api/` | API routes: ordinary Go files with any name. The folder gives the start of the path, and each typed handler states the method and the rest (`Get("[code]", ...)` in `server/api/countries/`). |
| `server/middleware/` | Server middleware for every request. |
| `shared/` | Go types used by both pages and the API; these generate TypeScript. |
| `public/` | Static files served as they are. |
| `modules/` | Local modules. |
| `config.go` (project root) | The app's typed config struct, with environment overrides ([decision 0023](../decisions/0023-config.md)). |
| `internal/wovegen/` | Generated Go code. Not edited by hand, and not committed ([decision 0043](../decisions/0043-generated-code-and-config-names.md)). |
| `.wove/types/` | Generated TypeScript types. Not edited by hand, and not committed. |

All Go code in these folders must still be idiomatic Go. Where a Nuxt convention would force non-idiomatic Go, the Go way wins.

## Request flow for a page

1. Server middleware runs.
2. The engine matches the route (static segments beat dynamic ones, and dynamic ones beat catch-all). A URL that matches no route gets a 404 from the default adapter's error page ([decision 0038](../decisions/0038-layouts-per-adapter-and-unmatched-routes.md)).
3. Route rules are checked. A cached response may be returned straight away. A cached route can't have route middleware and can't be used in an app that registers shared values, so nothing personal is skipped or leaked ([decision 0021](../decisions/0021-caching-stops-and-redirects.md)).
4. Route middleware runs. It can let the request continue, redirect it or return an error. It can also put values on `context.Context` for shared values.
5. All named loaders for the page and its layout run in parallel, except deferred ones when the adapter supports them. Each returns data, an error, an error page or a redirect.
6. Stops are resolved by one fixed ranking: a panic (500) first, then the outermost level, then an explicit stop before a required-loader failure, then declared order.
7. Shared values are added.
8. The engine hands the page, each loader's `{ data, error }` and the shared values to the active adapter through the contract.
9. The adapter writes the page or error page; the engine writes redirects, unless the adapter declares that it writes them. If any loader returned an error, or the page stopped, the response is not cached.
10. If there are deferred loaders, the browser fetches them straight afterwards, through a partial rerun.

A **partial rerun** follows the same flow, including server middleware and route middleware, but never uses the cache (step 3) and runs only the named loaders. A **static build** runs the whole flow once per page at build time, including server middleware and route middleware, on a `GET` request with no cookies and no user, and with empty shared values. A redirect or error from middleware skips the page. In `generate`, a page with an action is a build error, and API routes are left out and reported ([decision 0042](../decisions/0042-generate-without-a-server.md)). Failing pages are skipped and listed in a report; the build only fails with a fail-on-error flag ([decision 0027](../decisions/0027-static-build-errors.md)).

## Code generation

The generator **reads the app's Go source statically**, with Go's own `go/packages` and `go/types`, without running it: page and layout declarations, API handler calls, and the Go types that become TypeScript. Declarations must therefore be plain values. **Module build parts and build settings are run**, in a small generated build program that's only rebuilt when the modules list or config changes. See [decision 0031](../decisions/0031-code-generator-reads-go.md).

It writes:
- a router that registers every page and API route
- a registry of route middleware and layouts
- TypeScript types for every named loader (`{ data, error }`), every shared value and every API response

`dev` reruns the generator whenever a file changes. Generated code is meant to be read, so it should be formatted and commented.

## Repository strategy

- **To start:** one repository and one Go module, with each layer in its own package.
- **Later:** the engine and the contract become separate Go modules once their APIs are stable.
- **Releases:** the engine is documented for standalone use in phase 3, from the same Go module, as an easy way in. It becomes its own Go module in phase 4.
- **Where:** all repositories live in the GitHub organization `gowove`, named after the framework (Wove), with plain GitHub import paths (`github.com/gowove/wove/...`). The organization's and repository's names are therefore part of every import path and must not change once code is published.

See [decisions/0004-single-module-first.md](../decisions/0004-single-module-first.md) and [decisions/0009-code-home-and-reviews.md](../decisions/0009-code-home-and-reviews.md).
