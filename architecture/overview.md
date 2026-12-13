# Architecture overview

## The layers

The structure mirrors how Nuxt is built: Nitro (server engine) + Vue (view) + Nuxt (glue). Each layer below is a separate package with strict boundaries.

```
┌──────────────────────────────────────────────────────┐
│ Framework: conventions, code generator, CLI, defaults │
└──────────────┬──────────────────────────┬────────────┘
               │                          │
       ┌───────▼───────┐        ┌─────────▼─────────┐
       │    Engine     │        │ Renderer adapters │
       │ (like Nitro)  │        │ vue · live · ...  │
       └───────┬───────┘        └─────────┬─────────┘
               │                          │
               └────────────┬─────────────┘
                     ┌──────▼──────┐
                     │  Contract   │
                     └─────────────┘
```

### Dependency rules
1. The **contract** depends on nothing except the standard library.
2. The **engine** depends only on the contract. It knows nothing about Vue or any other frontend.
3. **Adapters** depend only on the contract, never on each other or on the engine.
4. The **framework** may depend on everything.
5. These rules are enforced by a lint check, not just by convention.

## What each layer owns

| Layer | Owns | Useful on its own? |
|---|---|---|
| Contract | The definitions of page, loader result, renderer and module | Yes, for adapter authors |
| Engine | Routing, handlers, middleware, caching, storage, background tasks, route rules | Yes, for any `net/http` app |
| Adapters | Turning a page and its props into a response for one frontend technology | Yes |
| Framework | File conventions, code generation, CLI (`dev`, `build`, `generate`, `add`), sensible defaults | No |

## Project conventions (first draft)

| Folder | Meaning |
|---|---|
| `pages/` | Page routes. `index` is the folder's root, `[param]` is a dynamic segment, `[...rest]` catches everything after it. |
| `layouts/` | Layouts; `default` is used unless a page chooses another. |
| `middleware/` | Named route middleware. |
| `server/api/` | API routes. |
| `server/middleware/` | Server middleware for every request. |
| `shared/` | Go types used by both pages and the API; these generate TypeScript. |
| `frontend/` | The adapter's own files (for example Vue components). |
| `public/` | Static files served as they are. |
| `modules/` | Local modules. |
| generated folder | Generated Go code and TypeScript types. Not edited by hand. |

## Request flow for a page

1. Server middleware runs.
2. The engine matches the route (static segments beat dynamic ones, and dynamic ones beat catch-all).
3. Route rules are checked. A cached response may be returned straight away.
4. Route middleware runs. It can let the request continue, redirect it or return an error.
5. The loader runs and returns props, a redirect or an error.
6. The engine hands the page and its props to the active adapter through the contract.
7. The adapter writes the response.

## Code generation

The generator reads the folders and writes:
- a router that registers every page and API route
- a registry of route middleware and layouts
- TypeScript types for every page's props and every API response

`dev` reruns the generator whenever a file changes. Generated code is meant to be read, so it should be formatted and commented.

## Repository strategy

- **To start:** one repository and one Go module, with each layer in its own package.
- **Later:** the engine and the contract become separate Go modules once their APIs are stable.
- **Releases:** the engine is released standalone early, as an easy way in.

See [decisions/0004-single-module-first.md](../decisions/0004-single-module-first.md).
