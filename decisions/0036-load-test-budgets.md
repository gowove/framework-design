# 0036: Load-test budgets as ratios against Nuxt, with numbers set by measurement

**Status:** accepted
**Date:** 2026-12-13
**Answers:** [RFC 0003](../rfcs/0003-plan-gaps.md), point 3
**Related:** decisions 0016, 0017 and 0020; [second fresh-eyes review](../reviews/0002-fresh-eyes-review.md), finding 3.4

## Context
The roadmap said nightly load tests must not "break any budget", and that the LiveView-style adapter must "meet its load-test budget", but testing.md had no throughput, latency, memory or concurrent-user budgets. Nuxt publishes no such budgets.

## Decision
- **Load-test budgets are added now as placeholder rows**, measured side by side against the Nuxt 4 reference app on the same runner (decision 0016):
  - **Throughput:** at least Nuxt's
  - **p95 latency:** no worse than Nuxt's
  - **Memory per instance:** lower than Nuxt's
  - **LiveView-style adapter:** a number of concurrent users with server-side state, at a p95 latency limit
- **The numbers are set by measurement:** the first three in phase 1, with the other budgets (#15); the LiveView row in phase 4.
- **k6 thresholds follow the budgets** (decision 0013), and a broken budget fails the nightly run.

## Why
- Ratios against Nuxt on the same runner are the reliable signal on shared machines (decision 0016).
- Placeholder rows make the roadmap's checks meaningful now, while the numbers come from real measurements.

## Consequences
- testing.md gets the new rows.
- Until phase 1 measures them, the rows can't fail anything.

## Alternatives considered
See [RFC 0003](../rfcs/0003-plan-gaps.md): concrete numbers now, or ratios only without budgets.
