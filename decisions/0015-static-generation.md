# 0015: Static generation: adapters declare support; links plus explicit lists

**Status:** accepted, amended by [0027](0027-static-build-errors.md) and [0037](0037-route-rules-in-practice.md)
**Date:** 2026-12-13
**Answers:** issue [#9](https://github.com/gowove/framework-design/issues/9)

## Context
Static generation renders pages to files at build time, so they can be served without a server.

How Nuxt does it: `nuxi generate` renders every page, finding them by following links from the home page plus routes listed by hand. `routeRules` with `prerender: true` pre-renders only some routes. Page data is saved as JSON (`_payload.json`), so browser navigation works without a server. This works because Vue is Nuxt's only renderer.

Our adapters differ: the Go templates adapter produces plain HTML easily; the Vue adapter needs server-side rendering with Node at build time; the LiveView-style adapter needs a live server connection, so static generation barely makes sense for it.

## Decision

### Adapters declare support
- **Each adapter declares whether it supports static generation.**
- **A build fails with a clear message** if a route marked static (by its route rule, or by `generate`) uses an adapter that can't generate it.
- Static generation is tested in the conformance suite **only for adapters that declare it**.
- The Go templates adapter and the Vue adapter will both declare support. The LiveView-style adapter won't.

### Which pages are generated
- **By default, the build follows links**, starting from the home page, as Nuxt does.
- **A dynamic page can also list its parameters explicitly**, for pages that no link reaches. For example, `/countries/[code]` could list all country codes.
- Both are combined: everything reached by links, plus everything listed.

### What runs at build time
- **Every loader runs once, at build time.** Deferred loaders run at build time too, because there's no server afterwards to fetch them.
- **Shared values are empty on static pages**, because there's no request and no logged-in user. Nuxt has the same limitation for pre-rendered pages.
- *Amended by decision 0027:* a page with any loader error, an explicit stop or a panic is **skipped and listed in a report**. The build only fails if a fail-on-error flag is set.
- **Page data is saved as files** next to the HTML, so adapters that navigate in the browser (such as the Vue adapter) work without a server. Partial reruns aren't available without a server; the adapter falls back to loading the saved page data.

## Why
- Declaring support matches how adapters already describe themselves (route rules, layouts), and leaves room for adapters like the LiveView-style one.
- Following links is what Nuxt developers expect; explicit lists cover what links miss.
- Running everything at build time, with empty shared values, is the only safe behaviour without a request.
- Never publishing a failing page matches the "never cache a failed page" rule. (Amended by decision 0027: failing pages are skipped and reported, instead of failing the build.)

## Consequences
- The renderer contract's self-description gains **static generation**.
- The page contract gains an optional **parameter list** for dynamic pages.
- `generate` (phase 3) needs a link crawler and must run adapters at build time, including Node for the Vue adapter.
- The reference app is a natural test: the country pages can be generated from the list page's links, and `/about/[...slug]` from an explicit list.

## Alternatives considered
- **Every adapter must support static generation:** consistent, but rules out adapters like the LiveView-style one.
- **Only official adapters may support it:** closes the door to outside adapters.
- **Following links only:** misses pages no link reaches.
- **Explicit lists only:** predictable, but more to write and less familiar to Nuxt developers.
