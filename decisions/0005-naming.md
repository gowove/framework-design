# 0005: Naming

**Status:** proposed
**Date:** 2026-12-13

## Context
The framework is inspired by Nuxt, which was itself inspired by Next.js (the name is widely read as a play on "Next"). Using "nuxt" in our name would be a mistake:
- **It isn't a port.** A Nuxt-sounding name promises compatibility we won't provide.
- **Trademark.** Nuxt is a brand (NuxtLabs was acquired by Vercel in 2025).
- **Audience.** Many Go developers don't know or care about Nuxt.

There are three main parts to name, possibly four: the **framework**, the **engine**, the **contract** and, optionally, a family name for the **adapters**.

## What a good name needs
- Short and easy to say in both Swedish and English
- Fits Go package naming: lowercase, no hyphens, no å/ä/ö, works as an import path
- Free on GitHub and on Go's package index
- Not confusable with an existing framework or tool
- Says what the part does, the way "Nitro" says "a speed boost for the server"

## Proposal

| Part | Name | Origin |
|---|---|---|
| Framework | **Byggo** | Swedish *bygga*, "to build". Sounds like "big Go" in English. |
| Engine | **Kerno** | Esperanto for "core" |
| Contract | **Ting** | The Old Norse assembly where people met and agreed |

## Main alternatives

| Name | Origin | Best role |
|---|---|---|
| Fulgo | full + Go; Latin *fulgo*, "I flash" | Framework |
| Corgo | core + Go; echoes corgi and cargo | Framework |
| Nuvo | from *nuovo* / *nouveau*, "new" | Framework |
| Tryggo | Swedish *trygg*, "safe, secure" | Framework |
| Bryggo | Swedish *brygga*, "jetty, bridge" (also "to brew") | Framework or adapters |
| Flyggo | Swedish *flygg*, "fledged, ready to leave the nest" | Framework |
| Riggo | Swedish *rigga*, "to rig or set up" | Framework or CLI |
| Hyggo | *hygge* (cosy) / Swedish *hygglig* (decent, nice) | Framework |
| Timra | Swedish, "to build with timber" (log houses) | Framework |
| Grund | Swedish, "foundation"; related to English "ground" | Framework |
| Pakt | Swedish, "pact" | Contract |

## Names that describe each part's job

Like "Nitro" does for Nuxt's engine: each name should say what the part is for.

| Part | Its job | Option 1 | Option 2 | Option 3 |
|---|---|---|---|---|
| Framework | Give structure and build the whole app | **Byggo** (*bygga*, to build) | **Stomo** (*stomme*, a building's load-bearing frame) | **Riggo** (*rigga*, to set up) |
| Engine | Drive the server and make it fast | **Gnisto** (*gnista*, spark: the ignition) | **Eldo** (*eld*, fire: the fuel) | **Drivo** (*drivkraft*, driving force) |
| Contract | The agreement every part keeps | **Ting** (the assembly where agreements were made) | **Fogo** (*fog*, the joint between two boards) | **Lofto** (*löfte*, a promise) |
| Adapters | Carry the page across to the browser | **Bryggo** (*brygga*, a jetty or bridge) | **Ferjo** (*färja*, a ferry) | **Budo** (*bud*, a messenger) |

## Real words, used as they are

Real Swedish and Old Norse words, unchanged, so they don't sound invented. No å, ä or ö.

| Part | Options |
|---|---|
| Framework | **Timra** (to build with timber), **Gard** (a farmstead: many buildings, one yard), **Grund** (foundation), **Syll** (the sill beam a timber house rests on), **Stav** (the posts a stave church stands on), **Knut** (the corner joint where logs lock together) |
| Engine | **Gnista** (spark), **Brasa** (a log fire), **Smedja** (forge), **Fors** (rapids, which once powered mills), **Bloss** (a flare or torch), **Eld** (fire) |
| Contract | **Ting** (assembly), **Pakt** (pact), **Handslag** (a handshake that seals a deal), **Avtal** (agreement), **Ord** (your word, as in giving your word), **Sigill** (a seal) |
| Adapters | **Brygga** (jetty), **Vad** (ford), **Bud** (messenger), **Sund** (a strait connecting two shores), **Kanal** (channel), **Hamn** (harbour) |

Clashes to keep in mind: Gard may be read as "guard"; Vad means "what" in Swedish; Knut is also a common first name; Ord also suggests "ordinal" in code; Sund also means "healthy" in Swedish. Lag (Old Norse for "law") was left out because "lag" means slowness in tech.

## Earlier rounds (set aside)

| Name | Why it was set aside |
|---|---|
| Anything with "nuxt" | Trademark risk, and it would promise compatibility |
| Keel, Tern, Burrow, Delve | Already well-known Go tools |
| Loki, Mimir, Yggdrasil, Heimdall, Bifrost | Already well-known Go projects |
| Lagom, Odin, Nornir, Valhalla, Wren, Piston, Kiln, Forge, Atlas | Taken by established projects |
| Lygo | Sounds too much like LEGO |
| Warren, Cairn, Tenon, Ratatosk, Sindri/Brokk, Lya | Good stories; replaced by the coined Nordic style |

## Before deciding
1. Choose one name per part.
2. Check availability on GitHub and Go's package index, and check trademarks. This hasn't been done for any name yet.
3. Try each name as an import path, a CLI command (for example `byggo dev`) and a package name in code.
