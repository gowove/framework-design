# Glossary

Use these words with these meanings, in docs, code and conversations.

| Term | Meaning |
|---|---|
| **Framework** | The thin glue layer: conventions, defaults, the code generator and the CLI. Depends on everything else. |
| **Engine** | The standalone server package, our equivalent of Nitro: handlers, middleware, caching, storage, background tasks and per-route rules. Works with any `net/http` app. |
| **Contract** | The small, stable package that defines what a page is and what a renderer must do. Everything depends on it; it depends on nothing. |
| **Adapter** (renderer adapter) | A package that implements the renderer contract for one frontend technology. There are three planned: the **Go templates adapter**, the **Vue adapter** and the **LiveView-style adapter**. |
| **Page** | A route that produces a view. It's made of a route, zero or more named loaders and a component name (see [contracts/page.md](contracts/page.md)). |
| **Loader** (named loader) | A server-side function on a page or layout that returns one named piece of typed data, an error, an error page or a redirect. All loaders for a request run in parallel. |
| **Required loader** | A loader whose failure turns into an error page instead of an error value |
| **Deferred loader** | A loader left out of the first response and fetched by the browser straight afterwards. It can only return data or an error. |
| **Partial rerun** | A request to rerun only some named loaders of the current page, for example after a filter changes |
| **Static generation** | Rendering pages to files at build time. Pages are found by following links, plus explicit parameter lists. |
| **Explicit stop** | An error page or redirect returned by a loader. When several things stop a page, one fixed ranking decides (see decision 0021). |
| **Shared value** | Named, typed data added to every page, such as the logged-in user. Registered once for the whole app; each generates its own TypeScript type. |
| **Props** | The data an adapter hands to the view: each named loader's `{ data, error }` plus the shared values. They generate TypeScript types. |
| **Layout** | A wrapper shared by several pages. |
| **API route** | A handler that returns data (usually JSON), not a view. Lives in `server/api/`. |
| **Route middleware** | Named logic that runs before a page, such as `auth`. It can let the request continue, redirect it or return an error. |
| **Server middleware** | Standard `net/http` middleware that runs on every request. |
| **Route rule** | A per-route setting for rendering and caching (server-rendered, static, cached or client-only), and optionally which adapter renders the route instead of the project's default. |
| **Module** | A Go package that extends the framework through a setup function and hooks. Not the same as a **Go module**, Go's unit of versioning; always write "Go module" for that. |
| **Hook** | A named, typed point in the lifecycle where a module can add behavior. |
| **Layer** | A whole app, packaged as a Go module, that another app can extend (pages, layouts and files included). |
| **Generated code** | Go code and TypeScript types written by the code generator into a generated folder. Readable, never edited by hand. |
| **Conformance suite** | The test suite that ships with a contract. Every adapter or module must pass it. |
| **Reference app** | The simple content app (REST Countries data) built in both Nuxt 4 and our framework, with one shared end-to-end suite. See decision 0008. |
| **Twin app** | The same app built in two frameworks and tested with the same suite. The reference app is our twin app. |
| **Fixture** | A recorded API response used in tests instead of the live API |
| **Golden file** | An approved snapshot of generated output. Tests compare new output against it. |
| **Performance budget** | A measured limit (time, memory, size) that CI enforces |
| **Go templates adapter** | The official adapter with no JavaScript, built on Go's `html/template`. Built first, in phase 1, to prove the contract. |
| **Vue adapter** | The default adapter: Vue through Inertia, with server-side rendering through Node. Phase 2. |
| **LiveView-style adapter** | The experimental, server-driven adapter: the server keeps per-user state and sends updates over a live connection. Phase 4. |
| **Default adapter** | The adapter a project uses for every route unless a route rule overrides it |
| **Optional adapter feature** | A feature an adapter declares it supports, such as deferred loaders, partial reruns, layouts or static generation. The engine falls back when it's missing. |
| **Inertia** | A protocol, from the Laravel world, where the server sends a component name and props and a frontend framework (here Vue) renders them, without a separate API |
| **Hydration** | The browser taking over server-rendered HTML and making it interactive |
| **Stale-while-revalidate** | A caching rule: serve the cached response straight away, and refresh it in the background |
| **Smoke test** | A quick check that something works at all, such as the nightly run against the live REST Countries API |
| **Machine profile** | A file describing one benchmark setup (hardware, OS, tool versions, power mode). Results are only compared within the same profile. See decision 0019. |
| **Page declaration** | A typed Go value that points to a page's view and holds its loaders, layout, middleware, actions, route rule, head and parameter list. Lives in an ordinary Go file with any name. See decision 0022. |
| **Dynamic segment** | A part of a route that matches any value, written `[code]` as in Nuxt. A catch-all is `[...slug]`. Brackets appear in view file names and strings, never in Go file or folder names. |
| **Action** | A named handler on a page for form posts. Returns a redirect, validation errors or an error page. See decision 0024. |
| **Config** | The app's typed Go struct of settings, with environment overrides. Each module has its own section. See decision 0023. |
| **Client-only** | A route rule: the view isn't rendered on the server. Loaders still run on the server, and their data is sent with the adapter's empty shell; the browser renders the page. Like Nuxt's `ssr: false`. Only adapters that render in the browser support it. |
| **Service** | A typed value, such as a database pool, that a module's runtime part registers and the app and other modules receive explicitly. See decision 0028. |
| **`add`** | The CLI command that creates files from templates (a page, an API route, a module), like `nuxi add`. |
| **RFC** | A written proposal for a decision, in `rfcs/`. Every decision starts as one (decision 0029). |
| **Contract status** | Draft (until proven by a real implementation), accepted (changes need an RFC that covers the conformance suite), stable (from v1, no breaking changes). See decision 0030. |
| **Convention** | A rule about where a file sits and what that means. Conventions are listed in the architecture overview. |
