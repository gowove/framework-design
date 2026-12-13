# 0019: Results from local machines

**Status:** accepted
**Date:** 2026-12-13
**Related:** [decision 0016](0016-performance-machines.md)

## Context
CI performance results come from shared free runners (decision 0016), which are noisy. Sebastian's local machine is quieter and more controllable, so results from it are useful, but the machine changes over time: new hardware, OS updates, new Go, Node or k6 versions, different power settings. Results are only comparable when the setup is the same.

Nuxt has no official place for performance results; people post their own benchmarks in blog posts or issues, usually without machine details. Go's `go test -bench` already prints the OS, architecture and CPU model, and `benchstat` compares result files. k6 can save results as JSON.

## Decision

### Stored in the framework repository
- Results live in a **`benchmarks/results/` folder in the framework repository**, one file (or folder) per run.
- Each run stores the raw output (`go test -bench` text, k6 JSON) plus a short summary: date, framework commit, what was measured, and which machine profile was used.

### Machine profiles
- Each setup is described in a **machine profile file** in `benchmarks/machines/`, with:
  - CPU model and number of cores, RAM, storage type
  - OS and version
  - Go, Node, Nuxt and k6 versions
  - power mode and anything else that affects speed (for example plugged in, no other heavy programs running)
- **Every result points to a profile.**
- **Any change to the setup means a new profile.** Old profiles are kept, never edited, so old results stay explainable.
- **Results are only compared within the same profile.** Comparing across profiles is allowed only as a clearly marked rough indication.

### Local results are supplementary
- Results from a local machine are clearly **labelled "local"**.
- They **never block a pull request** and are never used for budgets in CI.
- They're used to **follow trends over time** and to **double-check CI results** when the noise on free runners makes a result unclear.
- They **can be published**, always together with their machine profile and raw data, in the same open way as decision 0017.

## Why
- Keeping results in the repository versions them next to the code they measured.
- Machine profiles make a changing machine manageable: a change is visible, and comparisons stay fair.
- Treating local results as supplementary keeps CI the shared, reproducible signal, while still using the quieter machine.

## Consequences
- The framework repository grows with result files. Raw data should be kept small (summaries, not full traces).
- Running a local benchmark has to record the profile and commit, so phase 1 needs a simple, documented way to run and save them (for example a script or a CLI command).
- If dedicated machines come later (decision 0016), they get their own profiles in the same folder, and the same format works for them.

## Alternatives considered
- **A separate results repository:** keeps the framework repository smaller, but results are further from the code.
- **Posts in GitHub Discussions:** easy to write, but hard to compare and not machine-readable.
- **Machine details written into each result instead of profiles:** simpler, but harder to see when the setup changed.
- **Normalizing with a reference benchmark:** allows comparing across machines, but adds guesswork.
- **Local results equal to CI:** a stronger signal, but only one person can reproduce them.
- **Local results kept private:** loses useful data.
