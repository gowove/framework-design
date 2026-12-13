# 0002: Vue through Inertia is the default adapter; LiveView-style is the experiment

**Status:** accepted, amended by [0007](0007-primary-audience.md) and [0011](0011-adapters-per-route.md)
**Date:** 2026-12-13

## Context
Several adapters are possible. Treating them all as equal from day one multiplies the work and splits the docs and the community.

## Decision
- **Vue + Inertia** is the default. The docs, examples and starter templates use it.
- **LiveView-style** is the second adapter, built once the contract has proven itself.
- **Go compiled to WebAssembly** is not on the roadmap.

> **Amended:** decision 0007 also makes the **Go templates adapter** an official adapter, for teams that want no JavaScript. It's built first, in phase 1, to prove the contract. So "second adapter" above means the second adapter after the default; there are three planned adapters in total. Decision 0011 lets a project override the default adapter per route.

## Why
- Vue + Inertia is familiar to Nuxt developers and is proven (Laravel uses it).
- LiveView-style is where a Go framework can offer something Nuxt can't, because goroutines make per-user server state cheap.
- One default keeps conventions strong (principles 1 and 10).

## Consequences
- Server-side rendering of Vue needs a Node process running alongside the Go binary.
- The contract has to be designed so that the LiveView adapter fits later.

## Alternatives considered
- **Several equal adapters from the start:** rejected, too much work too early.
- **Go templates with htmx only, as the default:** simpler, but loses Vue and feels less like Nuxt. Rejected as the *default*, not as an adapter: decision 0007 makes Go templates an official adapter.
