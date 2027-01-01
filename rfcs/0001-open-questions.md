# RFC 0001: Open questions

**Status:** open

A running list of the project's open questions. Most are answered in phase 0; postponed ones name the phase that answers them. Each question is tracked as a GitHub issue with the `question` label; discuss it there. Answering a question takes an RFC of its own ([decision 0029](../decisions/0029-rfcs-for-every-decision.md)).

**Postponed questions** are answered later, on purpose. They keep their issue open, get the `postponed` label and the milestone of the phase that answers them, and that phase's "done when" in [roadmap.md](../roadmap.md) lists them.

## Audience and positioning
- Who is the primary audience: Nuxt developers moving to Go, or Go developers who want conventions? ([#1](https://github.com/gowove/framework-design/issues/1)) **Answered:** both, Nuxt developers first; Go idioms win conflicts. See [decision 0007](../decisions/0007-primary-audience.md).
- Who are the testers for phase 2's success tests? (Originally: is the first real-world use an internal project, and which one?) ([#2](https://github.com/gowove/framework-design/issues/2)) **Partly answered:** three test projects, a reference app, RealWorld and Yggdrasil (see [decision 0008](../decisions/0008-test-projects.md)). **Testers postponed to phase 1:** at least one Nuxt developer and one Go developer without Nuxt experience must be identified before phase 2 starts.

## Contracts
- Should a page be able to have several loaders that run in parallel? ([#3](https://github.com/gowove/framework-design/issues/3)) **Answered:** pages and layouts can each have several named loaders, all run in parallel; errors are values by default. See [decision 0010](../decisions/0010-page-data-model.md).
- Where do shared props (the logged-in user, flash messages) come from? ([#4](https://github.com/gowove/framework-design/issues/4)) **Answered:** named, typed shared values registered once for the whole app, provided by middleware. See [decision 0010](../decisions/0010-page-data-model.md).
- Are hooks typed functions or named events? ([#5](https://github.com/gowove/framework-design/issues/5)) **Postponed to phase 3**, when the module system is built. *Leaning:* one typed registration function per hook, for example `app.OnRoutesGenerated(...)`, checked by the compiler. This is the Go equivalent of Nuxt's typed hook names.
- How is module order decided? ([#6](https://github.com/gowove/framework-design/issues/6)) **Postponed to phase 3**. *Leaning:* registration order decides, as in Nuxt. A module can declare the modules it requires, and startup fails clearly if one is missing or registered after it. Nothing is reordered automatically.

## Rendering
- Is one adapter per project enough, or do we need different adapters for different routes? ([#7](https://github.com/gowove/framework-design/issues/7)) **Answered:** a default adapter per project, with per-route overrides from phase 3. See [decision 0011](../decisions/0011-adapters-per-route.md).
- How do streaming responses and partial page updates work? ([#8](https://github.com/gowove/framework-design/issues/8)) **Answered:** deferred loaders and partial reruns by loader name in phase 2; HTML streaming later as an optional adapter feature. See [decision 0014](../decisions/0014-deferred-loaders-and-partial-reruns.md).
- Can static generation work with every adapter? ([#9](https://github.com/gowove/framework-design/issues/9)) **Answered:** adapters declare support; pages are found by following links plus explicit lists. See [decision 0015](../decisions/0015-static-generation.md).

## Developer experience
- How fast must code generation be for `dev` to feel instant? ([#10](https://github.com/gowove/framework-design/issues/10)) **Postponed to phase 2**, when the code generator and `dev` are built. *Leaning:* keep the 200 ms budget for 100 pages, and regenerate only when files are added, removed or renamed, as Nuxt does.
- How are the Go dev server and Vite run together? ([#11](https://github.com/gowove/framework-design/issues/11)) **Postponed to phase 2**, when `dev` and the Vue adapter are built. *Leaning:* one command and one port, like Nuxt: `dev` starts Vite in the background and forwards asset requests to it.
- Which test helpers ship with the framework? ([#12](https://github.com/gowove/framework-design/issues/12)) **Postponed to phase 2**, when the test helpers are built. *Leaning:* the four helpers in [testing.md](../testing.md), plus one for partial reruns and deferred loaders.

## Testing
- Which load-testing tool should we use (for example k6 or vegeta)? ([#13](https://github.com/gowove/framework-design/issues/13)) **Answered:** k6, with Go benchmarks for micro-level tests. See [decision 0013](../decisions/0013-load-testing-tool.md).
- Where do the dedicated performance machines run, and who maintains them? ([#14](https://github.com/gowove/framework-design/issues/14)) **Answered:** free GitHub runners, with comparisons run side by side and reported as ratios; maintained by Sebastian Johansson. A stopgap: the goal is dedicated machines when possible. See [decision 0016](../decisions/0016-performance-machines.md).
- Are the first-draft performance budgets the right ones? ([#15](https://github.com/gowove/framework-design/issues/15)) **Postponed to phase 1:** the budgets can only be confirmed with real measurements, on the shared free runners ([decision 0016](../decisions/0016-performance-machines.md)), which may turn some absolute budgets into ratios. Until then, the first draft in [testing.md](../testing.md) is the starting point.
- How do we keep the Nuxt comparison fair (same features, same hardware, same caching)? ([#16](https://github.com/gowove/framework-design/issues/16)) **Answered:** production builds, pinned versions, measured with caching off and on, method and raw data published. See [decision 0017](../decisions/0017-fair-nuxt-comparison.md).
- Do generated golden files belong in the main repository or in a separate test-data folder? ([#17](https://github.com/gowove/framework-design/issues/17)) **Answered:** a `testdata/` folder next to the code generator, refreshed with an `-update` flag. See [decision 0018](../decisions/0018-golden-files.md).

## Project
- Name (see [decision 0005](../decisions/0005-naming.md)) ([#18](https://github.com/gowove/framework-design/issues/18)) **Answered:** Wove, with the GitHub organization `gowove` and the Go module `github.com/gowove/wove`. Only the framework gets a name; the other parts are named by role. See [decision 0005](../decisions/0005-naming.md) and [RFC 0005](0005-name.md).
- License ([#19](https://github.com/gowove/framework-design/issues/19)) **Answered:** MIT for code, CC BY 4.0 for this repository once public. See [decision 0012](../decisions/0012-licenses.md).
- Where the code repository lives, and who reviews RFCs ([#20](https://github.com/gowove/framework-design/issues/20)) **Answered:** a GitHub organization named after the framework, with plain GitHub import paths; this repository stays separate; Sebastian Johansson reviews RFCs for now. See [decision 0009](../decisions/0009-code-home-and-reviews.md).

## Open questions in other documents
These are smaller questions written down where they belong. They have no issue yet.
- ~~How are layouts for a non-default adapter named and placed?~~ **Answered:** one file per adapter with the same name ([decision 0038](../decisions/0038-layouts-per-adapter-and-unmatched-routes.md)).
- ~~Can a page loader opt in to waiting for a layout loader's result?~~ **Answered:** loaders share requests with `Once` ([decision 0052](../decisions/0052-loaders-share-requests.md)).
- Could partial rerun responses ever be cached? Not for now. ([decision 0014](../decisions/0014-deferred-loaders-and-partial-reruns.md))
- Could shared values marked as not personal (site settings, feature flags) be allowed on cached routes? To be looked at in phase 3. ([decision 0021](../decisions/0021-caching-stops-and-redirects.md))
- Which expressions count as plain values in a page declaration? Settled with golden files in phase 2. ([decision 0031](../decisions/0031-code-generator-reads-go.md))
- Is a partial rerun asked for through its own endpoint or a request header? Settled in phase 2. ([decision 0014](../decisions/0014-deferred-loaders-and-partial-reruns.md))
- Does the file structure for page declarations feel right in practice? Tried on the reference app at the start of phase 1, and revisited if not. ([decision 0022](../decisions/0022-writing-pages-and-api-routes.md))
- How do background tasks work? Needs its own RFC before phase 3. ([decision 0034](../decisions/0034-feature-schedule.md))
- How is a contract part marked experimental after v1? ([decision 0035](../decisions/0035-v1.md))
