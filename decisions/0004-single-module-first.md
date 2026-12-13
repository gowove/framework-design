# 0004: One Go module first; split into separate Go modules later

**Status:** accepted, amended by [0020](0020-phase-plan.md)
**Date:** 2026-12-13

## Context
The engine, the contract and the adapters are useful on their own (see the architecture overview). Releasing them as separate Go modules from day one would mean managing several versions and public APIs before we know what they should look like.

## Decision
- Start with **one repository and one Go module**, with each layer in its own package.
- Enforce the dependency rules with a lint check.
- Split the **contract** and the **engine** into separate Go modules once their APIs are stable.
- *Amended by decision 0020:* document the engine for standalone use in phase 3, from the same Go module ([decision 0020](0020-phase-plan.md)).

## Why
- Keeps the boundaries clear without committing to public APIs too early.
- Matches how Nuxt is built (Nitro and Vue are standalone; Nuxt is the glue).
- Go developers prefer small packages over large frameworks, so a standalone engine is an easy way in.

## Consequences
- The internal boundaries must be respected from the start, or splitting later will be painful.
- Everything stays on v0.x for a long time.

## Alternatives considered
- **Separate modules from the start:** too much version management too early.
- **One package with no boundaries:** easy at first, but makes the engine impossible to release on its own.
