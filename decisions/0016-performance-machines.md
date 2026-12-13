# 0016: Free GitHub runners, with side-by-side comparisons

**Status:** accepted
**Date:** 2026-12-13
**Answers:** issue #14

## Context
Load-test results are only comparable when they come from stable hardware. Ordinary CI machines share their CPUs with other users, so absolute results can vary by 10–20% between runs. The project has no budget for paid or dedicated machines.

## Decision
- **Performance tests run on GitHub's free hosted runners.**
- **Comparisons run side by side in the same job, on the same machine:** Nuxt against ours, and the main branch against a pull request. The two sides alternate several times (A, B, A, B...).
- **Results are reported as ratios** between the two sides, for example "2.3× faster" or "4% slower", with the median and spread over all rounds.
- **Absolute numbers** (requests per second, milliseconds) are published as **indicative only**, together with the runner's hardware.
- **Maintained by Sebastian Johansson**, as part of the CI setup (decision 0009).
- **Revisit** if funds or sponsors appear, or if a free dedicated option (such as Oracle Cloud's Always Free tier) becomes practical.

## Why
- Free, with no hardware to maintain.
- What matters most is comparison: against Nuxt, and old version against new. Running both sides on the same machine in the same job cancels most of the shared hardware's noise.
- Alternating rounds cancels slow drift during a run, such as other users' load changing.

## Consequences
- **Absolute budgets are shaky on shared machines** (for example "startup under 100 ms"). Phase 1 decides, with real measurements, which budgets stay absolute and which become ratios against the main branch ([#15](https://github.com/SebbeJohansson/framework-design/issues/15)). The 5% slowdown limit may need to be looser, or checked only on side-by-side ratios.
- Every performance job runs both sides, so jobs take roughly twice as long.
- Private repositories have a monthly allowance of free minutes; public repositories don't have that limit. Nightly load tests may need to run less often while the framework repository is private.
- Earlier documents that mention dedicated machines (decisions 0006 and 0013, and the testing strategy) are updated to point here.

## Alternatives considered
- **A dedicated-CPU cloud server:** stable and cheap, but not free.
- **GitHub's larger hosted runners:** paid, and still shared hardware.
- **Your own physical machine:** not practical.
- **Oracle Cloud Always Free:** dedicated cores for free, but needs a credit card at sign-up, free capacity can be scarce, idle servers can be reclaimed, and it needs maintaining.
- **Counting CPU instructions** (for example CodSpeed): almost no noise, but only for micro-benchmarks, and its Go support needs checking. Could be added later as a complement.
