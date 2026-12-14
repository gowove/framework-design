# 0048: Supply-chain protections for every repository

**Status:** accepted
**Date:** 2026-12-14
**Answers:** [RFC 0008](../rfcs/0008-supply-chain.md)
**Related:** decisions [0040](0040-repositories.md) and [0047](0047-decisions-for-code-repositories.md)

## Context
Attacks through hijacked package releases and GitHub Actions tags are common. `gowove/reference-tests` was set up with protections, and the other code repositories need the same.

## Decision
### JavaScript repositories
- **Every dependency is pinned to an exact version**, new ones too (pnpm's `savePrefix: ''`). CI installs with `--frozen-lockfile`.
- **No version younger than 7 days is installed** (pnpm's `minimumReleaseAge: 10080`).
- **No dependency runs install scripts** unless it's allowed by name; an unlisted one fails the install (`strictDepBuilds: true`).
- **CI runs `pnpm audit`** and fails on high or critical vulnerabilities.

### Go repositories
- **The Go toolchain is pinned** with a `toolchain` line in `go.mod`.
- **CI uses read-only modules** (`-mod=readonly`).
- **CI runs `govulncheck`** and fails when code calls a function with a known vulnerability.

### Every repository
- **GitHub Actions are pinned to full commit SHAs**, with the version as a comment.
- **Dependabot** opens one grouped pull request a month per ecosystem (npm, gomod, GitHub Actions), and waits 7 days after a release.
- **Exceptions are named and explained:** a version younger than 7 days, for example a security fix, is listed in `minimumReleaseAgeExclude` with a comment saying why, and removed once it's 7 days old.

## Why
- A hijacked release is usually found and pulled within days; the release age keeps it out until then.
- Exact versions, a frozen lockfile and read-only modules mean nothing changes unless someone merges it.
- Install scripts and moving Actions tags are common ways in.

## Consequences
- The newest versions of tools can be up to 7 days out of reach.
- Updates arrive as monthly pull requests that someone reviews and merges.
- `gowove/reference-tests` gets `pnpm audit` in CI; the other repositories get the protections when they're set up.

## Alternatives considered
See [RFC 0008](../rfcs/0008-supply-chain.md): versions locked to the minor or ranges; a 3- or 14-day release age; no vulnerability checks; version tags for Actions; weekly or per-package updates; no exceptions.
