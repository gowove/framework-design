# 0011: A default adapter per project, with per-route overrides

**Status:** accepted
**Date:** 2026-12-13
**Answers:** issue #7

## Context
A project might want a different renderer adapter on some routes, for example one live page using `vy-live` in an otherwise `vy-vue` app. Nuxt only has Vue, so it never faces this choice, but it does let each route choose how it renders through `routeRules` (server-rendered, static, cached or client-only).

## Decision
- **Each project has a default adapter.**
- **A route can override it** through its route rule, the same place where it chooses how it renders and is cached, as with Nuxt's `routeRules`.
- **Layouts belong to an adapter.** A route that overrides the adapter uses a layout written for that adapter, or no layout.
- **Shared values and loaders work the same with every adapter**, because they're part of the page contract, not the adapter.
- **Timing:** overrides are supported from phase 3, together with the other route rules. The first real use is `vy-live` in phase 4.

## Why
- One project can use the right tool per page, for example `vy-live` for a live dashboard and `vy-vue` everywhere else.
- Putting the override in the route rule keeps one place for "how does this route render", like Nuxt's `routeRules`.
- The engine already only knows the contract, so a per-route choice doesn't add knowledge about any frontend to it.

## Consequences
- `dev` and `build` must handle several adapters' builds at once (for example Vite for `vy-vue` and the `vy-live` client).
- Every adapter must describe which layouts it can render, and the code generator must check that each route's layout matches its adapter.
- The engine's tests must cover projects with mixed adapters, and the reference app should include at least one overridden route once two adapters exist.
- Navigating between routes with different adapters is a full page load, not an in-app navigation.

## Alternatives considered
- **One adapter per project, with per-route adapters left for a later RFC:** simpler, but defers a need that `vy-live` is likely to create.
- **One adapter per project, permanently:** simplest, but closes the door.
