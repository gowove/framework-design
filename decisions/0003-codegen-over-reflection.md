# 0003: Generate code at build time instead of using reflection at runtime

**Status:** accepted
**Date:** 2026-12-13

## Context
File conventions (pages in `app/pages/`, API routes in `server/api/`) need to become registered routes. Go can't load Go files dynamically at runtime, so the options are generating code or registering things by hand with reflection.

## Decision
A code generator reads the project's folders and writes readable Go code and TypeScript types into a generated folder. `dev` reruns it automatically.

## Why
- Principle 2: no magic you can't read.
- Nuxt already works this way: its `.nuxt/` folder contains generated routes and types.
- The compiler checks generated code, but it can't check reflection.

## Consequences
- The generator must be fast and invisible during development.
- The generated code becomes part of the developer experience, so it must be well formatted and commented.
- Editors and tooling see ordinary Go code.

## Alternatives considered
- **Reflection-based registration:** more magic, slower, and errors show up at runtime instead of compile time.
- **Fully manual registration:** idiomatic, but loses the conventions that make the framework worth using.
