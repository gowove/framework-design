# 0054: Loaders receive typed dependencies in their signature

**Status:** accepted
**Date:** 2027-01-02
**Answers:** [RFC 0014](../rfcs/0014-loader-dependencies.md)
**Related:** decisions [0022](0022-writing-pages-and-api-routes.md), [0028](0028-module-build-and-runtime.md) and [0031](0031-code-generator-reads-go.md)

## Context
Page declarations are plain values (decision 0031), so a loader can't be handed its dependencies when it's declared. Trying decision 0022's structure on the reference app showed it: the loaders reached the countries API client through a package-level variable set at startup. Decision 0028 says services are received explicitly, but not how a loader receives one.

## Decision
- **A second loader form, `LoadWith[D, T]`,** whose function takes the request context, a value of type `D` and the input, and returns `T` or an error. `D` is any type, usually the app's own struct of services.
- **The app provides each dependency type once at startup** (`engine.Provide(e, deps)`). Building fails with a clear error if a loader needs a type nobody provided, or if one type is provided twice.
- **Typed API routes get the same form** (`engine.APIWith`). Middleware gets one later, when an app needs it.
- `Load[T]` stays for loaders without dependencies. Declarations stay plain values, and the code generator reads `D` like `T`.

## Why
- The dependency shows in the function's signature (principle 2), with no global state (principle 7).
- A missing dependency fails at startup, not on a visitor's request (principle 10).
- Tests call a loader with fake dependencies directly.

## Consequences
- The page contract gets a new part, "Dependencies", with conformance tests.
- The reference app in Wove drops its package-level client.

## Alternatives considered
See [RFC 0014](../rfcs/0014-loader-dependencies.md): services on the context, or package-level variables.
