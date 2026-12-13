# Fresh-eyes review 3

**Date:** 2026-12-13
**Covers:** the repository as of the merge of pull request #42 (RFC 0005), plus the link cleanup after the move to `gowove/framework-design`

An independent, read-only review session with no knowledge of the discussions read the whole repository, the issues and the milestones, and tried to explain the project back, as phase 0's "done when" asks. Decisions and pull requests cite its findings by number (for example "finding 2.3"). The report is kept as it was delivered; findings fixed later are not edited here.

---

# Fresh-eyes review 3 of `gowove/framework-design`

Scope: I read every Markdown file, including the `.github/` templates and `config.yml`. Through the REST API I also read all 42 issues and pull requests, their comments (there are none on any issue or PR), the reviews, the 3 milestones and the labels. I changed nothing.

A script checked links and references:
- Every relative link resolves to a file.
- Every "decision NNNN" and "RFC NNNN" reference exists.
- Every `[0021](…)` or `[#N](…)` link text matches its target.
- Every review finding number cited in decisions 0020–0039 exists in `reviews/0001` or `reviews/0002`.

## 1. Explain the project back

**What and why.** Wove is a design for a Go web framework that feels like Nuxt (conventions, full stack, type-safe, easy to deploy), but it is not a port of Nuxt (`README.md:3,7,24`).
- It is for Nuxt developers first and Go developers second. When the two disagree, Go idioms win (`README.md:15-20`, decision 0007).
- The reason it exists: Go has small libraries but no framework that feels like Nuxt (`decisions/0007:19`).
- It has one maintainer, Sebastian Johansson, who approves every RFC (`decisions/0009:23`).
- Code will live at `github.com/gowove/wove`, it needs Go 1.25 or later, and it will be MIT-licensed (`README.md:7,11,52`).

**Architecture.** There are four layers (`architecture/overview.md:7-33`):
- **Contract:** standard library only. It defines a page, a loader result, a renderer and a module.
- **Engine:** depends on the contract only. It is the Nitro equivalent: routing, middleware, caching, storage, background tasks and route rules.
- **Adapters:** depend on the contract only. There are three:
  - Go templates: no JavaScript, built first in phase 1 to prove the contract.
  - Vue + Inertia: the default, phase 2, with server rendering through a Node child process (decision 0025).
  - LiveView-style: the phase 4 experiment.
- **Framework:** depends on everything. It holds the conventions, the code generator and the CLI (`dev`, `build`, `generate`, `add`).

Other parts of the design:
- Modules depend on the contract, the engine and the modules they require. A lint check enforces all of these rules (decision 0033).
- The code generator reads declarations and Go types statically with `go/packages`/`go/types`. It runs only module build parts and build settings, in a generated build program (decision 0031).
- Config is one typed Go struct with environment overrides (decisions 0023, 0039).
- Everything starts as one Go module. The contract and engine become nested Go modules in phase 4 (`overview.md:93-96`).

**A page, from request to HTML.**
- The view file decides the route, exactly as in Nuxt (`app/pages/countries/[code].vue`).
- Data lives in a typed page declaration, in an ordinary Go file in the nearest folder whose path has no brackets, with `View: "[code]"` (`contracts/page.md:38`, decision 0022).

The request flow (`overview.md:67-78`):
1. Server middleware runs.
2. The route is matched. An unmatched URL gets the default adapter's 404 page.
3. Route rules are checked. A cached whole response may return here. Cached routes can't have route middleware, and can't exist in an app with shared values.
4. Route middleware runs.
5. All page and layout loaders run in parallel. Each returns data, an error, an error page or a redirect.
6. Stops are ranked: panic, then outer level, then explicit stop over a required-loader failure, then declared order.
7. Shared values are added.
8. The adapter renders `{ data, error }` for each loader plus the shared values. The engine writes redirects unless the adapter declares it writes them.

Deferred loaders and partial reruns reuse this flow. Forms post to page actions (decision 0024). API routes are typed Go handlers (decision 0022).

**Testing and performance.** Tests come first (`testing.md:3`).
- Levels: unit tests (race detector, fuzzing), conformance suites, golden files, integration tests, Playwright end-to-end tests tagged by phase, Go benchmarks and k6 load tests.
- Contract parts are accepted one by one, once their conformance tests pass (decisions 0030, 0032).
- Three test projects:
  - a REST Countries reference app, built twice (Nuxt 4 and Wove), with a shared test repository
  - RealWorld (Conduit)
  - Yggdrasil
