# 0005: Naming

**Status:** accepted, amended by [0040](0040-repositories.md)
**Date:** 2026-12-13
**Answers:** issue [#18](https://github.com/gowove/framework-design/issues/18), through [RFC 0005](../rfcs/0005-name.md)
**Related:** decisions 0004 and 0009

## Context
The framework is inspired by Nuxt, which was itself inspired by Next.js (the name is widely read as a play on "Next"). Using "nuxt" in our name would be a mistake:
- **It isn't a port.** A Nuxt-sounding name promises compatibility we won't provide.
- **Trademark.** Nuxt is a brand (NuxtLabs was acquired by Vercel in 2025).
- **Audience.** Many Go developers don't know or care about Nuxt.

There are four parts to name: the **framework**, the **engine**, the **contract** and the **adapters** (used as a prefix, for example `x-vue`, `x-live`).

## Decision
- **The framework is called Wove.** It is a plain English word, the past tense of *weave*: server and client woven together.
- **Only the framework gets a name.** The engine, the contract and the adapters are named by role, as Go packages: `.../engine`, `.../contract`, `.../adapter/vue`. The engine can get a name of its own if it is ever used without Wove, the way Nitro left Nuxt ("Loom" is noted as an idea).
- **The GitHub organization is `gowove`,** because the bare name `wove` isn't available. The framework's repository and Go module is **`github.com/gowove/wove`**, so users write `wove.New()`. Other repositories are named by role: `gowove/docs`, `gowove/examples`, `gowove/testapps`, and this design repository, `gowove/framework-design`.
  > *Amended by decision 0040:* the full list is `wove`, `framework-design`, `reference-tests`, `reference-nuxt`, `reference-wove`, `realworld` and, from phase 2, `docs`. There's no `testapps` and no `examples`.
- **The engine stays at `github.com/gowove/wove/engine`,** also when it becomes its own Go module in phase 4 (a nested module in the same repository), so no import path changes.
- **The npm organization is `@gowove`,** for the Vue adapter's JavaScript packages from phase 2 (for example `@gowove/vue`).
- **No domain for now.** Import paths stay on GitHub (decision 0009), and the docs can be served from GitHub Pages.
- **Spelling:** `wove` in code and the CLI (`wove dev`), *Wove* in prose.

## Why
- Wove is easy to say and spell in English and Swedish, and it hints at what the framework does.
- Its image fits the design: Go and the view layer woven together through a contract.
- No Go module uses the name, and a first trademark search found no mark for developer tools or web frameworks.
- None of the original candidates worked out. Byggo didn't land, Gogard sounds like "go guard", and Vove, the runner-up, can be read as *vovve* (dog) in Swedish. See [RFC 0005](../rfcs/0005-name.md) for all the rounds.

## Consequences
- Phase 1 can start: the organization exists, and the import paths are known.
- "wove" is a common word, so searches need "wove go" or "gowove" at first.
- The unscoped npm package `wove` belongs to someone else. This doesn't matter, since every package is published under `@gowove`.
- **Trademark follow-ups:** EUIPO, PRV and the goods of US serial 99774574 are still unchecked. Live "Wove" marks in the software classes cover other markets (Pershing's wealth-management platform among them). If a real conflict turns up, a new RFC changes the name before any code is published.
- The five-person test wasn't run. It matters less for a plain English word than for a coined one.

## What a good name needs
- **Describes its role**, the way "Nitro" says "a speed boost for the server"
- Short and easy to say in both Swedish and English
- Fits Go package naming: lowercase, no hyphens, no å/ä/ö, works as an import path
- Free on GitHub and on Go's package index, with no trademark problems
- Not confusable with an existing framework or tool

## Earlier proposal (not chosen)

| Part | Name | Origin |
|---|---|---|
| Framework | **Byggo** | Swedish *bygga*, "to build". Reads as "big Go" in English. |
| Engine | **Kerno** | Esperanto for "core" |
| Contract | **Ting** | The Old Norse assembly where people met and agreed |
| Adapters | **Vy** | Swedish for "view", as Vue is in French. Used as a prefix: `vy-vue`, `vy-live`. |

**Alternative framework name: Gogard.** Go + *gard* (a yard or realm, as in Asgard and Midgard): "the realm of Go". "Go" sits at the start, so it needs no styling to be seen. It may sound slightly "fantasy".

### Styling Byggo (not chosen)
- **Logo:** *bygg* and *go* share the same "g", so both words stay whole. Tagline: **"Bygg. Go."** ("Build. Go.").
- **Don't** split it as byg**go**: "byg" isn't Swedish (in Danish it means "barley", or "build!").
- **Code:** always lowercase (`byggo`, `kerno`, `ting`, `vy-vue`). **Prose:** capitalised.
- Avoid Go's official logo and exact brand blue, and Vue's V-shaped logo.

### Known concerns about Byggo (not chosen)
- In Swedish, an "-o" ending often makes a slangy nickname for a person (*fyllo*, *pucko*), so *Byggo* can sound like a joking name for a builder.
- Pronunciation varies: "BIG-go" (English), "BÜG-go" (Swedish), sometimes "BYE-go".
- An "-go" ending alone doesn't say "Go" (compare Django and Mongo), so a description such as "a full-stack framework for Go" helps.
- Suggested test: show the name to two Swedes, one Dane and two non-Nordic developers, and ask what they think it is and how they say it.

## Earlier finalist families

| | Framework | Engine | Contract | Adapters | CLI |
|---|---|---|---|---|---|
| **A. Coined Nordic** | Byggo (*bygga*, to build) | Kerno (Esperanto, core) | Ting (Old Norse assembly) | — | `byggo dev` |
| **B. Real Nordic** | Timra (to build with timber) | Fors (rapids that powered mills) | Pakt (pact) | Sund (a strait joining two shores) | `timra dev` |
| **C. Pottery** | Clay (shaped into anything) | Kiln (where work is fired) | Slip (liquid clay that joins pieces) | Glaze (the visible finish) | `clay dev` |
| **D. Weaving** | Spindle (spins fibre into thread) | Shuttle (shoots across the loom) | Warp (the fixed threads everything weaves through) | Dye (same fabric, different colours) | `spindle dev` |
| **E. Music** | Score (everyone plays from the same sheet) | Forte (power) | Clef (how every note is read) | Timbre (same note, different instruments) | `score dev` |
| **F. Printing** | Folio (a sheet folded into pages) | Platen (the plate that presses) | Colophon (how the book was made) | Plates (different plates, different presses) | `folio dev` |

## Comparison

Ratings are 1–3, where 3 is best. "Known risk" covers only conflicts we already know about; availability was checked later, in [RFC 0005](../rfcs/0005-name.md).

| | Fits the roles | Easy to say | Memorable | Known risk | Notes |
|---|---|---|---|---|---|
| **A. Coined Nordic** | 2 | 3 | 3 | Low | Byggo is friendly and sounds like "big Go". Kerno and Ting don't share a theme with it. |
| **B. Real Nordic** | 2 | 2 | 2 | Low | Real words with a coherent story (timber, rapids, pact, strait). Harder for non-Swedes. |
| **C. Pottery** | 3 | 3 | 3 | **High** | Every name is literal and short. Clay is a popular C UI library; Kiln is a VMware Go tool. |
| **D. Weaving** | 3 | 2 | 2 | Medium | Warp is the most precise contract metaphor. Warp is also a Rust web framework. |
| **E. Music** | 3 | 3 | 2 | Medium | Elegant. Timbre is the best adapter metaphor found. Score is generic. |
| **F. Printing** | 2 | 1 | 2 | Medium | Folio fits pages perfectly, but Platen and Colophon are obscure. |

## Standout single names

These could be mixed across families if one family doesn't work as a whole.

| Role | Standouts |
|---|---|
| Framework | **Folio** (pages), **Clay** (a material you shape), **Byggo** (to build), **Timra** (to build with timber) |
| Engine | **Kiln**, **Fors**, **Mainspring** (the spring that powers a watch) |
| Contract | **Warp** (fixed threads), **Slip** (joins pieces), **Clef** (how everything is read), **Ting**, **Pakt** |
| Adapters | **Vy**, **Timbre**, **Projection** (how the world is drawn flat), **Glaze**, **Sund** |

## Other candidates

**Coined Nordic:** Fulgo (full + Go; Latin "I flash"), Corgo (core + Go), Nuvo ("new"), Tryggo (*trygg*, safe), Bryggo (*brygga*, jetty), Flyggo (*flygg*, fledged), Riggo (*rigga*, to set up), Hyggo (cosy), Stomo, Gnisto, Eldo, Drivo, Fogo, Lofto, Ferjo, Budo.

**Real Nordic:** Grund (foundation), Gard (farmstead), Syll (sill beam), Stav (stave), Knut (log-corner joint), Gnista (spark), Brasa (log fire), Smedja (forge), Bloss (flare), Eld (fire), Handslag (handshake), Avtal (agreement), Ord (your word), Sigill (seal), Brygga (jetty), Vad (ford), Bud (messenger), Kanal (channel), Hamn (harbour).

**Go first:** Goby (Go + *by*, a village; also a small fish), Gohavn (Go + *havn*, harbour), Gostav (a pun on Gustav), Gohem (Go + *hem*, home), Golund (Go + *lund*, grove), Gotun (Go + *tun*, farmyard), Gobo (a stage-light stencil), Gotland, Godis.

**More per part:** framework: Kadro, Hejmo, Bazo, Arbo, Bieno, Bygg, Varv, Koti, Tupa, Bo; engine: Forto, Fulmo, Fajro, Rapido, Pulso, Sampo, Tuli, Brus, Hast, Ignis; contract: Pakto, Akordo, Promeso, Sigelo, Vorto, Lova, Althing, Vow, Knot, Sigil; adapters: Ponto, Vido, Fenestro, Pordo, Spegulo, Silta, Ruta, Bild, Glugg.

**Other themes:**
- Clockwork: Arbor, Mainspring, Jewel, Dial
- Seafaring: Keelson, Gale, Charter, Pier
- Cartography: Meridian, Survey, Legend, Projection
- Beekeeping: Skep, Nectar, Comb, Pollen
- Mountaineering: Cairn, Ascent, Belay, Summit

## Set aside

| Name | Why |
|---|---|
| Anything with "nuxt" | Trademark risk, and it would promise compatibility |
| Keel, Tern, Burrow, Delve | Already well-known Go tools |
| Loki, Mimir, Yggdrasil, Heimdall, Bifrost | Already well-known Go projects (this Yggdrasil is the Yggdrasil network, not the test project of the same name in decision 0008) |
| Lagom, Odin, Nornir, Valhalla, Wren, Piston, Forge, Atlas, Harbor, Tempo, Tapestry, Sails | Taken by established projects |
| Lygo | Sounds too much like LEGO |
| Lag | Means slowness in tech |
| Gorm | The most popular database library for Go |
| Argo, Cargo, Hugo, Nesto, Domo | Well-known projects or companies |

## Next steps
1. ~~Move this repository into the `gowove` organization.~~ Done.
2. Do the trademark follow-ups (EUIPO, PRV, US serial 99774574).
