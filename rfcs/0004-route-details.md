# RFC 0004: Static routes, unsupported route rules, layouts per adapter, unmatched routes, and build settings from the environment

**Status:** accepted. Recorded in decisions [0037](../decisions/0037-route-rules-in-practice.md), [0038](../decisions/0038-layouts-per-adapter-and-unmatched-routes.md) and [0039](../decisions/0039-build-settings-from-environment.md).

## Summary
Answers the route details from the [second fresh-eyes review](../reviews/0002-fresh-eyes-review.md): what a static route rule does in a running server and what `generate` does with cached and client-only routes (3.7), route rules an adapter doesn't support (3.7), where layouts for overridden routes live (3.9), who renders the 404 for an unmatched URL (3.10), and whether environment variables override build settings (4.9).

## Motivation
Without these answers, phase 3 can't build route rules, overrides and `generate` consistently, and phase 2 can't say how config is read at build time.

## Proposal

| Question | How Nuxt does it | Options | Recommended |
|---|---|---|---|
| **Static route rule** | `prerender: true` renders the page during `nuxt build` and serves it as a file; `nuxt generate` prerenders every route, client-only routes become an empty shell | Prerender at build; cache forever after the first request; only for `generate` | **Prerender at build** |
| **Unsupported route rule** | Only Vue, so every rule is supported | Build error; fall back with a warning; ignore | **Build error** |
| **Layouts for overridden routes** | Only Vue: `layouts/default.vue` | Same name, other extension (`default.vue`, `default.html`); a folder per adapter; no layouts on overrides | **Same name, other extension** |
| **404 for an unmatched URL** | `error.vue` at the project root | The default adapter's error page, customisable with `app/error.vue` or `app/error.html`; a plain engine 404; the nearest route's adapter | **The default adapter's error page** |
| **Environment overrides for build settings** | `nuxt.config` is read at build time; `runtimeConfig` is overridden at startup | At build time only; not at all; at build time and at runtime | **At build time only** |

## Principles affected
- 5 (Every route chooses how it renders): the static rule is defined in a running server too.
- 10 (Predictable): unsupported rules fail the build instead of behaving differently.

## Testing impact
- End-to-end tests for static routes in a built binary, and for the custom error page.
- Code generator tests for unsupported rules and missing layouts.
- Renderer conformance: layouts are chosen by the adapter's extension.

## Alternatives
See the table above.

## Open questions
None.

## Outcome
Accepted as recommended on all five points.
