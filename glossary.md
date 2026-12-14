# Glossary

Use these words with these meanings, in docs, code and conversations.

| Term | Meaning |
|---|---|
| **Framework** | The thin glue layer: conventions, defaults, the code generator and the CLI. Depends on everything else. |
| **Engine** | The standalone server package, our equivalent of Nitro: handlers, middleware, caching, storage, background tasks and per-route rules. Works with any `net/http` app. |
| **Contract** | The small, stable package that defines what a page is, what a renderer must do and what a module is. Everything depends on it; it depends on nothing. |
| **Adapter** (renderer adapter) | A package that implements the renderer contract for one frontend technology. There are three planned: the **Go templates adapter**, the **Vue adapter** and the **LiveView-style adapter**. |
| **Page** | A route that produces a view. It's made of a view file (which decides the route) and, optionally, a page declaration with its named loaders and other settings (see [contracts/page.md](contracts/page.md)). |
| **Loader** (named loader) | A server-side function on a page or layout that returns one named piece of typed data, an error, an error page or a redirect. All loaders for a request run in parallel. |
| **Required loader** | A loader whose failure turns into an error page instead of an error value |
| **Deferred loader** | A loader left out of the first response and fetched by the browser straight afterwards. It can only return data or an error. |
| **Partial rerun** | A request to rerun only some named loaders of the current page, for example after a filter changes |
| **Static generation** | Rendering pages to files at build time. Pages are found by following links, plus explicit parameter lists. |
| **Explicit stop** | An error page or redirect returned by a loader. When several things stop a page, one fixed ranking decides (see [decision 0021](decisions/0021-caching-stops-and-redirects.md)). |
| **Shared value** | Named, typed data added to every page, such as the logged-in user. Registered once for the whole app; each generates its own TypeScript type. |
| **Props** | The data an adapter hands to the view: each named loader's `{ data, error }` plus the shared values. They generate TypeScript types. |
| **Layout** | A wrapper shared by several pages. |
| **API route** | A handler that returns data (usually JSON), not a view. Lives in `server/api/`. |
| **Route middleware** | Named logic that runs before a page, such as `auth`. It can let the request continue, redirect it or return an error. |
| **Server middleware** | Standard `net/http` middleware that runs on every request. |
| **Static route** | A route rule: the page is rendered during `build` and served from the binary as a file; its loaders don't run at runtime ([decision 0037](decisions/0037-route-rules-in-practice.md)). |
| **Error page** | The page an adapter renders for errors; for unmatched URLs, the default adapter's, customisable with `app/error.vue` ([decision 0038](decisions/0038-layouts-per-adapter-and-unmatched-routes.md)). |
| **Route rule** | A per-route setting for rendering and caching (server-rendered, static, cached or client-only), and optionally which adapter renders the route instead of the project's default. |
| **Module** | A Go package that extends the framework through a setup function and hooks. Not the same as a **Go module**, Go's unit of versioning; always write "Go module" for that. |
| **Hook** | A named, typed point in the lifecycle where a module can add behavior. |
| **Layer** | A module whose build part adds a whole app (pages, layouts and files), packaged as a Go module, so another app can extend it. Phase 4. |
| **Generated code** | Go code in `internal/wovegen/` and TypeScript types in `.wove/types/`, written by the code generator. Readable, never edited by hand, and not committed; `wove prepare` regenerates them after a fresh clone ([decision 0043](decisions/0043-generated-code-and-config-names.md)). |
| **Conformance suite** | The test suite that ships with a contract. The engine must pass the page contract's suite, every adapter the renderer contract's, and every module the module contract's. |
| **Reference app** | The simple content app (country data from an open dataset) built in both Nuxt 4 and our framework, with one shared end-to-end suite. See [decision 0008](decisions/0008-test-projects.md). |
| **Twin app** | The same app built in two frameworks and tested with the same suite. The reference app is our twin app. |
| **Fixture** | Prepared data used in tests instead of a live service, such as the countries API's built answers |
| **Countries API** | The small server in `gowove/reference-tests` that serves both reference apps pre-built answers from the open dataset mledoze/countries, in tests and when they run for real ([decision 0049](decisions/0049-countries-data-and-api.md)) |
| **Page spec** | The short written description of each reference-app page (URL, what it shows, which fields) that the shared suite tests ([decision 0045](decisions/0045-shared-suite-tags-markup-and-pinning.md)) |
| **Golden file** | An approved snapshot of generated output. Tests compare new output against it. |
| **Performance budget** | A measured limit (time, memory, size) that CI enforces |
| **Go templates adapter** | The official adapter with no JavaScript, built on Go's `html/template`. Built first, in phase 1, to prove the contract. |
| **Vue adapter** | The default adapter: Vue through Inertia, with server-side rendering through Node. Phase 2. |
| **LiveView-style adapter** | The experimental, server-driven adapter: the server keeps per-user state and sends updates over a live connection. Phase 4. |
| **Default adapter** | The adapter a project uses for every route unless a route rule overrides it |
| **Optional adapter feature** | A feature an adapter declares it supports, such as deferred loaders, partial reruns, writing redirects or static generation. The engine falls back when it's missing. Layouts aren't optional features: a missing layout is a build error ([decision 0038](decisions/0038-layouts-per-adapter-and-unmatched-routes.md)). |
| **Inertia** | A protocol, from the Laravel world, where the server sends a component name and props and a frontend framework (here Vue) renders them, without a separate API |
| **Hydration** | The browser taking over server-rendered HTML and making it interactive |
| **Stale-while-revalidate** | A caching rule: serve the cached response straight away, and refresh it in the background |
| **Smoke test** | A quick check that something works at all |
| **Machine profile** | A file describing one benchmark setup (hardware, OS, tool versions, power mode). Results are only compared within the same profile. See [decision 0019](decisions/0019-local-results.md). |
| **Page declaration** | A typed Go value that points to a page's view and holds its loaders, layout, middleware, actions, route rule, head and parameter list. Lives in an ordinary Go file with any name. See [decision 0022](decisions/0022-writing-pages-and-api-routes.md). |
| **Dynamic segment** | A part of a route that matches any value, written `[code]` as in Nuxt. A catch-all is `[...slug]`. Brackets appear in view file names and strings, never in Go file or folder names. |
| **Action** | A named handler on a page for form posts. Returns a redirect, validation errors or an error page. See [decision 0024](decisions/0024-page-actions.md). |
| **Config** | The app's typed Go struct of settings, with environment overrides. Each module has its own section. See [decision 0023](decisions/0023-config.md). |
| **Client-only** | A route rule: the view isn't rendered on the server. Loaders still run on the server, and their data is sent with the adapter's empty shell; the browser renders the page. Like Nuxt's `ssr: false`. Only adapters that render in the browser support it. |
| **Service** | A typed value, such as a database pool, that a module's runtime part registers and the app and other modules receive explicitly. See [decision 0028](decisions/0028-module-build-and-runtime.md). |
| **`add`** | The CLI command that creates files from templates (a page, an API route, a module), like `nuxi add`. |
| **RFC** | A written proposal for a decision, in `rfcs/`. Every decision starts as one ([decision 0029](decisions/0029-rfcs-for-every-decision.md)). |
| **Contract status** | Draft (until proven by a real implementation), accepted (changes need an RFC that covers the conformance suite), stable (from v1, no breaking changes). See [decision 0030](decisions/0030-contract-lifecycle.md). |
| **View** (view file) | The file an adapter renders for a page, such as `[code].vue` or `[code].html`. In `app/pages/`, it decides the route. Older text calls it the component. |
| **Declared order** | The order of the loaders in a page declaration. It decides which stop wins when two of the same kind stop a page ([decision 0021](decisions/0021-caching-stops-and-redirects.md)). |
| **Parameter list** | The parameters a dynamic page lists for static generation, when no link reaches them ([decision 0015](decisions/0015-static-generation.md)) |
| **Head** | A page's title and meta tags: fixed, or a function of its loaders' results |
| **Storage** | The engine's key-value storage, used by the cache. In memory by default. |
| **Background task** | Work the engine runs outside a request, such as a scheduled job. Phase 3, experimental; designed in its own RFC ([decision 0034](decisions/0034-feature-schedule.md)). |
| **Static build report** | The list of skipped pages, bad links and left-out API routes at the end of `generate`. With the fail-on-error flag, a non-empty report fails the build ([decision 0027](decisions/0027-static-build-errors.md), [decision 0042](decisions/0042-generate-without-a-server.md)). |
| **RealWorld** | The *Conduit* app from the RealWorld project, a well-known benchmark app with login and forms. A test project ([decision 0008](decisions/0008-test-projects.md)). |
| **Yggdrasil** | Sebastian Johansson's existing Go agent project with a custom Nuxt frontend, converted to our framework in phase 4. A test project ([decision 0008](decisions/0008-test-projects.md)). |
| **Phase** | One step of the roadmap (0 to 4). A phase starts when the previous one's "done when" is met. |
| **Build program** | A small program the code generator writes and runs to execute module build parts and build settings. Rebuilt only when the modules list or config changes ([decision 0031](decisions/0031-code-generator-reads-go.md)). |
| **v1** | The first stable release, after phase 3. Contract parts built by then become stable ([decision 0035](decisions/0035-v1.md)). |
| **Experimental** | A feature released after v1 that may still change; its contract parts aren't stable yet. |
| **Build part** | The part of a module that runs in the code generator, during `dev`, `build` and `generate`. See [decision 0028](decisions/0028-module-build-and-runtime.md). |
| **Runtime part** | The part of a module that runs once at startup, and registers services, middleware and hooks. See [decision 0028](decisions/0028-module-build-and-runtime.md). |
| **Build setting** | A config field read when the code generator and `build` run, such as the default adapter. Fixed in the binary ([decision 0039](decisions/0039-build-settings-from-environment.md)). |
| **Runtime value** | A config field read at startup, which environment variables can override then ([decision 0039](decisions/0039-build-settings-from-environment.md)). |
| **Empty shell** | The HTML an adapter sends for a client-only route: the page's frame and data, without the rendered view. |
| **Convention** | A rule about where a file sits and what that means. Conventions are listed in the architecture overview. |
