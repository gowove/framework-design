# 0039: Environment variables override build settings at build time only

**Status:** accepted
**Date:** 2026-12-13
**Answers:** [RFC 0004](../rfcs/0004-route-details.md)
**Related:** decisions 0023 and 0031; [second fresh-eyes review](../reviews/0002-fresh-eyes-review.md), finding 4.9

## Context
The config struct holds both runtime values and build settings, such as the default adapter (decision 0023). It wasn't said whether environment variables override build settings, and when. In Nuxt, `nuxt.config` is read at build time, so environment variables are read then, once; `runtimeConfig` can be overridden by `NUXT_...` variables when the server starts.

## Decision
- **Build settings** can be overridden by environment variables **when the code generator and `build` run**. The result is fixed in the binary.
- **At runtime, only runtime values** can be overridden.
- **Startup warns** if a build setting's environment variable is set at runtime, since it has no effect.
- Each config field is marked as a build setting or a runtime value, and the docs list which is which.

## Why
- It matches Nuxt, and what's fixed in the binary can't change at runtime anyway (the adapter, for example).
- The warning catches the common mistake of setting a build variable on a server.

## Consequences
- Decision 0023 and the config docs say which fields are build settings.

## Alternatives considered
See [RFC 0004](../rfcs/0004-route-details.md): no environment overrides for build settings, or overrides at both times.
