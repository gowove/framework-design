# 0053: Performance budgets, confirmed with measurements

**Status:** accepted
**Date:** 2027-01-02
**Answers:** [issue #15](https://github.com/gowove/framework-design/issues/15), through [RFC 0013](../rfcs/0013-performance-budgets.md)
**Related:** decisions [0016](0016-performance-machines.md), [0019](0019-local-results.md) and [0036](0036-load-test-budgets.md)

## Context
The performance budgets in testing.md were a first draft, to be confirmed with real measurements in phase 1. With the engine, the Go templates adapter and both reference apps built, and the load test running side by side in CI every night, they could be measured: static route matching takes about 13 ns, the binary starts in about 8 ms and is 14.7 MB, and against Nuxt the Wove reference app measured 3.65× the throughput, 0.39× the p95 latency and 0.08× the memory in CI. The same app measured against itself varies by about 5%.

## Decision
- **The Go budgets stay as drafted:** static route matching under 1 µs with no allocations, startup under 100 ms, binary under 20 MB. All are met by a wide margin; small regressions are the slowdown budget's job.
- **The load-test budgets are parity with Nuxt, with a noise margin, enforced nightly:** throughput at least 0.95× Nuxt's, p95 at most 1.05× Nuxt's, memory at most 0.9× Nuxt's, as medians of 5 alternating rounds on one runner. A missed budget fails the nightly run.
- **The slowdown budget between versions is 10%**, checked only side by side: a pull request against its base, on the same runner. A benchmark more than 10% slower fails the check, unless the change explains it.

## Why
- Parity is what decision 0036 promised; the margin keeps the check from failing on noise alone.
- A budget at the noise level (5%) would fail at random.
- Absolute numbers on shared runners are indicative only (decision 0016), so regressions are caught by ratios.

## Consequences
- `reference-tests`' load-test runner checks the margins, and `reference-wove`'s nightly run enforces them.
- `gowove/wove`'s benchmark job fails a pull request above a 10% slowdown.
- Issue #15 is answered.

## Alternatives considered
See [RFC 0013](../rfcs/0013-performance-budgets.md): tightening the Go budgets to the measurements; budgets that protect today's lead, or none enforced until phase 2; keeping the slowdown budget at 5%.
