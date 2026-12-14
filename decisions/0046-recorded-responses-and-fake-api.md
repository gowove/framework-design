# 0046: Recorded responses, served by a fake REST Countries API

**Status:** replaced by [0049](0049-countries-data-and-api.md)
**Date:** 2026-12-14
**Answers:** [RFC 0007](../rfcs/0007-test-setup.md), points 2 and 3
**Related:** decisions [0008](0008-test-projects.md), [0017](0017-fair-nuxt-comparison.md) and [0026](0026-shared-test-repository.md)

## Context
Decision 0026 puts recorded REST Countries responses in `reference-tests`, so test and performance results don't depend on the live API. It didn't say how an app gets them. Pages fetch their data on the server, so Playwright's browser-side interception can't replace those calls.

## Decision
### The fake API
- `reference-tests` ships **a small fake REST Countries server**, written in TypeScript, that serves the recorded responses.
- **Both apps read an API base URL setting**: pointed at the fake server in tests and load tests, and at the real API otherwise.

### The recordings
- **REST Countries v3.1**, with only the fields the pages use.
- **One JSON file per request**, at a path matching the request URL.
- **A record script** re-records them. It's run by hand when the nightly smoke test shows the live API changed.

## Why
- One fake server, outside both apps, keeps test-only code out of either app, which keeps the comparison fair (decision 0017).
- A base URL setting works the same in Nuxt and in Go.
- Re-recording by hand means results only change when someone decides they should.

## Consequences
- Both reference apps need an API base URL setting.
- The reusable workflow (decision 0045) starts the fake server before the app.

## Alternatives considered
See [RFC 0007](../rfcs/0007-test-setup.md): a record-and-replay proxy, or recorded files inside each app; one snapshot of all countries, or re-recording every night.
