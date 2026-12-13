# RFC 0001: Open questions

**Status:** open

A running list of questions that need answers before or during phase 1. Each can become its own RFC.

## Audience and positioning
- Who is the primary audience: Nuxt developers moving to Go, or Go developers who want conventions?
- Is the first real-world use an internal project? If so, which one?

## Contracts
- Should a page be able to have several loaders that run in parallel?
- Where do shared props (the logged-in user, flash messages) come from?
- Are hooks typed functions or named events?
- How is module order decided?

## Rendering
- Is one adapter per project enough, or do we need different adapters for different routes?
- How do streaming responses and partial page updates work?
- Can static generation work with every adapter?

## Developer experience
- How fast must code generation be for `dev` to feel instant?
- How are the Go dev server and Vite run together?
- Which test helpers ship with the framework?

## Testing
- Which load-testing tool should we use (for example k6 or vegeta)?
- Where do the dedicated performance machines run, and who maintains them?
- Are the first-draft performance budgets the right ones?
- How do we keep the Nuxt comparison fair (same features, same hardware, same caching)?
- Do generated golden files belong in the main repository or in a separate test-data folder?

## Project
- Name (see decision 0005)
- License
- Where the code repository lives, and who reviews RFCs
