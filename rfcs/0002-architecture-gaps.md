# RFC 0002: How the code generator reads Go, where modules are registered, how contracts are accepted, and what modules may import

**Status:** accepted. Recorded in decisions [0031](../decisions/0031-code-generator-reads-go.md), [0032](../decisions/0032-contract-parts.md) and [0033](../decisions/0033-module-dependencies.md).

## Summary
Answers the architecture gaps from the [second fresh-eyes review](../reviews/0002-fresh-eyes-review.md): how the code generator gets information out of Go code (3.1), where modules are registered (3.1), which suite proves the page contract and what "accepted in phase 1" means when parts arrive later (2.2, 2.3), and what a module may import (3.6).

## Motivation
- Page declarations, API handlers, the config struct and module build parts are all Go values that the code generator must read. Nothing said how. The reviewer called it "the centre of the architecture".
- Modules are "registered explicitly", but nothing said where.
- The page contract becomes accepted in phase 1, but no conformance suite for it exists, and most of its parts (layouts, actions, deferred loaders, route rules) are only built in phases 2–3.
- Modules weren't in the layer diagram or the dependency rules.

## Proposal

### 1. How the code generator reads Go
How Nuxt does it: `definePageMeta` is read statically from the file at build time (a macro, not run). `nuxt.config` and modules are run as code.

| Option | |
|---|---|
| **Hybrid (recommended)** | Pages, API routes and types are read **statically**: the generator parses and type-checks the source with Go's `go/packages` and `go/types`. Declarations must be plain values it can read without running them. **Module build parts and build settings are run**, in a small generated build program that's only rebuilt when modules or config change. |
| Static only | Everything read without running it. Fastest, but module build parts can't run code. |
| Build and run always | Any Go value works, but every change costs a compile, which hurts `dev` speed (#10). |

### 2. Where modules are registered
How Nuxt does it: `modules: [...]` in `nuxt.config`; the list's order is the order.

| Option | |
|---|---|
| **In the config struct (recommended)** | The typed config (decision 0023) has a modules list. Its order is the registration order, matching #6's leaning. |
| In `main.go` | Plain Go, but the code generator has to find and read that call too. |
| A separate modules file | Clear, but one more special file. |

### 3. How a contract is proven and accepted
Nuxt and Go have no equivalent; Go marks unfinished APIs as experimental.

| Option | |
|---|---|
| **Per part (recommended)** | The engine's contract tests become the **page contract's published conformance suite**. Each part of a contract has its own status; parts built and passing in a phase are accepted then, and later parts stay draft until their phase proves them. |
| Whole contract, when complete | Simple, but no stability for adapter authors until phase 3. |
| Whole contract in phase 1 | Fast, but parts get accepted before any code has used them. |

### 4. What a module may import
How Nuxt does it: a module can use anything (`@nuxt/kit`, Nitro, Vue).

| Option | |
|---|---|
| **Contract and engine (recommended)** | A module may depend on the contract, the engine, and modules it declares as required. Never on the framework layer or an adapter. Enforced by the same lint check. |
| Contract only | Strictest, but the contract has to grow to cover what modules need. |
| Anything | Most flexible, but weakens the dependency rules. |

## Principles affected
- 2 (No magic you can't read): declarations are plain values that the generator reads, and generated code stays readable.
- 7 (Idiomatic Go): Go's own `go/packages` and `go/types`; no reflection at runtime (decision 0003).
- 11 (Tested first): a contract part is only accepted once its conformance suite proves it.

## Testing impact
- A new published conformance suite for the page contract, run against the engine.
- Each contract part's status follows its conformance tests.
- The dependency lint check covers modules.
- Code generator golden files cover the static reading and the build program.

## Alternatives
See the tables above.

## Open questions
- Exactly which Go expressions count as "plain values" in a declaration is settled while building the code generator in phase 2, with golden files.

## Outcome
Accepted as recommended on all four points.
