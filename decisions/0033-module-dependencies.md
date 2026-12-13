# 0033: Modules may depend on the contract and the engine

**Status:** accepted
**Date:** 2026-12-13
**Answers:** [RFC 0002](../rfcs/0002-architecture-gaps.md), point 4
**Related:** decisions 0028 and 0031; [second fresh-eyes review](../reviews/0002-fresh-eyes-review.md), finding 3.6

## Context
Modules weren't in the layer diagram or the dependency rules, so it wasn't said what a module may import. In Nuxt, a module can use anything (`@nuxt/kit`, Nitro, Vue).

## Decision
- A module may depend on **the contract, the engine, and the modules it declares as required**.
- A module **must not depend on the framework layer or on any adapter**.
- **The framework layer loads modules**, from the modules list in config (decision 0031).
- The **same lint check** that enforces the other dependency rules enforces this one.

## Why
- Modules add middleware, routes and use storage, which live in the engine, so they need it.
- Keeping them away from the framework layer and adapters keeps the dependency direction clean: the framework loads modules, not the other way round.
- One lint check for every rule (principle 10: the rules are checked the same way everywhere).

## Consequences
- The layer diagram and the dependency rules in the architecture overview include modules.
- A module that needs something from the framework layer has to get it through the contract or a service.

## Alternatives considered
See [RFC 0002](../rfcs/0002-architecture-gaps.md): contract only, or anything.
