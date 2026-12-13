# Fresh-eyes review 2

**Date:** 2026-12-13
**Covers:** the repository as of the merge of pull request #37 (decision 0030)

An independent, read-only review session with no knowledge of the discussions read the whole repository, the issues and the milestones, and tried to explain the project back, as phase 0's "done when" asks. Decisions and pull requests cite its findings by number (for example "finding 2.3"). The report is kept as it was delivered; findings fixed later are not edited here.

---

# Fresh-eyes review of `SebbeJohansson/framework-design`

Scope: I read every Markdown file and the `.github/` templates, all 37 GitHub issues and PRs (with their comments), the 3 milestones and the labels. Nothing was changed. A script found no broken relative links. Every `decision NNNN` reference points to a file that exists.

## 1. Explain the project back

**What and why.** This is the design for a Go web framework that works like Nuxt (file conventions, full stack, typed, simple to deploy) but is not a port of it. It is for Nuxt developers who want a Go backend first, and for Go developers who want conventions second. When the two groups disagree, idiomatic Go wins. It exists because Go has no framework with Nuxt's developer experience (this "why" is only stated in decision 0007, line 19). It has one maintainer, Sebastian Johansson, who approves every decision.

**Architecture.** There are four layers.
- **Contract:** depends only on the standard library. It defines pages, loader results, renderers and modules.
- **Engine:** depends only on the contract. It is the Nitro-like server: routing, middleware, caching, storage and route rules.
- **Renderer adapters:** depend only on the contract. There are three: Go templates (no JavaScript, built first to prove the contract), Vue through Inertia (the default, with server rendering through a Node child process) and a LiveView-style adapter (the experiment).
- **Framework:** depends on everything. It holds the conventions, the code generator and the CLI (`dev`, `build`, `generate`, `add`).

A lint check enforces these dependency rules. Modules extend the framework with a build part and a runtime part. Everything starts as one Go module; the contract and engine are split into their own Go modules in phase 4.

**A page, from request to HTML.** The view file under `app/pages/` (for example `countries/[code].vue`) decides the route. If the page has data, it also has a typed "page declaration" in an ordinary Go file nearby that points to the view. The declaration holds the loaders, layout, middleware, actions, route rule, head and parameter list.

A request goes through these steps:
1. Server middleware runs.
2. The route is matched.
3. The route rule is checked, and a cached whole response may be returned here.
4. Route middleware runs.
5. All named loaders of the page and its layout run in parallel. Each loader returns data, an error, an error page or a redirect.
6. Stops are settled by a fixed ranking: a panic first, then the outer level, then an explicit stop over a required-loader failure, then declared order.
7. Shared values are added.
8. The adapter renders `{ data, error }` for each loader plus the shared values. The engine writes redirects, unless the adapter declares it writes them itself.

Deferred loaders and partial reruns reuse this flow. Forms post to named page actions. The code generator turns Go types into TypeScript types.

**Testing and performance.** Tests come first. The levels are unit tests (run with the race detector, plus fuzzing), conformance suites for adapters and modules, golden files, integration tests, Playwright end-to-end tests tagged by phase, and performance tests (Go benchmarks and k6).