- Performance runs on free GitHub runners, side by side, and is reported as ratios (decision 0016). Local results are saved with machine profiles (decision 0019).
- The draft budgets are confirmed in phase 1. Load-test budgets are ratios against Nuxt (decision 0036).

**Phases** (`roadmap.md`):
- **0:** design.
- **1:** test setup, contract, engine, and the Go templates adapter with a hand-wired reference app. Page and renderer parts are accepted.
- **2:** code generator, CLI, Vue adapter, config, actions, deferred loaders, RealWorld, success tests with real users, and a preliminary Nuxt comparison.
- **3:** route rules, `generate`, modules, the standalone engine docs, the full Nuxt comparison, then v1.
- **4:** experiments shipped as 1.x releases: LiveView-style adapter, Yggdrasil, streaming, layers, single-file pages and the Go module split.

**Undecided or postponed:**
- #15 (budgets) and #2 (testers): phase 1.
- #10, #11, #12: phase 2.
- #5 (hooks), #6 (module order): phase 3.
- Smaller open points (`rfcs/0001:41-46`): page loaders waiting for layout loaders, caching partial reruns, non-personal shared values on cached routes.
- Trademark follow-ups for the name (`decisions/0005:35`).

I could explain all of this from the repository alone.

## 2. Contradictions

2.1 **When layouts arrive.**
- `decisions/0020:30` says "Full head and SEO come with layouts and head handling in phase 2."
- `decisions/0034:19`, `roadmap.md:24,47` and `contracts/page.md:9` put layouts in phase 1.
- 0020's status (`:3`) is plain "accepted", not "amended by 0034". The current answer is 0034.

2.2 **Which repositories exist.**
- `decisions/0005:19` and `rfcs/0005:86` list `gowove/docs`, `gowove/examples` and `gowove/testapps` ("the twin reference apps, decision 0026").
- Decisions 0026 (`:11,25`) and 0009 (`:16`) instead list five repositories: the framework, the shared tests, the Nuxt 4 app, our app and RealWorld. 0026 (`:31`) rejects putting both apps in one repository.
- So it's unclear whether `testapps` is the shared test repository or both apps. `docs` and `examples` appear in no list in 0009 or 0026.

2.3 **"Decisions 0001–0030 have no RFC files."**
- `decisions/0029:20`, `CONTRIBUTING.md:21` and `rfcs/README.md:3` say this.
- But decision 0005, which is in that range, was settled through RFC 0005 (`decisions/0005:5`).
- Suggested wording: "…except decision 0005, accepted through RFC 0005."

2.4 **Are layouts an optional adapter feature?**
- `glossary.md:41` lists layouts among the optional adapter features, "the engine falls back when it's missing".
- `contracts/renderer.md:22-29` lists layouts separately from the optional features and gives them no fallback. `decisions/0038:15` makes a missing layout a build error.

2.5 **Every phase item has a "done when" check.**
- `decisions/0020:38` says each item has a matching check.
- These items have none:
  - Phase 1: the dependency lint check (`roadmap.md:26`) and in-memory storage (`:24`).
  - Phase 2: `add` (`:48`).
  - Phase 3: background tasks and other storage backends (`:80`).

2.6 **Which parts become nested Go modules.**
- `rfcs/0005:98` says "the contract and adapters follow the same rule" for the nested-module split.
- `roadmap.md:104`, `decisions/0035:15` and `overview.md:94` split only the contract and the engine. This is a nit.

## 3. Gaps

3.1 **`generate` and server-only features.** `decisions/0037:19-22` says `generate` renders every route to files. Nothing says what happens to:
- API routes
- page actions (forms)
- route middleware redirects (for example `auth`)

on a site with no server. The reference app has none of these, but RealWorld does.

3.2 **The open-question index is incomplete.** `rfcs/0001:41-46` is meant to collect questions "written down where they belong". It leaves out:
- the background-tasks RFC needed before phase 3 (`decisions/0034:38`)
- which expressions count as "plain values" (phase 2; `decisions/0031:18`, `rfcs/0002:67`)
- the partial-rerun endpoint or header (`decisions/0014:47`)
- how to mark contract parts experimental after v1 (`decisions/0035:23`)
- revisiting decision 0022 after the phase 1 trial (`decisions/0022:89`)

3.3 **Trademark follow-ups aren't tracked.**
- EUIPO, PRV and US serial 99774574 are open (`decisions/0005:35,135`, `rfcs/0005:140`).
- A conflict means a new RFC "before any code is published", and phase 1 creates the code repository.
- No issue, milestone or roadmap item tracks this.

