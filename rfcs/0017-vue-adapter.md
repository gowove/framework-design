# RFC 0017: How the Vue + Inertia adapter works

**Status:** accepted. Recorded in [decision 0058](../decisions/0058-vue-adapter.md).
**Related:** decisions [0002](../decisions/0002-vue-inertia-default-adapter.md), [0014](../decisions/0014-deferred-loaders-and-partial-reruns.md), [0022](../decisions/0022-writing-pages-and-api-routes.md), [0025](../decisions/0025-node-for-server-rendering.md), [0043](../decisions/0043-generated-code-and-config-names.md), [0048](../decisions/0048-supply-chain-protections.md), [0055](../decisions/0055-phase-2-answers.md) and [0056](../decisions/0056-api-route-declarations.md); the [renderer contract](../contracts/renderer.md)

## Summary
The Vue + Inertia adapter is phase 2's default adapter (decision 0002). Decisions already say that Go sends a component name and props, that the binary embeds a server bundle and starts Node itself (decision 0025), and that `wove dev` runs Vite behind one port (decision 0055). Six choices are still open before it can be built: the protocol, how a view reads its loaders, where the browser code comes from, where Vite's config lives, how Go talks to Node, and the typed fetch helper's shape.

## Motivation
- The adapter is what most Wove apps will use, so these choices shape every app's code.
- The typed fetch helper (decision 0022) and the Vue side of deferred loaders and partial reruns (decision 0014) wait for it.
- Every choice here is hard to change once apps depend on it.

## Proposal

### 1. The protocol between Go and the browser
| Option | What it means |
|---|---|
| **A. Inertia's own protocol, with the official `@inertiajs/vue3` client** | The adapter speaks Inertia's protocol (the page object, the `X-Inertia` headers, asset versions, partial reloads and deferred props). Navigation, forms, scroll and progress come from Inertia's client. |
| B. Our own protocol and client | Smaller and fitted exactly to loaders, but we'd write and maintain navigation, history, scroll and form handling ourselves. |

**Recommended: A.** It's what decision 0002 chose Inertia for: proven, documented and familiar. Inertia's partial-reload headers are translated by the adapter into the engine's partial rerun (decision 0055), and the adapter writes the answer as an Inertia page object, which the renderer contract's draft part for partial reruns allows.

### 2. How a view reads its loaders
| Option | Example, in `app/pages/countries/[code].vue` |
|---|---|
| **A. A typed composable** | `const { country, neighbours } = useLoaders<'countries/[code]'>()`; `useShared()` for shared values. Types come from `.wove/types`. |
| B. Props typed with the generated type | `const props = defineProps<PageLoaders['countries/[code]']>()`. |

**Recommended: A.** Vue's compiler has to resolve a `defineProps` type at build time, and it can't follow every imported, indexed type, so B breaks for some loader types. A composable needs no compiler support and reads the same in pages, layouts and components. Each loader arrives as `{ data, error }`, as in the Go templates adapter.

### 3. Where the browser code comes from
| Option | What it means |
|---|---|
| **A. Written by `wove prepare` into `.wove/client/`** | The composables, the fetch helper and the Inertia setup are generated next to the types and imported as `#wove`, like Nuxt's `#imports`. They always match the Go side's version. |
| B. An npm package, `@gowove/vue` | A normal package, but its version can drift from the Go module's, and it needs an npm organisation and a release process. |

**Recommended: A.** One version to keep in step, and nothing new to publish. Vue, Vite and `@inertiajs/vue3` still come from npm, pinned as decision 0048 requires.

### 4. Where Vite's config lives
| Option | What it means |
|---|---|
| **A. The app's own `vite.config.ts`, with a `wove()` plugin** | The file is short and visible: `plugins: [vue(), wove()]`. The plugin sets the entry, the `#wove` alias, the server build and the manifest the adapter reads. Other Vite plugins are added as usual. |
| B. Generated into `.wove/`, with overrides in the Wove config | Nothing to see in the app, like Nuxt's `vite` key in `nuxt.config`, but the real config is hidden. |

**Recommended: A.** Principle 2 (no magic you can't read), and Vite's docs then apply unchanged.

### 5. How Go talks to Node for server rendering
| Option | What it means |
|---|---|
| **A. Inertia's server-rendering server, over HTTP on a private local port** | The embedded bundle is Inertia's standard `createServer` entry; the adapter starts it on a random `127.0.0.1` port and posts the page object to it. Laravel does the same. |
| B. A pipe over standard input and output | No port, but a custom protocol that Inertia's tools don't know. |

**Recommended: A.** It's Inertia's documented way. If Node is down or a render fails, the page is sent for rendering in the browser instead, and the error is logged (and shown in `wove dev`).

### 6. The typed fetch helper's shape
| Option | Example |
|---|---|
| **A. One function keyed by method and route** | `await $api('GET /api/countries/[code]', { params: { code: 'swe' } })`, typed from the generated `APIRoutes`. |
| B. A generated function per route | `await api.countries.code.get({ code: 'swe' })`: reads well, but names have to be invented for every path, and renames break calls. |
| C. Nuxt-style paths | `await $fetch('/api/countries/swe')`, typed by matching the path against the routes: familiar, but slow for TypeScript with many routes and weak for methods and bodies. |

**Recommended: A.** The key is exactly what `APIRoutes` already has, there's no generated runtime code per route, and an unknown route or a wrong body is a type error. Errors come back as the `{ data, error }` shape loaders use.

### Details that follow either way
- **Views:** `.vue` files in `app/pages/` and `app/layouts/` (decision 0022); a layout becomes the page's Inertia layout.
- **Deferred loaders:** sent as Inertia deferred props; partial reruns as Inertia partial reloads.
- **Server rendering off:** pages render in the browser only, and the app is a true single binary (decision 0025).
- **`wove dev`:** starts Vite in the background and forwards its requests, as decision 0055 says; Vite's hot updates replace the page reload for `.vue` files.
- **`wove build`:** runs Vite's client and server builds, and embeds both outputs in the binary.
- **Conformance:** the adapter passes the renderer contract's suite, including starting, stopping and restarting Node.

## Principles affected
- 1 (Nuxt developers feel at home): Inertia, Vite and a `#wove` import.
- 2 (No magic you can't read): a visible `vite.config.ts`, generated code in `.wove/`.
- 6 (One binary): true without server rendering; Node on the host with it.

## Testing impact
- The renderer conformance suite gains the Vue adapter, with Node start, stop, restart and the version check.
- The code generator's golden files gain `.wove/client/`.
- The reference app gets Vue views, and the shared end-to-end tests run against it in `dev` and in the built binary.

## Alternatives
See the tables above.

## Open questions
None beyond the six above.

## Outcome
Accepted as recommended: option A for all six questions.
