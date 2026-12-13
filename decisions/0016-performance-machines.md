# 0016: Free GitHub runners, with side-by-side comparisons

**Status:** accepted
**Date:** 2026-12-13
**Answers:** issue [#14](https://github.com/gowove/framework-design/issues/14)

## Context
Load-test results are only comparable when they come from stable hardware. Ordinary CI machines share their CPUs with other users, so absolute results can vary by 10–20% between runs. The project has no budget for paid or dedicated machines.

## Decision
- **Performance tests run on GitHub's free hosted runners.**
- **Comparisons run side by side in the same job, on the same machine:** Nuxt against ours, and the main branch against a pull request. The two sides alternate several times (A, B, A, B...).
- **Results are reported as ratios** between the two sides, for example "2.3× faster" or "4% slower", with the median and spread over all rounds.
- **Absolute numbers** (requests per second, milliseconds) are published as **indicative only**, together with the runner's hardware.
- **Maintained by Sebastian Johansson**, as part of the CI setup.
- **This is a stopgap.** The goal is to move to **dedicated, consistent machines** once funds, sponsors or a suitable free option (such as Oracle Cloud's Always Free tier) appear. Free runners are what we can afford now, not what we'd choose.

## Why
- Free, with no hardware to maintain.
- What matters most is comparison: against Nuxt, and old version against new. Running both sides on the same machine in the same job cancels most of the shared hardware's noise.
- Alternating rounds cancels slow drift during a run, such as other users' load changing.

## Downsides of free runners
- **Noisy results:** the CPUs are shared with other users, so the same test can vary by 10–20% between runs. Side-by-side runs reduce this, but don't remove it.
- **Absolute numbers can't be trusted:** requests per second, startup time and latency depend on whatever else runs on the machine. Budgets like "startup under 100 ms" can fail or pass by luck.
- **Small regressions can hide:** a 2–3% slowdown can disappear in the noise, so the 5% limit is hard to enforce reliably.
- **Hardware can change without notice:** GitHub may move runners to other CPU types, which breaks comparisons over time (for example a performance history across releases).
- **No control over the machine:** CPU frequency scaling, turbo and background services can't be turned off or pinned.
- **Limited resources:** a few CPU cores and limited memory, so heavy load tests can't push either framework to its real limit, and the load generator (k6) competes with the server being tested on the same machine.
- **Time limits:** free minutes are capped for private repositories, and long jobs have a maximum run time, which limits how many rounds we can run.
- **Weaker public claims:** results from shared machines are easier for others to question, which matters for the Nuxt comparison (decision 0017).

## Future: dedicated machines
The wish is to move load tests and the Nuxt comparison to dedicated machines when possible. That would give:
- stable absolute numbers, so budgets can be absolute again;
- a reliable performance history across releases;
- the load generator on a separate machine from the server being tested;
- stronger public results.

Until then, side-by-side ratios on free runners are the main signal, and absolute numbers are indicative only. Results from a local machine can complement them (decision 0019).

## Consequences
- **Absolute budgets are shaky on shared machines** (for example "startup under 100 ms"). Phase 1 decides, with real measurements, which budgets stay absolute and which become ratios against the main branch ([#15](https://github.com/gowove/framework-design/issues/15)). The 5% slowdown limit may need to be looser, or checked only on side-by-side ratios.
- Every performance job runs both sides, so jobs take roughly twice as long.
- Private repositories have a monthly allowance of free minutes; public repositories don't have that limit. Nightly load tests may need to run less often while the framework repository is private.
- Earlier documents that mention dedicated machines (decisions 0006 and 0013, and the testing strategy) are updated to point here.

## Alternatives considered
- **A dedicated-CPU cloud server:** stable and cheap, but not free.
- **GitHub's larger hosted runners:** paid, and still shared hardware.
- **A physical machine owned by the maintainer, used as the CI machine:** not practical. (Local results from it are still useful as a complement, see decision 0019.)
- **Oracle Cloud Always Free:** dedicated cores for free, but needs a credit card at sign-up, free capacity can be scarce, idle servers can be reclaimed, and it needs maintaining.
- **Counting CPU instructions** (for example CodSpeed): almost no noise, but only for micro-benchmarks, and its Go support needs checking. Could be added later as a complement.
