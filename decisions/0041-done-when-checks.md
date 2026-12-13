# 0041: "Done when" checks for every phase item

**Status:** accepted
**Date:** 2026-12-13
**Answers:** [RFC 0006](../rfcs/0006-phase-0-gaps.md), point 2
**Related:** decisions [0020](0020-phase-plan.md) and [0034](0034-feature-schedule.md); [third fresh-eyes review](../reviews/0003-fresh-eyes-review.md), finding 2.5

## Context
Decision 0020 says every phase item has a matching "done when" check. Five items had none: the dependency lint check and in-memory storage (phase 1), `add` (phase 2), and background tasks and other storage backends (phase 3).

## Decision
Decision 0020's rule stays, and the roadmap gets these checks:
- **Phase 1:** "The dependency lint check runs in CI and fails on a forbidden import." "In-memory storage is covered by the engine's integration tests."
- **Phase 2:** "`add` creates a page, an API route and a module that build and run without changes."
- **Phase 3:** "Background tasks, designed in their own RFC, run in the reference app or RealWorld and are covered by tests, marked experimental." "At least one storage backend besides memory passes the same storage tests as the in-memory one."

## Why
- A phase can only be called done if every item can be checked (decision 0020).
- Loosening the rule to "major items" would make "done" a judgement call.

## Consequences
- The roadmap's "done when" lists for phases 1–3 grow by one or two lines each.

## Alternatives considered
See [RFC 0006](../rfcs/0006-phase-0-gaps.md): checks only for major items.
