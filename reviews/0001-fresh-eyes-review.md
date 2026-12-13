# Fresh-eyes review 1

**Date:** 2026-12-13
**Covers:** the repository as of the merge of pull request #31 (decision 0019)

An independent, read-only review session with no knowledge of the discussions read the whole repository, the issues and the milestones, and tried to explain the project back, as phase 0's "done when" asks. Decisions and pull requests cite its findings by number (for example "finding 2.3"). The report is kept as it was delivered; findings fixed later are not edited here.

---

# Review of `framework-design`: can a new reader explain the project back?

I read every Markdown file in the repository, including the `.github/` templates. I also read issues #1–#20 (bodies and comments, though none has comments), the PRs #21–#31, the milestones and labels, and the repository settings. I changed nothing.

## 1. The project explained back

**What and why.** This is the design for a full-stack Go web framework. It borrows Nuxt's developer experience: file-based conventions, typed data from the server to the browser, and per-route rendering and caching. The server is plain idiomatic Go and the app ships as one binary. It is aimed at Nuxt developers first and Go developers second. When the two groups pull in different directions, the idiomatic Go choice wins. The reason it exists is that Go has many small libraries but nothing that feels like Nuxt. Laravel Go is cited as an example of the same "spiritually similar, not a port" approach. The name hasn't been chosen yet. Byggo, Kerno, Ting and Vy are proposed.

**Architecture.** There are four layers:
- **Contract.** Defines the page, the loader result, the renderer and the module. It depends only on the Go standard library.
- **Engine.** The Nitro-like server: routing, middleware, caching, storage, background tasks and route rules. It depends only on the contract.
- **Renderer adapters.** Each one turns a page and its props into a response for one frontend technology: Vue+Inertia (the default), Go templates (no JavaScript) and a LiveView-style adapter (an experiment). They depend only on the contract.
- **Framework.** The glue on top: conventions, the code generator, the CLI and defaults. It may depend on everything.

A lint check enforces these rules. Everything starts as one Go module. The contract and engine are split into their own modules later.

**From request to HTML.**
1. Server middleware runs.
2. The route is matched.
3. Route rules are checked, and a cached response can be returned here.
4. Route middleware runs. It can redirect or fail, and it can put values on `context.Context`.
5. All named loaders of the page and its layout run in parallel. Deferred loaders are skipped if the adapter supports them.
6. Stops are resolved. Error pages and redirects are "explicit stops", and the outermost one wins. A failed required loader becomes an error page, and a panic becomes a 500.
7. Shared values are added.
8. The adapter receives each loader's `{data, error}` plus the shared values and writes the response.
9. A response that contains any loader error is never cached.
10. The browser fetches deferred loaders afterwards through a "partial rerun".

The code generator turns folders into a Go router and TypeScript types.

**Testing and performance.** Tests are written first, and tests are what prove claims like "fast". The test types are:
- unit tests, with the race detector, fuzzing and a 90% coverage target for the contract and engine
- conformance suites that every adapter and module must pass
- golden-file tests for the code generator
- integration tests
- Playwright end-to-end tests
- Go benchmarks and k6 load tests against draft budgets

There are three test projects: a twin reference app (REST Countries, built in both Nuxt 4 and this framework), RealWorld, and Yggdrasil. Performance runs on free GitHub runners, side by side, and is reported as ratios. Local runs are kept with machine profiles. The comparison with Nuxt uses production builds, pinned versions, and measures with caching both off and on.

**Phases.**

| Phase | Contents | Must be true before it starts |
|---|---|---|
| 0 | Design | — |
| 1 | Tests, contract, engine, Go templates adapter | Name chosen and GitHub organization created |
| 2 | Code generator, CLI, Vue adapter, full reference app, RealWorld | Testers found |
| 3 | Route rules, `generate`, module system, load tests | — |
| 4 | LiveView adapter, Yggdrasil, streaming, layers, split modules | — |

The roadmap also says a phase may not start until the previous one is done.

