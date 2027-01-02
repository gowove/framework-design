# Contract: renderer

**Status:** accepted part by part, once each part is built and passes its conformance tests ([decision 0032](../decisions/0032-contract-parts.md)). Stable with v1 ([decision 0030](../decisions/0030-contract-lifecycle.md)). The phase 1 part is built in [`gowove/wove`](https://github.com/gowove/wove), and the Go templates adapter (`adapter/tmpl`) passes the conformance suite in `contract/conformance`.

| Part | Built in | Status |
|---|---|---|
| Rendering pages and errors, describing itself, mounting assets | Phase 1 (Go templates adapter) | **Accepted** |
| Running its own process (Node) | Phase 2 (Vue adapter) | Draft |
| Deferred loaders, partial reruns, writing redirects, action results | Phase 2 | Draft. The engine's side of deferred loaders and partial reruns is built; the adapter learns which loaders were deferred from `RenderedPage.Deferred`. Action results are built: the adapter writes `RenderedPage.Status` and gives the view `RenderedPage.Action`, and the Go templates adapter passes the suite's check |
| Static generation | Phase 3 | Draft |
| Per-route adapters | Phase 3 | Draft |
| HTML streaming | Phase 4 | Draft |

## Purpose

Defines what a renderer adapter must do. This lets the framework support several frontend technologies without the engine knowing about any of them.

## An adapter must

1. **Render a page:** take a page (see [page.md](page.md)), each named loader's `{ data, error }`, the shared values and, after a failed form action, the action's result, and write a complete response.
2. **Render an error:** take a status code and a message, and write an error response in its own style.
3. **Describe itself:** a name, the file extension of its views (or that its views are written in Go code), which route rules it supports, which layouts it can render, and which **optional features** it supports:
   - **deferred loaders:** fetching them in the browser after the first response ([decision 0014](../decisions/0014-deferred-loaders-and-partial-reruns.md))
   - **partial reruns:** asking the engine to rerun named loaders ([decision 0014](../decisions/0014-deferred-loaders-and-partial-reruns.md))
   - **static generation:** rendering pages to files at build time ([decision 0015](../decisions/0015-static-generation.md))
   - **writing redirects:** writing the redirect response itself instead of the engine, for example Inertia's in-app redirects ([decision 0021](../decisions/0021-caching-stops-and-redirects.md))
   - **HTML streaming:** later, phase 4

   When an adapter lacks a feature, the engine falls back: deferred loaders run as normal loaders, partial reruns load the whole page again, the engine writes redirects, and a build fails clearly if a static route uses an adapter that can't generate it. **Any route rule the adapter doesn't support is a build error** ([decision 0037](../decisions/0037-route-rules-in-practice.md)).
4. **Mount its assets:** tell the engine which extra routes it needs, such as a JavaScript bundle or a WebSocket endpoint.

## An adapter may

- Run its own process, such as a Node process for server-side rendering. It must start and stop with the app.
- Add hooks to the build, such as running Vite.
- Offer extra features that only it supports. These must be clearly marked as adapter-specific.

## An adapter must not

- Run loaders or middleware itself.
- Depend on the engine or on another adapter.
- Change loader data or shared values.

## Default and per-route adapters

Each project has a **default adapter**, and a route can **override** it through its route rule (from phase 3). Layouts belong to an adapter, so an overridden route uses a layout written for its adapter, or none. Navigating between routes with different adapters is a full page load. See [decisions/0011-adapters-per-route.md](../decisions/0011-adapters-per-route.md).

## Planned adapters

| Adapter | Status | Notes |
|---|---|---|
| Vue + Inertia | Default, phase 2 | Go sends the component name and props, and Vue renders. Server-side rendering needs Node on the host: the binary embeds the server bundle and starts Node itself, and server rendering can be turned off ([decision 0025](../decisions/0025-node-for-server-rendering.md)). Declares deferred loaders and partial reruns (Inertia's deferred props and partial reloads), and static generation from phase 3, when `generate` exists. |
| LiveView-style | Experiment, phase 4 | State lives on the server, updates travel over a WebSocket, and a tiny JS client applies HTML diffs. Doesn't declare static generation. |
| Go templates | Official, phase 1 (test use), production-ready in phase 3 | Fully server-rendered, no JavaScript required. The official option for teams that want no frontend build. Also the adapter used to prove the contract in phase 1. Declares static generation from phase 3, when `generate` exists; deferred loaders and partial reruns fall back. |

## Conformance suite

Every adapter must pass the contract's conformance suite before it counts as an adapter. The suite checks at least:
- a page renders, and every named loader's `{ data, error }` and every shared value arrive unchanged
- a loader error that isn't required reaches the view as an error value, and the page still renders
- error pages render with the right status code
- a page rendered again after a failed action receives the action's result, with status 422
- redirects are never rendered as pages, and, if the adapter writes redirects itself, they have the right status and target
- the adapter never runs loaders or middleware itself
- assets and extra routes are mounted as declared
- the adapter starts and stops cleanly, including any Node process
- for each optional feature the adapter declares: deferred loaders arrive after the first response, partial reruns update only the named loaders, and static generation produces correct pages and saved page data
- the declared features match what the adapter actually does
- an adapter declares a feature only once the engine and CLI support it, so the suite never tests something that can't run yet

The engine is tested by the **page contract's own conformance suite** (see [the page contract](page.md#conformance-suite)), not by this one.

The suite is published with the contract, so outside authors can run it too. See [testing.md](../testing.md).

## Open questions

None at the moment. Layouts per adapter are answered by [decision 0038](../decisions/0038-layouts-per-adapter-and-unmatched-routes.md): one file per adapter with the same name (`default.vue`, `default.html`).
