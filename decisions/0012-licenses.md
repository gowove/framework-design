# 0012: Licenses: MIT for code, CC BY 4.0 for the design documents

**Status:** accepted, amended by [0044](0044-copyright-holder.md)
**Date:** 2026-12-13
**Answers:** issue [#19](https://github.com/gowove/framework-design/issues/19)

## Context
The code and the design documents need licenses before anything becomes public. Related projects: Nuxt, Nitro, Vue, Laravel and Inertia use MIT; Go uses BSD-3-Clause; Kubernetes uses Apache-2.0.

## Decision
- **Code: MIT.** Applies to the framework repository, the reference app repositories (including their shared test repository, decision 0026) and the RealWorld repository.
- **This design repository: CC BY 4.0**, once it's public. Until then it stays private and unlicensed.
- The copyright holder in the MIT license is **Sebastian Johansson**, until the organization (decision 0009) is set up and a different holder is chosen.
  > *Amended by decision 0044:* the holder is "The Wove Authors", in the code repositories and in this repository.

## Why
- MIT is the standard in the Nuxt, Vue and Laravel world, which is the main audience (decision 0007). It's short, simple and widely understood by companies.
- CC BY 4.0 is the usual license for documentation: anyone may share and adapt it, as long as they give credit. Code licenses aren't written with documents in mind.

## Consequences
- Each code repository gets an MIT `LICENSE` file when it's created.
- A CC BY 4.0 `LICENSE` file is added to this repository when it's made public.
- MIT has no explicit patent grant. That's accepted, as it is for Nuxt and Vue.

## Alternatives considered
- **Apache-2.0:** adds an explicit patent grant, but is longer and requires changed files to be marked.
- **BSD-3-Clause:** Go's own license; very close to MIT, with an extra clause about using the authors' names.
- **The same license for documents as for code:** simpler, but code licenses fit documents poorly.
