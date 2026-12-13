# 0037: Static routes are prerendered at build, and unsupported route rules fail the build

**Status:** accepted
**Date:** 2026-12-13
**Answers:** [RFC 0004](../rfcs/0004-route-details.md)
**Related:** decisions 0011, 0015 and 0027; [second fresh-eyes review](../reviews/0002-fresh-eyes-review.md), finding 3.7

## Context
It wasn't said what a "static" route rule does in a running server, as opposed to `generate`, or what `generate` does with cached and client-only routes. Nor what happens when a route uses a rule its adapter doesn't support.

How Nuxt does it: `routeRules: { prerender: true }` renders the page during `nuxt build` and serves it as a file. `nuxt generate` prerenders every route; cached routes are prerendered like static ones, and client-only routes (`ssr: false`) become an empty shell. Nuxt only has Vue, so every rule is always supported.

## Decision

### The static rule
- **A static route is rendered during `build`** and **served from the binary as a file**. Its loaders run once, at build time, with empty shared values (as in decision 0015); none run at runtime.
- Build-time errors follow decision 0027: a failing static page is skipped and reported, and the fail-on-error flag makes it fail the build.

### `generate`
- `generate` renders **every route** to files:
  - **server-rendered and cached routes** become static pages
  - **client-only routes** become the adapter's empty shell, with their data saved as files, as for other static pages

### Unsupported route rules
- Adapters already declare which route rules they support (the renderer contract).
- **A route whose rule its adapter doesn't support is a build error**, naming the route, the rule and the adapter. For example, a client-only route on the Go templates adapter, which has no browser rendering.

## Why
- Prerendering at build matches Nuxt, and makes "static" mean the same thing in a running server and in `generate`.
- A build error is predictable (principle 10): nothing silently behaves differently from what the rule says.

## Consequences
- `build` runs loaders for static routes, so it can need network access to the APIs they call.
- The renderer contract's fallback note is extended: unsupported route rules are build errors.

## Alternatives considered
See [RFC 0004](../rfcs/0004-route-details.md): caching forever after the first request, or the static rule only for `generate`; falling back with a warning, or ignoring the rule.
