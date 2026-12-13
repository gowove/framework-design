# RFC 0006: Repositories, phase checks, `generate` without a server, generated names, and the copyright holder

**Status:** accepted. Recorded in decisions [0040](../decisions/0040-repositories.md), [0041](../decisions/0041-done-when-checks.md), [0042](../decisions/0042-generate-without-a-server.md), [0043](../decisions/0043-generated-code-and-config-names.md) and [0044](../decisions/0044-copyright-holder.md).
**Related:** the [third fresh-eyes review](../reviews/0003-fresh-eyes-review.md) (findings 2.2, 2.5, 3.1, 3.5, 3.6 and 4.6)

## Summary
Answers the design findings from the third fresh-eyes review:
1. Which repositories the organization has, and what each holds (2.2).
2. The phase items that have no "done when" check (2.5).
3. What `generate` does with API routes, page actions and route middleware, and which request steps run when a page is rendered at build time (3.1, 4.6).
4. The names of the generated folder and the config file, whether generated code is committed, and the TypeScript shape of a loader's error (3.5).
5. Who holds the copyright now that the organization exists (3.6).

## Motivation
The review found phase 0 done, but these points are decisions, not wording, so they go through an RFC (decision 0029). Point 1 matters now, because phase 1 creates the first code repositories. The other points must be settled before the phase that builds them, and are cheaper to settle while nothing is built.

## Proposal

### 1. Repositories
Decisions 0005 and RFC 0005 list `gowove/docs`, `gowove/examples` and `gowove/testapps` ("the twin reference apps"). Decisions 0009 and 0026 list five repositories instead, and decision 0026 rejects putting both reference apps in one repository.

| Option | What it means |
|---|---|
| **A. One list, named by role** | Follow decisions 0009 and 0026, and drop `testapps`, which is ambiguous. |
| B. `testapps` holds both reference apps and their shared tests | Fewer repositories, but it reverses decision 0026. |
| C. Keep the names in decision 0005 | Doesn't say where the Nuxt app, our app and RealWorld live. |

How Nuxt does it: the framework is in `nuxt/nuxt`, with the website and examples in their own repositories (`nuxt/nuxt.com`, `nuxt/examples`).

**Recommended: A.** The organization holds:

| Repository | Holds | Created in |
|---|---|---|
| `gowove/wove` | The framework, engine, contract and adapters, in one Go module (decision 0004); the engine's standalone example (phase 3) | Phase 1 |
| `gowove/framework-design` | This repository | Done |
| `gowove/reference-tests` | The shared end-to-end suite, k6 scripts and recorded API responses for the twin reference apps (decision 0026) | Phase 1 |
| `gowove/reference-nuxt` | The Nuxt 4 reference app | Phase 1 |
| `gowove/reference-wove` | The reference app in Wove | Phase 1 |
| `gowove/realworld` | RealWorld in Wove, with its own tests | Phase 2 |
| `gowove/docs` | The docs site, served from GitHub Pages | Phase 2, when docs are written |

There's no `gowove/examples` until there's a need: the standalone engine example lives in `gowove/wove` (roadmap, phase 3). Yggdrasil stays in its own repository, outside the organization.

### 2. Phase items without a "done when" check
Decision 0020 says every phase item has a matching check. These items have none: the dependency lint check and in-memory storage (phase 1), `add` (phase 2), and background tasks and other storage backends (phase 3).

| Option | What it means |
|---|---|
| **A. Add the missing checks** | Keeps decision 0020's rule. |
| B. Loosen the rule to "major items" | Fewer checks, but "major" is a judgement call. |

**Recommended: A.** Add to the roadmap:
- **Phase 1:** "The dependency lint check runs in CI and fails on a forbidden import." "In-memory storage is covered by the engine's integration tests."
- **Phase 2:** "`add` creates a page, an API route and a module that build and run without changes."
- **Phase 3:** "Background tasks, designed in their own RFC, run in the reference app or RealWorld and are covered by tests, marked experimental." "At least one storage backend besides memory passes the same storage tests as the in-memory one."

### 3. `generate` without a server, and build-time rendering
Decision 0037 says `generate` renders every route to files, and a static route is rendered during `build`. It doesn't say what happens to features that need a server, or which steps of the request flow run when there's no real request.

How Nuxt does it: `nuxt generate` renders each page through a real request to the server at build time, so server middleware and route middleware run. API responses fetched while rendering are saved with the page; the API routes themselves aren't deployed, so a form that posts to one fails on the static site.

**3a. Features that need a server, in `generate`:**

| Feature | Options | Recommended |
|---|---|---|
| **Page actions** | Build error; skip and report; leave the form in place | **Build error**, naming the page and the action. A form that can't post is broken, and the build can say so before anything is published. |
| **API routes** | Build error; leave out and report; leave out silently | **Left out and listed in the static build report** (decision 0027). With the fail-on-error flag, the build fails. An app can call an outside API from the browser instead. |
| **Route middleware** | Run at build time; skip it; build error | **Run at build time** (3b). |

**3b. Which steps run at build time** (in `generate`, and for a static route during `build`):

| Option | What it means |
|---|---|
| **A. The same flow, with a build-time request** | Server middleware, route matching, route middleware and loaders all run, on a `GET` request with no cookies and no user. Shared values are empty, as decision 0015 says. |
| B. Loaders only | Faster, but a page can render at build time that its middleware would refuse at runtime. |

