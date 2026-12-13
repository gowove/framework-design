# Contract: module

**Status:** accepted part by part, once each part is built and passes its conformance tests ([decision 0032](../decisions/0032-contract-parts.md)). Stable with v1 ([decision 0030](../decisions/0030-contract-lifecycle.md)).

| Part | Built in | Status |
|---|---|---|
| Build part, runtime part, hooks, services, config sections | Phase 3 | Draft |
| Layers | Phase 4 | Draft |

## Purpose

Defines how a package extends the framework. The framework's own features (for example auth helpers) should use this same contract. Engine features such as routing, caching and storage are part of the engine, not modules.

## A module has

| Part | Description |
|---|---|
| Name | Unique, used in logs and in config |
| Build part | Optional. Runs in the code generator's build program ([decision 0031](../decisions/0031-code-generator-reads-go.md)), during `dev`, `build` and `generate` ([decision 0028](../decisions/0028-module-build-and-runtime.md)). |
| Runtime part | Optional. Runs once at startup. |
| Config | Both parts receive the module's typed config section ([decision 0023](../decisions/0023-config.md)). |
| Hooks | Optional. The lifecycle points it wants to act on. |

## What a module can do

**In its build part:**
- Add pages, layouts and API routes, which get generated routes and TypeScript types like the app's own (this is what makes layers possible)
- Add route rules
- Act on build hooks

**In its runtime part:**
- Register server middleware and named route middleware
- Register shared values
- Register **services**: typed values, such as a database pool, that the app and other modules receive explicitly
- Act on runtime hooks

## Lifecycle hooks (first draft)

| Hook | Part | When it runs |
|---|---|---|
| Config loaded | Runtime | After config is read and validated, before anything starts |
| Routes generated | Build | After the code generator has found all routes |
| Build | Build | During `build` and `generate` |
| Server starting | Runtime | Before the server accepts requests |
| Request | Runtime | At the start of each request (prefer server middleware) |
| Server stopping | Runtime | During a graceful shutdown |

## Rules

- Modules are registered explicitly, in the **modules list in config**; its order is the registration order ([decision 0031](../decisions/0031-code-generator-reads-go.md)). Nothing is discovered automatically. How order conflicts are handled is still open (see below).
- A module may depend on the contract, the engine and the modules it declares as required, never on the framework layer or an adapter ([decision 0033](../decisions/0033-module-dependencies.md)).
- A module must not depend on how another module is implemented, only on its published services.
- Setup errors stop startup with a clear message.

## Conformance suite

Every module must pass the module contract's conformance suite. It checks at least that the build part and the runtime part each run once in the right place, that setup errors stop startup with a clear message, that hooks run at the right points, and that shutdown is clean.

## Layers

A layer is a module that brings along a whole app: pages, layouts, components and files embedded in the Go module. One project can extend another by adding it as a layer. Pages in the project override pages from a layer with the same path.

## Open questions

- Are hooks typed functions or named events? ([#5](https://github.com/SebbeJohansson/framework-design/issues/5), postponed to phase 3.) Leaning: one typed registration function per hook.
- How is module order decided? ([#6](https://github.com/SebbeJohansson/framework-design/issues/6), postponed to phase 3.) Leaning: registration order, plus modules declaring the modules they require; startup fails clearly if one is missing or out of order.
