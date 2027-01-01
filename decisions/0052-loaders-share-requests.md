# 0052: Loaders share requests with `Once`

**Status:** accepted
**Date:** 2027-01-01
**Answers:** [RFC 0012](../rfcs/0012-loaders-sharing-requests.md)
**Related:** decisions [0010](0010-page-data-model.md) and [0021](0021-caching-stops-and-redirects.md)

## Context
All loaders of a request run in parallel and can't use each other's results (decision 0010). Building the reference app in Wove showed the cost: the country page's `neighbours` loader needs the country's borders, so it asked the countries API for the country a second time. The page contract also had the same question open between a layout's loaders and a page's.

## Decision
- **The contract gets `Once(ctx, key, fn)`.** Within one request, `fn` runs once per key; every loader asking for the same key waits for that call and gets the same result or error. A panic in `fn` is a panic in every loader that asked.
- **The engine gives each request its own store** for `Once`. The shared call runs on the request's context, so cancelling one loader doesn't cancel it for the others.
- **Loaders stay independent and parallel**, and decision 0021's stop ranking doesn't change.
- `Once` lives in the **contract package**, so every engine supports it, and the page contract's conformance suite checks it. Outside a request, `Once` just calls `fn`.

## Why
- It removes double requests with one small, explicit helper: sharing is by key, in the loader's code (principle 2).
- The parallel model and the ranking stay exactly as they are (principle 10).
- It answers the layout-and-page question the same way.

## Consequences
- The page contract gets a new phase 1 part, "Shared requests within a request".
- The reference app in Wove asks the countries API once per country page.

## Alternatives considered
See [RFC 0012](../rfcs/0012-loaders-sharing-requests.md): declared dependencies between loaders, or leaving it as it was.
