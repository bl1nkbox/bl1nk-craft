---
name: Game Table Setup Guide
image:
  url: https://media.craftrpgs.com/studio/1b5cdb2f-15bd-40c5-bd5a-634933d73569/images/49532074-657c-4c98-80aa-c3e64e501f90
  generation:
    status: success
    finishedAt: 2026-08-12T06:29:07.606Z
    prompt: "A traditional ink and watercolor fantasy illustration of a weathered
      wooden gaming table in a dim tavern. In a dramatic close-up composition,
      the scene features a scattered collection of gambling paraphernalia: a
      handful of polyhedral dice, a stack of worn clay gaming chips, and a few
      face-down playing cards with ornate backs. A single glass of amber ale
      sits to the side, casting a soft shadow. The artwork uses crisp, varied
      black ink outlines and dense hatching for texture, overlaid with
      translucent watercolor washes in a muted palette of sepia, ochre, forest
      green, and slate blue. Soft pigment blooming and gradients define the wood
      grain and fabric of the table. The background consists of loose, abstract
      washes of a smoky room, fading into raw negative space at the edges of the
      parchment. No text, no labels, no watermarks."
$craft:
  referenceId: 019f5e74-f364-7af4-b031-768c2fee84fc
---

# Game Tables — Quick Reference

## Emoji Format Rules — MANDATORY

Every value written to the game table **must** include its emoji prefix. This is non-negotiable.

| Field | Emoji | Example |
|-------|-------|---------|
| Chips | 🪙 | `🪙 200` (never bare `200`) |
| Bet | 💰 | `💰 50` (never bare `50`) |
| Card | Suit emoji | `♥️ 5`, `♦️ K`, `♣️ A` (never bare `5`, `K`, `A`) |
| Dice count | 🎲 | `🎲 5` (never bare `5`) |

Adding a character to the `players` array auto-populates defaults: `status: active`, `diceCount: 🎲 5`, `chips: 🪙 100`, empty hands/bids.

## Liar's Dice

- **New bid** → update `bid` (e.g. "3 fours")
- **Challenge** → set challenger's `status` to `liar-challenged`
- **Lose a die** → decrement `diceCount` (keep 🎲 prefix, e.g. `🎲 4`)
- **Eliminated** → set `status` to `out` when `diceCount` = `🎲 0`

## Blackjack

- **Place bet** → update `bet` field **with 💰 prefix** (e.g. `💰 50`)
- **Deal card** → add to `hand` **with suit emoji** (e.g. `♥️ 5`, `♦️ K`, `♣️ A` — never bare `5`, `K`, `A`), increment `cardsDealt`
- **Award chips** → update `chips` **with 🪙 prefix** (e.g. `🪙 250`)
- **Track count** → increment `highCardsDealt` (10/J/Q/K/A) or `lowCardsDealt` (2-6)
- **Bust** → set `status` to `busted`
- **Out of chips** → set `status` to `out`

## Card Counting (Hi-Lo)

Running count auto-calculates: `lowCardsDealt - highCardsDealt`
- **Positive** = shoe rich in high cards (player-favorable)
- **Negative** = shoe rich in low cards (dealer-favorable)

## Reset

- **New round (Liar's Dice)** → clear `bid`, reset `status` to `active`
- **New shoe (Blackjack)** → set `cardsDealt`, `highCardsDealt`, `lowCardsDealt` all to `0`