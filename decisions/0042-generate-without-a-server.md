# 0042: `generate` without a server, and the request flow at build time

**Status:** accepted
**Date:** 2026-12-13
**Answers:** [RFC 0006](../rfcs/0006-phase-0-gaps.md), point 3
**Related:** decisions [0015](0015-static-generation.md), [0024](0024-page-actions.md), [0027](0027-static-build-errors.md) and [0037](0037-route-rules-in-practice.md); [third fresh-eyes review](../reviews/0003-fresh-eyes-review.md), findings 3.1 and 4.6

## Context
Decision 0037 says `generate` renders every route to files, and a static route is rendered during `build`. It didn't say what happens to page actions, API routes and route middleware on a site with no server, or which steps of the request flow run when there's no real request.

How Nuxt does it: `nuxt generate` renders each page through a real request to the server at build time, so server middleware and route middleware run. API responses fetched while rendering are saved with the page; the API routes themselves aren't deployed.

## Decision
### Features that need a server, in `generate`
- **A page with an action is a build error**, naming the page and the action.
- **API routes are left out** of the output and **listed in the static build report** (decision 0027). With the fail-on-error flag, the build fails.

### The request flow at build time
When a page is rendered at build time (in `generate`, and for a static route during `build`):
- **The whole flow runs:** server middleware, route matching, route middleware and loaders, on a `GET` request with no cookies and no user. Shared values are empty, as decision 0015 says.
- **A redirect or error from middleware skips the page** and lists it in the report, like an explicit stop from a loader (decision 0027).

## Why
- A form that can't post is broken, and the build can say so before anything is published.
- One flow at build time and at runtime is predictable (principle 10): an `auth` page is skipped, not published without its check.
- It matches how Nuxt renders pages at build time.

## Consequences
- `build` and `generate` run middleware, so middleware must cope with a request that has no cookies or user.
- The static build report gains two kinds of entries: left-out API routes, and pages skipped by middleware.
- Code generator and end-to-end tests cover actions in `generate`, middleware at build time and the report.

## Alternatives considered
See [RFC 0006](../rfcs/0006-phase-0-gaps.md): skipping pages with actions, or publishing them with a broken form; making API routes a build error, or leaving them out silently; running only loaders at build time.
