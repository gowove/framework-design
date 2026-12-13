# 0024: Forms use page actions

**Status:** accepted
**Date:** 2026-12-13
**Related:** decision 0022; the [first fresh-eyes review](../reviews/0001-fresh-eyes-review.md) (finding 3.2)

## Context
There was no contract for forms and mutations, but RealWorld (phase 2) needs login and create/update/delete.

How others do it:
- **Nuxt** has no form actions. A form is sent to an API route with `$fetch`, and the page's data is refreshed afterwards.
- **Inertia** (Laravel) posts the form to the page's URL. The server validates it and redirects back, with errors as a shared value.
- **SvelteKit and Remix** have "actions" on the page.

## Decision
- **A page can declare named actions** in its page declaration (decision 0022). A page with one action can leave out the name.
- **A form posts to the page's own URL**, naming the action (for example `?action=create`).
- **The request flow for an action:** server middleware, route middleware, then the action. Loaders don't run before the action.
- **The action receives typed form input**, decoded into a Go struct, and returns exactly one of:
  - **a redirect:** the usual result on success, with 303 See Other (post-redirect-get)
  - **validation errors:** typed errors per field, plus the submitted values. The page is then rendered again with status 422: its loaders run, and the action's result reaches the view as a typed value.
  - **an error page**
- **Cross-origin protection is on by default**, using the standard library's cross-origin protection (`http.CrossOriginProtection`, Go 1.25). It needs no token, so forms don't need a shared value.
- **Action responses are never cached.**
- **The code generator makes TypeScript types** for each action's input and errors.
- **It works with every adapter:** a plain HTML form with the Go templates adapter, with no JavaScript, and Inertia's forms with the Vue adapter.
- **Phase 2**, together with RealWorld.

## Why
- Forms work without JavaScript, which the Go templates adapter needs (decision 0007).
- Post-redirect-get is a proven pattern, and it's how Inertia already works.
- Errors come back as typed values, matching "errors are values" (decision 0010).
- Cross-origin protection without tokens keeps forms compatible with cached routes and apps without shared values (decision 0021).

## Consequences
- The page contract gets a new part (actions) and the renderer contract a new input (the action result).
- Nuxt developers meet a concept Nuxt doesn't have. The "Coming from Nuxt" guide explains it as "an API route that belongs to the page".
- The project needs Go 1.25 or later.
- API routes stay available for JavaScript-only mutations.

## Alternatives considered
- **API routes only, like Nuxt:** fewer concepts, but forms don't work with the Go templates adapter.
- **API routes now, actions decided in phase 3:** RealWorld would be built twice.
