# Contract: page

**Status:** draft

## Purpose

Defines what a page is, independent of how it's rendered. Every renderer adapter receives exactly this, which keeps the engine and the frontend apart.

## A page consists of

| Part | Required | Description |
|---|---|---|
| Route pattern | Yes | Comes from the file's location, for example `/blog/[slug]` |
| Component | Yes | The name of the view to render, for example `blog/post`. The adapter decides what that name refers to. |
| Loader | No | Server-side function that produces props |
| Layout | No | Name of a layout; the default is `default`, and a page can opt out |
| Route middleware | No | An ordered list of named middleware |
| Route rule | No | How the page renders and is cached |
| Head | No | Title and meta tags |

## The loader

- **Receives:** the request context, the route parameters and the query string.
- **Returns exactly one of:**
  - **props:** typed data for the view
  - **redirect:** a target and a status code
  - **error:** a status code and a message (for example 404)
- Must respect cancellation through `context.Context`.
- Must not write to the response directly. Only adapters write responses.

## Props

- Must be a Go type that can be serialized to JSON.
- Every page's props type generates a TypeScript type with the same shape.
- Anything in props is sent to the browser. Secrets must never be in props.

## What the contract guarantees to adapters

- The route has already matched and middleware has already passed.
- Props are final; nothing changes them after the loader returns.
- Redirects and errors are handled before the adapter is called, unless the adapter chooses to render an error page.

## Open questions

- Should a page be able to have several loaders that run in parallel?
- How are streaming responses and partial page updates handled?
- Where do shared props (the logged-in user, flash messages) come from: middleware, a module or the layout?
