# Contract: renderer

**Status:** draft

## Purpose

Defines what a renderer adapter must do. This lets the framework support several frontend technologies without the engine knowing about any of them.

## An adapter must

1. **Render a page:** take a page (see [page.md](page.md)), each named loader's `{ data, error }` and the shared values, and write a complete response.
2. **Render an error:** take a status code and a message, and write an error response in its own style.
3. **Describe itself:** a name, which route rules it supports (for example, whether it can produce static pages), and which layouts it can render.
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
| Vue + Inertia | Default, phase 2 | Go sends the component name and props, and Vue renders. Server-side rendering needs a Node process. |
| LiveView-style | Experiment, phase 3 | State lives on the server, updates travel over a WebSocket, and a tiny JS client applies HTML diffs |
| Go templates | Official, phase 1 (test use), production-ready in phase 3 | Fully server-rendered, no JavaScript required. The official option for teams that want no frontend build. Also the adapter used to prove the contract in phase 1. |

## Conformance suite

Every adapter must pass the contract's conformance suite before it counts as an adapter. The suite checks at least:
- a page renders, and every named loader's `{ data, error }` and every shared value arrive unchanged
- a loader error that isn't required reaches the view as an error value, and the page still renders
- error pages render with the right status code
- redirects are never rendered as pages
- the adapter never runs loaders or middleware itself
- assets and extra routes are mounted as declared
- the adapter starts and stops cleanly, including any Node process

The engine's own tests (not the adapter's) check that loaders run in parallel, that the outermost explicit stop wins, that a failed required loader gives an error page, that a panic gives a 500, that responses with loader errors aren't cached, and that duplicate shared-value names fail at startup.

The suite is published with the contract, so outside authors can run it too. See [testing.md](../testing.md).

## Open questions

- How does an adapter share layouts with the framework's layout convention?
