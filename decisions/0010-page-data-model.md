# 0010: The page data model: named loaders, errors as values, shared values

**Status:** accepted, amended by [0021](0021-caching-stops-and-redirects.md)
**Date:** 2026-12-13
**Answers:** issues [#3](https://github.com/gowove/framework-design/issues/3) and [#4](https://github.com/gowove/framework-design/issues/4)

## Context
A page often needs data from several sources, and some data, such as the logged-in user, is needed on every page. We had to decide how loaders are structured, what happens when they fail, and where shared data comes from.

How Nuxt does it, for comparison:
- Any page, layout or component calls `useFetch` as often as it likes. Calls run one after another unless the developer uses `Promise.all`.
- A failed `useFetch` returns `{ data, error }` and the page renders anyway. `createError` and `navigateTo` stop it, and whichever happens first wins. Redirects usually live in route middleware.
- There are no shared props. A plugin or middleware fills `useState` or a Pinia store once, and every component reads it. Each piece is typed separately.

## Decision

### Loaders
- **Every page and every layout can have one or more named loaders.**
- **The engine runs all loaders for a request in parallel**, with no `Promise.all` needed.

### Failures
- **Errors are values by default:** each loader's result reaches the view as `{ data, error }`.
- **Explicit stops** (an error page or a redirect) stop the page, and the **outermost wins**: the layout before the page, then declared order.
  > *Amended by decision 0021:* one fixed ranking decides: a panic first, then the outermost level, then an explicit stop before a required-loader failure, then declared order. A cached route can't have route middleware or be used in an app with shared values.
- **Three safeguards:**
  1. A loader can be marked **required**; if it fails, the page shows an error page.
  2. **A response where any loader failed is never cached.**
  3. **A panic always gives a 500 error page.**

### Shared values
- **Registered once for the whole app.** Middleware puts values on `context.Context`, and each source registers a **named, typed shared value**.
- **Each shared value generates its own TypeScript type.** Modules use the same mechanism.
- **Duplicate names fail at startup.**

The details are in [contracts/page.md](../contracts/page.md).

## Why
- **Familiar to Nuxt developers** (decision 0007): several data sources per page and layout, `{ data, error }` results, and shared state typed piece by piece.
- **Faster by default than Nuxt:** loaders run in parallel without extra code.
- **More predictable than Nuxt:** outermost wins gives the same result on every request; Nuxt's "first one wins" can vary.
- **Idiomatic Go:** errors are values, data travels on `context.Context`, and registration happens once at startup.
- **The safeguards cover the risks of errors as values:** a broken page reporting "200 OK", a broken page being cached for everyone, and crashes being hidden.
- **Types cross the boundary** (principle 4): every loader and every shared value has its own generated type.

## Consequences
- The page contract, the renderer contract and the conformance suite must cover named loaders, `{ data, error }`, required loaders, outermost-wins, the caching rule and panics.
- The code generator must produce one TypeScript type per named loader and per shared value.
- A page loader can't use a layout loader's result. If that's needed later, it's a new RFC.
- Page authors have to think about which loaders are required.

## Alternatives considered
- **One loader per page, parallel work done by hand with goroutines:** the simplest contract, but further from Nuxt and slower by default.
- **Only page and layout loaders, one each:** less flexible than Nuxt's many `useFetch` calls.
- **First to finish wins:** closest to Nuxt, but the result can vary between requests.
- **Explicit stops only, no errors as values:** simpler, but less familiar to Nuxt developers.
- **Shared data only from layout loaders, or only from modules:** either has to repeat data or becomes awkward for app-specific values.
- **One shared type, or shared values merged into each page's type:** less modular; merging also repeats fields in every type.
