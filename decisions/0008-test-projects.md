# 0008: Three test projects: a reference app, RealWorld and Yggdrasil

**Status:** accepted, amended by [0026](0026-shared-test-repository.md) and [0049](0049-countries-data-and-api.md)
**Date:** 2026-12-13
**Answers:** issue [#2](https://github.com/gowove/framework-design/issues/2), partly. Finding testers is postponed to phase 1, so [#2](https://github.com/gowove/framework-design/issues/2) stays open.

## Context
Example apps that only we design test only what we thought of. We need projects that cover every feature on purpose, allow a fair comparison with Nuxt, and show whether the framework holds up in real use.

## Decision
Three projects, each with a different job. Each lives in **its own repository**.

| Project | Purpose | Built in | When |
|---|---|---|---|
| **Reference app** | Complete coverage of page features, and a fair comparison with Nuxt | Nuxt 4 **and** our framework (a twin app) | From phase 1, growing each phase |
| **RealWorld** | An external, well-known benchmark: the *Conduit* app from the RealWorld project | Our framework (Nuxt versions already exist) | Phase 2 |
| **Yggdrasil** | Real-world use: Sebastian Johansson's existing Go agent project, whose custom Nuxt frontend is converted to our framework | Our framework | Phase 4 |

### The reference app
- **Deliberately simple:** content pages that pull from a public API. The content itself doesn't matter.
- **Data source: [REST Countries](https://restcountries.com)**, which is free, needs no key, is safe for work and changes rarely.
  > *Amended by decision 0049:* REST Countries v3.1 no longer answers and v5 needs a key. The data comes from the open dataset mledoze/countries, pinned to a commit and served by our own countries API.
- **Pages (first draft):**

| Page | Exercises |
|---|---|
| Home | A static page |
| All countries | A list page with a cached route rule (stale-while-revalidate) |
| One country (`/countries/[code]`) | A dynamic page, a loader, head and SEO per page. About 250 pages, enough to test at scale. |
| One region (`/regions/[region]`) | A second dynamic segment |
| About (`/about/[...slug]`) | A catch-all route and a static route rule |
| Search | A client-only page |
| Unknown country | The 404 page |
| API unavailable | The 500 page |

- **One shared end-to-end test suite** that tests behaviour only, and runs against both the Nuxt 4 version and ours.
- **Recorded API responses** (fixtures) are used in end-to-end and performance tests, so results don't depend on the API's speed or uptime. A nightly smoke test against the live API catches changes to it.
  > *Amended by decision 0049:* there's no live API. The countries API serves pre-built answers from the pinned dataset, and the nightly smoke test is dropped.

### What each project covers

| Feature | Reference app | RealWorld | Yggdrasil |
|---|---|---|---|
| Static, dynamic and catch-all pages | Yes | Yes | Yes |
| Layouts, head and SEO | Yes | Yes | Yes |
| Loaders that fetch external data | Yes | Yes | Yes |
| Route rules: cached, static, client-only | Yes | No | Not known yet |
| Many pages | Yes (about 250) | No | No |
| Fair comparison with Nuxt 4 | Yes (twin app; the published comparison, decision 0017) | Informal only (existing Nuxt versions; not part of the published comparison) | No (only the old UI as "before") |
| Login, route middleware, redirects | No | Yes | Yes |
| Forms, API routes, create/read/update/delete | No | Yes | Yes |
| Real-time updates (LiveView-style adapter) | No | No | Likely |
| Existing Go code plugging into the engine | No | No | Yes |
| Migrating a Nuxt frontend | No | No | Yes |

## Why
- **Each project covers what the others can't.** Keeping the reference app simple works because RealWorld covers login and forms, and Yggdrasil covers real-time updates and real use.
- **One test suite against two implementations** is what makes the Nuxt comparison fair.
- **RealWorld is recognised by the community**, so results can be compared with other frameworks.
- **Yggdrasil is the main audience's migration path in practice**: a Go backend with a Nuxt frontend, moved into one framework (decision 0007).

## Consequences
- Three new repositories, plus a Nuxt 4 version of the reference app to maintain, and a shared test repository for the two reference apps (decision 0026).
- The reference app's tests must not depend on the live API: fixtures are required.
- Scale testing beyond about 250 pages, such as code-generator speed, uses a generated benchmark project inside the framework repository rather than an app.
- Yggdrasil arrives late (phase 4), so real-world feedback comes late. RealWorld partly makes up for this in phase 2.
- Testers are still needed (at least one Nuxt developer and one Go developer without Nuxt experience). This stays under issue #2 until they're found.

## Alternatives considered
- **Rebuilding an existing Nuxt app:** no suitable app identified.
- **Only our own reference app:** misses community comparison and real use.
- **A bigger reference app** (shop, blog with admin): more to maintain, and RealWorld already covers those features.
- **Other APIs:** PokéAPI (great for scale, but Pokémon is Nintendo's IP, which matters for a public showcase) and Open Library (slow responses would distort performance comparisons).
- **Converting Yggdrasil in phase 3:** rejected in favour of phase 4, when the framework is more complete.
- **One repository for all apps, or apps inside the framework repository:** rejected in favour of one repository per app.
