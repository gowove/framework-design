# 0047: Decisions for every repository go through RFCs here

**Status:** accepted
**Date:** 2026-12-14
**Answers:** [RFC 0007](../rfcs/0007-test-setup.md), point 6
**Related:** decisions [0029](0029-rfcs-for-every-decision.md) and [0040](0040-repositories.md)

## Context
Decision 0029 says every decision starts as an RFC, in this repository. With the code repositories created (decision 0040), it wasn't said whether that applies to them too.

## Decision
- **Any decision, for any repository in the organization, goes through an RFC in `gowove/framework-design`.**
- Code repositories use **ordinary pull requests** that carry out decisions, with the same commit and label rules as this repository. Implementation details that change no decision need no RFC.

## Why
- One place to find every decision and why it was made.
- The code repositories stay focused on code.

## Consequences
- A pull request in a code repository that would change a decision first needs an RFC here.
- `CONTRIBUTING.md` says so.

## Alternatives considered
See [RFC 0007](../rfcs/0007-test-setup.md): RFCs in each repository, or RFCs only for the framework.