**Still undecided.** Open issues are:
- the name (#18, which blocks the GitHub organization and phase 1)
- testers (#2, phase 1)
- the performance budgets (#15, phase 1)
- code-generation speed, how `dev` runs Vite, and the test helpers (#10, #11, #12, phase 2)
- whether hooks are typed and how module order is decided (#5, #6, phase 3)

**Where this summary relies on guesses.** I filled some gaps by guessing:
- how a phase-1 app is wired up when there is no code generator yet
- how the Node process is shipped with the binary
- who writes a redirect response

## 2. Contradictions

**2.1 Placeholder names are used despite the "role names only" rule.**
- `README.md:7` says the documents refer to parts by role "until then" (until the name is decided).
- `testing.md:21,61`, `decisions/0008:50`, `0011:8,18,23`, `0013:11,16`, `0014`, `0015:12,20,31` and `roadmap.md:73` all use `vy-vue` and `vy-live`. `0009:14` uses `.../kerno` and `0009:40` uses `byggo.dev/kerno`.

The README rule looks like the intent, so the usage is what drifted. A reader can't tell whether Vy, Kerno and Byggo are decided.

**2.2 "Single binary" versus the Node process.**
- `README.md:11` says "The result ships as a single binary", and principle 6 (`philosophy.md:22-23`) says one executable.
- `0002:20` says server-side rendering for the default Vue adapter "needs a Node process running alongside the Go binary". `roadmap.md:39` and `testing.md:84` agree.

So the default setup is not a single binary. Principle 6's exception clause is current, but the README's headline is misleading.

**2.3 The full reference app is required in phase 2, but route rules only arrive in phase 3.**
- `roadmap.md:48` (phase 2 done when) requires the reference app to pass the shared end-to-end suite "just like the Nuxt 4 version".
- That app exercises a cached route rule, a static route rule and a client-only page (`0008:27,30,31`). Route rules are a phase 3 item (`roadmap.md:59`, `0011:15`).

One of the two has to give.

**2.4 The Nuxt comparison is due in phase 2, but its tooling comes in phase 3.**
- `roadmap.md:55` (phase 2) says the first comparison with Nuxt is "measured and published".
- The load tests on free runners are listed under phase 3 (`roadmap.md:63`). Decision 0017 (`0017:21-23`) requires both caching-on and caching-off results, and caching-on depends on route rules, which are phase 3.

**2.5 The local-benchmark tooling is placed in two different phases.**
- `roadmap.md:64` puts it in phase 3.
- `0019:41` says "phase 1 needs a simple, documented way to run and save them".

**2.6 Static generation is promised before `generate` exists.**
- The Go templates adapter (phase 1) and the Vue adapter (phase 2) both "declare static generation" (`renderer.md:42,44`). The conformance suite tests every declared feature (`renderer.md:56`), and both adapters must pass it in their phase (`roadmap.md:30,39`).
- `generate` only arrives in phase 3 (`roadmap.md:61`, `0015:42`).

**2.7 Phase-1 end-to-end tests need phase-2 tools.**
- `testing.md:36` says end-to-end tests run against both `dev` and the binary from `build`.
- `roadmap.md:28` (phase 1 done when) requires the shared suite to pass, but the CLI with `dev` and `build` is phase 2 (`roadmap.md:38`).
- The same problem applies to head and SEO. The country page "exercises head and SEO per page" (`0008:28`), but "Layouts and head handling" is phase 2 (`roadmap.md:40`).

**2.8 Does the Go templates adapter count as an adapter?**
- `0002:11` says "LiveView-style is the second adapter".
- `0007:15` and `roadmap.md:24` make Go templates an official adapter, built in phase 1 before Vue. `testing.md:21` lists the adapters that must pass conformance as `vy-vue`, `vy-live` and community adapters, leaving out Go templates, which is the first adapter to pass it. The architecture diagram (`overview.md:14`, "vue · live · ...") also leaves it out.

Decision 0007 is current. Decision 0002, the test list and the diagram weren't updated.

**2.9 "Only adapters write responses" versus the engine writing responses.**
- `page.md:41` says "Only adapters write responses."
- The engine returns cached responses (`overview.md:62`), returns 400 for unknown loader names (`page.md:67`) and serves API routes (`glossary.md:21`). The renderer contract has no "write a redirect" duty (`renderer.md:9-20`), yet redirects must "never be rendered as pages" (`renderer.md:52`).

Who writes redirects isn't stated.

**2.10 Cancelling loaders conflicts with "outermost wins".**
- `page.md:40` says that when the page is stopped, the remaining loaders are cancelled.
- `page.md:55-56` says the outermost stop wins "whichever loader happens to finish first". If a page loader stops first and the layout loaders are cancelled, the layout can never win.

The engine must wait for every outer loader before cancelling. The text doesn't say so.

**2.11 Partial reruns skip server middleware.**
- `overview.md:71` says a partial rerun "follows the same flow from step 4", which skips step 1 (server middleware).
- `glossary.md:23` says server middleware "runs on every request".

**2.12 When the engine ships standalone.**
- `0004:13` and `overview.md:86` say "released standalone early".
- `roadmap.md:65` puts it in phase 3, and `roadmap.md:76` only splits the engine into its own Go module in phase 4.

"Early" and "phase 3" don't match, and "standalone" before the split is undefined (see 4.6).

**2.13 Where the reference app and its shared pieces live.**
- `0008:11,61` says each of the three projects gets its own repository ("Three new repositories, plus a Nuxt 4 version").
- `0009:15` lists the Nuxt 4 reference app and our reference app as separate repositories.
- `testing.md:97-99` puts the reference app's fixtures inside the framework repository.

No document says where the shared end-to-end suite and k6 scripts live. `0013:21` says scripts "live with each test project", but the twin apps are in two repositories.

**2.14 Module order is stated as a rule while the question is postponed.**
- `module.md:38` says "Modules are registered explicitly, in order".
- `module.md:53` and #6 (postponed to phase 3) say module order is undecided.
- `research/nuxt-foundations.md:14` likewise states "Typed hooks" as settled, while #5 is postponed.

**2.15 When per-route overrides get used.**
- `0011:25` says the reference app should include an overridden route "once two adapters exist", which is phase 2 (Go templates plus Vue).
- `roadmap.md:72` ties the first override to LiveView in phase 4.

**2.16 How many test levels there are.**
- `testing.md:3` and `0006:11` say "three levels: unit, end-to-end and performance".
- `testing.md:11-66` lists six numbered levels.

## 3. Gaps

**3.1 Caching meets shared values and middleware.** A cached response is returned at step 3, before route middleware (step 4) and before shared values are added (step 7) (`overview.md:62-66`). Nothing says:
- whether a cached page skips auth checks
- whether it serves the first visitor's `user` or `flash` to everyone
- what the cache key, time-to-live and storage are

Principle 5 calls caching first-class, but no document specifies it.

**3.2 No contract for mutations, forms or "actions".** `testing.md:42` tests "forms and actions", and RealWorld needs create/read/update/delete (`0008:49`). There is no contract for POST to a page, and "action" is never defined.

**3.3 No contract for API routes.** `overview.md:78` generates "TypeScript types for every API response", but nothing describes how an API route is written, typed or registered.

**3.4 How a page is written down.** `overview.md:45` says a page folder holds "each page's Go loader and its view file". No document says how a page declares any of the following:
- its loader names
- required or deferred loaders
- its layout
- its middleware list
- its route rule
- its head
- its parameter list (`page.md:13-20`)

It is also unclear whether a route rule lives in the page or in config.

**3.5 Config is undefined.** `module.md:14` mentions "the module's typed config" and `module.md:29` a "Config loaded" hook. Only `research/nuxt-foundations.md:16` mentions "Typed config in Go, with env overrides". No design document defines config.

**3.6 Deploying with Node.** Nothing says how the Node server-side rendering process is shipped, started or versioned with the binary. Only `renderer.md:24` says "it must start and stop with the app". This is the default setup (see 2.2).

**3.7 Precedence between a required-loader failure and an explicit stop.** `overview.md:65` lists both but gives no order. Example: the page's required loader fails while the layout returns a redirect. Which one wins?

**3.8 Static builds and ordinary loader errors.** `0015:30` covers required failures, explicit stops and panics. It doesn't say what happens to a page whose non-required loader returns an error at build time. It also doesn't say whether a crawled link to a 404 page or a redirect fails the build (`0015:30` says "for that page", `overview.md:71` says the build fails).

**3.9 Deferred loaders and caching.** There's no rule on whether the first response (without its deferred data) may be cached, or what happens when a deferred loader then fails.

**3.10 Undefined terms.**
- `client-only` (principle 5, `0008:31`): do loaders run?
- "services" (`module.md:23,39`)
- "the app" (`module.md:14`)
- the `add` CLI command (`overview.md:37`), which appears nowhere else
- the name of the "generated folder" (`overview.md:54`)
- the TypeScript shape of `error`
- "Head" when it depends on loader data (`page.md:19` versus `0008:28`)
- "hydration", "Inertia", "LiveView", "stale-while-revalidate", "machine profile", "smoke test", "default adapter", "declared feature": none of these is in the glossary

**3.11 Yggdrasil is never introduced.** `0008:17` calls it "an existing Go agent project" and `testing.md:95` "an existing Go project". No document says whose it is, where it lives, or whether it is internal, which is what #2 asked. `0005:102` sets "Yggdrasil" aside as an "already well-known Go project" name without saying whether that is the same project.

**3.12 Phases without a full "done when".**
- Phase 4 has no "done when" at all (`roadmap.md:71-76`), although `roadmap.md:3` says each phase has one.
- Phase 3's "done when" (`roadmap.md:67-69`) leaves out route rules, `generate`, the module system, a production-ready Go templates adapter and the standalone engine.
- Phase 2's leaves out layouts and head, deferred loaders and partial reruns, and test helpers as checks.

**3.13 How the phase-1 app is wired.** Phase 1 runs reference-app pages on the engine before the code generator and CLI exist. Nothing says whether pages are registered by hand or how.

**3.14 Module setup and code generation.** `module.md:20` lets modules add pages and layouts at setup, which "runs once at startup" (`module.md:14`). Code generation and TypeScript types happen at build time (decision 0003). Nothing explains how pages added by a module get generated routes and types, or when setup runs relative to the "Routes generated" hook (`module.md:30`).

**3.15 Open questions outside RFC 0001.** These have no issue and aren't in RFC 0001, so phase 0's "answered or postponed" check can't see them:
- `renderer.md:65` (layouts)
- `page.md:103` (waiting for a layout loader)
- the `0014:31` caveat that a later decision might add caching for partial reruns ("unless a later decision adds a rule for it")

**3.16 Contract status has no lifecycle.** All three contracts are "Status: draft" (`page.md:3`, `renderer.md:3`, `module.md:3`). `README.md:5` says code starts "once the contracts are settled". Nothing defines when a contract stops being a draft, and no phase requires it.

**3.17 `postponed` label is not documented.** CONTRIBUTING's label table (`CONTRIBUTING.md:24-30`) leaves out `postponed`, which `rfcs/0001:7` and `roadmap.md:10` depend on.

## 4. Unclear or ambiguous text

**4.1 The phase 0 criterion.** `roadmap.md:5-12`: it's unclear whether the "Done when" line is the only criterion or the bullets (name decided, organization created) must also hold. *Suggest:* "Done when all items above are complete **and** …".

**4.2 The adapter's guarantee about errors.** `page.md:96-97` says "no explicit stop or required-loader failure happened … except that the adapter renders the error page". This contradicts itself in one sentence. *Suggest:* split it into two guarantees: one for the success path and one for the error-page path (status plus message only).

**4.3 Which middleware provides shared values.** `page.md:81` and `0010:30` say "Middleware provides the values". `overview.md:63` says route middleware. Since shared values go on every page, server middleware seems meant. *Suggest:* name the middleware kind.

**4.4 "Within the same file"** (`page.md:55`). This implies loaders are grouped by file, which isn't stated anywhere. *Suggest:* "Within the page (or within the layout), the first loader in declared order wins."

**4.5 "Fails the build for that page"** (`0015:30`) versus "fails" (`overview.md:71`). It's unclear whether the whole build fails or only that page is skipped. *Suggest:* "the build fails, naming the page".

**4.6 "Release the engine as a standalone package"** (`roadmap.md:65`) while it's still inside the single module. *Suggest:* define this as a tagged and documented import path inside the one module, or move it to phase 4.

**4.7 Unclear status lines in RFC 0001.**
- `rfcs/0001:11`: #2 is marked "**Answered** … Still open … **Postponed**" in one bullet. *Suggest:* "Partly answered (decision 0008); testers postponed to phase 1."
- `rfcs/0001:5` says questions "before or during phase 1", but items are postponed to phases 2 and 3.

**4.8 Second person in decision records.** `0009:38,40` ("Your personal account", "your own domain") and `0016:51` ("Your own physical machine") read like notes to one person. *Suggest:* third person ("the maintainer's personal account").

**4.9 HTML streaming is listed as an "open question".** `page.md:102` lists it, but it's decided in decision 0014. *Suggest:* move it to a "Planned" note.

**4.10 "Go module" versus "module".** `glossary.md:27` says a layer is "packaged as a Go module", while `module.md:48` says a layer "is a module". "Module" means both a framework extension (`glossary.md:25`) and Go's versioning unit (decision 0004). *Suggest:* always write "Go module" for the versioning unit, and add a glossary note.

**4.11 Rejected but now official.** `0002:25` rejects "Go templates with htmx only", while decision 0007 makes Go templates official. *Suggest:* add a one-line note in 0002 that "rejected as default" doesn't mean "rejected as an adapter".

## 5. Stale or broken references

**5.1 Wrong decision cited.** `0016:15` says "Maintained by Sebastian Johansson, as part of the CI setup (decision 0009)". Decision 0009 says nothing about CI or maintenance.

**5.2 #2's status doesn't match.** `0008:5` says "**Answers:** issue #2", but #2 is open (labels `postponed`, milestone Phase 1), and `roadmap.md:34` says phase 1 "answers #2".

**5.3 Stale section name in #2.** Issue #2 points to "testing.md (Reference apps)". That section is now "Test projects" (`testing.md:88`).

**5.4 Decision PRs have no labels.** PRs #21–#31 record decisions but have no labels. `CONTRIBUTING.md:28` says to use `decision` for recording a decision.

**5.5 The decision process isn't what was followed.** `CONTRIBUTING.md:19` and `rfcs/README.md:9` say decisions come from settled RFCs. In practice, decisions 0007–0019 answer issues through PRs, and the only RFC (0001) stays "open". The documented process doesn't describe the one used.

**5.6 The PR template doesn't match the RFC outline.** `CONTRIBUTING.md:14` says "The pull request template has the same sections" as the RFC outline. The PR template has "Testing impact" (`.github/pull_request_template.md:15`), and the RFC outline (`rfcs/README.md:11-17`) doesn't.

**5.7 Decisions changed without "amended by" notes.** Decision 0002 was extended by 0007 (Go templates official) and 0011 (per-route adapters), and decision 0006 was changed by 0016. Neither 0002 nor 0006 carries a note. The template (`0000:3`) only allows "replaced by NNNN".

**5.8 Plain-text references with no link.**
- `philosophy.md:44` says "(see research)".
- `roadmap.md:79` says "(see research)".
- `rfcs/0001:37` says "see decision 0005".
- `0016:46` claims the earlier documents were "updated to point here". They were, but `testing.md:86` and `0006:25` cite "(decision 0016)" without a link, unlike other references.

**5.9 Milestone descriptions carry a tool footer.** All three milestone descriptions (Phase 1, 2, 3) end with a "Generated by Claude Code" footer after the description text. This is GitHub metadata, not a document, but it's what a reader sees there.

**5.10 Issue statuses otherwise match.** Open: #2, #5, #6, #10, #11, #12, #15, #18. Their labels and milestones match `rfcs/0001` and `roadmap.md`. All closed issues match their "Answered" entries. No broken file links found.

## 6. Consistency

**6.1 Glossary "Page" is out of date.** `glossary.md:11` says a page has "an optional loader" (singular). After decision 0010 it's "zero or more named loaders" (`page.md:15`).

**6.2 The "Answers:" field is used unevenly.**
- Decisions 0001–0006 have no "Answers:" field. 0007–0018 do.
- 0019 uses it for something else ("a follow-up to decision 0016", `0019:5`).
- 0005 doesn't reference #18.
- The template (`0000-template.md`) has no such field.

**6.3 Decision 0005 doesn't follow the template.** It has "Proposal", "Earlier finalist families", "Next steps" and no "Decision" or "Consequences" sections. That's acceptable for a proposed record, but it isn't stated.

**6.4 Decision 0016 adds a non-template section.** It adds "Downsides of free runners" and "Future: dedicated machines".

**6.5 All decisions share one date.** All 19 are dated 2026-12-13, so their order shows nothing.

**6.6 Inconsistent notation in the coverage table.** `0008:45` uses "—" in Yggdrasil's route-rules cell and "No" elsewhere, with no legend.

**6.7 Project naming varies.**
- "Reference app" versus "twin app" (`glossary.md:30-31`): the twin app is just the reference app's property.
- Yggdrasil is "an existing Go agent project" (`0008:17`) versus "an existing Go project" (`testing.md:95`).
- RealWorld versus *Conduit* is used consistently.

**6.8 Adapter names vary.** Across documents the same adapters are called: "Vue + Inertia", "Vue through Inertia", `vy-vue`, "vue"; and "LiveView-style", `vy-live`, "live". See 2.1.

**6.9 Repository scope lists differ.** `CONTRIBUTING.md:3` leaves out rfcs, roadmap and glossary. `README.md:5` leaves out testing, roadmap and glossary.

**6.10 Numbering is clean.** Principles 1–11 and decisions 0000–0019 are contiguous, and every principle citation (2, 3, 4, 7, 10, 11) points at the right principle. The one weak citation is `0002:17`, which cites principle 10 for "one default keeps conventions strong", where principle 1 fits better.

## 7. Verdict

**Almost.** The why, the layers and the request flow can be explained back from the documents alone. But the phase plan contradicts itself in several places (2.3–2.7), and core runtime behaviour can only be filled in by guessing: caching with shared values and middleware, who writes redirects, mutations and forms, and deploying with Node. Phase 0's own checklist is also unmet, because the name (#18) and the GitHub organization don't exist.

**Top 5 to fix first:**
1. **Phase timing (2.3–2.7, 3.12).** Several "done when" items need features from later phases. A reader can't tell what each phase actually delivers.
2. **Caching meets shared values and route middleware (3.1).** As written, a cached page could serve one user's data to everyone and skip auth.
3. **Forms, mutations and API routes have no contract (3.2, 3.3).** RealWorld and the end-to-end suite depend on them.
4. **"Single binary" versus the Node process for server-side rendering (2.2, 3.6).** The headline promise doesn't hold for the default adapter, and deploying with Node is undescribed.
5. **Proposed names used as if decided (2.1), and the Go templates adapter left out of the adapter lists (2.8).** Readers get a wrong picture of what's settled and which adapters exist.
