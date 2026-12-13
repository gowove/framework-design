# Contract: page

**Status:** draft

## Purpose

Defines what a page is, independent of how it's rendered. Every renderer adapter receives exactly this, which keeps the engine and the frontend apart.

## A page consists of

| Part | Required | Description |
|---|---|---|
| Route pattern | Yes | Comes from the file's location, for example `/countries/[code]` |
| Component | Yes | The name of the view to render, for example `countries/detail`. The adapter decides what that name refers to. |
| Named loaders | No | Zero or more server-side functions that each produce one named piece of data |
| Layout | No | Name of a layout; the default is `default`, and a page can opt out. A layout can have its own named loaders. |
| Route middleware | No | An ordered list of named middleware |
| Route rule | No | How the page renders and is cached, and optionally which adapter renders it instead of the project's default (see [decision 0011](../decisions/0011-adapters-per-route.md)) |
| Head | No | Title and meta tags |
| Parameter list | No | For a dynamic page, the parameters to generate at build time when no link reaches them (see [decision 0015](../decisions/0015-static-generation.md)) |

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
- Must respect cancellation through `context.Context`. When the page is stopped, the remaining loaders are cancelled.
- Must not write to the response directly. Only adapters write responses.
- Loader names must be unique within a page and its layout.

## Results and failures

### Errors are values by default
- **Each named loader's result reaches the view as data plus an error**, like Nuxt's `useFetch` returns `{ data, error }`. An ordinary error doesn't stop the page; the view decides what to show.

### Required loaders
- A loader can be marked **required**. If a required loader returns an ordinary error, the page stops and shows an error page (500, or the status the error carries).
- A page's main data is usually required. Extras, such as `neighbours`, usually aren't.

### Explicit stops: outermost wins
- An error page or a redirect stops the page.
- If several loaders stop the page, the **outermost one wins**: the layout before the page. Within the same file, the first loader in declared order wins.
- The result is the same on every request, whichever loader happens to finish first.

### Deferred loaders
- A loader can be marked **deferred**: it's left out of the first response, and the browser fetches it straight afterwards (see [decision 0014](../decisions/0014-deferred-loaders-and-partial-reruns.md)).
- A deferred loader can only return **data or an error**, never an error page or a redirect.
- **A required loader can't be deferred.**
- If the adapter doesn't support deferred loaders, the engine runs them as normal loaders.

### Partial reruns
- The browser can ask to **rerun only named loaders** of the current page or its layout.
- Route middleware runs again, and every rule in this section applies as usual. Shared values are sent again.
- An unknown loader name is rejected (400). Partial rerun responses aren't cached.
- If the adapter doesn't support partial reruns, the update falls back to loading the whole page again.

### Panics
- A loader that panics always produces a **500** error page. A panic is never turned into an error value.

### Caching
- **A response where any loader returned an error is never cached**, whatever the route rule says. This stops a broken page from being served to everyone.

## Shared values

Data that every page needs, such as the logged-in user or a flash message.

- **Registered once for the whole app.** Each source registers a **named, typed shared value**: for example the app registers `user` and `flash`, and an auth module registers `session`.
- **Middleware provides the values** by putting them on `context.Context`. A registered function reads them and adds them to every page's response.
- **Modules use the same mechanism** as the app.
- **Names must be unique.** If two sources register the same name, startup fails with a clear error.
- Shared values are added after the loaders have run, and before the response reaches the adapter.
- **On static pages, shared values are empty**, because there's no request and no logged-in user.

## Types

- Every loader's data and every shared value must be a Go type that can be serialized to JSON.
- **Each named loader generates a TypeScript type of `{ data, error }`**, so the frontend has to handle the error case. For a deferred loader, the type also makes clear that the data can be missing at first.
- **Each shared value generates its own TypeScript type**, available on every page next to the page's own data. This is piece by piece, like Nuxt's `useState` and Pinia stores.
- Anything in loader data or shared values is sent to the browser. Secrets must never be in them.

## What the contract guarantees to adapters

- The route has already matched and middleware has already passed.
- All loaders have finished, and no explicit stop or required-loader failure happened. Those are handled before the adapter is called, except that the adapter renders the error page.
- The data is final: every named loader's `{ data, error }` and every shared value. Nothing changes it after the adapter receives it.

## Planned

- HTML streaming, as an optional adapter feature, is planned for phase 4. Only deferred loaders may be streamed (see [decision 0014](../decisions/0014-deferred-loaders-and-partial-reruns.md)).

## Open questions

- Can a page loader opt in to waiting for a layout loader's result, as SvelteKit allows? Not supported for now.
