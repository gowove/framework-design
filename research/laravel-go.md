# Research: Laravel Go

Laravel Go (also called "Laravel for Go") was announced by Taylor Otwell on 2 December 2026, a day after Laravel Rust. Both were built side by side in one repository. It is in beta.

> Note: the official blog post (laravel.com/blog/introducing-laravel-for-go) couldn't be read directly while researching. This summary is based on Taylor Otwell's posts on X and on third-party write-ups. Check it against the original.

## What it is
A full-stack Go web framework with routing, auth, models, queues, durable workflows and real-time events built in.

## Principles worth copying
- **"Spiritually similar", not a port.** Taylor has said he doesn't believe in porting Laravel to other languages, and that some Laravel features won't make it into the Go version at all.
- **Strong conventions, partly for AI agents.**
- **Fully idiomatic Go.** It doesn't try to make Go into something it isn't, and he admits it feels less "magical" than the Rust version.
- **Built on `net/http` and goroutines**, with no third-party web framework underneath. Existing Go handlers and middleware plug straight in.
- **Explicit wiring.** State and transactions are passed through `context.Context`, and shared dependencies are wired once at startup rather than hidden in a container.

## How it handles the frontend
**Full Inertia support.** Go handles the route and the data and sends a component name plus props. Vue or React renders in the browser. Server-side rendering uses a Node process. Go never runs in the browser.

We didn't find whether it also has an equivalent of Livewire (Laravel's server-driven UI tool).

## What we take from it
- Our decision 0001 (Go owns the server) and 0002 (Vue through Inertia by default) follow the same reasoning.
- Principle 7 (idiomatic Go) and principle 10 (predictable for agents) come directly from it.

## Not to be confused with
**Goravel**, an older community framework that mirrors Laravel's structure closely and relies on more reflection and "magic". Its weak spot, which Laravel Go avoids, is fighting Go's idioms.

## Sources
- https://x.com/taylorotwell/status/2128190652580352275
- https://x.com/taylorotwell/status/2128192852501156197
- https://x.com/taylorotwell/status/2109743729632268770
- https://laravelmagazine.com/laravel-go-beta-full-stack-framework
- https://msaied.com/articles/introducing-laravel-go-a-full-stack-go-framework-with-laravel-conventions
- https://devlms.com/blog/laravel-go/
