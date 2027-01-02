# 0055: Phase 2's answers: code-generation speed, dev, test helpers, the prefix and partial reruns

**Status:** accepted
**Date:** 2027-01-02
**Answers:** [RFC 0015](../rfcs/0015-phase-2-questions.md), issues [#10](https://github.com/gowove/framework-design/issues/10), [#11](https://github.com/gowove/framework-design/issues/11) and [#12](https://github.com/gowove/framework-design/issues/12)
**Related:** decisions [0014](0014-deferred-loaders-and-partial-reruns.md), [0023](0023-config.md) and [0031](0031-code-generator-reads-go.md)

## Context
Five questions were postponed to phase 2, where the code that depends on them is written.

## Decision
1. **Code-generation speed (#10):** two budgets, measured on the generated benchmark project. Adding, removing or renaming a view file updates the routes **within 200 ms for 100 pages**. Changes that need type information (loader types, TypeScript) finish **within 2 s**, in the background, while `dev` keeps serving.
2. **Go and Vite (#11):** **one command, one port.** `wove dev` starts the Go server and Vite in the background, and forwards Vite's requests (the client, modules, hot updates) to it.
3. **Test helpers (#12):** a **`wovetest` package** with the helpers [testing.md](../testing.md) lists, plus partial reruns: build the app in memory and request a page, reading its view, title, props and shared values; run one loader with fake input and dependencies; call an API route without a server; and make a partial rerun. The fourth helper in testing.md, an end-to-end run with one command, comes with the CLI.
4. **Environment variable prefix (decision 0023):** **`WOVE_`**, as in `WOVE_API_SECRET` for the field `APISecret`.
5. **Partial reruns (decision 0014):** a `GET` to the page's own URL with the header **`X-Wove-Loaders: countries,neighbours`** reruns only those loaders and answers with their results as JSON. Route middleware runs as for the page.

## Why
These were the leanings written down when the questions were postponed; nothing built since contradicts them. Type-checking Go takes longer than scanning folders, so one 200 ms budget for everything would need a type-checking cache. One port keeps `dev` one command, like Nuxt. The header reuses the page's routing and middleware, as Inertia's partial reloads do.

## Consequences
- The benchmark project measures both budgets; the code generator scans folders separately from type-checking.
- `wove dev` proxies Vite; the Vue adapter's client asks for partial reruns with the header.
- The page contract's conformance suite tests partial reruns through the header.

## Alternatives considered
See [RFC 0015](../rfcs/0015-phase-2-questions.md).
