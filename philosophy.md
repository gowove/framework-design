# Philosophy

Nuxt describes itself as intuitive, extendable, type-safe, performant, production-grade and full-stack. We keep those values and translate them into Go. Where Nuxt and Go disagree, **Go wins**: we want code that looks like Go, not JavaScript written in Go.

## The principles

### 1. The folder structure is the API
Where a file sits decides what it does: a page, a layout, an API route, middleware. A new developer, or an AI agent, should be able to guess where something belongs without reading the docs.

### 2. No magic you can't read
Conventions become **generated Go code** that you can open, read and debug. We prefer generating code at build time over reflection at runtime, and we don't auto-import anything. If something happens, it's written down somewhere.

### 3. Go owns the server; the browser is a choice
Routing, data, middleware, caching and rendering decisions belong to Go. How the browser draws the page is up to a **renderer adapter**. The default is Vue, but it is not the only option.

### 4. Types cross the boundary
The Go types a page loader returns generate TypeScript types. The frontend never has to guess what the server sends it.

### 5. Every route chooses how it renders
Server-rendered, static, cached (stale-while-revalidate) or client-only, set per route. Caching is a first-class feature, not something bolted on later. The trade-off: page caching can't be used in an app with shared values, such as a logged-in user; those apps cache inside loaders and API routes instead ([decision 0021](decisions/0021-caching-stops-and-redirects.md)).

### 6. One binary, deploy anywhere
`build` produces one executable with its assets embedded. There's no runtime to install and no `node_modules` in production, except where an adapter needs a Node process for server-side rendering. Then the binary starts Node itself, and turning server rendering off gives a true single binary again.

### 7. Idiomatic Go
Use the standard `net/http` handlers and middleware, pass `context.Context` explicitly, and wire everything once at startup. Anything a Go developer already knows should still work.

### 8. Small core, everything else is a module
The core does as little as possible. Features are modules, and the framework's own features use the same module system everyone else does. The engine's basics (routing, caching, storage) stay in the engine.

### 9. Progressive
Start with just an `app/pages/` folder. Add an API, middleware, modules and caching only when you need them. A small app should feel small.

### 10. Predictable for people and agents
Strict conventions and readable generated code make the framework easy for AI agents to work with as well as people. This is a goal, not a side effect.

### 11. Tested first
Every feature starts with its tests: unit, end-to-end and performance. Claims such as "fast" or "type-safe" count only once a test shows them. The contract comes with a test suite that every adapter must pass. Apps built with the framework should be just as easy to test. See [testing.md](testing.md).

## What we deliberately give up

| Nuxt has | We don't, because |
|---|---|
| The same code running on server and in the browser | Go in the browser costs too much (see [research/go-in-the-browser.md](research/go-in-the-browser.md)) |
| Auto-imports | They conflict with Go's explicit imports (principle 2) |
| Implicit global context (`useX()` anywhere) | We pass `context.Context` explicitly (principle 7) |

## How to use these principles

When two designs both work, choose the one that fits the principles better. When a principle gets in the way repeatedly, write an RFC to change it. Don't quietly work around it.
