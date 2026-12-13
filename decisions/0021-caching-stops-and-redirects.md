# 0021: Caching, the ranking of stops, and who writes redirects

**Status:** accepted
**Date:** 2026-12-13
**Related:** decisions [0010](0010-page-data-model.md) and [0014](0014-deferred-loaders-and-partial-reruns.md); the [first fresh-eyes review](../reviews/0001-fresh-eyes-review.md) (findings 2.9, 2.10, 3.1, 3.7, 3.9, 4.2 and 4.3)

## Context
The review found four gaps in the request flow:
- A cached response is returned **before route middleware and shared values**, so a cached page could skip `auth` and show the first visitor's user to everyone. The cache key, time-to-live and storage weren't specified.
- It wasn't said what happens to **deferred loaders on a cached route**.
- "The outermost stop wins" clashed with "cancel the remaining loaders", and it wasn't said whether a **redirect beats a failed required loader**.
- "Only adapters write responses" didn't match reality, and **nobody was assigned redirects**.

How Nuxt does it:
- **Caching:** route rules with `swr` or `isr` make Nitro cache the whole HTML by URL. Route middleware and user data are baked in, and the docs warn against caching personalised pages.
- **Deferred data:** a lazy `useFetch` on a cached page is cached in its pending state, and the browser fetches fresh data after the page loads.
- **Stops:** no fixed order. Page and layout data load in parallel, and whichever `createError` or `navigateTo` comes first wins.
- **Redirects:** on the server, h3 sends a normal 302; in the browser, `navigateTo` navigates within the app.

## Decision

### Caching: the whole response, like Nuxt, with hard guards
- A cached route stores the **whole response**, keyed by **path and query**. The **time-to-live** comes from the route rule, and the cache uses the **engine's storage**, in memory by default. Only `GET` and `HEAD` are cached.
- A cached response skips route middleware and shared values, so:
  - **a cached route can't have route middleware**;
  - **a cached route can't be used in an app that registers shared values**.
- The **code generator rejects** both, and **startup checks them again** with a clear error.
- As before, a response with any loader error is never cached; neither is an error page or a redirect.

### Deferred loaders on a cached route: always fresh
- Deferred loaders are **left out of the cached response**. The browser always fetches them fresh through a partial rerun, which is never cached (decision 0014). This matches Nuxt.

### Stops: one fixed ranking
From highest to lowest:
1. **A panic** always gives a 500.
2. **The outermost level wins:** the layout before the page.
3. **Within one level, an explicit stop beats a required-loader failure.**
4. **Within the same kind, the first loader in declared order wins.**

The engine **waits for outer loaders before deciding**, and cancels a loader only once its result can no longer change the outcome. So the result is the same on every request, except that a panic in a loader cancelled before it finished is not seen; panics are bugs, so that's accepted.

### Who writes the response
- **The adapter** writes pages and error pages.
- **The engine** writes redirects, cached responses, 400s for unknown loader names, and API routes.
- **An adapter may declare that it writes redirects itself**, as a new optional feature. The Vue adapter needs this for Inertia's in-app redirects. If it isn't declared, the engine writes them.

### Wording fixes
- The adapter's guarantees are split: one set for rendering a page, one for an error page (status and message only), one for a redirect.
- Shared values are usually provided by **server middleware**, since they go on every page; route middleware can provide them too.

## Why
- **Whole-response caching** is the fastest option and the one Nuxt developers know. Rejecting route middleware and shared values on cached routes turns Nuxt's warning into a check, so a leak can't happen by mistake (principle 10).
- **Fresh deferred loaders** let a cached page still have live parts.
- **A fixed ranking** keeps the outcome the same on every request, which "first to finish" can't. A deliberate redirect or error page says more than a failure.
- **The engine writing redirects by default** means most adapters get them for free; the override covers Inertia.

## Consequences
- **In practice, an app that registers any shared value (for example `user` or `flash`) can't cache any route.** Apps with login can't use page caching at all, only deferred loaders and caching inside loaders or API routes. See the open question below.
- The reference app must not register shared values while it has a cached route.
- The engine has to track which loaders can still change the outcome, instead of simply cancelling on the first stop.
- The renderer contract gets a new optional feature, writing redirects, with conformance tests.
- Decision 0010 is amended, and the page contract, renderer contract, architecture overview, glossary and decision 0014 are updated.

## Open question
- **Shared values marked as not personal**, such as site settings or a feature flag, could be allowed on cached routes. Not decided; to be looked at when route rules are built in phase 3.

## Alternatives considered
- **Caching loader results only**, with middleware and shared values always run per request: safe for every app, but costs a render on every request (for the Vue adapter, a Node render).
- **Caching the whole response but skipping the cache for logged-in requests** (session cookie): fast for visitors, but relies on the cookie check being right.
- **Caching deferred loaders with the page,** or not allowing them on cached routes.
- **Failures first** (a failed required loader beats any explicit stop), or **first to finish** (like Nuxt, but not the same on every request).
- **Adapters writing all redirects,** or **the engine only, with no override.**
