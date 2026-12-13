# 0029: Every decision starts as an RFC

**Status:** accepted
**Date:** 2026-12-13
**Related:** decision 0009; the [first fresh-eyes review](../reviews/0001-fresh-eyes-review.md) (finding 5.5)

## Context
CONTRIBUTING and the RFC README said decisions come from settled RFC files. In practice, during phase 0, decisions 0007 to 0019 came from an open-question issue, a discussion, and a pull request that added a decision record and closed the issue. Decisions 0020 to 0028 came the same way from the findings of the first fresh-eyes review ([reviews/0001](../reviews/0001-fresh-eyes-review.md)), without issues. The only RFC file is RFC 0001, the list of open questions.

How others do it: Nuxt has no formal RFC process; it uses issues, Discussions and pull requests. Vue keeps a separate `vuejs/rfcs` repository for big changes.

## Decision
- **From now on, every decision starts as an RFC file** in `rfcs/`, using the outline in `rfcs/README.md`.
- **The flow, in one pull request:**
  1. The RFC file is added, with the options and a recommendation, and linked from the question's issue (if there is one).
  2. Discussion happens on the pull request.
  3. Sebastian Johansson approves or rejects it (decision 0009).
  4. Before merging, the same pull request marks the RFC as accepted or rejected, adds the decision record (for an accepted RFC), and closes the issue.
- **Not every pull request is a decision.** Typo fixes, broken links and cleanups that change no decision need no RFC.
- **Decisions 0001–0030**, including this one, were made through issues and pull requests during phase 0. They stay as they are, and get no RFC files after the fact. The exception is decision 0005, which was still proposed and was accepted through [RFC 0005](../rfcs/0005-name.md).
- **RFC 0001** stays as the index of open questions.

## Why
- An RFC records the options and the reasoning before the decision, in the same place, which makes the history easy to follow.
- Keeping it to one pull request avoids doubling the work: the RFC and its decision record are reviewed together.
- It makes the written process and the real one match.

## Consequences
- Each decision takes a little longer: an RFC file and a decision record, instead of a decision record alone.
- The RFC index in `rfcs/README.md` grows with every decision.
- CONTRIBUTING, the RFC README and RFC 0001 are updated.

## Alternatives considered
- **Documenting the phase-0 way** (issue, then a pull request with a decision record), with RFC files only for big changes: less work, but the options and reasoning would only live in issues and pull requests.
- **Dropping RFC files:** simplest, but no place for longer proposals.
