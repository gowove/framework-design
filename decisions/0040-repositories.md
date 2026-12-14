# 0040: One list of repositories, named by role

**Status:** accepted
**Date:** 2026-12-13
**Answers:** [RFC 0006](../rfcs/0006-phase-0-gaps.md), point 1
**Related:** decisions [0005](0005-naming.md), [0009](0009-code-home-and-reviews.md) and [0026](0026-shared-test-repository.md); [third fresh-eyes review](../reviews/0003-fresh-eyes-review.md), finding 2.2

## Context
Decision 0005 listed `gowove/docs`, `gowove/examples` and `gowove/testapps` ("the twin reference apps"). Decisions 0009 and 0026 listed the framework, the shared reference-app tests, the Nuxt 4 reference app, our reference app and RealWorld, each in its own repository, and decision 0026 rejected putting both reference apps in one. Phase 1 creates the first of these repositories.

## Decision
The `gowove` organization holds:

| Repository | Holds | Created in |
|---|---|---|
| `gowove/wove` | The framework, engine, contract and adapters, in one Go module (decision 0004), and the engine's standalone example (phase 3) | Phase 1 |
| `gowove/framework-design` | This design repository | Done |
| `gowove/reference-tests` | The shared end-to-end suite, k6 scripts, page spec and countries API for the twin reference apps (decisions 0026 and 0049) | Phase 1 |
| `gowove/reference-nuxt` | The Nuxt 4 reference app | Phase 1 |
| `gowove/reference-wove` | The reference app in Wove | Phase 1 |
| `gowove/realworld` | RealWorld in Wove, with its own tests | Phase 2 |
| `gowove/docs` | The docs site, served from GitHub Pages | Phase 2, when docs are written |

- There's **no `gowove/testapps`** and **no `gowove/examples`**. An examples repository is created only when there's a need.
- Yggdrasil stays in its own repository, outside the organization.

## Why
- It keeps decision 0026's one repository per app, so neither reference app depends on the other.
- `testapps` was ambiguous: it could mean the shared tests or both apps.
- Names by role follow decision 0005's rule for everything but the framework.

## Consequences
- Decisions 0005, 0009 and 0026 point to this list.
- Phase 1 creates `wove`, `reference-tests`, `reference-nuxt` and `reference-wove`.

## Alternatives considered
See [RFC 0006](../rfcs/0006-phase-0-gaps.md): both reference apps and their tests in `gowove/testapps`, which reverses decision 0026; or keeping decision 0005's names, which don't say where each app lives.
