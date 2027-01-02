# 0023: Config is a typed Go struct with environment overrides

**Status:** accepted, amended by [0039](0039-build-settings-from-environment.md) and [0057](0057-config-package.md) (the struct lives in a `config` package)
**Date:** 2026-12-13
**Related:** the [first fresh-eyes review](../reviews/0001-fresh-eyes-review.md) (finding 3.5)

## Context
The module contract mentions "the module's typed config" and a "Config loaded" hook, but no document defined config.

How Nuxt does it: `nuxt.config.ts` holds build settings, and `runtimeConfig` holds runtime values. Every runtime key can be overridden by an environment variable (`NUXT_API_SECRET` overrides `apiSecret`). Values under `runtimeConfig.public` are also sent to the browser.

## Decision
- **The app defines its config as a Go struct** in one file at the project root, with **defaults in code**.
- **Environment variables override fields by name**, with a prefix (`WOVE_API_SECRET` for the field `APISecret`; the prefix is `WOVE_`, [decision 0055](0055-phase-2-answers.md)). Nested fields join their names with underscores.
- **Startup validates the config** and fails with a clear message that names the field and the variable.
- **Each module gets its own typed section**, overridden the same way (for example `APP_AUTH_...`). The module receives its section in setup, and the "Config loaded" hook runs after everything has been read and validated.
- **Build settings live in the same struct** (for example the default adapter), and the code generator reads them by running them in its build program (decision 0031). Environment variables override them only at build time ([decision 0039](0039-build-settings-from-environment.md)).
- **The modules list lives in the same struct**; its order is the registration order (decision 0031).
- **Config is server-only by default.** A separate public section can be sent to the browser, like Nuxt's `runtimeConfig.public`, and generates a TypeScript type.
- **Secrets only come from the environment**, never from the file's defaults.

## Why
- A Go struct is checked by the compiler and needs no parser (principles 4 and 7).
- Overrides by name are what Nuxt developers know from `runtimeConfig`, and what Go apps deployed in containers expect.
- Failing at startup turns a missing variable into a clear error instead of a runtime surprise.

## Consequences
- Changing a default needs a rebuild; changing a value only needs a new environment variable.
- The framework needs a small, well-tested loader for environment variables, with no reflection at runtime (decision 0003): the code generator writes it from the struct.
- The module contract's "typed config" now has a definition.

## Alternatives considered
- **A YAML or TOML file plus environment overrides:** easy to edit without rebuilding, but not checked by the compiler.
- **Environment variables only:** simple, but build settings like the default adapter don't fit well.
