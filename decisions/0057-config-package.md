# 0057: The config struct lives in a `config` package

**Status:** accepted
**Date:** 2027-01-02
**Related:** amends decisions [0023](0023-config.md) and [0043](0043-generated-code-and-config-names.md); decisions [0003](0003-codegen-over-reflection.md), [0031](0031-code-generator-reads-go.md) and [0054](0054-loader-dependencies.md)

## Context
Decision 0043 put the config in `config.go` at the project root. The root is the app's `main` package, and Go can't import `package main`, so neither the generated environment loader in `internal/wovegen` nor the code generator's build program (decision 0031) could use the config type. Found while building decision 0023; the user chose the answer.

## Decision
- **The config is `type Config struct` in `config/config.go`**, package `config` (`example.com/app/config`), with its defaults in `func Default() Config`. Without `Default`, the defaults are the zero values.
- `wove prepare` writes `internal/wovegen/config.go`, with `LoadConfig`, which starts from `Default()` and applies the environment with no reflection (decisions 0003 and 0023).
- Variable names: `WOVE_` plus the field's name in upper snake case (`CountriesAPIURL` → `WOVE_COUNTRIES_API_URL`); nested structs join names with underscores. An `env:"PORT"` tag names the variable in full, for names a platform sets.
- Tags: `required:"true"` fails startup when the value is empty; `secret:"true"` fails startup when `Default()` sets it, so secrets only come from the environment. An optional `Validate() error` method runs last.
- Every problem is reported at once, each naming the field and the variable.
- A field named `Public` is the public section; its TypeScript type is generated as `PublicConfig`.
- App code gets the config like any other dependency (decision 0054): `engine.ProvideValue(cfg)`, or a field of the app's dependencies.

## Why
- A package of its own can be imported by the generated code, the build program, tests and the app alike.
- It keeps everything decision 0023 chose: a typed struct, defaults in code, environment overrides by name, and no reflection at runtime.

## Consequences
- Decision 0043's "`config.go` at the project root" becomes `config/config.go`.
- Module sections and build settings join the struct when modules and the build program exist.
