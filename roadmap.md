# Roadmap

Each phase has a clear "done" definition. Don't start the next phase until the current one is done.

## Phase 0: Design (now)
- Philosophy, architecture, the three contracts and the first decisions written down
- Name decided
- Open questions in RFC 0001 answered, or deliberately postponed

**Done when:** someone who wasn't part of the discussions can read this repository and explain the project back.

## Phase 1: Contract and engine
- The contract package, matching `contracts/`
- The engine: route matching, loaders, route middleware, server middleware, API routes, error handling
- A minimal adapter (Go templates) just to prove the contract works
- Lint check for the dependency rules

**Done when:** a small app with five routes (home, list, detail, an API route and a protected page) runs on the engine alone, without the framework.

## Phase 2: Framework and Vue adapter
- Code generator: folders become routes, and props become TypeScript types
- CLI: `dev` (with hot reload), `build` (one binary)
- The Vue + Inertia adapter, including server-side rendering through Node
- Layouts and head handling

**Done when:**
- A Nuxt developer can build the same five-page app in under an hour, without reading the source.
- `build` produces a single binary under 20 MB, not counting the Node process used for server-side rendering.

## Phase 3: Production features
- Route rules: cached (stale-while-revalidate), static, client-only
- `generate` for static sites
- The module system and the first official modules
- Release the engine as a standalone package

## Phase 4: Experiments
- LiveView-style adapter
- Layers
- Split the contract and the engine into separate Go modules

## Not planned
- Go compiled to WebAssembly (see research)
- Compatibility with existing Nuxt projects
