# 0011: A default adapter per project, with per-route overrides

**Status:** accepted, amended by [0020](0020-phase-plan.md) and [0038](0038-layouts-per-adapter-and-unmatched-routes.md)
**Date:** 2026-12-13
**Answers:** issue [#7](https://github.com/gowove/framework-design/issues/7)

## Context
A project might want a different renderer adapter on some routes, for example one live page using the LiveView-style adapter in an otherwise Vue app. Nuxt only has Vue, so it never faces this choice, but it does let each route choose how it renders through `routeRules` (server-rendered, static, cached or client-only).

## Decision
- **Each project has a default adapter.**
- **A route can override it** through its route rule, the same place where it chooses how it renders and is cached, as with Nuxt's `routeRules`.
- **Layouts belong to an adapter** (named per adapter, decision 0038). A route that overrides the adapter uses a layout written for that adapter, or no layout.
- **Shared values and loaders work the same with every adapter**, because they're part of the page contract, not the adapter.
- **Timing:** overrides are supported from phase 3, together with the other route rules. The first use is a Go templates page inside the Vue reference app, in phase 3; the LiveView-style adapter follows in phase 4 ([decision 0020](0020-phase-plan.md)).

## Why
- One project can use the right tool per page, for example the LiveView-style adapter for a live dashboard and the Vue adapter everywhere else.
- Putting the override in the route rule keeps one place for "how does this route render", like Nuxt's `routeRules`.
- The engine already only knows the contract, so a per-route choice doesn't add knowledge about any frontend to it.

## Consequences
- `dev` and `build` must handle several adapters' builds at once (for example Vite for the Vue adapter and the LiveView-style adapter's client).
- Every adapter must describe which layouts it can render, and the code generator must check that each route's layout matches its adapter.
- The engine's tests must cover projects with mixed adapters, and the reference app should include at least one overridden route once two adapters exist.
- Navigating between routes with different adapters is a full page load, not an in-app navigation.

## Alternatives considered
- **One adapter per project, with per-route adapters left for a later RFC:** simpler, but defers a need that the LiveView-style adapter is likely to create.
- **One adapter per project, permanently:** simplest, but closes the door.
