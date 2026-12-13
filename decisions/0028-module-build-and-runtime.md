# 0028: Modules have a build part and a runtime part

**Status:** accepted
**Date:** 2026-12-13
**Related:** decisions 0003 and 0022; the [first fresh-eyes review](../reviews/0001-fresh-eyes-review.md) (finding 3.14)

## Context
The module contract said setup "runs once at startup", but also that modules can add pages and layouts, which need generated routes and TypeScript types at build time. It didn't say how both can be true.

How Nuxt does it: modules run at build time and can add pages (`extendPages`), components and types. Runtime code goes in plugins, which a module registers.

## Decision
A module has two parts. Either can be left out.
- **The build part** runs in the code generator, during `dev`, `build` and `generate`. It can:
  - add pages, layouts and API routes, which get generated routes and TypeScript types like the app's own
  - add route rules
  - act on build hooks, such as "Routes generated" and "Build"
- **The runtime part** runs once at startup. It can:
  - register services, middleware and shared values
  - act on runtime hooks, such as "Config loaded", "Server starting", "Request" and "Server stopping"
- Both parts receive the module's typed config section (decision 0023).
- **Services** are typed values a module's runtime part registers, such as a database pool, that the app and other modules receive explicitly. Nothing is looked up by name at runtime.

## Why
- It matches Nuxt's split between modules (build) and plugins (runtime), which Nuxt developers know.
- Pages added by modules get generated routes and types, so they're no different from the app's own (principle 4).
- Runtime work stays at startup, with no reflection (decision 0003).

## Consequences
- The module contract and its conformance suite cover both parts and which hooks belong to each.
- Layers (phase 4) are modules whose build part adds a whole app.
- A module author has to think about which part a feature belongs in. The docs give examples of each.

## Alternatives considered
- **Runtime only:** pages from modules would have no generated routes or types.
- **Build only:** one place, but harder for modules that need runtime decisions, such as connecting to a database.
