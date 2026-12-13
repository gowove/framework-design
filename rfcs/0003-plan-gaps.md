# RFC 0003: Scheduling the unscheduled features, v1, load-test budgets, and templates in phase 1

**Status:** accepted. Recorded in decisions [0034](../decisions/0034-feature-schedule.md), [0035](../decisions/0035-v1.md) and [0036](../decisions/0036-load-test-budgets.md).

## Summary
Answers the plan gaps from the [second fresh-eyes review](../reviews/0002-fresh-eyes-review.md): features described but not scheduled (3.2), no v1 in the roadmap (3.3), missing load-test budgets (3.4), and how the Go templates adapter loads `[code].html` in phase 1, before the code generator exists (3.5).

## Motivation
- Shared values, layouts (needed for the "layout before page" ranking), storage, background tasks and the `add` command appear in the documents but in no phase.
- Decision 0030 makes contracts stable "with v1", but the roadmap never mentions v1.
- The roadmap requires load tests not to break "any budget", but no load-test budgets exist.
- `go:embed` rejects `[code].html`, and phase 1 has no code generator to pack the templates.

## Proposal

### 1. When the unscheduled features are built
How Nuxt did it: Nitro's storage came early, since it backs the cache; Nitro's tasks arrived late and are still experimental.

| Option | |
|---|---|
| **Spread by need (recommended)** | Phase 1: shared values, layouts with their loaders, and in-memory storage. Phase 2: `add`, with the CLI. Phase 3: background tasks and other storage backends. |
| As late as possible | A smaller phase 1, but the ranking's layout level and RealWorld's login wait. |
| Cut tasks and `add` | Removed from the plan until after v1. |

### 2. When v1 is
How Nuxt did it: Nuxt 3.0 shipped after a long release-candidate period, with unfinished features behind "experimental" flags.

| Option | |
|---|---|
| **After phase 3 (recommended)** | v1 when phase 3 is done; phase 4 ships as 1.x features marked experimental until proven. |
| After phase 4 | More complete, but the stability promise comes much later. |
| Decide in phase 3 | No v1 point now. |

### 3. Load-test budgets
Nuxt publishes no such budgets.

| Option | |
|---|---|
| **Placeholders now (recommended)** | Rows measured as ratios against Nuxt on the same runner, with numbers set in phase 1 (#15), or phase 4 for LiveView. |
| Concrete numbers now | Clear, but shared runners make absolute numbers unreliable (decision 0016). |
| Ratios only, no budgets | Nothing fails on load tests; the roadmap's wording changes. |

### 4. Templates in phase 1
| Option | |
|---|---|
| **Read from disk (recommended)** | Phase 1 reads templates at runtime with `os.DirFS`, which accepts bracket names; packing into the binary comes with the code generator in phase 2. |
| Tiny packer in phase 1 | A self-contained phase 1 binary, but phase 1 grows. |
| Temporary safe names | Simple, but the trial of decision 0022 in phase 1 becomes less real. |

## Principles affected
- 10 (Predictable): unfinished features ship marked experimental after v1, so users know what may still change.
- 11 (Tested first): load tests get budgets to fail on.

## Testing impact
- Phase 1's page-contract conformance suite covers shared values and the layout level of the stop ranking.
- New load-test budget rows, enforced by k6 thresholds.

## Alternatives
See the tables above.

## Open questions
None.

## Outcome
Accepted as recommended on all four points.
