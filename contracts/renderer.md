# Contract: renderer

**Status:** draft

## Purpose

Defines what a renderer adapter must do. This lets the framework support several frontend technologies without the engine knowing about any of them.

## An adapter must

1. **Render a page:** take a page (see [page.md](page.md)) and its props, and write a complete response.
2. **Render an error:** take a status code and a message, and write an error response in its own style.
3. **Describe itself:** a name, and which route rules it supports (for example, whether it can produce static pages).
4. **Mount its assets:** tell the engine which extra routes it needs, such as a JavaScript bundle or a WebSocket endpoint.

## An adapter may

- Run its own process, such as a Node process for server-side rendering. It must start and stop with the app.
- Add hooks to the build, such as running Vite.
- Offer extra features that only it supports. These must be clearly marked as adapter-specific.

## An adapter must not

- Run loaders or middleware itself.
- Depend on the engine or on another adapter.
- Change props.

## Planned adapters

| Adapter | Status | Notes |
|---|---|---|
| Vue + Inertia | Default, phase 2 | Go sends the component name and props, and Vue renders. Server-side rendering needs a Node process. |
| LiveView-style | Experiment, phase 3 | State lives on the server, updates travel over a WebSocket, and a tiny JS client applies HTML diffs |
| Go templates | Maybe | Fully server-rendered, no JS required |

## Open questions

- Can one project use different adapters for different routes, or only one per project? (Start with one per project.)
- How does an adapter share layouts with the framework's layout convention?
- What is the minimum test suite every adapter must pass?
