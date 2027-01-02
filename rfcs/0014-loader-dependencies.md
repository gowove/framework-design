# RFC 0014: How loaders reach their dependencies

**Status:** accepted. Recorded in [decision 0054](../decisions/0054-loader-dependencies.md).
**Related:** decisions [0022](../decisions/0022-writing-pages-and-api-routes.md), [0028](../decisions/0028-module-build-and-runtime.md) and [0031](../decisions/0031-code-generator-reads-go.md)

## Summary
Page declarations are plain values, so the code generator can read them without running them (decision 0031). A plain value can't be handed its dependencies, such as an API client or a database pool, when it's declared. Trying decision 0022's file structure on the reference app showed the gap: its loaders reach the countries API client through a package-level variable that `main` sets at startup. This RFC proposes how loaders receive dependencies instead.

## Motivation
- Decision 0028 says services are typed values that "the app and other modules receive explicitly. Nothing is looked up by name at runtime", but it doesn't say how a loader, declared as a plain value, receives one.
- Package-level variables work, but they're hidden global state: hard to test in parallel, and easy to use before they're set up.
- Every real app has dependencies, so the answer shapes how every page is written.

## Proposal

| Option | What it means |
|---|---|
| **A. Typed dependencies in the loader's signature** | A second loader form, `contract.LoadWith[D, T]{Name: "countries", Func: loadAll}`, where `loadAll(ctx, deps D, in Input) (T, error)`. `D` is any type, usually the app's own struct of services. The app provides it once at startup (`engine.Provide(e, deps)`); `Build` fails clearly if a loader needs a type nobody provided. The code generator reads `D` like it reads `T`. |
| B. Services on the context | The engine puts registered services on the request's context; a loader gets one with `contract.Service[T](ctx)`. Simple, but a missing service is only found at runtime, and it's a lookup by type. |
| C. Package-level variables | What the trial did. No framework support needed, but it's global state. |

**Recommended: A.** It keeps declarations plain values, the dependency shows in the function's signature, a missing one fails at startup, and tests can call a loader with fake dependencies directly.

With A, the reference app's list page becomes:

```go
type Deps struct{ Countries *countries.Client } // the app's services

var All = contract.Page{
	View: "index",
	Loaders: []contract.Loader{
		contract.LoadWith[Deps, []countries.Summary]{Name: "countries", Required: true, Func: loadAll},
	},
}

func loadAll(ctx context.Context, deps Deps, _ contract.Input) ([]countries.Summary, error) {
	return deps.Countries.All(ctx)
}
```

and `main` calls `engine.Provide(e, Deps{Countries: countries.New(url)})`.

Details to settle:
- **One type or several:** an app provides one value per type; a module provides its own type (decision 0028's services).
- **Middleware and API handlers** get the same form (`engine.APIWith`, a middleware form taking `D`), so dependencies work the same everywhere.
- `Load[T]` stays for loaders without dependencies.

## Principles affected
- 2 (No magic you can't read): the dependency is in the signature.
- 7 (Idiomatic Go): explicit parameters instead of global state.
- 10 (Predictable): a missing dependency fails at startup.

## Testing impact
- The page contract's conformance suite gains tests: a loader receives the provided value; building fails when a needed type isn't provided.
- The reference app drops its package-level client.

## Alternatives
See the table above.

## Open questions
None.

## Outcome
Accepted as recommended: option A. Middleware gets its typed form later, when an app needs one; loaders and API routes get it now.
