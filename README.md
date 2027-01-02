# Wove: framework design

Design documents for a Go web framework that is **spiritually similar to Nuxt**: strong conventions, full-stack, type-safe, and simple to deploy. It is not a port of Nuxt.

This repository holds writing only: philosophy, architecture, contracts, decisions, RFCs, reviews, the roadmap, the testing strategy, the glossary and research. Code lives elsewhere, starting in phase 1 with the contracts as drafts (see [decision 0030](decisions/0030-contract-lifecycle.md)).

> **Name:** the framework is called **Wove** (see [decisions/0005-naming.md](decisions/0005-naming.md)). It lives in the GitHub organization [`gowove`](https://github.com/gowove), and its Go module is `github.com/gowove/wove`. Only the framework has a name: these documents refer to the other parts by their role, *the engine*, *the contract* and *adapters*.

**Status:** phases 0 and 1 are done, except naming phase 2's testers; phase 2 (the code generator, CLI and Vue adapter) has started. See the [roadmap](roadmap.md).

## In one paragraph

Go owns the server: routing, data loading, middleware, the API, caching and background work. The browser is handled by a **renderer adapter**. The default adapter is Vue through Inertia. A Go templates adapter, with no JavaScript, is built first to prove the contract, and a server-driven, LiveView-style adapter is the experiment. Conventions (where a file sits decides what it does) are turned into generated, readable Go code and TypeScript types. The result ships as a single binary, plus Node if you use server rendering with the Vue adapter (see [decision 0025](decisions/0025-node-for-server-rendering.md)). It needs Go 1.25 or later.

## Who it is for

Both audiences, with Nuxt developers first (see [decisions/0007-primary-audience.md](decisions/0007-primary-audience.md)):

- **First:** teams and developers who know Nuxt and want a Go backend.
- **Also:** Go developers who want conventions and a full-stack framework without giving up idiomatic Go.

When the two pull in different directions, **Go idioms win**.

## What it is not

- Not a Nuxt port, and not compatible with Nuxt projects.
- Not Go running in the browser (see [research/go-in-the-browser.md](research/go-in-the-browser.md)).
- Not a framework full of magic: anything that is generated can be opened and read.

## Map of this repository

| Path | Contents |
|---|---|
| [philosophy.md](philosophy.md) | The principles. Read this first. |
| [glossary.md](glossary.md) | Fixed meanings for the words we use |
| [architecture/overview.md](architecture/overview.md) | The layers and how they depend on each other |
| [contracts/](contracts/) | Plain-language specs: page, renderer, module |
| [decisions/](decisions/) | One short record per decision, explaining why |
| [rfcs/](rfcs/) | Open questions and proposals |
| [reviews/](reviews/) | Fresh-eyes reviews of the whole repository, cited by finding number |
| [research/](research/) | Background: Nuxt's foundations, Laravel Go, Go in the browser |
| [testing.md](testing.md) | Test-first strategy: unit, end-to-end and performance |
| [roadmap.md](roadmap.md) | Phases and when each one counts as done |

## How to contribute

- **To propose any decision:** open an RFC in `rfcs/`. The decision record is added in the same pull request (see [decision 0029](decisions/0029-rfcs-for-every-decision.md)).
- **To use a term:** check the glossary first. If a term isn't there, add it.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full process.

## License

The framework's code will be MIT-licensed. This repository's documents will be licensed under CC BY 4.0 once it's public; until then it stays private. See [decisions/0012-licenses.md](decisions/0012-licenses.md).
