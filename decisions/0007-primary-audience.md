# 0007: Primary audience: both, with Nuxt developers first

**Status:** accepted, amended by [0022](0022-writing-pages-and-api-routes.md)
**Date:** 2026-12-13
**Answers:** issue [#1](https://github.com/gowove/framework-design/issues/1)

## Context
The framework could be aimed at Nuxt developers who want a Go backend, at Go developers who want conventions, or at both. The choice affects the docs, the defaults, the folder layout and what counts as success.

## Decision
- **Both audiences, with Nuxt developers first.** What makes the project different is Nuxt's developer experience, so that's who we design for first.
- **Go idioms always win.** When the two audiences pull in different directions, the idiomatic Go choice is made, even if Nuxt developers find it less familiar.
- **Folder layout follows Nuxt 4:** the app in `app/` (`app/pages/`, `app/layouts/`, `app/middleware/`, `app/components/`), with `server/`, `shared/`, `public/` and `modules/` at the root. *Amended by decision 0022:* view files follow Nuxt exactly, including `[code].vue`; Go files have free names and point to their view, because Go rejects `[` in Go file and folder names.
- **Docs are written for Go first**, plus a "Coming from Nuxt" guide that maps Nuxt concepts to ours.
- **The Go templates adapter becomes an official option** for teams that want no JavaScript build. Vue through Inertia stays the default (decision 0002).
- **Success is tested with both audiences** in phase 2 (see the roadmap).

## Why
- Go already has many small libraries; it has no framework that feels like Nuxt. That's the gap we fill.
- Laravel Go takes the same approach: made for people who know Laravel, written so that Go developers feel at home.
- "Go idioms win" matches the philosophy's opening rule ("where Nuxt and Go disagree, Go wins") and principle 7.
- Copying the Nuxt 4 layout lets a Nuxt developer recognise a project at a glance, without touching how the Go code is written.
- An official no-JavaScript adapter gives Go developers a way in that doesn't require Vue.

## Consequences
- Every convention borrowed from Nuxt has to be checked against Go idioms before it's adopted.
- Two success tests in phase 2: a Nuxt developer, and a Go developer without Nuxt experience (whose code must also pass `go vet` and `staticcheck`).
- We need testers from both groups. This is tracked in issue #2.
- The "Coming from Nuxt" guide becomes a phase 2 deliverable.
- The Go templates adapter needs production quality by phase 3, not just enough to prove the contract.

## Alternatives considered
- **Nuxt developers only:** risks Go developers seeing it as "JavaScript ideas in Go".
- **Go developers only:** loses what makes the project different.
- **Tie-breaks favouring Nuxt developers, or decided case by case:** rejected in favour of a fixed rule that keeps the code idiomatic.
- **Flat layout (`pages/` at the root) or a Go-style layout:** rejected, because the Nuxt 4 layout is what Nuxt developers expect today.
- **Nuxt-first docs, or two parallel doc tracks:** rejected; Go-first docs plus one guide is clearer and cheaper to maintain.
