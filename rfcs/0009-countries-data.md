# RFC 0009: Country data from an open dataset, served by our own countries API

**Status:** accepted. Recorded in [decision 0049](../decisions/0049-countries-data-and-api.md).
**Related:** decisions [0008](../decisions/0008-test-projects.md), [0017](../decisions/0017-fair-nuxt-comparison.md), [0026](../decisions/0026-shared-test-repository.md), [0045](../decisions/0045-shared-suite-tags-markup-and-pinning.md) and [0046](../decisions/0046-recorded-responses-and-fake-api.md)

## Summary
REST Countries, the reference app's data source, no longer works as decision 0008 assumed. This RFC replaces it with a pinned open dataset, served to both reference apps by our own small countries API.

## Motivation
Decision 0008 chose REST Countries because it was "free, needs no key, … and changes rarely", and decision 0046 records v3.1 responses from it. Both assumptions broke:
- **Every v3.1 address now redirects** to `files-03.restcountries.com/countries.00/legacy.json`, whatever the path. That file holds only an error: "This API version has been deprecated … migrate to our new version (v5)."
- **The current API, v5, needs an API key**, and its fields are shaped differently.

So there's nothing to record from v3.1, and v5 brings a key and a dependency on a service we don't control.

**mledoze/countries**, the open dataset REST Countries was originally built from, is still on GitHub under the Open Database License (ODbL). It has 250 countries with the same field shapes as v3.1 (`name`, `cca3`, `capital`, `region`, `subregion`, `area`, `languages`, `currencies`, `borders`) and an SVG flag per country. It has no population and no flag alt text.

## Proposal

### 1. The data source
| Option | What it means |
|---|---|
| **A. mledoze/countries, pinned to a commit, without population** | No key and no live service. The country table shows area instead of population; flag alt text is `Flag of <name>`. |
| B. mledoze/countries plus population from the World Bank's keyless API | Keeps population, but two sources and more code to merge them. |
| C. REST Countries v5 with an API key | The maintained, live API, but a key as a secret and a service we don't control. |

**Recommended: A.**

### 2. The countries API
| Option | What it means |
|---|---|
| **A. Our own simple URLs** | `GET /countries`, `/countries/{code}`, `/countries?codes=a,b` and `/regions/{region}`, each answering only the fields the pages need. Nothing pretends to be REST Countries. |
| B. Keep v3.1-style URLs | Fewer changes to the page spec, but it imitates an API that no longer exists. |

**Recommended: A.** It replaces the "fake API" of decision 0046, and is called **the countries API**. It serves both apps in tests, in load tests and when an app runs for real.

### 3. How it answers
| Option | What it means |
|---|---|
| **A. Pre-built files** | A build script turns the pinned dataset into one JSON file per answer; the server only reads files. |
| B. Computed on each request | Less to commit, but its speed becomes part of every measurement. |

**Recommended: A.** Constant, fast answers keep it from skewing the comparison with Nuxt (decision 0017).

### 4. Flags
| Option | What it means |
|---|---|
| **A. SVG files, served by the countries API** | `/flags/{code}.svg`, from the dataset. Answers include the URL. |
| B. Emoji flags | No images, so the app no longer tests image handling. |

**Recommended: A.**

### 5. Keeping the data current
| Option | What it means |
|---|---|
| **A. No nightly check; updates by pull request** | The dataset is pinned to a commit. Updating it is a deliberate pull request that reruns the build script. |
| B. A nightly check for new commits | Opens an issue when the dataset changes. More automation. |

**Recommended: A.** The nightly smoke test against a live API (decisions 0008 and 0026) is dropped, since there's no live API.

### 6. License
| Option | What it means |
|---|---|
| **A. A separate license for the built data** | `reference-tests` stays MIT for code. The built data folder is under the ODbL, with attribution to mledoze/countries, and both apps' About pages credit it. |
| B. Credit in the README only | May not meet the ODbL's share-alike rule for the built files. |

**Recommended: A.**

### 7. Where it runs in load tests
| Option | What it means |
|---|---|
| **A. In the same job, as its own process** | Started next to the app; both apps get the same one, so it stays fair, and its answers are static files. |
| B. On a separate machine | Doesn't share CPU with the app, but adds network delay and setup. |

**Recommended: A.**

## Principles affected
- 11 (Tested first): the tests no longer depend on a service outside the project.

## Testing impact
- The countries API and its built data replace the fake API and the recordings in `gowove/reference-tests`.
- The page spec changes: our own API URLs, area instead of population in the country table, `Flag of <name>` as alt text, and About texts that credit the dataset.
- The nightly smoke test is dropped.

## Alternatives
See the tables above.

## Open questions
None.

## Outcome
Accepted as recommended on all seven points.
