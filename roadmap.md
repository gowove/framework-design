# Roadmap

Each phase has a clear "done" definition. Don't start the next phase until the current one is done. **Tests come first in every phase** (see [testing.md](testing.md)): a phase's tests are written before its code.

## Phase 0: Design (now)
- Philosophy, architecture, the three contracts and the first decisions written down
- Testing strategy, performance budgets and the reference apps described
- Name decided
- Open questions in RFC 0001 answered, or deliberately postponed

**Done when:** someone who wasn't part of the discussions can read this repository and explain the project back.

## Phase 1: Tests, contract and engine
1. **Test setup first:**
   - CI that runs unit tests with the race detector, fuzz tests, end-to-end tests and benchmarks
   - The five-route reference app written as **end-to-end tests that fail**, before any framework code exists
   - Benchmarks and budgets prepared for route matching and rendering
2. The contract package, matching `contracts/`, together with its **conformance suite**
3. The engine: route matching, loaders, route middleware, server middleware, API routes, error handling
4. The Go templates adapter, in a first version that passes the conformance suite. It proves the contract and becomes the official no-JavaScript option later.
5. Lint check for the dependency rules

**Done when:**
- The five-route app runs on the engine alone and passes its end-to-end tests
- The Go templates adapter passes the conformance suite
- Contract and engine have at least 90% unit test coverage, and the race detector is clean
- Route matching meets its performance budget
- The first draft of the performance budgets has been confirmed or adjusted with real measurements

## Phase 2: Framework and Vue adapter
- Code generator, with golden-file tests: folders become routes, and props become TypeScript types
- CLI: `dev` (with hot reload), `build` (one binary)
- The Vue + Inertia adapter, including server-side rendering through Node. It must pass the conformance suite.
- Layouts and head handling
- Test helpers for apps built with the framework
- Docs written for Go first, plus a **"Coming from Nuxt"** guide that maps Nuxt concepts to ours
- The Nuxt version of the five-route app, for comparison

**Done when:**
- The five-route app's end-to-end tests pass in both `dev` and the built binary, on Chromium, Firefox and WebKit
- A Nuxt developer can build the same five-page app in under an hour, without reading the source
- A Go developer without Nuxt experience can build the same app in under an hour, and the code passes `go vet` and `staticcheck` without warnings
- The "Coming from Nuxt" guide covers every concept in the five-route app
- `build` produces a single binary within the size budget
- Startup time and code-generation time are within budget
- The first comparison with Nuxt has been measured and published

## Phase 3: Production features
- Route rules: cached (stale-while-revalidate), static, client-only, each with end-to-end tests
- The Go templates adapter made production-ready as the official no-JavaScript option
- `generate` for static sites
- The module system, its conformance suite and the first official modules
- The large reference app, and load tests on dedicated machines
- Release the engine as a standalone package

**Done when:** load tests on the reference apps run every night without breaking any budget.

## Phase 4: Experiments
- LiveView-style adapter, passing the conformance suite, load-tested with many concurrent users (the live reference app)
- Layers
- Split the contract and the engine into separate Go modules

## Not planned
- Go compiled to WebAssembly (see research)
- Compatibility with existing Nuxt projects
