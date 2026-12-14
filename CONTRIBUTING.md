# Contributing

This repository holds writing only: philosophy, architecture, contracts, decisions, RFCs, reviews, the roadmap, the testing strategy, the glossary and research.

## Before you write
- Read [philosophy.md](philosophy.md). When two designs both work, choose the one that fits the principles better.
- Use the words in [glossary.md](glossary.md). If a term is missing, add it.

## Asking a question
Open an issue with the **Open question** template. Questions that need a real discussion can also go in Discussions.

## Proposing a change: every decision starts as an RFC
All in one pull request (see [decision 0029](decisions/0029-rfcs-for-every-decision.md)):
1. Copy the outline in [rfcs/README.md](rfcs/README.md) into `rfcs/NNNN-short-title.md`, with the options and a recommendation. If it answers an open question, link the issue.
2. Open a pull request. The pull request template has the same sections. Discussion happens on the pull request, and anyone may comment.
3. For now, Sebastian Johansson (SebbeJohansson on GitHub) approves or rejects every RFC (see [decision 0009](decisions/0009-code-home-and-reviews.md)).
4. Before merging, mark the RFC as accepted or rejected, add the decision record (copy [decisions/0000-template.md](decisions/0000-template.md) into a new numbered file), and close the issue.

Typo fixes, broken links and cleanups that change no decision need no RFC.

This applies to every repository in the `gowove` organization: decisions for the code repositories also go through an RFC here, and their pull requests carry them out, with the same commit and label rules ([decision 0047](decisions/0047-decisions-for-code-repositories.md)).

Every code repository uses the same supply-chain protections: exact versions, a 7-day minimum release age, no install scripts, GitHub Actions pinned to commit SHAs, vulnerability checks in CI and monthly Dependabot updates ([decision 0048](decisions/0048-supply-chain-protections.md)).

Decisions 0001–0030 were made during phase 0 through issues and pull requests, without RFC files, except decision 0005, which was accepted through [RFC 0005](rfcs/0005-name.md).

## Testing comes first
Any change to a contract must also describe how its conformance suite changes. Any change that could affect speed must say which performance budget it touches. See [testing.md](testing.md).

## Labels
| Label | Use it for |
|---|---|
| `rfc` | Pull requests with an RFC: every decision (decision 0029) |
| `decision` | Pull requests that record a decision (with an RFC from decision 0029 on, so usually together with `rfc`) |
| `research` | Background findings |
| `question` | Open questions |
| `postponed` | Open questions answered later on purpose; they also get the milestone of the phase that answers them (see [RFC 0001](rfcs/0001-open-questions.md)) |
