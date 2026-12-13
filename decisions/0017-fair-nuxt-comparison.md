# 0017: How the Nuxt comparison is kept fair

**Status:** accepted, amended by [0020](0020-phase-plan.md)
**Date:** 2026-12-13
**Answers:** issue [#16](https://github.com/gowove/framework-design/issues/16)

## Context
We want to show, not just claim, whether the framework is faster than Nuxt. A comparison that favours one side would be worthless, and would hurt trust with the main audience (decision 0007).

Already settled: the same spec and shared end-to-end suite (decision 0008), the same k6 scripts (decision 0013), the same recorded API data (decision 0008), and side-by-side runs on the same machine (decision 0016).

## Decision

### The same conditions on both sides
- **Production builds on both sides:** Nuxt built with `nuxt build` and run with Node (`node .output/server/index.mjs`), against our single binary from `build`.
- **Pinned versions:** the latest stable Nuxt 4, and Node's current long-term-support version. Versions are listed with every result, and updated when new stable versions come out.
- **The same machine, in the same job**, alternating several rounds after warm-up runs. Results are the median and spread over all rounds (decision 0016).
- **The same features:** the shared end-to-end suite must pass against both versions before any measurement counts. Before phase 3, that means the tests tagged for the current phase.

### Caching: measured both ways
- **Caching off:** raw rendering speed.
- **Caching on**, with the same route rules in both versions (Nuxt's `routeRules` and ours): real-world speed.
- **Both results are always reported together**, from phase 3. *Amended by decision 0020:* the one exception is the first, preliminary comparison in phase 2, before route rules exist: it has caching off only and is clearly labelled preliminary ([decision 0020](0020-phase-plan.md)).

### Openness
- **Published:** the method, versions, runner hardware, k6 scripts, recorded API data and raw results, so anyone can rerun the comparison.
- **Nuxt developers are invited** to point out anything unfair, and justified corrections are applied to both the method and the published results.

## Why
- Production builds and pinned versions are the minimum for a credible comparison.
- Measuring with and without caching shows both raw speed and real-world speed, so neither result hides the other.
- Publishing everything lets others check the work, which is the only way a performance claim is believable.

## Consequences
- The Nuxt 4 version of the reference app has to be kept up to date with Nuxt releases.
- Published results need a place (for example a page in the framework's docs, updated per release).
- Corrections from the Nuxt community may change published numbers; that's intended.

## Alternatives considered
- **Caching off only, or caching on only:** either hides half of the picture.
- **Publishing only a summary:** less work, but harder for others to check.
- **Keeping the comparison internal:** no public proof.
