# Research: Nuxt's foundations

Nuxt is less one framework than a stack of smaller layers held together by conventions and generated code.

## The layers and their Go equivalents

| Nuxt layer | What it does | Go equivalent |
|---|---|---|
| Vue | The view layer | A renderer adapter behind the contract |
| Vite | Dev server, hot reload, bundling | Go toolchain plus a file watcher; Vite stays for frontend assets |
| Nitro | Server engine: API, caching, storage, tasks, deploy presets | **The engine** |
| h3 | Minimal HTTP layer | The standard `net/http` package |
| unjs | Small libraries that also work outside Nuxt | Standalone Go packages |
| hookable | Lifecycle hooks; Nuxt's core is built from modules | Hooks, registered at startup (typed functions is the leaning, [#5](https://github.com/gowove/framework-design/issues/5)) |
| `.nuxt/` folder | Generated routes, types and config | `internal/wovegen/` for Go code and `.wove/types/` for TypeScript types (decision 0043) |
| `nuxt.config` | One layered config file | Typed config in Go, with env overrides |
| Modules | Extend the framework | Module contract |
| Layers | One project extends another | Go modules that embed pages and files |
| `shared/` | Types used by both app and server | Go types that generate TypeScript |
| Composables (`useX()`) | Context available everywhere, implicitly | `context.Context`, passed explicitly |
| Auto-imports | No import statements needed | Dropped |

## Nuxt's values, translated

| Value | In Go | Compared with Nuxt |
|---|---|---|
| Intuitive | Same conventions | Same |
| Extendable | Modules and explicit hooks | Same |
| Type-safe | The compiler checks the server; generated TS covers the client | Stronger |
| Performant | Native speed, goroutines, built-in caching | Stronger |
| Production-grade | One binary (plus Node for Vue server rendering, decision 0025) | Simpler |
| Full-stack | Server in Go, browser through an adapter | The biggest difference |

## Key findings
1. **Conventions → generated code → types** is what holds Nuxt together, and it translates well to Go.
2. Nuxt **already depends on generated code**, so code generation in Go is faithful to Nuxt, not a workaround.
3. Nitro is a standalone project used by other frameworks too. That supports releasing our engine standalone.
4. Nuxt is named after Next.js, which inspired it. An official Nuxt blog post says the project was first called ORION (the link wasn't recorded; to be checked).
