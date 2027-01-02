# RFC 0016: How API routes are declared

**Status:** accepted. Recorded in [decision 0056](../decisions/0056-api-route-declarations.md).
**Related:** decisions [0022](../decisions/0022-writing-pages-and-api-routes.md), [0031](../decisions/0031-code-generator-reads-go.md), [0043](../decisions/0043-generated-code-and-config-names.md) and [0054](../decisions/0054-loader-dependencies.md)

## Summary
Decision 0022 puts API routes in ordinary Go files under `server/api/`: the folder gives the start of the path, and each handler states its method and the rest, as in `Get("[code]", ...)`. Go doesn't allow a bare call at the top level of a file, so a handler has to be declared as a value the code generator can read. This RFC chooses that value's form.

## Motivation
- The code generator registers API routes and writes their TypeScript types and a typed fetch helper (decision 0022), so it must find every route and its input and output types without running the app (decision 0031).
- Pages are already declared as plain composite literals (`contract.Page{...}`, `contract.Load[T]{...}`). API routes should feel the same.
- The engine already has typed API routes (`engine.API`, `engine.APIWith`); they're registered by hand today.

## Proposal

### 1. The form of a declaration
| Option | Example, in `server/api/countries/countries.go` |
|---|---|
| **A. A composite literal, like pages** | `var Country = contract.API[CountryIn, countries.Details]{Method: http.MethodGet, Path: "[code]", Func: getCountry}` |
| B. A value from a call | `var Country = api.Get("[code]", getCountry)`: shorter, but the generator has to recognise a specific call, and the value's types come from inference. |
| C. A registration function | `func Routes(r *api.Router) { r.Get("[code]", getCountry) }`: reads like a router, but the generator has to read statements in a function body, which decision 0031 keeps out. |

**Recommended: A.** It's the same kind of plain value as a page declaration: the generator reads the type arguments for TypeScript and the string constants for the route, and nothing is magic.

### 2. One type, or one per method
| Option | Example |
|---|---|
| **A. One type with a `Method` field** | `contract.API[In, Out]{Method: http.MethodGet, ...}`, and `contract.APIWith[D, In, Out]` for routes with dependencies (decision 0054). Two types in all. |
| B. One type per method | `contract.Get[In, Out]{Path: "[code]", ...}`, `contract.Post`, `Put`, `Patch`, `Delete`, each with a `...With` form: shorter to read, but ten types. |

**Recommended: A.** The method is a named constant from `net/http`, which decision 0031 allows.

### Details that follow either way
- **Path:** relative to the folder under `server/api/`, in Nuxt syntax: in `server/api/countries/`, `Path: ""` is `/api/countries` and `Path: "[code]"` is `/api/countries/[code]`. Brackets stay in strings (decision 0022).
- **Input and output:** `Func` receives the request context and the input struct (filled from path parameters, query string and JSON body) and returns the output or an error, as `engine.API` does today.
- **Plain handlers:** `contract.Handler{Method: ..., Path: ..., Handler: ...}` takes an `http.Handler` for files, streaming or anything unusual. It gets no generated types.
- **Checks:** two declarations for the same method and path, a path that isn't a string constant, or a route whose dependency isn't provided are build errors.
- The types live in `contract`, so apps declare routes without importing the engine, as with pages.

## Principles affected
- 2 (No magic you can't read): a route is a plain value.
- 7 (Idiomatic Go): ordinary types and `net/http` constants.

## Testing impact
- The code generator's golden files gain API routes, their TypeScript types and the fetch helper.
- The engine registers `contract.API` values; its tests and the conformance suite cover them.

## Alternatives
See the tables above.

## Open questions
None.

## Outcome
Accepted as recommended: option A for both questions.
