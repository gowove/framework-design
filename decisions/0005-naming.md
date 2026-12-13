# 0005: Naming

**Status:** proposed
**Date:** 2026-12-13

## Context
The framework is inspired by Nuxt, which was itself inspired by Next.js (the name is widely read as a play on "Next"). Using "nuxt" in our name would be a mistake:
- **It isn't a port.** A Nuxt-sounding name promises compatibility we won't provide.
- **Trademark.** Nuxt is a brand (NuxtLabs was acquired by Vercel in 2025).
- **Audience.** Many Go developers don't know or care about Nuxt.

## What a good name needs
- Short and easy to say, ideally one word
- Fits Go package naming: lowercase, no hyphens, works as an import path
- Free on GitHub and on Go's package index
- Not confusable with an existing framework
- Works as a family: the **framework**, the **engine** and the **contract** may each need a name

## Candidates (availability not yet checked)

**Framework**
| Name | Idea |
|---|---|
| Warren | A network of connected burrows (gophers live in burrows): many parts, one structure |
| Keel | The structural base of a ship: foundations and conventions |
| Loam | Fertile soil: a good place for apps to grow |
| Tern | A small, fast bird: short and easy to say |

**Engine**
| Name | Idea |
|---|---|
| Kiln | Where things are fired and hardened. Pairs with the speed theme of "Nitro" without copying it. |
| Piston | The part of an engine that does the work |

**Contract**
Plain and descriptive is probably best, for example the framework's name plus "contract" or "page".

## Decision
Not made yet. Next steps:
1. Shortlist 2–3 names.
2. Check GitHub, Go's package index and trademarks.
3. Check how each name works as an import path and in a CLI command.
