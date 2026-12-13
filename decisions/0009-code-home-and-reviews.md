# 0009: Where the code lives, and who reviews RFCs

**Status:** accepted, amended by [0026](0026-shared-test-repository.md), [0005](0005-naming.md) and [0040](0040-repositories.md)
**Date:** 2026-12-13
**Answers:** issue [#20](https://github.com/gowove/framework-design/issues/20)

## Context
In Go, the repository address is also the import path. Wherever the code lives first is what every user's `import` lines will say, and moving it later breaks their code. The project will have several repositories (the framework, the reference app in Nuxt 4 and in ours, RealWorld; the engine stays in the framework repository, as its own Go module from phase 4), and someone has to approve RFCs.

## Decision

### Where the code lives
- **A new GitHub organization**, named after the framework, holds all the project's repositories. It's created once the name is decided (issue #18).
  - *Amended by [0005](0005-naming.md):* the organization is [`gowove`](https://github.com/gowove), because the bare name `wove` isn't available. The framework's repository is `gowove/wove`; other repositories are named by role.
  - *Amended by [0040](0040-repositories.md):* the full list of repositories, with their names and the phase that creates each.
- **Plain GitHub import paths**, for example `github.com/gowove/wove/engine`. No custom domain.
- **One repository per app**, as decided in 0008: the framework (engine, contract, adapters and framework in one Go module, as decided in 0004), the shared tests for the twin reference apps (decision 0026), the Nuxt 4 reference app, the reference app in our framework, and RealWorld.

### This design repository
- **Stays separate from the code**, as Go keeps its proposals in their own repository.
- **Moves into the organization** once it exists. GitHub redirects the old address, and there's no Go import path to break here.

### Who reviews RFCs
- **Sebastian Johansson (SebbeJohansson on GitHub) reviews and approves every RFC, for now.**
- Anyone may comment on an RFC pull request.
- Revisit this when other people start contributing regularly.

## Why
- An organization groups the project's repositories and lets co-owners be added later, without the code being tied to one person's account.
- Plain GitHub paths need no domain or extra setup. The trade-off is accepted knowingly (see consequences).
- Keeping design and code apart lets the design be discussed and changed without code changes, and vice versa.
- One reviewer is fast and consistent while the project is young.

## Consequences
- **The organization's name and the repository name become part of every import path.** Renaming either later is a breaking change for every user, so both must be chosen carefully with the name (issue #18). Moving later would require a new major version or a custom import path added after the fact.
- No code repository can be created until the name is decided, so phase 1 starts after #18.
- With one reviewer, the project depends on one person's time. That's acceptable for now.

## Alternatives considered
- **The maintainer's personal account:** ties the import path to a username, and is harder to hand over.
- **Personal account now, organization later:** the move would change the import path and break users.
- **A custom import path on the project's own domain** (for example `<name>.dev/engine`): makes moving painless, but needs a domain and a small web page. Rejected for now in favour of simplicity.
- **Design docs inside the code repository:** keeps them together, but mixes discussion with code. Can be revisited when going public.
- **A core group, or open review with a final say:** needs contributors first.
