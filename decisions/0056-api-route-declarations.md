# 0056: API routes are declared as plain values, like pages

**Status:** accepted
**Date:** 2027-01-02
**Answers:** [RFC 0016](../rfcs/0016-api-route-declarations.md)
**Related:** decisions [0022](0022-writing-pages-and-api-routes.md), [0031](0031-code-generator-reads-go.md) and [0054](0054-loader-dependencies.md)

## Context
Decision 0022 puts API routes in Go files under `server/api/`, with the folder giving the start of the path and each handler stating its method and the rest. Go doesn't allow a bare call at the top level, so a route must be a value the code generator can read without running it (decision 0031).

## Decision
- **An API route is a package-level composite literal**, like a page declaration:

  ```go
  // server/api/countries/countries.go: GET /api/countries/[code]
  var Country = contract.API[CountryIn, countries.Details]{Method: http.MethodGet, Path: "[code]", Func: getCountry}
  ```

- **Two types:** `contract.API[In, Out]`, and `contract.APIWith[D, In, Out]` for routes that need a provided dependency (decision 0054). The method is a `Method` field, written with `net/http`'s constants.
- **`Path` is relative to the folder** under `server/api/`, in Nuxt syntax: `""` is the folder's own path.
- **`Func`** receives the request context (and, for `APIWith`, the dependency) and the input struct, filled from path parameters, query string and JSON body, and returns the output or an error.
- **`contract.Handler{Method, Path, Handler}`** takes a plain `http.Handler`, with no generated types.
- Declarations must be exported. Two for the same method and path, a `Method` or `Path` that isn't a constant, or a missing dependency are build errors.
- The types live in `contract`, so apps don't import the engine to declare routes.

## Why
It's the same kind of plain value as `contract.Page` and `contract.Load`: the generator reads type arguments for TypeScript and constants for the route, with nothing special to recognise. Two types keep the API small.

## Consequences
- The code generator registers API routes and writes their TypeScript types and a typed fetch helper, with golden files.
- The engine registers `contract.API` values; the conformance suite covers them.

## Alternatives considered
See [RFC 0016](../rfcs/0016-api-route-declarations.md): a value from a call (`api.Get(...)`), a registration function, and one type per method.
