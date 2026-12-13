# Glossary

Use these words with these meanings, in docs, code and conversations.

| Term | Meaning |
|---|---|
| **Framework** | The thin glue layer: conventions, defaults, the code generator and the CLI. Depends on everything else. |
| **Engine** | The standalone server package, our equivalent of Nitro: handlers, middleware, caching, storage, background tasks and per-route rules. Works with any `net/http` app. |
| **Contract** | The small, stable package that defines what a page is and what a renderer must do. Everything depends on it; it depends on nothing. |
| **Adapter** (renderer adapter) | A package that implements the renderer contract for one frontend technology, for example Vue through Inertia, or LiveView-style. |
| **Page** | A route that produces a view. It's made of a route, an optional loader and a component name. |
| **Loader** (named loader) | A server-side function on a page or layout that returns one named piece of typed data, an error, an error page or a redirect. All loaders for a request run in parallel. |
| **Required loader** | A loader whose failure turns into an error page instead of an error value |
| **Deferred loader** | A loader left out of the first response and fetched by the browser straight afterwards. It can only return data or an error. |
| **Partial rerun** | A request to rerun only some named loaders of the current page, for example after a filter changes |
| **Static generation** | Rendering pages to files at build time. Pages are found by following links, plus explicit parameter lists. |
| **Explicit stop** | An error page or redirect returned by a loader. The outermost one wins. |
| **Shared value** | Named, typed data added to every page, such as the logged-in user. Registered once for the whole app; each generates its own TypeScript type. |
| **Props** | The data an adapter hands to the view: each named loader's `{ data, error }` plus the shared values. They generate TypeScript types. |
| **Layout** | A wrapper shared by several pages. |
| **API route** | A handler that returns data (usually JSON), not a view. Lives in `server/api/`. |
| **Route middleware** | Named logic that runs before a page, such as `auth`. It can let the request continue, redirect it or return an error. |
| **Server middleware** | Standard `net/http` middleware that runs on every request. |
| **Route rule** | A per-route setting for rendering and caching (server-rendered, static, cached or client-only), and optionally which adapter renders the route instead of the project's default. |
| **Module** | A Go package that extends the framework through a setup function and hooks. |
| **Hook** | A named, typed point in the lifecycle where a module can add behavior. |
| **Layer** | A whole app, packaged as a Go module, that another app can extend (pages, layouts and files included). |
| **Generated code** | Go code and TypeScript types written by the code generator into a generated folder. Readable, never edited by hand. |
| **Conformance suite** | The test suite that ships with a contract. Every adapter or module must pass it. |
| **Reference app** | The simple content app (REST Countries data) built in both Nuxt 4 and our framework, with one shared end-to-end suite. See decision 0008. |
| **Twin app** | The same app built in two frameworks and tested with the same suite |
| **Fixture** | A recorded API response used in tests instead of the live API |
| **Golden file** | An approved snapshot of generated output. Tests compare new output against it. |
| **Performance budget** | A measured limit (time, memory, size) that CI enforces |
| **Convention** | A rule about where a file sits and what that means. Conventions are listed in the architecture overview. |
