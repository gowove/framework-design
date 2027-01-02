# RFC 0015: Phase 2's open questions

**Status:** accepted. Recorded in [decision 0055](../decisions/0055-phase-2-answers.md).
**Answers:** issues [#10](https://github.com/gowove/framework-design/issues/10), [#11](https://github.com/gowove/framework-design/issues/11) and [#12](https://github.com/gowove/framework-design/issues/12)
**Related:** decisions [0014](../decisions/0014-deferred-loaders-and-partial-reruns.md), [0023](../decisions/0023-config.md), [0031](../decisions/0031-code-generator-reads-go.md) and [0043](../decisions/0043-generated-code-and-config-names.md)

## Summary
Phase 2 builds the code generator, the CLI and the Vue adapter. Five questions were postponed to it: how fast code generation must be (#10), how the Go server and Vite run together (#11), which test helpers ship (#12), the environment variable prefix (decision 0023) and how the browser asks for a partial rerun (decision 0014). This RFC answers them, mostly with the leanings already written down.

## Motivation
Each one shapes code that phase 2 writes first: the generator's design depends on #10, `dev` on #11, the test helpers on #12, config on the prefix, and the Vue adapter on the partial-rerun request.

## Proposal

### 1. Code-generation speed (#10)
The generator reads Go statically with `go/packages` (decision 0031). Type-checking a project and its imports takes longer than scanning folders.

| Option | What it means |
|---|---|
| **A. Two budgets** | Adding, removing or renaming a view file updates the routes **within 200 ms for 100 pages**, from a folder scan. Changes that need type information (loader types, TypeScript) finish **within 2 s**, in the background; `dev` keeps serving meanwhile. Both are measured on the generated benchmark project. |
| B. One budget of 200 ms for everything | Needs a persistent type-checking cache; much more work, and `go/packages` alone often takes longer. |

**Recommended: A.**

### 2. Running Go and Vite together (#11)
| Option | What it means |
|---|---|
| **A. One command, one port** | `wove dev` starts the Go server on one port and Vite in the background, and forwards Vite's requests (the client, modules, hot updates) to it. Like `nuxi dev`. |
| B. Two ports | Go and Vite each on their own port; the developer opens Go's. Simpler, but two processes to watch and CORS to handle. |

**Recommended: A.**

### 3. Test helpers (#12)
| Option | What it means |
|---|---|
| **A. A `wovetest` package with five helpers** | Build the app in memory (`wovetest.New`), request a page and read its props and title, run one loader with fake input and dependencies, check shared values, and make a partial rerun. The four from testing.md plus partial reruns. |
| B. Document httptest only | No package; apps use `net/http/httptest` against the built handler. Less to maintain, more boilerplate in every app. |

**Recommended: A.**

### 4. The environment variable prefix (decision 0023)
| Option | What it means |
|---|---|
| **A. `WOVE_`** | `WOVE_API_SECRET` for the field `APISecret`, `WOVE_AUTH_…` for a module's section. Like Nuxt's `NUXT_`. |
| B. `APP_` | Framework-neutral, but generic enough to clash with other tools. |
| C. Set per app | Each app chooses; flexible, but docs and examples can't show one name. |

**Recommended: A.**

### 5. How the browser asks for a partial rerun (decision 0014)
| Option | What it means |
|---|---|
| **A. A header on the page's own URL** | A `GET` to the page with `X-Wove-Loaders: countries,neighbours` reruns only those loaders and answers with their results as JSON. Route middleware runs as for the page. Like Inertia's partial reloads, which the Vue adapter uses. |
| B. A separate endpoint | `/_wove/loaders?path=/countries&names=…`. Easy to see in logs, but the path has to be matched again and protected separately. |

**Recommended: A.**

## Principles affected
- 9 (Progressive): `dev` stays one command.
- 10 (Predictable): one prefix, one way to ask for a partial rerun.

## Testing impact
- The benchmark project measures both code-generation budgets.
- `wovetest` gets its own tests, and the reference app and RealWorld use it.
- The page contract's conformance suite tests partial reruns through the header.

## Alternatives
See the tables above.

## Open questions
None.

## Outcome
Accepted as recommended: option A for all five questions.
