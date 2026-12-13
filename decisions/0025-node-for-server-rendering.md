# 0025: Node for server-side rendering: an embedded bundle, with Node on the host

**Status:** accepted
**Date:** 2026-12-13
**Related:** decision 0002; principle 6; the [first fresh-eyes review](../reviews/0001-fresh-eyes-review.md) (findings 2.2 and 3.6)

## Context
The README promised "a single binary", but server-side rendering with the default Vue adapter needs a Node process running next to the Go binary (decision 0002). Nothing said how Node is shipped, started or versioned.

How Nuxt does it: `nuxt build` makes an `.output/` folder with the dependencies bundled, run with `node .output/server/index.mjs`. Node must be installed on the host.

## Decision
- **The binary embeds the Vue adapter's server bundle** (the JavaScript that renders Vue on the server).
- **The Vue adapter starts `node` itself**, from inside the binary, as a child process. It passes Node the embedded bundle, restarts it if it crashes, and stops it on shutdown. The adapter owns the process, as the renderer contract allows.
- **The host must have Node installed.** The supported Node versions are the long-term-support versions, checked at startup with a clear error.
- **Server-side rendering can be turned off** for the Vue adapter. Then pages are rendered in the browser only, and the app is a **true single binary** with nothing to install.
- **The Go templates adapter never needs Node.**
- The docs say this plainly: **"one binary, plus Node if you use Vue server rendering."**

## Why
- It's what Nuxt developers already do (Node on the host), with less to copy: one file instead of an `.output/` folder.
- Inertia's server rendering is built for Node, so a JavaScript engine inside Go would be slower and riskier.
- Teams that want a true single binary can choose the Go templates adapter or turn server rendering off.

## Consequences
- Principle 6's exception ("except where an adapter needs a Node process") stays, and the README is corrected.
- The binary-size budget doesn't count Node, as testing.md already says.
- The Vue adapter's conformance suite covers starting, stopping and restarting the Node process, and the Node version check.
- Containers for apps using Vue server rendering need a Node base image.

## Alternatives considered
- **A JavaScript engine inside Go** (goja in pure Go, or V8 through cgo): a true single binary, but slower, riskier, and not what Inertia's server rendering expects.
- **Shipping Node alongside** (a Node single-executable application or a container image): nothing to install, but two files or an image instead of one.
