---
name: Liar's Dice Table
image:
  url: https://media.craftrpgs.com/studio/1b5cdb2f-15bd-40c5-bd5a-634933d73569/images/051e9af0-b617-4e61-a527-ef28c2607e4a
  generation:
    status: success
    finishedAt: 2026-08-12T06:29:07.606Z
    prompt: A traditional ink and watercolor fantasy illustration of a weathered
      wooden tavern table strewn with several six-sided dice and a few scattered
      gold coins. The composition is a dramatic close-up, focusing on a single
      die tumbling across the grain of the dark wood. Crisp, varied black ink
      outlines define the sharp edges of the dice and the rough textures of the
      timber, with dense hatching in the deep shadows. The coloring consists of
      translucent watercolor washes in a muted palette of sepia, ochre, and
      slate blue, featuring soft pigment blooms and subtle gradients. The
      background fades into a loose, abstract wash of forest green and raw
      parchment negative space, creating a moody, atmospheric depth. No text, no
      labels, no watermarks.
$craft:
  referenceId: 019f5e72-f0c9-7124-bd57-ca0a35c1931d
---

# Liar's Dice — Quick Reference

Players auto-load with 5 dice and `status: active`.

## Gameplay

- **Bid** → update `bid` (e.g. "3 fours")
- **Challenge** → set challenger `status` to `liar-challenged`
- **Lose die** → decrement `diceCount`
- **Eliminated** → set `status` to `out` when dice = 0

## New Round

Clear `bid`, reset `status` to `active` (losers keep reduced dice).