# RFC 0008: Supply-chain protections for every repository

**Status:** accepted. Recorded in [decision 0048](../decisions/0048-supply-chain-protections.md).
**Related:** decisions [0040](../decisions/0040-repositories.md) and [0047](../decisions/0047-decisions-for-code-repositories.md)

## Summary
Sets the supply-chain protections every code repository in the organization uses, for JavaScript and for Go: exact versions, a minimum release age, no install scripts, pinned GitHub Actions, vulnerability checks and controlled updates.

## Motivation
Attacks through hijacked package releases and GitHub Actions tags are common. `gowove/reference-tests` already has protections; `reference-nuxt`, `reference-wove` and `wove` are next. One rule for every repository keeps them the same, and keeps the published Nuxt comparison from depending on a compromised package.

## Proposal

### JavaScript repositories
| Protection | Options | Recommended |
|---|---|---|
| **Versions** | Exact; locked to the minor (`~`); ranges (`^`) | **Exact**, also for new dependencies (pnpm's `savePrefix: ''`), plus the lockfile with `--frozen-lockfile` in CI |
| **Release age** | 3, 7 or 14 days; none | **7 days**, through pnpm's `minimumReleaseAge` |
| **Install scripts** | Blocked unless allowed by name; allowed | **Blocked**, and an unlisted script fails the install (`strictDepBuilds`) |
| **Vulnerability check** | `pnpm audit` for high and above; all levels; none | **High and above**, failing CI |

### Go repositories
Go already locks versions exactly, through `go.mod` and `go.sum`.

| Protection | Options | Recommended |
|---|---|---|
| **Toolchain** | Pinned in `go.mod`; not pinned | **Pinned** with a `toolchain` line |
| **Modules in CI** | Read-only; writable | **Read-only** (`-mod=readonly`), so CI fails instead of changing `go.mod` or `go.sum` |
| **Vulnerability check** | `govulncheck`; none | **`govulncheck`**, failing CI when code calls a function with a known vulnerability |

### Every repository
| Protection | Options | Recommended |
|---|---|---|
| **GitHub Actions** | Pinned to full commit SHAs; version tags | **Full commit SHAs**, with the version as a comment |
| **Updates** | Dependabot monthly and grouped; weekly; one pull request per package | **Dependabot, monthly, one grouped pull request per ecosystem** (npm, gomod, GitHub Actions), waiting 7 days after a release |
| **Exceptions** | Named and explained; none | **Named and explained:** a version younger than 7 days, for example a security fix, is listed in pnpm's `minimumReleaseAgeExclude` with a comment saying why, and removed once it's 7 days old |

## Principles affected
- 10 (Predictable): the same protections in every repository; nothing changes unless someone merges it.

## Testing impact
- CI in every repository runs the vulnerability check, and installs or builds without changing the lockfile.
- The newest versions of tools may be up to 7 days out of reach.

## Alternatives
See the tables above.

## Open questions
None.

## Outcome
Accepted as recommended.
