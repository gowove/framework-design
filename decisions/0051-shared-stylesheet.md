# 0051: One shared stylesheet for both reference apps

**Status:** accepted
**Date:** 2026-12-17
**Answers:** [RFC 0011](../rfcs/0011-shared-stylesheet.md)
**Related:** decisions [0017](0017-fair-nuxt-comparison.md) and [0045](0045-shared-suite-tags-markup-and-pinning.md)

## Context
The page spec says what each reference-app page shows, but not how it looks. If each app styled itself, the two would send different CSS, which would skew the comparison with Nuxt (decision 0017).

## Decision
- **`gowove/reference-tests` holds one small, plain stylesheet**, `styles/styles.css`, released with the suite.
- **Each app commits a copy** of the file from the release it pins, and serves it as it is.
- **Each app's CI checks its copy is identical** to the pinned release's file.

## Why
- The same CSS, byte for byte, on both sides of the comparison.
- A committed copy needs no network at build time.

## Consequences
- Moving an app's pin to a new release can also mean updating its copy of the stylesheet.
- The page spec refers to the stylesheet.

## Alternatives considered
See [RFC 0011](../rfcs/0011-shared-stylesheet.md): no CSS, or each app styling itself; downloading the file at build time.
