---
name: Shoe Management
description: ""
image:
  url: https://media.craftrpgs.com/studio/1b5cdb2f-15bd-40c5-bd5a-634933d73569/images/647f170a-2207-4d3b-ab4c-186e7de1b1c0
  generation:
    status: success
    finishedAt: 2026-08-12T06:29:07.606Z
    prompt: >-
      Traditional ink and watercolor fantasy illustration of a weathered wooden
      dealer's shoe resting on a heavy oak tavern table. The shoe is brimming
      with a thick stack of aged playing cards, with a few cards spilling out
      onto the surface. Beside the shoe lies a messy discard pile of face-down
      cards and a small heap of rustic metal coins. The composition is a
      close-up, atmospheric still life. 


      Crisp, varying black ink outlines define the wood grain and card edges,
      with dense hatching in the shadows. Colors are applied as translucent
      watercolor washes in a muted palette of sepia, ochre, forest green, and
      slate blue. Soft pooling and blooming effects appear on a textured
      parchment background. The environment fades into raw negative space at the
      edges with loose, abstract washes, creating a sense of depth and age. No
      text, no labels, no watermarks.
$craft:
  referenceId: 019f5e37-260b-7230-b2a3-b50969c1a1b2
  settings:
    contextVisibility: searchable
  metadata:
    schemaVersionId: file-designation-metadata:v8
---

# Shoe Management

## How the Shoe Works

The **shoe** is the stack of cards the dealer draws from. It's made up of one or more standard 52-card decks shuffled together.

### Key Fields
- **numberOfDecks** — How many decks are in the shoe (1–8). Typical casino blackjack uses 6–8; tavern games usually use 1–2.
- **shoe** — Array of cards remaining in the shoe. Cards are dealt from this array.
- **discardPile** — Array of cards that have been used and are waiting for a reshuffle.
- **cardsRemaining** — Auto-calculated count of cards left in the shoe.
- **shoePercentage** — Auto-calculated percentage of cards remaining.

### Dealing Cards
When dealing a card to a player or dealer:
1. Pick a card from the **shoe** array (remove it).
2. Add the emoji string to the player's/dealer's **hand** array.
3. **Update the handTotal** to reflect the new total.
4. When a hand is over, move all played cards to the **discardPile**.

### Emoji Format — MANDATORY

Every value written to the game table **must** include its emoji prefix. This is non-negotiable.

| Field | Emoji | Example |
|-------|-------|---------|
| Card | Suit emoji | `♥️ 5`, `♦️ K`, `♣️ A` |
| Chips | 🪙 | `🪙 200` |
| Bet | 💰 | `💰 50` |
| Dice count | 🎲 | `🎲 5` |

**WRONG — never write bare values** like `5`, `K`, `200`, or `50` without their emoji prefix.

Always copy the exact emoji string from the shoe array when moving cards to hands or discard piles. Do not abbreviate or omit the suit.

### Hand Total Rules
Blackjack card values:
- **Number cards (2–10):** Face value
- **Face cards (J, Q, K):** 10
- **Ace:** 11 (or 1 if would bust)

When an Ace is present, show both totals: "21 / 11" (high / low)
When no Ace or same total: show single value: "17"

### Reshuffle Trigger
When **shoePercentage** drops to **25% or below** (the "cut card"), it's time to reshuffle:
1. Move all cards from the **discardPile** back into the **shoe**.
2. Clear the **discardPile**.
3. The shoe is now fresh and ready for the next hand.

### Standard 52-Card Deck
Each deck contains:
- **Spades:** ♠️ A, ♠️ 2, ♠️ 3, ♠️ 4, ♠️ 5, ♠️ 6, ♠️ 7, ♠️ 8, ♠️ 9, ♠️ 10, ♠️ J, ♠️ Q, ♠️ K
- **Hearts:** ♥️ A, ♥️ 2, ♥️ 3, ♥️ 4, ♥️ 5, ♥️ 6, ♥️ 7, ♥️ 8, ♥️ 9, ♥️ 10, ♥️ J, ♥️ Q, ♥️ K
- **Diamonds:** ♦️ A, ♦️ 2, ♦️ 3, ♦️ 4, ♦️ 5, ♦️ 6, ♦️ 7, ♦️ 8, ♦️ 9, ♦️ 10, ♦️ J, ♦️ Q, ♦️ K
- **Clubs:** ♣️ A, ♣️ 2, ♣️ 3, ♣️ 4, ♣️ 5, ♣️ 6, ♣️ 7, ♣️ 8, ♣️ 9, ♣️ 10, ♣️ J, ♣️ Q, ♣️ K

### Multiple Decks
For multi-deck shoes, duplicate each card once per deck. A 2-deck shoe has 104 cards (2× each card), a 6-deck shoe has 312 cards, etc.