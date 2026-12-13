# Contributing

This repository holds writing only: philosophy, architecture, contracts, decisions, RFCs, the roadmap, the testing strategy, the glossary and research.

## Before you write
- Read [philosophy.md](philosophy.md). When two designs both work, choose the one that fits the principles better.
- Use the words in [glossary.md](glossary.md). If a term is missing, add it.

## Asking a question
Open an issue with the **Open question** template. Questions that need a real discussion can also go in Discussions.

## Proposing a change
1. Copy the outline in [rfcs/README.md](rfcs/README.md) into `rfcs/NNNN-short-title.md`.
2. Open a pull request. The pull request template has the same sections.
3. Discussion happens on the pull request, and anyone may comment.
4. For now, Sebastian Johansson (SebbeJohansson on GitHub) approves or rejects every RFC (see [decision 0009](decisions/0009-code-home-and-reviews.md)).

## Recording a decision
When an RFC is settled, copy [decisions/0000-template.md](decisions/0000-template.md) into a new numbered file, and mark the RFC as accepted or rejected.

## Testing comes first
Any change to a contract must also describe how its conformance suite changes. Any change that could affect speed must say which performance budget it touches. See [testing.md](testing.md).

## Labels
| Label | Use it for |
|---|---|
| `rfc` | Proposals to change a principle, contract or the architecture |
| `decision` | Recording a decision |
| `research` | Background findings |
| `question` | Open questions |
| `postponed` | Open questions answered later on purpose; they also get the milestone of the phase that answers them (see [RFC 0001](rfcs/0001-open-questions.md)) |
