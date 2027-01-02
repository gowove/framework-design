# Testing strategy

**Rule: test first.** Every feature starts with its tests. Every feature must have unit, end-to-end and performance tests; the full list of test levels, including conformance, golden-file and integration tests, is below. Code is written to make those tests pass. A feature isn't done until all of its tests are green. See [decisions/0006-test-first.md](decisions/0006-test-first.md).

## Why
- The contract is the most important interface in the project. Tests are the only reliable proof that the engine and every adapter honour it.
- "Performant" is one of the values we took from Nuxt. Without performance tests, that's only a claim.
- Generated code is part of the developer experience, so it has to be tested as carefully as hand-written code.
- Tests are executable documentation, which helps both people and AI agents (principle 10).

## The levels

### 1. Unit tests
- Go's built-in `testing` package, with table-driven tests.
- **Always run with the race detector**, because the engine is concurrent.
- **Fuzz tests** (Go's built-in fuzzing) wherever input comes from outside: route matching, parameter parsing, page declarations, and the code generator's input files.
- **Coverage target:** 90% for the contract and the engine, 80% for everything else. Coverage is a signal, not a goal in itself.

### 2. Conformance tests
- **The contract comes with a test suite** that every implementation must pass:
  - the engine, against the page contract ([decision 0032](decisions/0032-contract-parts.md))
  - every renderer adapter (the Go templates adapter, the Vue adapter, the LiveView-style adapter and any adapter from the community)
  - every module, against the module contract
- An adapter that doesn't pass the conformance suite isn't an adapter.
- The suite is published together with the contract, so outside authors can run it too.

### 3. Code generator tests
- **Golden files:** for a set of example projects, the generated Go code and TypeScript types are compared against approved snapshots. They live in a `testdata/` folder next to the code generator and are refreshed with an `-update` flag. Any change to the output has to be reviewed and approved in the same pull request (see [decision 0018](decisions/0018-golden-files.md)).
- **Compile check:** generated code must compile and pass `go vet`, and the generated TypeScript must pass type checking.

### 4. Integration tests
- The engine and an adapter together, using in-memory HTTP requests (Go's `httptest`).
- Covers the request flow from start to finish: middleware, route rules, loader, adapter, response.

### 5. End-to-end tests
- **A real browser**, using Playwright, against the test projects (see below).
- Run against both `dev` and the binary produced by `build`, from phase 2. In phase 1 they run against the hand-wired reference app.
- **Tagged by phase and feature**, so each phase runs only the tests that should pass by then ([decision 0020](decisions/0020-phase-plan.md)). Tags look like `@phase1 @loaders`, and phase N runs every test tagged `@phase1` to `@phaseN` ([decision 0045](decisions/0045-shared-suite-tags-markup-and-pinning.md)).
- **Elements are found by accessible role and visible text**, with `data-testid` only as a fallback, so the same tests work against any adapter and also check accessibility.
- Run for every adapter.
- **Covers at least:**
  - first page load (server-rendered HTML is correct and complete)
  - the page becoming interactive in the browser (hydration), for adapters that render in the browser
  - navigating between pages
  - forms and actions
  - redirects from middleware (for example a protected page)
  - error pages (404 and 500)
  - API routes
  - hot reload in `dev`
  - deferred loaders arriving after the first response, and partial reruns updating only the named loaders
  - static builds: every page found by following links and parameter lists, and browser navigation working without a server
- **Browsers:** Chromium on every change; Firefox and WebKit nightly.

### 6. Performance tests

**Micro-benchmarks** (Go's built-in benchmarks):
- Route matching, rendering and props serialisation
- Measure time **and memory allocations**
- Compare against the previous version with `benchstat`

**Load tests** with **k6** (on the reference app and RealWorld; see [decision 0013](decisions/0013-load-testing-tool.md)):
- Throughput, and response times at p50, p95 and p99
- Memory use under load
- Concurrent users, especially for the LiveView-style adapter, where each user has server-side state
- The same k6 scripts run against both versions of the reference app, and k6 thresholds match the performance budgets

**Developer experience measurements:**
- Startup time of the built binary
- Binary size
- How fast the code generator reruns after a change in `dev`
- Time to the first page after `dev` starts

**Comparison with Nuxt** (see [decision 0017](decisions/0017-fair-nuxt-comparison.md)):
- The reference app built in Nuxt 4, measured the same way, with the same countries API and data. This is how we show whether we're actually faster, not just say so.
- Production builds on both sides, pinned versions (latest stable Nuxt 4, Node's long-term-support version), and the shared end-to-end suite passing against both first.
- Measured twice: **caching off** and **caching on** with the same route rules. Both results are always reported.
- The method, versions, hardware, scripts, country data and raw results are published, and Nuxt developers are invited to point out anything unfair.

## Performance budgets

Confirmed with measurements in phase 1 ([decision 0053](decisions/0053-performance-budgets.md), which answers [#15](https://github.com/gowove/framework-design/issues/15)). A change that breaks a budget fails CI.

| What | Budget |
|---|---|
| Matching a static route | Under 1 µs, with no memory allocations |
| Startup time of the built binary | Under 100 ms |
| Binary size (reference app) | Under 20 MB, not counting the Node process for server-side rendering |
| Rerunning the code generator for 100 pages | Under 200 ms (to be confirmed in phase 2, [#10](https://github.com/gowove/framework-design/issues/10)) |
| Throughput (load test, reference app) | At least 0.95× the Nuxt 4 version's, side by side on the same runner, as the median of 5 alternating rounds; enforced nightly ([decisions 0036](decisions/0036-load-test-budgets.md) and [0053](decisions/0053-performance-budgets.md)) |
| p95 latency (load test, reference app) | At most 1.05× the Nuxt 4 version's, measured the same way |
| Memory per instance (load test, reference app) | At most 0.9× the Nuxt 4 version's, measured the same way |
| Concurrent users (LiveView-style adapter) | A number of users with server-side state, at a p95 latency limit. Set in phase 4. |
| Slowdown between versions | No more than 10% on any benchmark without an approved explanation, checked only side by side: a pull request against its base, on the same runner ([decisions 0016](decisions/0016-performance-machines.md) and [0053](decisions/0053-performance-budgets.md)) |

## Test projects
Three projects, each in its own repositories (the reference app has three: the Nuxt 4 version, ours, and their shared tests), used across the test levels so that results describe the same thing. See [decisions/0008-test-projects.md](decisions/0008-test-projects.md).

| Project | What it exercises | When |
|---|---|---|
| **The reference app** | Simple content pages about every country, from an open dataset ([decision 0049](decisions/0049-countries-data-and-api.md)): static, dynamic and catch-all pages, layouts, head, route rules, about 250 pages. Built in Nuxt 4 **and** in our framework, with one shared end-to-end suite. | From phase 1 |
| **RealWorld** (*Conduit*) | Login, route middleware, forms, API routes, create/read/update/delete, and an informal comparison with other frameworks (the published Nuxt comparison uses the reference app) | Phase 2 |
| **Yggdrasil** | Real use: Sebastian Johansson's existing Go agent project (a Go backend with a custom Nuxt frontend), whose frontend is converted. Existing Go code plugging into the engine, and likely real-time updates for the LiveView-style adapter. | Phase 4 |

Supporting pieces:
- **A generated benchmark project** with 1,000+ pages and no external data, for code-generator speed and route matching at scale. It lives inside the framework repository.
- **A shared test repository** for the twin reference apps, `gowove/reference-tests`, with the shared end-to-end suite, the k6 scripts, the page spec and the **countries API**. The countries API serves pre-built answers from the open dataset mledoze/countries, pinned to a commit, so end-to-end and performance results never depend on an outside service ([decision 0049](decisions/0049-countries-data-and-api.md)). Both apps reach it through the `COUNTRIES_API_URL` setting, and pull a pinned, tagged release of the repository through a composite action (decisions [0045](decisions/0045-shared-suite-tags-markup-and-pinning.md) and [0050](decisions/0050-run-suite-action.md)). A short **page spec** in the same repository says what each page shows. One **shared stylesheet**, also released from it, keeps both apps' CSS identical ([decision 0051](decisions/0051-shared-stylesheet.md)).

## When the tests run

| When | What runs |
|---|---|
| Every pull request | Unit tests with the race detector, conformance, golden files, integration, end-to-end on Chromium, micro-benchmarks compared with the main branch |
| Every night | End-to-end on all browsers, load tests (from phase 1; RealWorld from phase 3), the Nuxt comparison (from phase 2) (less often while the framework repository is private, to stay within the free minutes) |
| Every release | Everything, with results published in the release notes |

Performance tests run on **GitHub's free hosted runners**. Because their CPUs are shared, comparisons run **side by side in the same job**, alternating several rounds, and results are reported as **ratios** (for example "2.3× faster"). Absolute numbers are indicative only. This is a stopgap: free runners are noisy, and the goal is to move to **dedicated machines** when funds or sponsors allow. See [decision 0016](decisions/0016-performance-machines.md) for the downsides.

Results from a **local machine** can be saved too, in `benchmarks/results/` in the framework repository. Each result points to a **machine profile** (hardware, OS, tool versions, power mode); any change to the setup means a new profile, and results are only compared within the same profile. Local results are labelled "local", never block a pull request, and are used to follow trends and double-check CI. See [decision 0019](decisions/0019-local-results.md).

## Testing for people who use the framework
Apps built with the framework should be easy to test too. The framework ships helpers to:
- call a loader directly with a fake request
- render a page in a test and inspect the result
- call an API route without starting a server
- run an end-to-end test against the app with one command

Which helpers ship is decided in phase 2 ([#12](https://github.com/gowove/framework-design/issues/12)). The current leaning is these four, plus one for partial reruns and deferred loaders.

## The definition of done
A feature is done when:
1. Its tests were written first and now pass
2. Unit, integration and end-to-end tests cover it
3. It's covered by the performance tests (load tests on a test project), it has micro-benchmarks if it's on a hot path, and no performance budget is broken
4. Conformance tests are updated if it touches a contract
