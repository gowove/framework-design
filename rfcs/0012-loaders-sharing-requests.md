# RFC 0012: Loaders that need the same data

**Status:** accepted. Recorded in [decision 0052](../decisions/0052-loaders-share-requests.md).
**Related:** decisions [0010](../decisions/0010-page-data-model.md) and [0021](../decisions/0021-caching-stops-and-redirects.md); the open question in [contracts/page.md](../contracts/page.md#open-questions)

## Summary
All loaders of a request run in parallel and can't use each other's results (decision 0010). Building the reference app in Wove showed what that costs: the country page's `neighbours` loader needs the country's borders, so it asks the countries API for the country a second time. This RFC proposes how loaders can share a request without giving up the parallel model and the fixed stop ranking.

## Motivation
- **Double requests.** The Wove reference app calls the countries API twice per country page. Nuxt's version awaits the country first, then asks for the neighbours.
- **The open question** in the page contract ("can a page loader wait for a layout loader's result?") is the same problem between levels.
- The first local comparison still shows Wove ahead (2.29× the throughput of Nuxt, see `gowove/wove/benchmarks/results`), but every real app with related data would pay for this.

## Proposal

| Option | What it means | Nuxt and others |
|---|---|---|
| **A. Shared requests within a request** | The engine gives each request a small cache. A helper, `contract.Once(ctx, key, fn)`, runs `fn` once per key per request; a second loader asking for the same key waits for the first call and gets the same result. Loaders stay independent and parallel; the ranking doesn't change. | Like Nuxt's `useFetch` deduplicating by key, and React's `cache()`. |
| B. Declared dependencies | A loader names the loaders it needs (`After: []string{"country"}`) and receives their results; the engine runs it after them. | Like SvelteKit's `await parent()`. Changes "all loaders run in parallel", and makes the ranking and cancellation rules more complex (a loader waiting on a stopped one). |
| C. Leave it | Apps call twice, or load related data in one loader. | |

**Recommended: A.** It removes the double request with one small helper, keeps decision 0021's ranking exactly as it is, and answers the open question too: a layout loader and a page loader can share a request the same way.

With A, the reference app's `neighbours` loader becomes:

```go
c, err := contract.Once(ctx, "country:"+code, func(ctx context.Context) (countries.Details, error) {
	return api.Country(ctx, code)
})
```

and the `country` loader makes the same call, so the countries API is asked once.

Details to settle:
- **Cancellation:** a shared call runs on the request's context, not on one loader's, so cancelling the loader that started it doesn't cancel it for the others.
- **Errors and panics** are shared like results: both loaders see the same error; a panic in the shared function counts as a panic in each loader that asked.
- **Scope:** one request only. Caching across requests stays with route rules (decision 0021).

## Principles affected
- 2 (No magic you can't read): sharing is explicit, by key, in the loader's code.
- 10 (Predictable): the ranking doesn't change.

## Testing impact
- The page contract's conformance suite gains tests: two loaders sharing a key call the function once; an error is seen by both; cancelling one loader doesn't cancel the shared call for the other.
- The reference app drops its second countries API request; its load-test numbers change.

## Alternatives
See the table above.

## Open questions
None. `Once` lives in the contract package, so every engine must support it and the conformance suite checks it.

## Outcome
Accepted as recommended: option A, with `Once` in the contract.
