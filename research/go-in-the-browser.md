# Research: Go in the browser

## Summary
Go can run in the browser through WebAssembly (Wasm). What holds it back is file size, startup time and how it reaches the page, not whether it's technically possible.

## The problems

| Problem | Detail |
|---|---|
| File size | Every Wasm file carries Go's runtime, garbage collector and scheduler. Hello world is about 2 MB; real apps reach 5–10 MB. Vue is about 35 KB. |
| Startup time | The file has to download and compile before the page is interactive, which hurts Core Web Vitals and SEO. |
| No direct DOM access | Every DOM change goes through a JavaScript bridge, which is slow for the many small updates reactive UIs make. |
| No browser-native garbage collection | Browsers now offer one (WasmGC), but Go doesn't use it, so Go ships its own. Kotlin and Dart use WasmGC and produce much smaller files. |
| TinyGo | An alternative compiler that brings files down to roughly 100–300 KB, but supports less of the standard library and reflection, so many packages break. |

## Earlier attempts
- **Vugu:** a Vue-like framework with single-file components compiled to Wasm. Largely inactive.
- **Vecty:** React-like. Stalled.
- **go-app:** progressive web apps in Wasm. Alive, but still ships large files.

Lesson: writing the code was never the hard part. File size, developer experience and the ecosystem were.

## Options compared

| | Vue + Inertia | Go compiled to Wasm | LiveView-style |
|---|---|---|---|
| Write the UI in Go | No | Yes | Yes |
| Bundle size | Small | Large | Tiny |
| Fast interactions | Yes | Yes, after loading | Depends on latency |
| SEO | Yes (with Node rendering) | Weak | Yes |
| Maturity | High | Low | Medium |
| Genuinely new | Low | Medium | High |

## The LiveView model
Component state lives on the server. Events travel over a WebSocket and the server sends back only HTML diffs, so the browser needs only a small client (about 10–30 KB). Go suits this well because goroutines make per-user state cheap.

Downsides: every interaction needs a round trip to the server, nothing works offline, and the server holds state for every connected user.

## When to look at Wasm again
If Go starts targeting WasmGC, file sizes could drop enough to make it worth reconsidering.