There are three test projects:
- a REST Countries reference app, built in both Nuxt 4 and this framework, with a shared test repository
- RealWorld (Conduit)
- Yggdrasil (Sebastian's existing project)

Performance runs on free GitHub runners, with the two sides run alternately in the same job and results reported as ratios. Local results are stored with machine profiles. The draft budgets are confirmed in phase 1. The Nuxt comparison is published with caching off in phase 2 and both ways in phase 3.

**Phases.**
- **Phase 0, design:** needs the name, the GitHub organization, and every open question answered or postponed.
- **Phase 1, tests, contract and engine:** starts only once the name and organization exist. It covers the test setup, the hand-wired reference app, the engine and the Go templates adapter, and ends with the page and renderer contracts accepted.
- **Phase 2, code generator, CLI and Vue adapter:** also config, actions, deferred loaders and the first success tests with real users.
- **Phase 3:** route rules, caching, `generate`, modules and the standalone engine docs.
- **Phase 4:** the LiveView-style adapter, Yggdrasil, streaming, layers, single-file pages and the Go module split.

Each phase starts only when the previous phase's "done when" list is met.

**Undecided.**
- The name (#18) and the organization.
- Postponed: #15 (budgets) and #2 (testers) to phase 1; #10, #11 and #12 to phase 2; #5 (hooks) and #6 (module order) to phase 3.
- Smaller open points: layout sharing between adapters, page loaders waiting for layout loaders, caching partial reruns, and non-personal shared values on cached routes.

## 2. Contradictions

2.1 **What a "component" is.**
- `contracts/page.md` line 14 makes "Component" a required part, "The name of the view to render, for example `countries/detail`". `glossary.md` line 11 also says a page is "made of a route, zero or more named loaders and a component name".
- `contracts/page.md` line 25 and decision 0022 (lines 28–31, 40–42) say the view file itself decides the route, the declaration points to it with `View: "[code]"`, and a page without data needs no Go code. Under that model, a name like `countries/detail` can't exist.
- Current: 0022. The table row and the glossary entry are stale.

2.2 **What proves the page contract.**
- `contracts/page.md` line 3 says the contract "becomes accepted in phase 1, once the engine passes its conformance suite".
- `glossary.md` line 29 and `testing.md` lines 20–22 say conformance suites are for adapters and modules. `contracts/renderer.md` line 62 says the engine has "its own tests (not the adapter's)". No page-contract conformance suite is described anywhere. Decision 0030 line 18 says "the engine and the Go templates adapter".
- Which suite accepts the page contract is undefined.

2.3 **"Accepted" in phase 1 versus parts built later.**
- Decision 0030 line 17 says a contract stays a draft "until its conformance suite passes with at least one real implementation". `roadmap.md` line 35 accepts the page and renderer contracts in phase 1.
- But layouts and head (roadmap line 47), actions (50), deferred loaders and partial reruns (51), and route rules, caching, parameter lists and adapter overrides (72–75) only arrive in phases 2–3.
- So most of the contract is "accepted", meaning changes need an RFC that covers the conformance suite, before any implementation of those parts exists.

2.4 **The Go templates adapter can't cover the whole reference app.**
- `roadmap.md` line 84 (phase 3 done): "The Go templates adapter covers every page of the reference app."
- The reference app has a client-only Search page (decision 0008 line 31), and `glossary.md` line 49 says client-only is supported "only [by] adapters that render in the browser". The Go templates adapter has no JavaScript.

2.5 **Does every feature need performance tests?**
- `testing.md` line 3 says "Every feature must have unit, end-to-end and performance tests". `philosophy.md` line 38 says the same.
- `testing.md` lines 126–127 (definition of done) require "Unit, integration and end-to-end tests", and benchmarks only "if it's on a hot path".

2.6 **Is caching a module or part of the engine?**
- `contracts/module.md` line 7: "The framework's own features (for example caching or auth helpers) should use this same contract." `philosophy.md` principle 8 (line 29) agrees.
- `architecture/overview.md` line 37 and `glossary.md` line 8 put caching in the engine. The roadmap builds caching in phase 3, alongside the module system, not as a module.

2.7 **Decision 0015's stale "Why".**
- Decision 0015 line 37 says "Failing the build on errors avoids publishing broken static pages".
- The amended line 30 and decision 0027 say the build succeeds by default and skips failing pages. Current: 0027.

2.8 **How the naming decision gets made.**
- Decision 0005 line 116: "Decide, and mark this record as accepted."
- Decision 0029 lines 13 and 20 say every decision from now on starts as an RFC, and only "decisions 0001–0030 … stay as they are". `rfcs/0001-open-questions.md` line 5 says answering a question takes an RFC. `rfcs/README.md` line 3 calls 0001–0030 the exception.
- It is unclear whether #18 needs an RFC or a direct edit of 0005. Current: 0029, which implies an RFC.

2.9 **Where the standalone engine lives.**
- Decision 0009 line 8 lists "later a standalone engine" among the project's repositories.
- Decision 0020 lines 33–34, `architecture/overview.md` line 89 and `roadmap.md` line 96 only speak of a separate Go module.
- If the engine moves to a new repository, its import path changes, which 0009 lines 33–34 call a breaking change.

2.10 **Is RealWorld compared with Nuxt?**
- Decision 0008 line 47 lists RealWorld as "Fair comparison with Nuxt 4: Yes (existing Nuxt versions)".
- Decision 0017, `testing.md` lines 71–75 and the roadmap only compare the reference app. `testing.md` line 95 says "comparison with other frameworks".

2.11 **What an adapter receives.**
- `contracts/renderer.md` line 11 says rendering a page includes "after a failed form action, the action's result".
- `contracts/page.md` lines 130–133 ("What the contract guarantees to adapters") list only loader results and shared values.

2.12 **What the contract defines.**
- `glossary.md` line 9 says the contract defines "what a page is and what a renderer must do".
- `architecture/overview.md` line 36 and `contracts/module.md` include modules.

## 3. Gaps

3.1 **How the code generator gets information out of Go code.** Page declarations (`View: "[code]"`, loader lists), API handler calls (`Get("[code]", ...)`), the config struct's defaults and build settings (decision 0023 line 17) and module build parts (decision 0028 line 14) are all Go values that the code generator must read. Nothing says whether it parses the source or compiles and runs a program. Nothing says where modules are registered (`contracts/module.md` line 45 only says "explicitly"). This is the centre of the architecture.

3.2 **Features that are described but not scheduled in any phase.**
- Shared values (the phase 1 engine list on `roadmap.md` line 24 doesn't include them, and no other phase does).
- Background tasks and storage (`glossary.md` line 8, `architecture/overview.md` line 37), which are only named.
- The `add` command (`architecture/overview.md` line 39, `glossary.md` line 51).
- Whether layouts and layout loaders exist in phase 1, even though the phase 1 engine must rank "layout before page".

3.3 **No v1 in the roadmap.** Decision 0030 line 19 ties "stable" to the framework's v1 release, but `roadmap.md` never mentions v1.

3.4 **Load-test budgets don't exist.**
- `roadmap.md` line 86 ("without breaking any budget") and line 99 (the LiveView adapter "meets its load-test budget") depend on them.
- `testing.md` line 63 says k6 thresholds match budgets.
- But the budget table (`testing.md` lines 81–87) has no throughput, latency, memory or concurrent-user limits, and no rendering budget, although `roadmap.md` line 21 prepares one.

3.5 **Go templates with bracket names in phase 1.** Decision 0022 line 29 says `go:embed` rejects `[code].html`, so the code generator packs the templates. Phase 1 has no code generator (`roadmap.md` line 29), yet the Go templates adapter must render `/countries/[code]`. Nothing says how.

3.6 **Modules are missing from the layer diagram.** Modules don't appear in the diagram or in the dependency rules (`architecture/overview.md` lines 7–30). It isn't said what a module package may import.

3.7 **What "static" means.**
- What a "static" route rule does in a running server, as opposed to `generate`.
- What `generate` does with cached or client-only routes.
- What happens when a route rule isn't supported by the route's adapter. `contracts/renderer.md` line 20 only covers static.

3.8 **The "fresh-eyes review" isn't available.** Decisions 0020–0030 cite its findings by number (for example 0020 line 5, 0021 line 5, 0022 line 5). It isn't in the repository, in any issue or in any PR, so those references can't be followed.

3.9 **Layouts for an overridden route.** Decision 0011 line 13 says an overridden route uses "a layout written for that adapter". Nothing says how that layout is named or where it sits next to `app/layouts/default.vue` (for example `default.html`). This is related to, but not the same as, the open question on `contracts/renderer.md` line 68.

3.10 **Unmatched routes.** Nothing says who renders the 404 for an unmatched route, or which adapter does when routes use different adapters.

3.11 **Facts a newcomer needs that are hard to find.**
- The minimum Go version (1.25, from decision 0024 line 38) is not in the README or the architecture.
- The README's one-paragraph summary (line 11) leaves out the Go templates adapter, which is built first.
- Yggdrasil is only described as "an existing Go agent project" (`testing.md` line 96).

## 4. Unclear or ambiguous text

4.1 **`contracts/page.md` lines 65–66** (and decision 0021 line 40). "The result is the same on every request" is followed by "A cancelled loader can't panic … that's accepted". Since a panic ranks first, cancelling a loader that would have panicked does change the result. Suggested wording: "The result is the same on every request, except that a panic in a loader cancelled before it finished is not seen."

4.2 **Decision 0022 line 41 and `architecture/overview.md` line 47.** "The nearest folder above it whose name has no brackets." For `regions/[region]/stats/index.vue`, the folder `stats/` has no brackets in its name, but its path does, and Go rejects that path. Suggested wording: "the nearest folder, starting with the view's own, whose path contains no brackets".

4.3 **`architecture/overview.md` line 65.** "Cached routes can't have route middleware or shared values" reads as a per-route rule. `contracts/page.md` line 87 and decision 0021 line 26 make it app-wide. Suggested wording: "can't be used in an app that registers shared values".

4.4 **`contracts/page.md` line 25 and decision 0022 line 59.** They list "data, actions, a route rule or head" as the reasons a page needs a declaration. They don't say whether a page that only needs route middleware or a non-default layout also needs one. Say so explicitly.

4.5 **`roadmap.md` lines 63–64.** "Build the reference app in under an hour": is that the full app, including the route-rule pages that only work in phase 3? With which adapter? Name the subset.

4.6 **`roadmap.md` lines 83–84.**
- What does "covers every page" mean for an adapter that isn't the project's default: a second copy of the app, or overrides?
- How can the report be empty when the app deliberately has 404 and 500 pages (decision 0008 lines 32–33)?
- Bad crawled links are reported (decision 0027 line 14).

4.7 **`testing.md` line 90.** "Three projects, each in its own repository", yet the reference app spans three repositories (decision 0026 line 25). Suggested wording: "each in its own repositories".

4.8 **`testing.md` line 107.** It doesn't say which phase nightly load tests and the Nuxt comparison start in. The roadmap says RealWorld nightly runs start in phase 3 (line 77) and the comparison in phase 2.

4.9 **Decision 0023 lines 14 and 17.** Do environment overrides apply to build settings (for example the default adapter) at build time, at run time, or not at all?

4.10 **`README.md` lines 44–45.** "To record a decision: copy `decisions/0000-template.md`" reads as an alternative to an RFC, which contradicts decision 0029. Suggested wording: "To propose any decision: open an RFC; the decision record is added in the same pull request."

4.11 **Decision 0025 line 14.** "The binary starts `node` itself" and "the adapter restarts it" name two different owners. State that the adapter owns the process (as `contracts/renderer.md` line 25 implies).

4.12 **`testing.md` line 41.** Hydration is a required end-to-end check "for every adapter" (line 38), but the Go templates adapter has no JavaScript. Say "for adapters that render in the browser".

4.13 **`contracts/renderer.md` line 68.** "How does an adapter share layouts with the framework's layout convention?" doesn't say what is unresolved. State the actual question, for example the naming of per-adapter layouts.

## 5. Stale or broken references

5.1 **The fresh-eyes review.** Its finding numbers are cited in decisions 0020–0030 and in PRs #32–#36, but the review can't be found anywhere (see 3.8).

5.2 **Decision 0029 line 8** says "every decision from 0007 to 0028 came from an open-question issue … and a pull request that … closed the issue". On GitHub, decisions 0020–0028 came from PRs #33–#36, which close no issue and come from the review.

5.3 **Decision statuses that weren't updated.**
- Decision 0011 is "accepted", but decision 0020 line 51 says "Decisions 0004, 0011 and 0017 are amended". It should read "amended by 0020".
- Decisions 0008, 0009 and 0013 were updated by decision 0026 (line 27), and decision 0014 by decision 0021 (line 62). None of them shows this in its status.
- Decision 0010 has "amended by 0021" in its status but no inline note, although the template (line 8) asks for one.

5.4 **Labels.**
- CONTRIBUTING line 30 says decision PRs get `decision`. PRs #21–#31 have it, but #33–#37, which record decisions 0020–0030, have no labels.
- The `rfc` label's GitHub description ("Proposal to change a principle, contract or the architecture") doesn't match CONTRIBUTING line 29 ("every decision").

5.5 **Out-of-date issue texts.**
- Issue #2's body still says "No candidate yet" and "Blocks: phase 1 planning". Its title asks about the first real-world use, while only the testers part is still open (RFC 0001 line 11).
- Issue #11's body uses `vy-vue`, and PRs #23 and #25 use `kerno` and `vy-live`. These are undecided names; PR #32 removed them from the documents only.

5.6 **`rfcs/0001-open-questions.md`.**
- Line 37: the #18 entry has no status, unlike every other entry. It should say "Open, must be decided in phase 0."
- Lines 41–45 leave out decision 0021's open question (line 65, non-personal shared values on cached routes).

5.7 **Decision 0012 line 11** lists the MIT repositories, but not the shared test repository from decision 0026.

5.8 **`research/nuxt-foundations.md`.**
- Line 31: "Production-grade | One binary" leaves out decision 0025's Node exception.
- Line 38 cites "an official blog post" without a source.

5.9 **Issue and milestone statuses match the documents.** #2 and #15 are on Phase 1, #10–#12 on Phase 2, #5–#6 on Phase 3, all labelled `postponed`. #18 is open with no milestone. All "Answered" issues are closed. Nothing to fix here.

## 6. Consistency

6.1 **"Component", "view", "view file" and "component name"** are used for the same thing (`contracts/page.md` line 14, `contracts/renderer.md` line 13, decision 0022). The glossary has none of them. `roadmap.md` line 43 says "props become TypeScript types", while the contracts speak of loader `{ data, error }` types and shared-value types.

6.2 **Terms used but missing from the glossary:** view or view file, component, declared order, parameter list, head, storage, background tasks, fail-on-error flag or report, RealWorld, Yggdrasil, and phase.

6.3 **"Layer" is defined two ways.** `glossary.md` line 27 says "a whole app, packaged as a Go module". `contracts/module.md` line 55 and decision 0028 line 31 say a layer is a framework module.

6.4 **Stale term.** `testing.md` line 16 fuzzes "page meta", a term used nowhere else. It should be "page declarations".

6.5 **"Cross-site protection"** in decision 0024 line 23 versus **"cross-origin protection"** in the same line, line 33, and `contracts/page.md` line 98.

6.6 **Decision header formats vary.**
- "Answers" is never linked; "Related" is linked only in decision 0019 line 5.
- Decisions 0020–0030 put free text in "Related" ("the fresh-eyes review (findings …)").
- Inline amendment notes exist in decisions 0002, 0007 and 0015, but not in decisions 0004, 0006, 0010 or 0017.

6.7 **Links are inconsistent.** The glossary links some decisions (`contracts/page.md` line 11) but not others ("see decision 0021" on line 17, and decisions 0008, 0019, 0022, 0024 and so on). `roadmap.md` line 27 cites "decision 0022" twice without a link, while line 48 links it.

6.8 **RFC statuses.** RFC 0001's status "open" isn't one of the statuses `rfcs/README.md` defines (accepted or rejected). It isn't said whether RFC numbers and decision numbers are separate sequences.

6.9 **Module hooks.** `contracts/module.md` line 40 lists a runtime "Request" hook, which decision 0028 line 20's list of runtime hooks leaves out.

6.10 **Numbering is clean.** Decisions run 0000–0030 with no gaps, and the RFC is 0001. No issue.

## 7. Verdict

**No.** Two phase 0 items are plainly not done: the name (#18 is open, decision 0005 is "proposed") and the GitHub organization and repository move. Beyond those, I could explain the project back. But a few points stopped me from explaining it with confidence: how the code generator reads Go declarations, what proves and accepts the page contract in phase 1, and the page-model contradiction.

**Top 5 to fix first, by how much they hurt a new reader:**
1. **3.1:** Explain how the code generator reads page declarations, handler calls, the config struct and module build parts, and where modules are registered.
2. **2.2 and 2.3:** Define which suite proves the page contract, and what "accepted in phase 1" means when layouts, actions, deferred loaders and route rules arrive in phases 2–3.
3. **2.1:** Fix the "Component" row in `contracts/page.md` and the glossary's Page entry so they match decision 0022's view-file model.
4. **3.2, 3.3 and 3.4:** Schedule the unscheduled features (shared values, layouts in phase 1, storage, background tasks, `add`, v1), and add the missing load-test budgets.
5. **2.4 and 4.6:** Reconcile the phase 3 check "the Go templates adapter covers every page" and the "empty report" static build with the reference app's client-only, 404 and 500 pages.
