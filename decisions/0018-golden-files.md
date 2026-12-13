# 0018: Golden files live in testdata/ next to the code generator

**Status:** accepted
**Date:** 2026-12-13
**Answers:** issue [#17](https://github.com/gowove/framework-design/issues/17)

## Context
The code generator is tested with golden files: approved snapshots of the generated Go code and TypeScript types (testing.md). They have to live somewhere. Nuxt's own tests use Vitest snapshots in `__snapshots__` folders next to the tests. The Go convention is a `testdata/` folder next to the package.

## Decision
- **Golden files live in a `testdata/` folder next to the code generator's package**, in the framework repository.
- **They're refreshed with an `-update` flag** on the tests, and the refreshed files are reviewed in the same pull request as the code change.
- Each example project used for golden-file tests lives in `testdata/` too, next to its expected output.

## Why
- It's the Go convention: Go's tools ignore folders named `testdata`, and Go developers know where to look (principle 7).
- Code and snapshots change in the same pull request, so a change to the generated output is always reviewed with the code that caused it.
- It matches Nuxt's approach in spirit: snapshots next to the tests, in the same repository.

## Consequences
- The framework repository grows with the golden files. That's accepted.
- Reviewers have to read changes to golden files as carefully as code changes.

## Alternatives considered
- **One top-level `testdata/` folder:** easier to find, but less Go-like.
- **A separate repository:** keeps the framework repository smaller, but code and snapshots can drift apart.
