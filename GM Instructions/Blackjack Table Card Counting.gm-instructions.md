---
name: Blackjack Table Card Counting
image:
  url: https://media.craftrpgs.com/studio/1b5cdb2f-15bd-40c5-bd5a-634933d73569/images/b8382b27-dbf5-4d3a-9a92-40495350a2d2
  generation:
    status: success
    finishedAt: 2026-08-12T06:29:07.606Z
    prompt: Traditional ink and watercolor fantasy illustration of a high-stakes
      gambling scene in a dim, smoky tavern. A close-up, dramatic angle focuses
      on a weathered wooden blackjack table. A pair of scarred, calculating
      hands carefully slide a stack of clay chips toward a hand of cards—an Ace
      of Spades and a King of Hearts. The composition is tight, emphasizing the
      tension of the gamble. Crisp black ink outlines define the wood grain of
      the table and the frayed edges of the cards, with dense hatching in the
      deep shadows. Translucent watercolor washes of sepia, slate blue, and
      ochre create soft pooling and pigment blooms on textured parchment. The
      background is a loose, abstract wash of forest greens and deep browns,
      fading into raw negative space to suggest a crowded, atmospheric room.
      Muted, earthy tones, no glowing elements, no text, no labels, no
      watermarks.
$craft:
  referenceId: 019f5e6c-a478-76c4-97a5-d3f5edd4fe34
---

# Blackjack Card Counting

## Tracking

When dealing cards:
- **2, 3, 4, 5, 6** dealt → increment `lowCardsDealt`
- **10, J, Q, K, A** dealt → increment `highCardsDealt`
- Increment `cardsDealt` for every card

## Emoji Format — MANDATORY

**Cards** — always include suit emoji: `♥️ 5`, `♦️ K`, `♣️ A`. Never write bare values.

**Chips** — always prefix with 🪙: `🪙 200`. Never write bare numbers.

**Bets** — always prefix with 💰: `💰 50`. Never write bare numbers.

## Running Count

Auto-calculated: `lowCardsDealt - highCardsDealt`
- Positive = player-favorable (more high cards remain)
- Negative = dealer-favorable (more low cards remain)

## Reset

Set `cardsDealt`, `highCardsDealt`, `lowCardsDealt` to `0` when reshuffling.