**Recommended: A.** One flow is predictable (principle 10). A redirect or error from middleware, like an explicit stop from a loader, skips the page and lists it in the report (decision 0027). For example, an `auth` page is skipped, not published without its check.

### 4. Names left open
**4a. The generated folder.** How Nuxt does it: `.nuxt/`. Go can't use a hidden folder: an import path element can't start with a dot, and the `go` tool ignores such folders.

| Option | What it means |
|---|---|
| **A. `internal/wovegen/`** | A normal Go package that can't be imported from outside the app. Go files start with Go's standard `// Code generated … DO NOT EDIT.` line. TypeScript types go in `internal/wovegen/ts/`. |
| B. `wovegen/` at the root | Visible, but other Go modules could import it. |
| C. A separate folder for TypeScript, such as `.wove/types/` | Matches Nuxt for the TypeScript half, but splits generated code in two places. |

**Recommended: A.**

**4b. Is generated code committed?** How Nuxt does it: `.nuxt/` is ignored by git, and `nuxi prepare` (usually run after install) creates it after a fresh clone.

| Option | What it means |
|---|---|
| A. Neither folder is committed; a `prepare` command | Matches Nuxt. `dev` and `build` regenerate anyway; `wove prepare` makes `go test`, `go vet` and editor support work after a fresh clone. |
| B. Commit the Go code, ignore the TypeScript | The usual Go habit, so plain Go tools work straight after a clone, but generated diffs show up in reviews and can conflict. |
| C. Decide in phase 2 | Leaves it open until `dev` and `build` exist. |

**Recommended: C.**

**4c. The config file.** How Nuxt does it: `nuxt.config.ts` at the root.

| Option | What it means |
|---|---|
| **A. `config.go`** | An ordinary Go file name, in the root package. |
| B. `wove.config.go` | Easy to find for Nuxt developers, but a dotted Go file name is unusual. |
| C. Any file, found by the struct's type | No fixed name, but harder to find by eye. |

**Recommended: A.** Plain Go wins conflicts (decision 0007), and a fixed name keeps conventions readable (principle 1).

**4d. The TypeScript shape of a loader's error.** How Nuxt does it: `useFetch` gives `error` as a `FetchError` with a status code, a status message and a message.

| Option | What it means |
|---|---|
| **A. `{ status: number; message: string } \| null`** | A small, fixed shape for every loader. |
| B. A typed error per loader | More precise, but each loader needs its own error type. |
| C. A string | Simplest, but loses the status. |

**Recommended: A.** The message is the error's public message only. Internal error text is never sent to the browser in production, because loader results are sent as they are ([the page contract](../contracts/page.md#types) says nothing secret may be in them). In `dev`, the full text is shown.

### 5. Copyright holder
Decision 0012 makes Sebastian Johansson the copyright holder "until the organization … is set up and a different holder is chosen". The organization exists, but it isn't a legal entity.

| Option | What it means |
|---|---|
| **A. "The Wove Authors"** | Each contributor keeps the copyright of their own work, as the MIT license already allows. Used by Go ("The Go Authors") and Kubernetes. Nothing changes when someone new contributes. |
| B. Keep Sebastian Johansson | Accurate today, but wrong once others contribute. |
| C. A foundation or company | Needs a legal entity, which doesn't exist. |

How Nuxt does it: "Nuxt Team".

**Recommended: A.** It applies to the code repositories (MIT) and to this repository (CC BY 4.0). Contributors don't sign anything extra.

## Principles affected
- 1 (The folder structure is the API): fixed names for the generated folder and the config file.
- 7 (Idiomatic Go): generated Go code is a normal Go package under `internal/`, and the config file has a plain Go name.
- 10 (Predictable): one request flow at build time and at runtime; build errors and report entries instead of silently broken static sites.

## Testing impact
- **Point 2:** new "done when" checks in phases 1–3; the lint check and storage get CI and integration tests.
- **Point 3:** code generator tests for actions in `generate`; end-to-end tests that middleware runs at build time, that a middleware stop skips the page and reports it, and that API routes are listed in the report.
- **Point 4:** golden files use `internal/wovegen/` and `.wove/types/`; the page contract's conformance suite checks the error shape, and that internal error text isn't sent in production.
- Points 1 and 5 change no test.

## Alternatives
See the tables above.

## Open questions
None.

## Outcome
Accepted, with two changes from the recommendations.
- **Point 1:** as recommended. The reference apps keep three repositories (decision 0026), named `reference-tests`, `reference-nuxt` and `reference-wove`; `docs` comes in phase 2; there's no `examples` and no `testapps`.
- **Point 2:** as recommended, with the checks worded as proposed.
- **Point 3:** as recommended: actions are a build error, API routes are left out and reported, and the full flow runs at build time.
- **Point 4a: option C instead of A.** Generated Go code goes in `internal/wovegen/`, and TypeScript types in `.wove/types/`, like Nuxt's `.nuxt/`.
- **Point 4b: option A instead of C.** Neither folder is committed. `wove prepare` regenerates them after a fresh clone, and is built with the rest of the CLI in phase 2.
- **Points 4c, 4d and 5:** as recommended: `config.go`; `{ status, message }`, with only the public message in production and the full text in `dev`; "The Wove Authors".
