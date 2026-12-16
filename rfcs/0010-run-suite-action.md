# RFC 0010: A composite action, not a reusable workflow, runs the shared suite

**Status:** accepted. Recorded in [decision 0050](../decisions/0050-run-suite-action.md).
**Related:** decisions [0045](../decisions/0045-shared-suite-tags-markup-and-pinning.md) and [0049](../decisions/0049-countries-data-and-api.md)

## Summary
Decision 0045 says `gowove/reference-tests` offers a reusable GitHub Actions workflow that runs the shared suite against an app. This RFC replaces it with a composite action, and names the setting apps read the countries API's address from.

## Motivation
A reusable workflow runs in its own job, so it would have to set up and build each app itself: Node and pnpm for `reference-nuxt`, Go for `reference-wove`. It can't know those steps without growing an input for every toolchain. A composite action runs as steps inside the app's own job, after the app has set itself up.

## Proposal

### 1. How an app runs the suite
| Option | What it means |
|---|---|
| **A. A composite action** | Each app's own workflow sets up and builds the app, then calls `gowove/reference-tests/.github/actions/run-suite@<tag>` with the command that starts it. The action starts the countries API and the app, waits for both, and runs the suite. |
| B. A reusable workflow, as decision 0045 says | Takes the toolchain, a build command and a start command as inputs, and sets up Node or Go itself. |
| C. A reusable workflow running an app container | Toolchain-neutral, but every app builds a container image. |

**Recommended: A.**

### 2. The countries API's address in the apps
| Option | What it means |
|---|---|
| **A. `COUNTRIES_API_URL`** | The same name the countries API uses for its own public address, since it's the same value. |
| B. `API_BASE_URL` | A generic name. |
| C. Each app's own convention | More flexible, less uniform. |

**Recommended: A.**

## Principles affected
- 10 (Predictable): both apps run the suite the same way, with one setting name.

## Testing impact
- Both apps call the action from their own CI, after setting up and building themselves.
- Pinning stays the same: the action is used at a release tag of `reference-tests`.

## Alternatives
See the tables above.

## Open questions
None.

## Outcome
Accepted as recommended.
