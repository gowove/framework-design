# 0032: Contracts are accepted part by part, and the page contract gets a conformance suite

**Status:** accepted
**Date:** 2026-12-13
**Answers:** [RFC 0002](../rfcs/0002-architecture-gaps.md), point 3
**Related:** decision 0030; [second fresh-eyes review](../reviews/0002-fresh-eyes-review.md), findings 2.2 and 2.3

## Context
Decision 0030 accepts the page and renderer contracts in phase 1, once their conformance suite passes. But no conformance suite was described for the page contract (only for adapters and modules), and most of its parts are only built in phases 2–3.

## Decision
- **The page contract gets a published conformance suite**, run against the engine. It's what used to be called "the engine's own tests": loaders run in parallel, the stop ranking, required loaders, panics, caching rules, shared values, actions and so on. Another engine implementing the page contract could run it too.
- **Each part of a contract has its own status** (draft, accepted, stable), shown in a table at the top of the contract file.
- **A part is accepted when it's built and its conformance tests pass**, in the phase that builds it. Parts not built yet stay draft.
- **The contract as a whole becomes stable with v1**, as decision 0030 says.

## Why
- Adapter authors get stability for the parts that exist, as soon as they're proven.
- No part is accepted before code has used it (principle 11).
- Go marks unfinished APIs as experimental in a similar way.

## Consequences
- Decision 0030 is amended: "accepted in phase 1" now means the parts built in phase 1.
- Each contract file gets a table of its parts, with their phase and status.
- The roadmap's "done when" lists accept the parts each phase builds.
- The testing strategy lists the page contract's conformance suite next to the adapter and module suites.

## Alternatives considered
See [RFC 0002](../rfcs/0002-architecture-gaps.md): the whole contract when complete, or the whole contract in phase 1.
