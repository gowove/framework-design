# RFC 0011: One shared stylesheet for both reference apps

**Status:** accepted. Recorded in [decision 0051](../decisions/0051-shared-stylesheet.md).
**Related:** decisions [0017](../decisions/0017-fair-nuxt-comparison.md), [0045](../decisions/0045-shared-suite-tags-markup-and-pinning.md) and [0049](../decisions/0049-countries-data-and-api.md)

## Summary
The two reference apps must look alike and send the same amount of CSS, or the comparison with Nuxt isn't fair. This RFC puts one stylesheet in `gowove/reference-tests`, released with the suite, and says how each app gets it.

## Motivation
The page spec says what each page shows, but not how it looks. If each app styled itself, page weight and rendering cost would differ for reasons unrelated to the framework (decision 0017).

## Proposal

### 1. Where the styling comes from
| Option | What it means |
|---|---|
| **A. One shared stylesheet in `reference-tests`** | A small plain CSS file, released with the suite. Both apps serve it as it is. |
| B. No CSS | Browser defaults. Perfectly fair, but the apps look unfinished. |
| C. Each app styles itself | Freedom per app, but page weight differs. |

**Recommended: A.**

### 2. How each app gets it
| Option | What it means |
|---|---|
| **A. A committed copy, checked in CI** | Each app commits `styles.css` from the release it pins, and CI checks it's identical to that release's file. No network at build time. |
| B. Downloaded at build time | Always in step, but the build needs the network. |

**Recommended: A.**

## Principles affected
- 10 (Predictable): both apps send the same CSS, byte for byte.

## Testing impact
- Each app's CI checks its copy of `styles.css` against the pinned release.
- The comparison with Nuxt includes the same stylesheet on both sides.

## Alternatives
See the tables above.

## Open questions
None.

## Outcome
Accepted as recommended.
