# 0050: A composite action runs the shared suite; apps read `COUNTRIES_API_URL`

**Status:** accepted
**Date:** 2026-12-16
**Answers:** [RFC 0010](../rfcs/0010-run-suite-action.md)
**Related:** decisions [0045](0045-shared-suite-tags-markup-and-pinning.md) and [0049](0049-countries-data-and-api.md)

## Context
Decision 0045 said `gowove/reference-tests` offers a reusable workflow that runs the suite against an app. A reusable workflow runs in its own job, so it would have to set up each app's toolchain (Node for `reference-nuxt`, Go for `reference-wove`) itself.

## Decision
- `gowove/reference-tests` offers **a composite action, `.github/actions/run-suite`**, instead of a reusable workflow.
- Each app's own workflow **sets up and builds the app**, then calls the action at a release tag with the command that starts the app.
- The action **starts the countries API and the app, waits for both, and runs the suite** for the requested phase.
- **Apps read the countries API's address from `COUNTRIES_API_URL`**, the same name the countries API uses for its own public address.

## Why
- Each app keeps its own setup steps; the action needs no input per toolchain.
- Everything runs in one job, on one machine, which also suits the side-by-side load tests.
- One setting name in both apps keeps them alike.

## Consequences
- Decision 0045 is amended: a composite action replaces the reusable workflow. Pinning still uses release tags.
- The page spec names `COUNTRIES_API_URL` as the API base URL setting.

## Alternatives considered
See [RFC 0010](../rfcs/0010-run-suite-action.md): a reusable workflow with toolchain inputs, or one running an app container; `API_BASE_URL`, or each app's own convention.
