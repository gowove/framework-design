# 0026: The twin reference apps share a separate test repository

**Status:** accepted, amended by [0049](0049-countries-data-and-api.md)
**Date:** 2026-12-13
**Related:** decisions 0008, 0009, 0013 and 0020; the [first fresh-eyes review](../reviews/0001-fresh-eyes-review.md) (finding 2.13)

## Context
The Nuxt 4 reference app and ours live in separate repositories (decisions 0008 and 0009), but nothing said where their shared end-to-end suite, k6 scripts and recorded API responses live. testing.md put the recordings in the framework repository, and decision 0013 said load-test scripts "live with each test project". Nuxt has nothing like this.

## Decision
- **A separate repository holds the shared pieces** of the twin reference apps:
  - the shared end-to-end suite, with its tags per phase and feature (decision 0020)
  - the k6 scripts for the reference app
  - the recorded API responses (fixtures), and the nightly smoke test against the live REST Countries API
    > *Amended by decision 0049:* the countries API and its data, built from the pinned mledoze/countries dataset. There's no nightly smoke test.
- **Both reference-app repositories pull a pinned version** of it in CI, so a change to the tests is a deliberate update on both sides.
- RealWorld and Yggdrasil keep their own tests and k6 scripts in their own repositories.
- The framework repository keeps only what's about the framework itself, such as the generated benchmark project and golden files.

## Why
- One source of truth for what both versions must do, which is what makes the comparison fair (decision 0017).
- Neither app depends on the other's repository.
- Pinned versions mean the two apps are always tested against the same suite.

## Consequences
- One more repository in the organization: the framework, the shared reference-app tests, the Nuxt 4 reference app, our reference app, and RealWorld.
- Updating the suite takes two small changes (one per app) to move the pin.
- Decisions 0008, 0009 and 0013 and the testing strategy are updated.

## Alternatives considered
- **In our reference app's repository**, checked out by the Nuxt one: fewer repositories, but the Nuxt side depends on ours.
- **Both apps in one repository:** simplest for the twin, but changes "one repository per app".
