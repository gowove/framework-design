# Contract: page

**Status:** accepted part by part, once each part is built and passes its conformance tests ([decision 0032](../decisions/0032-contract-parts.md)). Stable with v1 ([decision 0030](../decisions/0030-contract-lifecycle.md)). The phase 1 parts are built in [`gowove/wove`](https://github.com/gowove/wove) (`contract` and `engine`) and pass the conformance suite in `contract/conformance`; changing them now needs an RFC that covers the suite.

| Part | Built in | Status |
|---|---|---|
| Views, page declarations, named loaders, results, required loaders, panics | Phase 1 | **Accepted** |
| Stops ranking, including the layout level | Phase 1 | **Accepted** |
| Layouts, with their loaders | Phase 1 | **Accepted** |
| Head: the page title | Phase 1 | **Accepted** |
| Head: everything else (meta tags, SEO) | Phase 2 | Draft |
| Deferred loaders, partial reruns | Phase 2 | Draft |
| Actions | Phase 2 | Draft: built in `gowove/wove` and passing the conformance suite; waiting for acceptance |
| Generated types | Phase 2 | Draft |
| Shared values | Phase 1 ([decision 0034](../decisions/0034-feature-schedule.md)) | **Accepted** |
| Shared requests within a request (`Once`) | Phase 1 ([decision 0052](../decisions/0052-loaders-share-requests.md)) | **Accepted** |
| Dependencies (`LoadWith`, provided at startup) | Phase 1 ([decision 0054](../decisions/0054-loader-dependencies.md)) | **Accepted** |
| Caching and route rules | Phase 3 | Draft |
| Parameter lists (static generation) | Phase 3 | Draft |

## Purpose

Defines what a page is, independent of how it's rendered. Every renderer adapter receives exactly this, which keeps the engine and the frontend apart.

## A page consists of

| Part | Required | Description |
|---|---|---|
| Route pattern | Yes | Comes from the view file's location, exactly as in Nuxt: `app/pages/countries/[code].vue` gives `/countries/[code]` (see [decision 0022](../decisions/0022-writing-pages-and-api-routes.md)) |
| View | Yes | The view file that decides the route, for example `app/pages/countries/[code].vue`, or `Path` for adapters whose views are written in Go code, for example the LiveView-style adapter ([decision 0022](../decisions/0022-writing-pages-and-api-routes.md)). The adapter decides how to render it. |
| Named loaders | No | Zero or more server-side functions that each produce one named piece of data |
| Layout | No | Name of a layout; the default is `default`, and a page can opt out. A layout can have its own named loaders. |
| Route middleware | No | An ordered list of named middleware |
| Route rule | No | How the page renders and is cached, and optionally which adapter renders it instead of the project's default (see [decision 0011](../decisions/0011-adapters-per-route.md)) |
| Actions | No | Named form actions for POST requests (see [decision 0024](../decisions/0024-page-actions.md)) |
| Head | No | Title and meta tags: fixed values, or a function of the loaders' results that runs after the loaders |
| Parameter list | No | For a dynamic page, the parameters to generate at build time when no link reaches them (see [decision 0015](../decisions/0015-static-generation.md)) |

## How a page is written

The route comes from the **view file** (`app/pages/countries/[code].vue`). A page needs a typed **page declaration** as soon as it has anything besides its view: loaders, actions, route middleware, a layout other than `default`, a route rule, head or a parameter list. The declaration lives in an ordinary Go file with any name, in the nearest folder, starting with the view's own, whose path contains no brackets. The declaration points to its view (`View: "[code]"`) and holds every other part in the table above. A page with none of these needs no Go code. The view file's extension must match the route's adapter. When an adapter writes its views as Go code, the declaration states the path instead (`Path: "[code]"`). Later, the Go code can optionally live inside the view file, in a `<server lang="go">` block (phase 4). The loaders are an ordered list: **that order is the "declared order"** used when ranking stops. See [decision 0022](../decisions/0022-writing-pages-and-api-routes.md).

## Named loaders

A page and its layout can each have **one or more named loaders**. For example, a country page might have `country` and `neighbours`, and its layout `regions`. See [decisions/0010-page-data-model.md](../decisions/0010-page-data-model.md).

### What a loader receives
- The request context (`context.Context`), including any values middleware has put on it
- The route parameters and the query string

### What a loader returns
Exactly one of:
- **data:** typed data for the view
- **an error:** an ordinary failure, for example an API that didn't answer
- **an error page:** an explicit stop, with a status code and a message (for example 404)
- **a redirect:** an explicit stop, with a target and a status code

### Rules
- **All loaders for a request run in parallel:** the layout's and the page's. They can't use each other's results.
- **Loaders run after route middleware.** Login checks and redirects that don't need data belong in middleware.
- Must respect cancellation through `context.Context`. The engine cancels a loader once its result can no longer change which stop wins (see below).
- Must not write to the response directly. The adapter writes pages and error pages; the engine writes everything else (see "Who writes the response").
- Loader names must be unique within a page and its layout.

### Dependencies
- A loader that needs a dependency, such as an API client or a database pool, declares it in its signature: **`LoadWith[D, T]`**, whose function receives the request context, a value of type `D` and the input. `D` is usually the app's own struct of services.
- The app **provides** each dependency type once at startup. Building fails with a clear error if a loader needs a type nobody provided, or if one type is provided twice.
- Declarations stay plain values, and the code generator reads `D` like it reads `T`. `Load[T]` stays for loaders without dependencies. See [decision 0054](../decisions/0054-loader-dependencies.md).

### Sharing a request
- Two loaders that need the same data, such as a country's details for both `country` and `neighbours`, share one call with **`Once(ctx, key, fn)`**: `fn` runs once per key per request, and every loader asking for that key waits for it and gets the same result, error or panic.
- The shared call runs on the **request's context**, not the loader's that started it, so cancelling one loader doesn't cancel it for the others.
- It works the same between a layout's loaders and a page's. Sharing lasts one request only; caching across requests is for route rules. See [decision 0052](../decisions/0052-loaders-share-requests.md).

## Results and failures

### Errors are values by default
- **Each named loader's result reaches the view as data plus an error**, like Nuxt's `useFetch` returns `{ data, error }`. An ordinary error doesn't stop the page; the view decides what to show.

### Required loaders
- A loader can be marked **required**. If a required loader returns an ordinary error, the page stops and shows an error page (500, or the status the error carries).
- A page's main data is usually required. Extras, such as `neighbours`, usually aren't.

### Stops: one fixed ranking
- An error page or a redirect (an **explicit stop**) stops the page, and so does a failed required loader.
- When several things stop the page, this ranking decides, from highest to lowest:
  1. **A panic** always gives a 500.
  2. **The outermost level wins:** the layout before the page.
  3. **Within one level, an explicit stop beats a required-loader failure.** A redirect or error page is a deliberate answer; a failure is not.
  4. **Within the same kind, the first loader in declared order wins.**
- The result is the same on every request, whichever loader happens to finish first, except that a panic in a loader cancelled before it finished is not seen.
- **The engine waits for outer loaders before deciding**, and cancels a loader only once its result can no longer change the outcome. Panics are bugs, so missing one in a cancelled loader is accepted. See [decision 0021](../decisions/0021-caching-stops-and-redirects.md).

### Deferred loaders
- A loader can be marked **deferred**: it's left out of the first response, and the browser fetches it straight afterwards (see [decision 0014](../decisions/0014-deferred-loaders-and-partial-reruns.md)).
- A deferred loader can only return **data or an error**, never an error page or a redirect.
- **A required loader can't be deferred.**
- If the adapter doesn't support deferred loaders, the engine runs them as normal loaders.
- A deferred loader's error page or redirect counts as an ordinary error of its result.
- The adapter is told which loaders were deferred (`RenderedPage.Deferred`), and fetches them with a partial rerun. The generated TypeScript marks them optional.

### Partial reruns
- The browser can ask to **rerun only named loaders** of the current page or its layout.
- Route middleware runs again, and every rule in this section applies as usual. Shared values are sent again.
- An unknown loader name is rejected (400). Partial rerun responses aren't cached.
- If the adapter doesn't support partial reruns, the update falls back to loading the whole page again.
- **How it's asked for** ([decision 0055](../decisions/0055-phase-2-answers.md)): a `GET` to the page's own URL with the header `X-Wove-Loaders`, naming the loaders separated by commas. The answer is JSON, `{"loaders": {name: {data, error}}, "shared": {...}}`, with `Cache-Control: no-store`. An error page becomes a JSON error with its status, `{"error": {status, message}}`; a redirect is a redirect, which the browser follows. Pages that can be rerun send `Vary: X-Wove-Loaders`.

### Panics
- A loader that panics always produces a **500** error page. A panic is never turned into an error value.

### Caching
- A cached route stores the **whole response**, keyed by path and query, like Nuxt's `routeRules` with Nitro. The time-to-live comes from the route rule, and the cache uses the engine's storage (in memory by default). Only `GET` and `HEAD` requests are cached.
- A cached response is returned **before route middleware runs and before shared values are added** (only server middleware runs first). So, to make sure personal data can't leak:
  - **A cached route can't have route middleware.**
  - **A cached route can't be used in an app that registers shared values.**
  - The code generator rejects both, and startup checks them again with a clear error.
- **A response where any loader returned an error is never cached**, whatever the route rule says. Neither is an error page or a redirect. This stops a broken page from being served to everyone.
- **Deferred loaders aren't part of the cached response.** The browser always fetches them fresh through a partial rerun, which is never cached.
- See [decision 0021](../decisions/0021-caching-stops-and-redirects.md).

## Actions

- A page can declare **named actions**. A form posts to the page's own URL, naming the action.
- Server middleware and route middleware run first, then the action. Loaders don't run before it.
- The action receives typed form input and returns a **redirect** (303, post-redirect-get), **validation errors** (the page is rendered again with status 422, its loaders run, and the action's result reaches the view as a typed value), or an **error page**.
- Cross-origin protection is on by default. Action responses are never cached.
- See [decision 0024](../decisions/0024-page-actions.md).
- **As built:** actions are `contract.Act[In]` or `contract.ActWith[D, In]` values in the page's `Actions`, and a form names one with `?action=create` (a page's only action may be unnamed). `Func` returns `nil` to redirect back to the page with 303, `contract.Redirect` to go elsewhere (the status becomes 303), `contract.Invalid(contract.FieldErrors{...})` for the 422 render, or `contract.ErrorPage`; any other error is a 500, and input that can't be decoded is a 400. Input is decoded from an HTML form by `form` tags or from a JSON body (Inertia's forms) by `json` tags, plus `path` and `query` tags. The view receives `RenderedPage.Action` (the action's name, an error per field and the submitted values) with `RenderedPage.Status` 422. Cross-origin protection is the standard library's `http.CrossOriginProtection`; `engine.Options.TrustedOrigins` lists other origins that may post. The generated TypeScript has `PageActions`, with each action's form fields and errors.

## Shared values

Data that every page needs, such as the logged-in user or a flash message.

- **Registered once for the whole app.** Each source registers a **named, typed shared value**: for example the app registers `user` and `flash`, and an auth module registers `session`.
- **Middleware provides the values** by putting them on `context.Context`, usually server middleware, since shared values go on every page. Route middleware can provide them too. A registered function reads them and adds them to every page's response.
- **Modules use the same mechanism** as the app.
- **Names must be unique.** If two sources register the same name, startup fails with a clear error.
- Shared values are added after the loaders have run, and before the response reaches the adapter.
- **On static pages, shared values are empty**, because there's no request and no logged-in user.

## Types

- Every loader's data and every shared value must be a Go type that can be serialized to JSON.
- **Each named loader generates a TypeScript type of `{ data, error }`**, so the frontend has to handle the error case. `error` is `{ status: number; message: string } | null`. In production, `message` is only the error's public message; internal error text stays on the server. In `dev`, the full text is shown ([decision 0043](../decisions/0043-generated-code-and-config-names.md)). For a deferred loader, the type also makes clear that the data can be missing at first.
- **Each shared value generates its own TypeScript type**, available on every page next to the page's own data. This is piece by piece, like Nuxt's `useState` and Pinia stores.
- Anything in loader data or shared values is sent to the browser. Secrets must never be in them.

## Who writes the response

| Response | Written by |
|---|---|
| A page | The adapter |
| An error page | The adapter |
| A redirect | The engine, unless the adapter declares that it writes redirects itself (an optional feature; the Vue adapter needs it for Inertia) |
| A cached response, a 400 for an unknown loader name, an API route | The engine |

## What the contract guarantees to adapters

When the adapter is asked to **render a page**:
- The route has already matched and middleware has already passed.
- All loaders have finished, and nothing stopped the page.
- The data is final: every named loader's `{ data, error }`, every shared value and, after a failed form action, the action's result. Nothing changes it after the adapter receives it.

When the adapter is asked to **render an error page**:
- It receives only a status code and a message. No loader data is passed.

When the adapter is asked to **write a redirect** (only if it declares that feature):
- It receives the target and the status code, and must not render a page.

## Conformance suite

The page contract has its own conformance suite, run against the engine and published with the contract, so another engine could run it too ([decision 0032](../decisions/0032-contract-parts.md)). Each part's tests are added in the phase that builds it. It checks at least:
- loaders run in parallel, and stops follow the fixed ranking, including the layout level (decision 0021)
- loaders sharing a key with `Once` call its function once per request, see the same error, and don't cancel it for each other
- a loader declared with `LoadWith` receives the provided value, and building fails when its type isn't provided
- a failed required loader gives an error page, and a panic gives a 500
- layouts and their loaders run with the page
- responses with loader errors aren't cached, and cached routes with route middleware or shared values are rejected
- duplicate shared-value names fail at startup
- actions run and return their result to the page
- deferred loaders arrive after the first response, and partial reruns run only the named loaders and reject unknown names

See [testing.md](../testing.md).

## Planned

- HTML streaming, as an optional adapter feature, is planned for phase 4. Only deferred loaders may be streamed (see [decision 0014](../decisions/0014-deferred-loaders-and-partial-reruns.md)).

## Open questions

- ~~Can a page loader opt in to waiting for a layout loader's result, as SvelteKit allows?~~ **Answered:** loaders that need the same data share the request with `Once` ([decision 0052](../decisions/0052-loaders-share-requests.md)).
