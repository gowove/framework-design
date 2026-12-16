# 0045: The shared suite: tags, selectors, a page spec, and pinned releases

**Status:** accepted, amended by [0050](0050-run-suite-action.md)
**Date:** 2026-12-14
**Answers:** [RFC 0007](../rfcs/0007-test-setup.md), points 1, 4 and 5
**Related:** decisions [0020](0020-phase-plan.md), [0026](0026-shared-test-repository.md) and [0040](0040-repositories.md)

## Context
Decision 0020 asks for end-to-end tests tagged by phase and feature, and decision 0026 for a shared suite that both reference apps pin. Neither said how tests are tagged, how the suite finds elements in two different apps, or how the pin works.

## Decision
### Tags
- Each test has **a phase tag and a feature tag**, as Playwright tags, for example `@phase1 @loaders`.
- **Tags are cumulative:** phase N runs every test tagged `@phase1` to `@phaseN`. The Nuxt app runs the whole suite.

### Selectors and the page spec
- The suite finds elements **by accessible role and visible text first** (Playwright's `getByRole` and `getByText`). **`data-testid`** is used only where nothing else identifies an element.
- `reference-tests` holds **a short written page spec**: for each page, its URL, what it shows and which fields. The suite tests that spec, and both apps are built from it.

### Pinning
- `reference-tests` **tags releases** (`v0.1.0` and so on) and offers **a reusable GitHub Actions workflow** that runs the suite against an app.
  > *Amended by decision 0050:* a composite action, `.github/actions/run-suite`, replaces the reusable workflow. Each app sets itself up, then calls the action at a release tag.
- Each reference app calls that workflow with a release tag. Moving the pin is a one-line change in each app.

## Why
- Cumulative tags give each phase one clear target, and feature tags make it possible to run one feature's tests.
- Role and text selectors work the same in any framework, and also test accessibility.
- A written spec is easier to build from than tests alone.
- Tags and a reusable workflow need no package publishing and no submodules.

## Consequences
- Both apps must use accessible markup that matches the spec.
- Changing the suite means a new release, then a one-line change in each app.

## Alternatives considered
See [RFC 0007](../rfcs/0007-test-setup.md): a folder per phase, or a phase tag only; `data-testid` only, or roles and text only; the suite as the only spec, or a full spec with wireframes; an npm package, or a git submodule.
