# 0013: k6 for load tests

**Status:** accepted, amended by [0026](0026-shared-test-repository.md)
**Date:** 2026-12-13
**Answers:** issue [#13](https://github.com/gowove/framework-design/issues/13)

## Context
The testing strategy needs a load-testing tool for throughput, response times, memory under load and concurrent users. Nuxt doesn't prescribe one; Node benchmarks often use `autocannon`.

## Decision
- **k6** runs all load tests: against the reference app (both the Nuxt 4 version and ours), RealWorld and, later, pages using the LiveView-style adapter.
- **Go's own benchmarks** (`testing.B`, compared with `benchstat`) stay for micro-level measurements.
- The same k6 scripts run against both versions of the reference app, so the Nuxt comparison uses identical load.

## Why
- **Realistic scenarios:** several pages in sequence, ramping up users, and many concurrent connections for the LiveView-style adapter.
- **Pass/fail limits that can fail CI**, which fits the performance budgets in testing.md.
- Good reports, and a large community. The tool itself is written in Go.

## Consequences
- Load-test scripts are written in JavaScript, k6's scripting language. They live with each test project; for the twin reference apps, in their shared test repository (decision 0026).
- k6 has to be installed on the runners that run load tests (decision 0016).
- k6 thresholds are kept in line with the performance budgets in testing.md.

## Alternatives considered
- **vegeta:** written in Go and precise at a constant request rate, but its scenarios are basic.
- **oha:** fast and simple, but limited scenarios and no CI limits.
