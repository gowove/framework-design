# 0027: Static builds skip failing pages and report them

**Status:** accepted
**Date:** 2026-12-13
**Related:** decision 0015; the [first fresh-eyes review](../reviews/0001-fresh-eyes-review.md) (findings 3.8 and 4.5)

## Context
Decision 0015 said a required-loader failure, an explicit stop or a panic "fails the build for that page". It didn't say whether that means the whole build or only that page, what happens with an ordinary (not required) loader error, or with a crawled link that leads to a 404 or a redirect.

How Nuxt does it: Nitro's prerendering has a `failOnError` setting. When it's off, failing pages are logged and skipped, and the build succeeds.

## Decision
- **A failing page is skipped** and not written. A page fails if any loader returns an error (required or not), if it stops with an error page or a redirect, or if it panics.
- **A crawled link that leads to a 404 or a redirect** is recorded too.
- **The build ends with a report** listing every skipped page and bad link, with the reason.
- **The build succeeds by default.** With a fail-on-error flag, it fails if the report isn't empty, naming the pages.
- **The reference app's CI uses the flag**, so its static build must be clean.

## Why
- One broken page doesn't block publishing every other page, as in Nuxt.
- Skipping, instead of saving the error into the page, means a static site never bakes in a broken page forever.
- The flag gives CI and careful teams a strict build.

## Consequences
- Decision 0015's "fails the build" is replaced by this, and the architecture overview is updated.
- A site can be published with missing pages if nobody reads the report. The report must be impossible to miss, and the docs recommend the flag in CI.
- The conformance suite's static-generation part checks that failing pages are skipped and reported.

## Alternatives considered
- **Strict, whole build:** the build fails on any problem. Safest, but one flaky API call blocks every page.
- **Strict on stops only:** an ordinary loader error is saved into the page as an error value, which bakes it in.
