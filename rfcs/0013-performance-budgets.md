# RFC 0013: Performance budgets, confirmed with measurements

**Status:** accepted. Recorded in [decision 0053](../decisions/0053-performance-budgets.md).
**Answers:** issue [#15](https://github.com/gowove/framework-design/issues/15)
**Related:** decisions [0016](../decisions/0016-performance-machines.md), [0019](../decisions/0019-local-results.md) and [0036](../decisions/0036-load-test-budgets.md); [testing.md](../testing.md#performance-budgets-first-draft)

## Summary
Phase 1 asks for the first draft of the performance budgets to be confirmed or adjusted with real measurements, including the load-test ratios against Nuxt (decision 0036). The measurements now exist. This RFC proposes the numbers.

## Motivation
The budgets in testing.md were guesses. The engine, the Go templates adapter and both reference apps now exist, and the load test runs side by side in CI every night, so the guesses can be checked.

## Measurements

| What | Budget (draft) | Measured | Where |
|---|---|---|---|
| Matching a static route | Under 1 µs, no allocations | About 13 ns, 0 allocations | `gowove/wove`, `BenchmarkMatchStatic`; a test enforces both |
| Startup time of the built binary | Under 100 ms | About 8 ms to the first answer | Local, [claude-cloud-container-2027-01](https://github.com/gowove/wove/tree/main/benchmarks/machines) |
| Binary size (reference app) | Under 20 MB | 14.7 MB (10.1 MB stripped) | Local |
| Throughput against Nuxt | At least Nuxt's | 3.65× in CI (4 cores), 2.29× locally | Side by side, caching off, phase 1 pages |
| p95 latency against Nuxt | No worse than Nuxt's | 0.39× in CI, 0.67× locally | Same runs |
| Memory per instance against Nuxt | Lower than Nuxt's | 0.08× in CI (22 MB against 282 MB), 0.10× locally | Same runs |
| Slowdown between versions | No more than 5% | The same app measured against itself varies by about 5% | Local, side by side |

The CI numbers come from `gowove/reference-wove`'s nightly workflow; the local ones are in `gowove/wove/benchmarks/results/2027-01-01-local-reference-phase1`.

## Proposal

### 1. The budgets for the Go side
| Option | What it means |
|---|---|
| **A. Keep them as they are** | All three are met by a wide margin; they still catch a large regression. |
| B. Tighten them to the measurements | For example static matching under 100 ns and startup under 25 ms. Catches smaller regressions, but absolute numbers on shared runners are noisy (decision 0016). |

**Recommended: A.** Small regressions are the slowdown budget's job.

### 2. The load-test budgets against Nuxt
| Option | What it means |
|---|---|
| **A. Parity, with a noise margin, enforced nightly** | Throughput at least 0.95× Nuxt's, p95 at most 1.05× Nuxt's, memory at most 0.9× Nuxt's, as medians over 5 alternating rounds. The nightly run fails when one is missed. This is decision 0036's intent, with room for the 5% noise. |
| B. Protect the lead | For example throughput at least 2×, p95 at most 0.75×, memory at most 0.25×. Keeps today's advantage as a promise, but the lead can shrink legitimately as features arrive (head, actions, the Vue adapter's server rendering). |
| C. Don't enforce yet | Report only, until phase 2 brings the Vue adapter, which is the real comparison. |

**Recommended: A.** It's what decision 0036 promised, and the noise margin keeps it from failing at random.

### 3. The slowdown budget between versions
| Option | What it means |
|---|---|
| **A. 10%, on side-by-side ratios only** | benchstat's comparison of a pull request against its base (already in `gowove/wove`'s CI) fails above 10% on any benchmark, unless the change explains it. |
| B. Keep 5% | The noise alone is about 5%, so it would fail at random. |

**Recommended: A.**

## Principles affected
- 11 (Tested first): budgets that CI enforces.

## Testing impact
- The nightly side-by-side run enforces the load-test budgets (`enforce-budgets: 'true'`, with the margins above in `reference-tests`' runner).
- `gowove/wove`'s benchmark job fails a pull request above a 10% slowdown.
- testing.md's budget table gets the numbers and closes #15.

## Alternatives
See the tables above.

## Open questions
None.

## Outcome
Accepted as recommended on all three points.
