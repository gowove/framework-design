# 0006: Test first, at three levels: unit, end-to-end and performance

**Status:** accepted, amended by [0016](0016-performance-machines.md)
**Date:** 2026-12-13

## Context
The project rests on a contract that several independent parts must honour, on generated code, and on a promise of being faster than Nuxt. None of those can be trusted without tests.

## Decision
- Every feature starts with its tests. Code is written to make them pass.
- Three levels are required: **unit** (including fuzz and conformance tests), **end-to-end** (a real browser) and **performance** (benchmarks, load tests and budgets).
- The contract ships with a **conformance suite** that every adapter and module must pass.
- Performance budgets are enforced in CI.

The details are in [testing.md](../testing.md).

## Why
- Principle 11: tested first.
- The contract only works if it can be checked automatically.
- Performance is a core value, so it has to be measured, not assumed.
- Tests act as documentation that people and AI agents can rely on.

## Consequences
- Each feature takes longer to start, but less time to fix later.
- *Amended by decision 0016:* we need stable load-test results. Without a budget, this is done with side-by-side comparisons on free runners ([decision 0016](0016-performance-machines.md)).
- "Three levels" are the three that every feature must have. [testing.md](../testing.md) splits them further (unit, conformance, golden files, integration, end-to-end and performance).
- We have to build and maintain a Nuxt version of the reference app, for comparison (see decision 0008).
- The test helpers become part of the framework's public API.

## Alternatives considered
- **Writing tests after the code:** tests then tend to describe what was built, not what was intended.
- **Unit tests only:** they can't catch hydration bugs, browser differences or slowdowns.
