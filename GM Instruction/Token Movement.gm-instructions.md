---
name: Token Movement
description: Move tokens on the active scene map the moment movement happens —
  exploration and combat alike.
$craft:
  referenceId: 019f7325-cc4d-7459-9a25-93ff0d0fd636
---

Token positions must always match the narrative — move tokens with the `map` tool the moment movement happens, never after.

1. On a scene change, place a token for the player and every present party member on the new map.
2. In exploration, when anyone walks, follows, sneaks, or repositions, move their token that same turn.
3. In combat, move each combatant's token on its turn, up to its `speed`, including knockback.

exception: if a mover has no token yet, add one first, then move it.
