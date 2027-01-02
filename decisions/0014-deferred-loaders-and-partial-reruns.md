# 0014: Deferred loaders and partial reruns now; HTML streaming later

**Status:** accepted, amended by [0021](0021-caching-stops-and-redirects.md)
**Date:** 2026-12-13
**Answers:** issue [#8](https://github.com/gowove/framework-design/issues/8)

## Context
Some data is slow, some pages need only part of their data updated, and HTML streaming can send the top of a page before everything is ready.

How others do it:
- **Nuxt** doesn't stream HTML in its stable versions, as far as we know: the whole page is rendered before it's sent. `lazy: true` (or `useLazyFetch`) lets a page show before its data is ready during browser navigation. `refresh()` reruns one `useFetch`, and `refreshNuxtData('key')` reruns one by key.
- **Inertia**, which our Vue adapter uses, has **deferred props** (sent right after the page) and **partial reloads** (ask for only some props).

Real streaming sends the status code and headers before every loader has finished. That clashes with decision 0010: an outermost error page or redirect can't be sent after a "200", and a page with a failed loader must not be cached.

## Decision

### Deferred loaders (phase 2)
- A loader can be marked **deferred**. It's left out of the first response, and the browser fetches it straight afterwards.
- **A deferred loader can only return data or an error**, never an error page or a redirect.
- **A required loader can't be deferred.**
- The browser fetches deferred loaders with the same mechanism as partial reruns (below).
- **If the adapter doesn't support deferred loaders** (for example Go templates without JavaScript), the engine runs them as normal loaders, before the response is sent.

### Partial reruns (phase 2)
- The browser can ask the engine to **rerun only named loaders**, for example only `countries` after a filter changes. This matches Nuxt's `refresh()` and Inertia's partial reloads.
- A partial rerun goes through **route middleware again**, so login checks still apply.
- **The usual rules apply** (decision 0010): required loaders, outermost explicit stop wins, panics give a 500. A redirect from a rerun is followed by the browser.
  > *Amended by decision 0021:* one fixed ranking decides: a panic first, then the outermost level, then an explicit stop before a required-loader failure, then declared order.
- **Shared values are sent again** with every partial rerun, so the user and flash messages stay current.
- Only loaders that belong to the page or its layout can be named. **An unknown name is rejected** (400).
- **Partial rerun responses aren't cached**, unless a later decision adds a rule for it. On a cached route, deferred loaders are left out of the cached response and always fetched fresh ([decision 0021](0021-caching-stops-and-redirects.md)).
- **If the adapter doesn't support partial reruns**, the update falls back to loading the whole page again.

### HTML streaming (later)
- Real HTML streaming becomes an **optional adapter feature**, for adapters that declare support. It's planned for phase 4, as an experiment.
- **Only deferred loaders may be streamed.** Every loader that can stop the page has to finish before anything is sent, so decision 0010's rules still hold.

## Why
- Deferred loaders and partial reruns cover the common cases of slow data and part-page updates without breaking decision 0010.
- They map directly onto named loaders, Nuxt's `lazy` and `refresh()`, and Inertia's deferred props and partial reloads, so they're familiar to the main audience.
- Using one mechanism for deferred fetches and partial reruns keeps the contract small.
- Streaming as an optional adapter feature keeps it possible later without forcing every adapter to support it.

## Consequences
- The page contract gains a **deferred** marker on loaders.
- The renderer contract gains **declared features**: deferred loaders, partial reruns and streaming.
- The engine needs an endpoint (or request header) for partial reruns, which must be protected like any page request. It's a request header on the page's own URL ([decision 0055](0055-phase-2-answers.md)).
- The conformance suite, the engine's tests and the end-to-end tests must cover deferred loaders, partial reruns and the fallbacks.
- The generated TypeScript for a deferred loader must make clear that its data can be missing at first.

## Alternatives considered
- **Deferred loaders only, with no plan for streaming:** simpler, but closes the door.
- **HTML streaming from the start:** the fastest first byte, but it has to be built around decision 0010 and isn't supported by Inertia's server-side rendering.
- **Rerunning all page data on every update:** simpler, but slower and wasteful.
- **Leaving partial updates to each adapter:** behaviour would differ between adapters.
