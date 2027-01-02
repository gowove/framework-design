# 0043: Where generated code goes, the config file's name, and the shape of loader errors

**Status:** accepted, amended by [0057](0057-config-package.md) (the config lives in `config/config.go`)
**Date:** 2026-12-13
**Answers:** [RFC 0006](../rfcs/0006-phase-0-gaps.md), point 4
**Related:** decisions [0003](0003-codegen-over-reflection.md), [0010](0010-page-data-model.md) and [0023](0023-config.md); [third fresh-eyes review](../reviews/0003-fresh-eyes-review.md), finding 3.5

## Context
The architecture spoke of "a generated folder" and "a config file" without names, and the page contract said each loader generates a TypeScript type of `{ data, error }` without saying what `error` looks like.

How Nuxt does it: generated routes, types and config go in `.nuxt/`, which git ignores; `nuxi prepare` creates it after a fresh clone. The config is `nuxt.config.ts`. `useFetch` gives `error` as a `FetchError` with a status code and a message. Go can't put Go code in a hidden folder: an import path element can't start with a dot.

## Decision
- **Generated Go code goes in `internal/wovegen/`**, a normal Go package that can't be imported from outside the app. Its files start with Go's standard `// Code generated … DO NOT EDIT.` line.
- **Generated TypeScript types go in `.wove/types/`**, like Nuxt's `.nuxt/`.
- **Neither folder is committed.** `dev` and `build` regenerate them. **`wove prepare`** regenerates them after a fresh clone, so `go test`, `go vet` and editor support work. It's built with the rest of the CLI in phase 2.
- **The config file is `config.go`**, at the project root.
- **A loader's error is `{ status: number; message: string } | null`** in TypeScript, the same for every loader.
- **In production, `message` is only the error's public message.** Internal error text stays on the server and in its logs. In `dev`, the full text is shown.

## Why
- `internal/` is the idiomatic Go place for code only the app may import (principle 7); the TypeScript half matches what Nuxt developers expect.
- Not committing generated code avoids noisy diffs and stale files, as in Nuxt; `wove prepare` covers the fresh clone.
- `config.go` is a plain Go name, and a fixed name keeps conventions readable (principle 1).
- One small error shape is easy to handle in every view, and loader results are sent to the browser as they are, so internal error text must not be in them.

## Consequences
- Plain Go tools fail on a fresh clone until `wove prepare`, `dev` or `build` has run; the docs and the project template say so.
- `go install` from an app's repository doesn't work without the generator.
- Golden files use `internal/wovegen/` and `.wove/types/`.
- The page contract's conformance suite checks the error shape, and that internal error text isn't sent in production.
- The CLI gains `prepare` in phase 2.

## Alternatives considered
See [RFC 0006](../rfcs/0006-phase-0-gaps.md): Go and TypeScript together in `internal/wovegen/` or in `wovegen/` at the root; committing the generated Go code, or deciding in phase 2; `wove.config.go`, or any file name; a typed error per loader, or a plain string.
