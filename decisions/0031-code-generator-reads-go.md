# 0031: The code generator reads Go statically, runs only module build parts, and modules are listed in config

**Status:** accepted
**Date:** 2026-12-13
**Answers:** [RFC 0002](../rfcs/0002-architecture-gaps.md), points 1 and 2
**Related:** decisions 0003, 0022, 0023 and 0028; [second fresh-eyes review](../reviews/0002-fresh-eyes-review.md), finding 3.1

## Context
Page declarations, API handlers, the config struct and module build parts are all Go values that the code generator must read, and nothing said how, or where modules are registered.

How Nuxt does it: `definePageMeta` is read statically from the file at build time; `nuxt.config` and modules are run as code; modules are listed in `nuxt.config`, in order.

## Decision

### Read statically: pages, API routes and types
- The code generator **parses and type-checks the app's source** with Go's own `go/packages` and `go/types`, without running it.
- It reads **page declarations, layout declarations, API handler calls** (`Get("[code]", ...)`), and the **Go types** of loader data, shared values, action input, API input and output and public config, which become TypeScript.
- So **declarations must be plain values** the generator can read without running them: literals, references to functions and named constants. A value computed at runtime is a clear build error that names the field. Which expressions are allowed exactly is settled with golden files in phase 2.

### Run: module build parts and build settings
- **Module build parts** (decision 0028) and the **build settings in config** (decision 0023, such as the default adapter) are run as code.
- The code generator writes a **small build program** that imports the app's config and its modules, runs their build parts, and passes the result back. It's only **rebuilt when the modules list or config changes**, so ordinary page edits stay fast in `dev`.
- What module build parts add (pages, layouts, API routes, route rules) goes through the same checks as the app's own.

### Modules are listed in config
- The app's typed config has a **modules list**. Its **order is the registration order** (as #6's leaning).
- The code generator's build program uses it for build parts; startup uses the same list for runtime parts.

## Why
- Static reading keeps the `dev` loop fast (#10) and needs no compile for ordinary edits, like Nuxt's static `definePageMeta`.
- Running only module build parts gives modules full Go where they need it, as Nuxt modules run as code.
- One modules list in config is one place to look, like Nuxt's `modules: [...]`.
- Go's own packages for parsing and type-checking mean no custom parser and no reflection at runtime (decision 0003, principle 7).

## Consequences
- Some ways of writing Go aren't allowed in declarations (for example building a loader list in a loop). The errors must say what to write instead.
- Two code paths in the generator: static reading and the build program. Both need golden-file tests.
- Decisions 0022, 0023 and 0028 and the module contract are updated to point here.

## Alternatives considered
See [RFC 0002](../rfcs/0002-architecture-gaps.md): static only, build and run always; modules in `main.go` or a separate modules file.
