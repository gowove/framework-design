# RFC 0007: The shared reference-app tests: tags, recorded responses, pinning, shared markup, and the process in code repositories

**Status:** accepted. Recorded in decisions [0045](../decisions/0045-shared-suite-tags-markup-and-pinning.md), [0046](../decisions/0046-recorded-responses-and-fake-api.md) and [0047](../decisions/0047-decisions-for-code-repositories.md).
**Related:** decisions [0008](../decisions/0008-test-projects.md), [0020](../decisions/0020-phase-plan.md), [0026](../decisions/0026-shared-test-repository.md), [0029](../decisions/0029-rfcs-for-every-decision.md) and [0040](../decisions/0040-repositories.md)

## Summary
Phase 1 starts with the shared end-to-end suite for the twin reference apps, in `gowove/reference-tests` (decisions 0026 and 0040). This RFC settles what the suite needs before it can be written:
1. How tests are tagged by phase and feature.
2. How the apps get recorded REST Countries responses during tests.
3. Which data is recorded, how it's stored, and how it's re-recorded.
4. How the apps pin a version of `reference-tests`.
5. Which selectors the suite uses, and whether there's a written page spec.
6. Whether the RFC process applies to the code repositories.

## Motivation
Decision 0020 asks for tests tagged by phase and feature, and decision 0026 for a pinned shared suite with recorded responses, but neither says how. Both apps depend on these answers, and the comparison with Nuxt is only fair if both apps are tested the same way.

## Proposal

### 1. Tags
| Option | What it means |
|---|---|
| **A. `@phaseN` and a feature tag, cumulative** | Playwright tags such as `@phase1 @loaders`. Phase N runs every test tagged `@phase1` to `@phaseN`. The Nuxt app runs everything. |
| B. A folder per phase | `tests/phase1/`, `tests/phase2/`, with feature tags inside. Moving a test between phases means moving the file. |
| C. A phase tag only | Simpler, but no way to run only one feature's tests. |

**Recommended: A.**

### 2. Recorded responses during tests
Pages fetch their data on the server, so Playwright's browser-side interception can't replace those calls.

| Option | What it means |
|---|---|
| **A. A fake API server** | `reference-tests` ships a small server that serves the recorded responses. Both apps read an API base URL setting, pointed at the fake server in tests and at the real API otherwise. |
| B. A record-and-replay proxy | No base URL setting, but proxy setup differs between Node (Nuxt) and Go. |
| C. Recorded files inside each app | No server, but each app gets test-only code paths, which hurts the fair comparison. |

**Recommended: A**, written in TypeScript, in the same toolchain as the suite.

### 3. What is recorded
| Option | What it means |
|---|---|
| **A. REST Countries v3.1, one JSON file per request, re-recorded by hand** | Only the fields the pages use. Files sit at a path matching the request URL. A record script re-records them; it's run by hand when the nightly smoke test shows the live API changed. |
| B. One snapshot of all countries | Smaller, but the fake server must re-implement the API's filtering. |
| C. Re-recorded every night | Always fresh, but more automation to maintain, and results change without anyone deciding. |

**Recommended: A.**

### 4. Pinning
| Option | What it means |
|---|---|
| **A. Git tags and a reusable workflow** | `reference-tests` tags releases (`v0.1.0` and so on) and offers a reusable GitHub Actions workflow. Each app calls it with a tag, so moving the pin is a one-line change. |
| B. An npm package, `@gowove/reference-tests` | `reference-wove` would need a `package.json` only for its tests. |
| C. A git submodule | No publishing, but submodules are easy to get wrong. |

**Recommended: A.**

### 5. Shared markup and the page spec
**5a. Selectors.**

| Option | What it means |
|---|---|
| **A. Roles and visible text first, `data-testid` as a fallback** | The suite finds elements the way a user would (Playwright's `getByRole` and `getByText`), which also tests accessibility. `data-testid` only where nothing else identifies an element. |
| B. `data-testid` only | Very stable, but tests nothing about accessibility, and both apps carry test-only attributes. |
| C. Roles and text only | Purest, but some elements, such as a list of countries, are hard to target. |

**Recommended: A.**

**5b. The page spec.**

| Option | What it means |
|---|---|
| **A. A short written spec, and the suite tests it** | One short section per page in `reference-tests`: its URL, what it shows and which fields. |
| B. The suite is the spec | No separate document. |
| C. A full spec with markup and wireframes | Much more to write before any test. |

**Recommended: A.**

### 6. The process in code repositories
| Option | What it means |
|---|---|
| **A. RFCs here, pull requests there** | Any decision, for any repository, goes through an RFC in this repository. Code repositories use ordinary pull requests that carry out decisions, with the same commit and label rules. |
| B. RFCs in each repository | Each code repository has its own `rfcs/` folder for decisions that only affect it. |
| C. RFCs only for the framework | The reference repositories are test tooling and use plain pull requests. |

**Recommended: A.**

## Principles affected
- 10 (Predictable): one tagging rule, one way to serve recorded data, and one place for decisions.
- 11 (Tested first): the suite and the page spec are written before either app.

## Testing impact
- Defines how the shared end-to-end suite is written, tagged, pinned and run, and how both apps get recorded data.
- Both reference apps need an API base URL setting.
- The suite also checks basic accessibility, through role-based selectors.

## Alternatives
See the tables above.

## Open questions
None. Tooling (Playwright in TypeScript, the Node version, the package manager), the browsers in phase 1, the CI layout, the nightly smoke test and the k6 scripts are decided in the pull requests that add them.

## Outcome
Accepted as recommended on all six points.
