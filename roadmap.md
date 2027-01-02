# Roadmap

Each phase has a clear "done" definition. Don't start the next phase until the current one is done. **Tests come first in every phase** (see [testing.md](testing.md)): a phase's tests are written before its code.

## Phase 0: Design (done, 2026-12-13)
- Philosophy, architecture, the three contracts and the first decisions written down ✅
- Testing strategy, performance budgets and the test projects described ✅
- Name decided: **Wove** (decision 0005) ✅
- GitHub organization created under that name (`gowove`), and this repository moved into it ✅
- Open questions in RFC 0001 answered, or deliberately postponed (postponed questions carry the `postponed` label and their phase's milestone) ✅

**Done when:** all items above are complete, and someone who wasn't part of the discussions can read this repository and explain the project back.

✅ Confirmed by the [third fresh-eyes review](reviews/0003-fresh-eyes-review.md).

## Phase 1: Tests, contract and engine (done except testers, 2026-12-13 to 2027-01-02)
Starts when phase 0 is done. The name and the organization had to exist first, because the repositories' names become import paths.

1. **Test setup first:**
   - CI that runs unit tests with the race detector, fuzz tests, end-to-end tests and benchmarks
   - The shared test repository for the twin reference apps, `gowove/reference-tests` (decisions [0026](decisions/0026-shared-test-repository.md) and [0040](decisions/0040-repositories.md)), with the shared end-to-end suite and recorded API responses written first, as **tests that fail** before any framework code exists. Each test is **tagged with the phase and feature it needs**, and each phase runs only the tags that should pass by then ([decision 0020](decisions/0020-phase-plan.md)).
   - The Nuxt 4 version of the reference app, so the whole shared suite is proven against a known-good implementation
   - Benchmarks and budgets prepared for route matching and rendering
   - **Load-test tooling:** k6 on free runners with side-by-side runs ([decision 0016](decisions/0016-performance-machines.md)), and a simple way to run benchmarks locally and save the results with a machine profile ([decision 0019](decisions/0019-local-results.md))
2. The contract package, matching `contracts/`, together with its **conformance suite**
3. The engine: route matching, loaders, layouts with their loaders, route middleware, server middleware, shared values, in-memory storage, API routes, error handling ([decision 0034](decisions/0034-feature-schedule.md))
4. The Go templates adapter, in a first version that passes the conformance suite. It proves the contract and becomes the official no-JavaScript option later. Head is limited to the page title in this phase.
5. Lint check for the dependency rules
6. Pages written as page declarations ([decision 0022](decisions/0022-writing-pages-and-api-routes.md)), even though they're registered by hand in this phase. **Trying the file structure on the reference app comes first**, and [decision 0022](decisions/0022-writing-pages-and-api-routes.md) is revisited if it doesn't feel right. ✅ Tried in `gowove/reference-wove`: the structure holds up and decision 0022 stays. The trial found one gap, how a plain-value declaration's loaders reach their dependencies, answered by [decision 0054](decisions/0054-loader-dependencies.md).

There's no code generator or CLI yet, so the reference app's pages are **registered by hand** in a small `main.go` and run with `go run`. The Go templates are **read from disk** at runtime, which accepts names like `[code].html` ([decision 0034](decisions/0034-feature-schedule.md)).

**Done when:**
- The reference app's first pages (home, all countries, one country, 404) run on the engine with the Go templates adapter, registered by hand, and pass the shared end-to-end tests tagged for phase 1 ✅
- API routes and middleware are covered by the engine's integration tests ✅
- The Go templates adapter passes the conformance suite ✅
- The parts of the page and renderer contracts built in phase 1 are marked **accepted**, after passing their conformance suites ([decision 0032](decisions/0032-contract-parts.md)) ✅
- Contract and engine have at least 90% unit test coverage, and the race detector is clean ✅
- The dependency lint check runs in CI and fails on a forbidden import ✅
- In-memory storage is covered by the engine's integration tests ✅
- Route matching meets its performance budget ✅
- Load tests run side by side on free runners against the Nuxt 4 reference app and our first pages, and local results can be saved with a machine profile ✅
- The first draft of the performance budgets, including the load-test ratios against Nuxt ([decision 0036](decisions/0036-load-test-budgets.md)), has been confirmed or adjusted with real measurements, which answers [#15](https://github.com/gowove/framework-design/issues/15) ✅
- Testers for phase 2's success tests are identified (at least one Nuxt developer and one Go developer without Nuxt experience), which answers [#2](https://github.com/gowove/framework-design/issues/2)

## Phase 2: Framework and Vue adapter (now, from 2027-01-02)

Started before phase 1's last check, the testers for phase 2's success tests ([#2](https://github.com/gowove/framework-design/issues/2)), by Sebastian Johansson's choice: the testers are only needed for the success tests at the end of phase 2.

- Code generator, with golden-file tests: folders become routes, and props become TypeScript types. *Started:* pages, layouts and API routes ([decision 0056](decisions/0056-api-route-declarations.md)), with the TypeScript types of loaders and API routes, and `wove prepare`, used by `gowove/reference-wove`; the view files are packed into the generated code, so the app is one binary. Still to come: shared values' types, and the typed fetch helper, which comes with the Vue adapter's browser code
- ✅ The generated benchmark project (1,000+ pages), for code-generator speed and route matching at scale: in `internal/benchproject`. With 100 pages, a view change updates the routes in about 2 ms (budget 200 ms) and a full run takes about 0.75 s (budget 2 s); matching among 1,000 routes stays under 200 ns. CI checks the budgets
- CLI: `dev` (with hot reload), `build` (one binary), and `prepare`, which regenerates code after a fresh clone ([decision 0043](decisions/0043-generated-code-and-config-names.md)). *Started:* `prepare`, and `dev` on one port, which regenerates, rebuilds and restarts the app on every change and reloads the browser; build errors show in the browser. Vite joins `dev` with the Vue adapter. `build` regenerates the code and builds one binary
- The Vue + Inertia adapter, including server-side rendering through Node. It must pass the conformance suite.
- Head handling (layouts arrive in phase 1)
- The `add` command ([decision 0034](decisions/0034-feature-schedule.md))
- Page declarations read by the code generator, and typed API handlers with generated TypeScript types and a typed fetch helper ([decision 0022](decisions/0022-writing-pages-and-api-routes.md))
- ✅ Typed config with environment overrides ([decision 0023](decisions/0023-config.md)): `config/config.go` ([decision 0057](decisions/0057-config-package.md)), with the loader generated by `wove prepare`; used by `gowove/reference-wove`
- Page actions for forms, with cross-origin protection ([decision 0024](decisions/0024-page-actions.md)). *Built* in the engine, the Go templates adapter, the code generator (TypeScript types) and `wovetest`; Inertia's forms come with the Vue adapter, and RealWorld will use them
- Deferred loaders and partial reruns, supported by the Vue adapter
- Test helpers for apps built with the framework
- Docs written for Go first, plus a **"Coming from Nuxt"** guide that maps Nuxt concepts to ours
- The reference app in our framework, with every page except route-rule behaviour (that waits for phase 3)
- RealWorld (*Conduit*) in our framework, in its own repository

**Done when:**
- The reference app passes the shared end-to-end tests tagged for phase 2, in both `dev` and the built binary, on Chromium, Firefox and WebKit. Only the tests for route-rule behaviour (caching, static and client-only) are left for phase 3.
- RealWorld passes the RealWorld project's own tests, with its forms written as page actions and its API as typed handlers
- A missing or invalid config value stops startup with a clear message
- Head works in the reference app, and deferred loaders and partial reruns pass the Vue adapter's conformance suite
- The test helpers are used by the reference app's and RealWorld's own tests
- A Nuxt developer can build the reference app (the pages tagged for phase 2, with the Vue adapter) in under an hour, without reading the source
- A Go developer without Nuxt experience can build the same pages in under an hour, and the code passes `go vet` and `staticcheck` without warnings
- The "Coming from Nuxt" guide covers every concept in the reference app
- `add` creates a page, an API route and a module that build and run without changes
- `build` produces a single binary within the size budget; it starts Node itself for Vue server rendering, and runs without Node when server rendering is off ([decision 0025](decisions/0025-node-for-server-rendering.md))
- Startup time and code-generation time are within budget
- A **first, preliminary comparison with Nuxt, with caching off**, has been measured and published. It's labelled preliminary, because the caching-on half needs route rules (phase 3).
- The parts of the page and renderer contracts built in phase 2 are marked **accepted**
- The postponed questions [#10](https://github.com/gowove/framework-design/issues/10) (code-generation speed), [#11](https://github.com/gowove/framework-design/issues/11) (running Go and Vite together) and [#12](https://github.com/gowove/framework-design/issues/12) (test helpers) are answered ✅ [decision 0055](decisions/0055-phase-2-answers.md)

## Phase 3: Production features
- Route rules: cached (stale-while-revalidate), static (prerendered during `build`), client-only, and per-route adapter overrides, each with end-to-end tests; unsupported rules are build errors ([decision 0037](decisions/0037-route-rules-in-practice.md))
- The full reference app, including its route-rule pages, and its first overridden route: a page rendered by the Go templates adapter inside the Vue app
- The Go templates adapter made production-ready as the official no-JavaScript option
- `generate` for static sites: following links plus explicit parameter lists, for adapters that declare support
- The module system, its conformance suite and the first official modules
- Nightly load tests on RealWorld, next to the reference app
- Background tasks (marked experimental) and other storage backends ([decision 0034](decisions/0034-feature-schedule.md))
- The engine documented for **standalone use**: its own docs and an example of using it without the framework, from the same Go module

**Done when:**
- The reference app passes the whole shared end-to-end suite, just like the Nuxt 4 version, including one overridden route
- The full comparison with Nuxt, caching off and on, has been measured and published ([decision 0017](decisions/0017-fair-nuxt-comparison.md))
- `generate` builds the reference app as a static site with an empty report (its deliberate 404 and 500 test pages aren't linked, so they aren't crawled), using the fail-on-error flag ([decision 0027](decisions/0027-static-build-errors.md)), and the Go templates adapter and the Vue adapter pass the static-generation part of the conformance suite
- The Go templates adapter can render every page of the reference app except the client-only Search page (it has no browser rendering), tested through route overrides
- The module system passes its conformance suite, with both its build part and its runtime part ([decision 0028](decisions/0028-module-build-and-runtime.md)), and at least one official module uses it; the module contract's phase 3 parts, and the page and renderer parts built in phase 3, are marked **accepted**
- Load tests on the reference app and RealWorld run every night without breaking any budget
- The engine's standalone example runs and is covered by tests
- Background tasks, designed in their own RFC, run in the reference app or RealWorld and are covered by tests, marked experimental
- At least one storage backend besides memory passes the same storage tests as the in-memory one
- v1 is released
- The postponed questions [#5](https://github.com/gowove/framework-design/issues/5) (typed hooks) and [#6](https://github.com/gowove/framework-design/issues/6) (module order) are answered

## v1
Released when phase 3 is done. Every contract part built so far becomes **stable**, under Go's compatibility promise. Phase 4 ships as 1.x releases, with its features marked experimental until proven ([decision 0035](decisions/0035-v1.md)).

## Phase 4: Experiments
- LiveView-style adapter, passing the conformance suite, load-tested with many concurrent users, and used on at least one overridden route in the reference app
- **Yggdrasil:** convert its Nuxt frontend to our framework, the first real-world use, and the source for real-time testing with the LiveView-style adapter
- HTML streaming as an optional adapter feature, for deferred loaders only
- Layers
- These features ship in 1.x releases, marked experimental until proven
- Optional single-file pages: Go code in a `<server lang="go">` block inside the view file, with a language server for editor support ([decision 0022](decisions/0022-writing-pages-and-api-routes.md))
- Split the contract and the engine into separate Go modules

**Done when:**
- The LiveView-style adapter passes the conformance suite, meets its load-test budget with many concurrent users, and renders at least one overridden route in the reference app
- Yggdrasil runs on our framework in real use, and its old Nuxt frontend is retired
- HTML streaming passes the conformance suite for at least one adapter that declares it
- One project extends another as a layer, covered by end-to-end tests
- A page with a `<server>` block works like one with a separate Go file, with autocomplete and errors in the editor
- The contract and the engine are separate Go modules with tagged releases

## Not planned
- Go compiled to WebAssembly (see [research/go-in-the-browser.md](research/go-in-the-browser.md))
- Compatibility with existing Nuxt projects
