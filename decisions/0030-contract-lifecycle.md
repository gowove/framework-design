# 0030: When a contract stops being a draft

**Status:** accepted, amended by [0032](0032-contract-parts.md)
**Date:** 2026-12-13
**Related:** decisions 0004 and 0029; the [first fresh-eyes review](../reviews/0001-fresh-eyes-review.md) (finding 3.16)

## Context
All three contracts (page, renderer, module) are "Status: draft". The README said code starts "once the contracts are settled", but nothing said when a contract is settled, and no phase required it.

How others do it: Nuxt has no contracts; it uses version numbers and "experimental" flags. Go's convention is that v0 may change, and v1 brings a compatibility promise.

## Decision
A contract has three statuses:

| Status | When | Changes |
|---|---|---|
| **Draft** | Until its conformance suite passes with at least one real implementation | Through an RFC (decision 0029). Expected while the first implementation is built. |
| **Accepted** | Once proven: the page and renderer contracts in phase 1 (the engine and the Go templates adapter), the module contract in phase 3 | Through an RFC that also says how the conformance suite changes and how existing implementations are affected |
| **Stable** | With the framework's v1 release, after phase 3 ([decision 0035](0035-v1.md)), under Go's compatibility promise | No breaking changes until a new major version |

- **Code starts in phase 1 with the contracts as drafts.** The README is corrected.
- The status at the top of each contract file says which phase makes it accepted.
- *Amended by decision 0032:* statuses apply per part of a contract. A part is accepted when it's built and its conformance tests pass, in the phase that builds it.

## Why
- A contract can't be called settled before real code has used it; the conformance suite is the proof (principle 11).
- Three steps give freedom while building, care once others depend on it, and Go's usual promise at v1.

## Consequences
- The phase 1 "done when" includes accepting the page and renderer contracts; phase 3 includes the module contract.
- Adapter and module authors outside the project should wait for "accepted" before relying on a contract.

## Alternatives considered
- **Accepting all three now:** clear, but they haven't met real code yet.
- **Drafts until v1:** most freedom, but no point where they're settled.
