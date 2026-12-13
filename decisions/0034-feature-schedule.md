# 0034: Scheduling shared values, layouts, storage, background tasks and add; templates from disk in phase 1

**Status:** accepted
**Date:** 2026-12-13
**Answers:** [RFC 0003](../rfcs/0003-plan-gaps.md), points 1 and 4
**Related:** decisions 0020 and 0022; [second fresh-eyes review](../reviews/0002-fresh-eyes-review.md), findings 3.2 and 3.5

## Context
Shared values, layouts, the engine's storage, background tasks and the `add` command were described but not scheduled in any phase. And `go:embed` rejects `[code].html`, while phase 1 has no code generator to pack the Go templates (decision 0022).

How Nuxt did it: Nitro's storage came early, since it backs the cache; Nitro's tasks arrived late and are still experimental.

## Decision

### When each feature is built
| Feature | Phase | Why then |
|---|---|---|
| **Shared values** | 1 | Part of the page contract and the request flow; RealWorld's login needs them in phase 2 |
| **Layouts, with their loaders** | 1 | The stop ranking's "layout before page" level can only be tested with layouts. Head handling stays in phase 2. |
| **In-memory storage** | 1 | The engine's basic storage; the cache in phase 3 is built on it |
| **`add`** | 2 | Comes with the rest of the CLI |
| **Background tasks** | 3 | A production feature; marked experimental until proven |
| **Other storage backends** | 3 | Needed for caching across several instances |

### Templates in phase 1
- In phase 1, the hand-wired app **reads the Go templates from disk at runtime**, with `os.DirFS`, which accepts bracket names such as `[code].html`.
- **Packing the templates into the binary** comes with the code generator in phase 2 (decision 0022).
- So the phase 1 binary needs its `app/pages/` folder next to it; that's fine for a test setup.

## Why
- Phase 1's engine can't prove the stop ranking or the request flow without layouts and shared values.
- Storage before caching mirrors Nitro, where storage backs the cache.
- Reading from disk keeps the real `[code].html` names in phase 1, so the trial of decision 0022's structure is real, with nothing temporary to rename.

## Consequences
- Phase 1 grows a little: shared values, layouts and in-memory storage.
- The page contract's part table and the roadmap are updated.
- Background tasks need their own design (an RFC) before phase 3.

## Alternatives considered
See [RFC 0003](../rfcs/0003-plan-gaps.md): building them as late as possible, or cutting tasks and `add`; a tiny packer in phase 1, or temporary safe names.
