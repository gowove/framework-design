# Contract: module

**Status:** draft

## Purpose

Defines how a package extends the framework. The framework's own features (for example caching or auth helpers) should use this same contract.

## A module has

| Part | Description |
|---|---|
| Name | Unique, used in logs and in config |
| Setup | Runs once at startup. Receives the app and the module's typed config section ([decision 0023](../decisions/0023-config.md)). |
| Hooks | Optional. The lifecycle points it wants to act on. |

## What a module can do during setup

- Add routes, API routes, middleware and route rules
- Add pages and layouts (this is what makes layers possible)
- Register named route middleware
- Add hooks to the build and the code generator
- Register services that other code receives explicitly

## Lifecycle hooks (first draft)

| Hook | When it runs |
|---|---|
| Config loaded | After config is read, before anything starts |
| Routes generated | After the code generator has found all routes |
| Server starting | Before the server accepts requests |
| Request | At the start of each request (prefer server middleware) |
| Server stopping | During a graceful shutdown |
| Build | During `build` and `generate` |

## Rules

- Modules are registered explicitly. Nothing is discovered automatically at runtime. How their order is decided is still open (see below).
- A module must not depend on how another module is implemented, only on its published services.
- Setup errors stop startup with a clear message.

## Conformance suite

Every module must pass the module contract's conformance suite. It checks at least that setup runs once, that setup errors stop startup with a clear message, that hooks run at the right points, and that shutdown is clean.

## Layers

A layer is a module that brings along a whole app: pages, layouts, components and files embedded in the Go module. One project can extend another by adding it as a layer. Pages in the project override pages from a layer with the same path.

## Open questions

- Are hooks typed functions or named events? ([#5](https://github.com/SebbeJohansson/framework-design/issues/5), postponed to phase 3.) Leaning: one typed registration function per hook.
- How is module order decided? ([#6](https://github.com/SebbeJohansson/framework-design/issues/6), postponed to phase 3.) Leaning: registration order, plus modules declaring the modules they require; startup fails clearly if one is missing or out of order.
