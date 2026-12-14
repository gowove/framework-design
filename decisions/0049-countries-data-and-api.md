# 0049: Country data from mledoze/countries, served by our own countries API

**Status:** accepted
**Date:** 2026-12-14
**Answers:** [RFC 0009](../rfcs/0009-countries-data.md)
**Related:** decisions [0008](0008-test-projects.md), [0017](0017-fair-nuxt-comparison.md), [0026](0026-shared-test-repository.md) and [0046](0046-recorded-responses-and-fake-api.md)

## Context
Decision 0008 chose REST Countries as the reference app's data source, and decision 0046 records v3.1 responses from it. REST Countries v3.1 no longer answers: every v3.1 address redirects to a file that only says the version is deprecated. Its current API, v5, needs an API key.

## Decision
### The data
- **The reference app's data comes from [mledoze/countries](https://github.com/mledoze/countries)**, the open dataset REST Countries was originally built from, **pinned to a commit**.
- It has no population, so **the country table shows area instead of population**. Flag alt text is `Flag of <common name>`.
- **Updating the dataset is a deliberate pull request** that moves the pin and reruns the build script. There's no nightly smoke test.

### The countries API
- `gowove/reference-tests` ships **the countries API**, a small TypeScript server built on Node's `http` module, with no dependencies. It replaces the fake API of decision 0046.
- **Its URLs are our own:** `GET /countries`, `/countries/{code}`, `/countries?codes=a,b` and `/regions/{region}`, each answering only the fields the pages need, plus **flag images** at `/flags/{code}.svg`.
- **A build script turns the pinned dataset into one JSON file per answer**, holding its status and body. The server only reads files. A request with no file gets a 404 and a log line naming it.
- **Both apps use it** in tests, in load tests and when they run for real, through their API base URL setting. In CI and load tests it runs **in the same job as the app, as its own process**.

### License
- The built data is under the **Open Database License (ODbL)**, with attribution to mledoze/countries, in its own folder with its own license file. The code stays MIT.
- **Both apps' About pages credit the dataset.**

## Why
- No key, no live service and no surprise changes: the data only changes when someone moves the pin.
- Pre-built files give constant, fast answers, so the countries API doesn't skew the comparison with Nuxt (decision 0017).
- Our own URLs don't pretend to be an API that no longer exists.
- A separate license for the built data meets the ODbL's share-alike rule.

## Consequences
- Decision 0046 is replaced. Decisions 0008 and 0026 are amended: the data source changes, and the nightly smoke test is dropped.
- The page spec in `gowove/reference-tests` changes: the API URLs, area instead of population, flag alt text and the About texts.
- The reference app doesn't test population formatting; area is formatted the same way.

## Alternatives considered
See [RFC 0009](../rfcs/0009-countries-data.md): mledoze/countries plus World Bank population, or REST Countries v5 with a key; v3.1-style URLs; answers computed on each request; emoji flags; a nightly check for new data; a credit in the README only; the countries API on a separate machine.
