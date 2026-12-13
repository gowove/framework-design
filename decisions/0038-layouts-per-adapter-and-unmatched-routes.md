# 0038: Layouts per adapter share a name; unmatched URLs use the default adapter's error page

**Status:** accepted
**Date:** 2026-12-13
**Answers:** [RFC 0004](../rfcs/0004-route-details.md)
**Related:** decisions 0011 and 0022; [second fresh-eyes review](../reviews/0002-fresh-eyes-review.md), findings 3.9 and 3.10

## Context
Decision 0011 said a route that overrides the adapter uses "a layout written for that adapter", but not where that layout is. And nothing said who renders the 404 for a URL that matches no route. Nuxt only has Vue, so `layouts/default.vue` is the only kind of layout, and an unmatched URL shows `error.vue` at the project root.

## Decision

### Layouts
- Layouts sit together in `app/layouts/`, **one file per adapter with the same name**: `default.vue` for the Vue adapter, `default.html` for the Go templates adapter.
- A route uses **the layout with its adapter's extension**. If it's missing, that's a **build error**, unless the page opts out of layouts.
- A layout's Go declaration (its loaders) can be shared by its adapter versions, or written per version; the code generator checks that each view has at most one declaration (decision 0022).

### Unmatched URLs
- A URL that matches no route is rendered as a **404 by the project's default adapter**, as its error page.
- A project can **customise the error page** with `app/error.vue` (or `app/error.html` for the Go templates adapter), like Nuxt's `error.vue`. The same page is used for every error the default adapter renders.

## Why
- The same name with another extension is the same rule as pages (decision 0022): the extension says which adapter the file is for.
- One error page from the default adapter is predictable, and matches Nuxt's root `error.vue`.

## Consequences
- The renderer contract's open question about layouts is answered.
- Routes overriding the adapter render their own errors with their own adapter; only unmatched URLs always use the default adapter.

## Alternatives considered
See [RFC 0004](../rfcs/0004-route-details.md): a layout folder per adapter, or no layouts on overridden routes; a plain engine 404, or the nearest route's adapter.
