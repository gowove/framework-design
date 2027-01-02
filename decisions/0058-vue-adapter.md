# 0058: How the Vue + Inertia adapter works

**Status:** accepted
**Date:** 2027-01-02
**Related:** [RFC 0017](../rfcs/0017-vue-adapter.md); decisions [0002](0002-vue-inertia-default-adapter.md), [0014](0014-deferred-loaders-and-partial-reruns.md), [0022](0022-writing-pages-and-api-routes.md), [0025](0025-node-for-server-rendering.md), [0048](0048-supply-chain-protections.md), [0055](0055-phase-2-answers.md) and [0056](0056-api-route-declarations.md)

## Context
RFC 0017 asked six questions before the default adapter could be built. The user accepted every recommendation.

## Decision
1. **Protocol:** the adapter speaks Inertia's own protocol, and the browser uses the official `@inertiajs/vue3` client. The adapter translates Inertia's partial-reload headers into the engine's partial rerun, and writes the answer as an Inertia page object.
2. **Reading loaders:** a typed composable, `useLoaders<'/countries/[code]'>()`, plus `useShared()`. Each loader arrives as `{ data, error }`.
3. **Browser code:** `wove prepare` writes it into `.wove/client/`, imported as `#wove`. There's no npm package. Vue, Vite and `@inertiajs/vue3` come from npm, pinned as decision 0048 requires.
4. **Vite's config:** the app's own `vite.config.ts`, with a `wove()` plugin next to `vue()`.
5. **Server rendering:** Inertia's standard server-rendering entry, started by the adapter on a random `127.0.0.1` port and called over HTTP. If Node is down or a render fails, the page is sent for rendering in the browser, and the error is logged (and shown in `wove dev`).
6. **Typed fetch helper:** `$api('GET /api/countries/[code]', { params: { code: 'swe' } })`, typed from the generated `APIRoutes`. Errors come back as `{ data, error }`.

The details RFC 0017 lists under "Details that follow either way" apply as written.

## Why
See RFC 0017: Inertia is proven and familiar; the composable needs no compiler support; generated browser code can't drift from the Go version; a visible Vite config follows principle 2; Inertia's own server rendering is what Laravel uses; the fetch helper's key is exactly the generated route key.

## Consequences
- The renderer contract's draft parts for running a process (Node) and for partial reruns are built with this adapter.
- The code generator writes `.wove/client/` along with `.wove/types/`.
