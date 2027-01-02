# RFCs

An RFC is a written proposal for a decision: changing a principle, a contract or the architecture, or answering an open question. **Every decision starts as an RFC** ([decision 0029](../decisions/0029-rfcs-for-every-decision.md)); decisions 0001–0030, made during phase 0, are the exception (except decision 0005, accepted through [RFC 0005](0005-name.md)).

## Process
All in one pull request:
1. Copy the outline below into a new file: `NNNN-short-title.md`, with the options and a recommendation. Link the question's issue, if there is one.
2. Open a pull request. Discussion happens on the pull request, and anyone may comment.
3. Sebastian Johansson (SebbeJohansson on GitHub) reviews and approves or rejects it. See [decision 0009](../decisions/0009-code-home-and-reviews.md).
4. Before merging, mark the RFC as accepted or rejected, add the decision record in `decisions/` (for an accepted RFC), and close the issue.

## Outline
- **Summary:** one paragraph
- **Motivation:** what problem this solves
- **Proposal:** the change, described in plain language
- **Principles affected:** which ones, and how
- **Testing impact:** does this change a contract, a conformance suite, a performance budget or a test project? See [testing.md](../testing.md).
- **Alternatives**
- **Open questions**

## Statuses
- **proposed:** open for discussion in its pull request
- **accepted** or **rejected:** settled; an accepted RFC has a decision record
- **open:** only for RFC 0001, the running index of open questions

RFC numbers and decision numbers are separate sequences.

## Index
| RFC | Title | Status |
|---|---|---|
| [0001](0001-open-questions.md) | Open questions | open |
| [0002](0002-architecture-gaps.md) | How the code generator reads Go, where modules are registered, how contracts are accepted, and what modules may import | accepted |
| [0003](0003-plan-gaps.md) | Scheduling the unscheduled features, v1, load-test budgets, and templates in phase 1 | accepted |
| [0004](0004-route-details.md) | Static routes, unsupported route rules, layouts per adapter, unmatched routes, and build settings from the environment | accepted |
| [0005](0005-name.md) | The name | accepted |
| [0006](0006-phase-0-gaps.md) | Repositories, phase checks, `generate` without a server, generated names, and the copyright holder | accepted |
| [0007](0007-test-setup.md) | The shared reference-app tests: tags, recorded responses, pinning, shared markup, and the process in code repositories | accepted |
| [0008](0008-supply-chain.md) | Supply-chain protections for every repository | accepted |
| [0009](0009-countries-data.md) | Country data from an open dataset, served by our own countries API | accepted |
| [0010](0010-run-suite-action.md) | A composite action, not a reusable workflow, runs the shared suite | accepted |
| [0011](0011-shared-stylesheet.md) | One shared stylesheet for both reference apps | accepted |
| [0012](0012-loaders-sharing-requests.md) | Loaders that need the same data | accepted |
| [0013](0013-performance-budgets.md) | Performance budgets, confirmed with measurements | accepted |
| [0014](0014-loader-dependencies.md) | How loaders reach their dependencies | accepted |
| [0015](0015-phase-2-questions.md) | Phase 2's open questions | accepted |
| [0016](0016-api-route-declarations.md) | How API routes are declared | accepted |
| [0017](0017-vue-adapter.md) | How the Vue + Inertia adapter works | proposed |