3.4 **The page contract has no conformance section.** `contracts/module.md:55-57` and `contracts/renderer.md:56-69` each have one. The page contract's suite is described only in `contracts/renderer.md:71`. That description leaves out layouts, actions, deferred loaders and partial reruns, which `decisions/0032:12` includes.

3.5 **Names that are still missing** (review 0001's 3.10, still open):
- the generated folder (`overview.md:61`)
- the config file (`overview.md:60`)
- the TypeScript shape of a loader's `error` (`contracts/page.md:128`)

3.6 **Copyright holder.** `decisions/0012:13` makes Sebastian the holder "until the organization … is set up and a different holder is chosen". The organization now exists, and nothing says whether the holder changes.

## 4. Unclear or ambiguous text

4.1 **`decisions/0023:14`.** "`APP_API_SECRET` … the actual prefix follows from the framework's name." The name is now decided.
- Suggested wording: "with the prefix `WOVE_` (for example `WOVE_API_SECRET`)", or "the prefix is decided in phase 2".

4.2 **`roadmap.md:15`.** "Starts once the name and the organization exist" reads as a looser condition than `:3` ("Don't start the next phase until the current one is done"). `decisions/0005:32` adds "Phase 1 can start".
- Suggested wording: "Starts when phase 0 is done. The name and organization are needed because…"

4.3 **`roadmap.md:6,7,10`.** Items 3 and 4 have ✅, but items 1, 2 and 5 don't, so a reader can't tell whether those are done. Mark all done items, or none.

4.4 **Head in phase 1.** The Go templates adapter renders the page title in phase 1 (`roadmap.md:25`). But the Head contract part is "Phase 2" (`contracts/page.md:10`). Say whether the title is an accepted part in phase 1.

4.5 **`contracts/page.md:27`.** It says "`Path` for adapters whose views are written in Go code" but names no adapter. Only `decisions/0022:35` mentions the LiveView-style adapter, templ or gomponents.
- Suggested wording: "…, for example the LiveView-style adapter (decision 0022)".

4.6 **`overview.md:78`.** "A static build runs the flow once per page." Do server middleware and route middleware run when there's no request? Say which steps run.

4.7 **Caching versus login.** Principle 5 calls caching "first-class" (`philosophy.md:20`). But `decisions/0021:58` says "Apps with login can't use page caching at all." That trade-off is significant, and only a decision mentions it. Add a line to principle 5 or the README.

4.8 **`rfcs/0005:82`.** It says "If it passes [the hand checks and five-person test], it is the name." But the test was skipped (`:131-132`) and the name was accepted. Add "(the five-person test was later dropped, see the checklist)".

## 5. Stale or broken references

5.1 **The repository move is done, but the text still says "once moved":** `decisions/0005:19`, `rfcs/0005:86`, and next step 1 at `decisions/0005:134`.

5.2 **`decisions/0014:28`.** "outermost explicit stop wins" is superseded by 0021's ranking. The status (`:3`) says "amended by 0021", but there is no inline note, which the template asks for (`0000:8`).

5.3 **Missing "amended by" statuses:**
- 0011 (by 0038, which is mentioned at `:13`)
- 0020 (by 0034; see 2.1)

This repeats review 0002's finding 5.3.

5.4 **Labels.** The RFC pull requests #39–#42 have no labels. `CONTRIBUTING.md:29-30` says RFC pull requests get `rfc`, and decision pull requests get `decision` too. This repeats review 0002's finding 5.4.

5.5 **Issue bodies are out of date.**
- The open postponed issues #5, #6, #10, #11, #12 and #15 still show their original options. They don't mention the leaning or the postponement, which appear only in RFC 0001.
- #15's budget list leaves out the load-test rows (decision 0036).
- Closed #8 still says "phase 4 for vy-live". PRs #23 and #25 still use `kerno` and `vy-live`. This is review 0002's finding 5.5, still not fixed (GitHub only).

5.6 **Unchecked sources in research.** `research/nuxt-foundations.md:38` still says "the link wasn't recorded; to be checked" (review 0002's finding 5.8, second half). `research/laravel-go.md:5` says "Check it against the original".

5.7 **`decisions/0005:81`.** "nothing has been checked for availability yet" was overtaken by RFC 0005's checks. This is a nit.

5.8 **GitHub state versus the documents: these match.**
- Open: #2 and #15 (Phase 1), #10–#12 (Phase 2), #5 and #6 (Phase 3). All are labelled `question` and `postponed`.
- All issues marked "Answered" are closed. #18 was closed by PR #42.
- The milestone descriptions are clean.
- The `rfc` label's description matches CONTRIBUTING.
- Every PR is merged, by the maintainer.

5.9 **Earlier findings still not fixed:**
- Review 0001: 3.10 in part (see 3.5 above); 6.2/6.6 (see 6.1 below).
- Review 0002: 5.3 and 5.4 came back with new cases (5.3 and 5.4 above); 5.5 and 5.8 are partly unfixed (5.5 and 5.6 above); 6.6 in part (6.1 below).
- Everything else in both reviews is fixed.

## 6. Consistency

6.1 **Decision headers.**
- The template's "Answers: issue #N" (`decisions/0000:5`) doesn't fit 0031–0039, which answer RFCs ("Answers: [RFC 0002]…").
- 0007–0018 have unlinked "issue #N". 0031+ are linked.
- "Related" is linked in 0019 but plain text in 0021 and 0022.
- Suggestion: change the template to "Answers: issue #N or RFC NNNN (linked)".

6.2 **RFC headers and sections.**
- RFC 0002–0004 say "Status: accepted. Recorded in decisions…". RFC 0005 says only "accepted", plus Answers and Related fields.
- RFC 0004 has no Motivation section, and RFC 0005 has no Alternatives section, although the outline requires both (`rfcs/README.md:12-19`).

6.3 **Amendment versus pointer update is undefined.**
- 0031 (`:38`) updates 0022, 0023 and 0028. Only 0023 shows any "amended by" (and that is by 0039).
- State when a later decision counts as an amendment.

6.4 **"Module" versus "Go module."** The glossary says always write "Go module" (`glossary.md:27`). Exceptions: `decisions/0004:1` ("separate modules") and `rfcs/0005:98` ("a nested module").

6.5 **Glossary gaps:**
- build part / runtime part (used in `glossary.md:29,66` but not defined)
- build setting / runtime value (decision 0039)
- "empty shell" (`decisions/0037:22`, `glossary.md:51`)

6.6 **Weak principle citations.** `decisions/0033:20` cites principle 2 for "one lint check". `rfcs/0003:51` cites principle 9 for experimental features. This is a nit.

6.7 **Numbering is clean.** Decisions run 0000–0039, RFCs 0001–0005, reviews 0001–0002 and principles 1–11, with no gaps. Every link resolves.

## 7. Verdict

**Yes, phase 0 is done.** None of the findings above stops a new reader from explaining the project. They are cleanups, not blockers.

Each phase 0 item in `roadmap.md:6-12`:
- **Philosophy, architecture, three contracts, first decisions:** done. `philosophy.md`, `architecture/overview.md`, `contracts/*` and 39 decisions are all present. Each contract has a part table.
- **Testing strategy, performance budgets, test projects:** done. `testing.md` has budgets, including the load-test rows from decision 0036, and decision 0008 describes the projects.
- **Name decided (Wove):** done (decision 0005, RFC 0005, #18 closed). The trademark follow-ups are open and untracked (3.3). That isn't a blocker, but it should be tracked.
- **Organization created and repository moved:** done. The API returns `gowove/framework-design`, and every link points there.
- **RFC 0001 questions answered or postponed:** done. Every open issue has `postponed` and its phase's milestone, and appears in that phase's "done when". The index of smaller questions is incomplete (3.2), which is a nice-to-have.
- **Someone outside can explain it back:** yes (section 1). The questions behind the earlier verdicts are now answered: how the code generator reads Go, page-contract acceptance, the page model, scheduling, static builds, layouts and 404s.

**Top 5 to fix, by how much they hurt a new reader:**
1. **2.2:** Give one list of repositories and say what `gowove/testapps` holds.
2. **2.1 and 5.3:** Fix 0020's "layouts in phase 2" and add the missing "amended by" statuses (0011, 0020) and 0014's inline note.
3. **2.5:** Add "done when" checks for the lint check, in-memory storage, `add`, background tasks and storage backends, or relax decision 0020's rule.
4. **3.3:** Open an issue (Phase 1 milestone) for the EUIPO, PRV and US serial 99774574 checks, since a name change after code exists breaks import paths.
5. **3.2 and 3.4:** Complete RFC 0001's index of smaller open questions, and give `contracts/page.md` its own conformance section.

Smaller fixes worth doing at the same time: 4.1 (environment prefix), 4.3 (✅ marks), 5.1 ("once moved"), 5.4 (RFC pull request labels).
