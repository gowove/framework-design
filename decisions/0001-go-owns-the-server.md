# 0001: Go owns the server; the browser is handled by an adapter

**Status:** accepted
**Date:** 2026-12-13

## Context
Nuxt runs the same code on the server and in the browser. Go can't do this cheaply: Go compiled to WebAssembly produces files of several megabytes, starts slowly and reaches the page only through a JavaScript bridge.

## Decision
Go handles everything on the server. The browser side is handled by a renderer adapter, behind a stable contract.

## Why
- Principle 3: Go owns the server; the browser is a choice.
- Laravel Go made the same choice and supports Vue and React through Inertia.
- See [research/go-in-the-browser.md](../research/go-in-the-browser.md).

## Consequences
- We give up writing one piece of code that runs on both sides.
- The renderer contract becomes the most important interface in the project.
- Type safety across the boundary depends on generating TypeScript types.

## Alternatives considered
- **Go compiled to WebAssembly:** too large and slow to start, and earlier projects (Vugu, Vecty) stalled.
- **Running Vue inside Go through an embedded JS engine:** slow and fragile.
