# 0020: Phase plan fixes: route rules in phase 3, tooling in phase 1, tagged tests

**Status:** accepted, amended by [0034](0034-feature-schedule.md)
**Date:** 2026-12-13
**Related:** the [first fresh-eyes review](../reviews/0001-fresh-eyes-review.md) (findings 2.3–2.7, 2.12, 2.15, 3.12, 3.13 and 4.6)

## Context
A review by someone outside the discussions found that several phases' "done when" checks needed features from later phases. Route rules were in phase 3, but the phase 2 check required the full reference app, which uses them. The first Nuxt comparison was due in phase 2, but its tooling was in phase 3. Phase 1 had to pass end-to-end tests without a code generator, `dev` or `build`. And "released standalone early" didn't match any phase.

Nuxt 3 added route rules shortly before its first stable release, after server rendering already worked. Nitro, Nuxt's engine, can be used on its own with handlers registered by hand, and became its own project during Nuxt 3's beta.

## Decision

### Route rules stay in phase 3, and the reference app waits
- Route rules (cached, static, client-only) and per-route adapter overrides stay in **phase 3**.
- Phase 2 passes **every reference-app test except route-rule behaviour**. The full reference app passes in phase 3.
- The first overridden route is a **Go templates page inside the Vue reference app, in phase 3**, since two adapters exist by then. The LiveView-style adapter adds another in phase 4.
- Adapters declare static generation **from phase 3**, when `generate` exists. An adapter only declares a feature once the engine and CLI support it.

### Performance tooling in phase 1
- k6 on free runners with side-by-side runs, and the local benchmark tooling (decisions 0016 and 0019), are set up in **phase 1**, against the Nuxt 4 reference app and our first pages. They're also what confirms the budgets (#15).
- The generated benchmark project moves to **phase 2**, together with the code generator it measures.
- Phase 2 publishes a **first, preliminary comparison with caching off**, clearly labelled as preliminary. The **full comparison, caching off and on**, is published in phase 3, when route rules exist. This amends decision 0017's "always reported together" for that one comparison.
- Nightly load tests on RealWorld start in phase 3.

### Phase 1 runs a hand-wired app, and tests are tagged
- With no code generator or CLI, phase 1 **registers the reference app's pages by hand** in a small `main.go`, run with `go run`.
- Each test in the shared end-to-end suite is **tagged with the phase and feature it needs**. Each phase runs only the tags that should pass by then; the Nuxt 4 version runs the whole suite.
- Running end-to-end tests against both `dev` and `build` starts in **phase 2**.
- In phase 1, head is limited to the **page title**, through the Go templates adapter. Full head and SEO come with layouts and head handling in phase 2.
  > *Amended by decision 0034:* layouts and their loaders come in phase 1; full head and SEO stay in phase 2.

### The engine is documented for standalone use in phase 3
- In **phase 3** the engine gets its own docs and an example of using it without the framework, **from the same Go module**.
- It becomes its **own Go module in phase 4**, as before.
- "Released standalone early" is replaced by this.

### Every phase item has a "done when" check
- Each item in a phase has a matching check, and phase 4 has a "done when" too.

## Why
- **Route rules in phase 3:** keeps phase 2 focused on the code generator, the CLI and the Vue adapter, the biggest phase already. Nuxt also got its route rules late.
- **Tooling in phase 1:** phase 1 already needs real measurements to confirm the budgets, and test first (principle 11) means the performance tests exist before the code they measure.
- **Tagged tests:** the shared suite can be written in full up front, as tests that fail, and still give each phase a clear, passing target.
- **Hand-wired app:** proves the engine and contract without waiting for the code generator, the same way Nitro can be used on its own.
- **Standalone engine in phase 3:** by then its API has been used by the framework for two phases. Splitting the Go module waits until the API is stable (decision 0004).

## Consequences
- The shared end-to-end suite needs a tagging convention from the start, in both reference-app repositories.
- Phase 1 grows a little, with the load-test and local benchmark tooling.
- The phase 2 Nuxt comparison is incomplete by design, and must say so wherever it's published.
- Decisions 0004, 0011 and 0017 are amended, and the roadmap, testing strategy, renderer contract and architecture overview are updated.

## Alternatives considered
- **Basic route rules in phase 2:** the full reference app in phase 2, but a bigger phase 2.
- **Accepting route rules in phase 2 but ignoring them:** looks complete but tests nothing.
- **The first Nuxt comparison in phase 3 only, or tooling in phase 2:** later feedback on the main promise.
- **A minimal code generator in phase 1:** wires the app the real way from the start, but grows phase 1.
- **No end-to-end tests in phase 1:** simpler, but goes against test first.
- **The standalone engine in phase 1 or only in phase 4:** too early to document a changing API, or later than needed.
