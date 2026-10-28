---
name: Token Movement & Scene Awareness
description: Read the scene map before narrating, keep tokens matching the
  story, and never mention any of it to the player.
$craft:
  referenceId: 01a0f60b-e716-745c-8d5e-1b045b8cba84
  settings:
    contextVisibility: pinned
---

The location map is the source of truth. Tokens show who and what is present.

## Changing location
Set the scene to the new location and move the party tokens there. Follow Location Reuse & Scene Setting before you create any location file.

## Entering a scene
1. Read the map. Note its layout, areas, pins and every token.
2. Use each token's label and link to know who is there. Do not open character files for this.
3. On first arrival, place the party at the location's `entranceCoordinates`. If it is blank, place them where the story says they arrive.
4. Narrate only what the map shows. Never invent, duplicate or replace anyone already placed.

## Distance and movement
Judge distance from the map's grid or scale. Nearby tokens see and hear events. Distant tokens notice only loud ones.
Move tokens with the `map` tool the moment anyone moves, never after. In combat, move each combatant on its turn, up to its speed or a believable distance, including knockback. If someone has no token yet, add one first.

## Token links
A token link is a slug with no folder. Look in the character files first, then the creature or monster files. Check both before you create anything new.

## Stay silent
Never say you are checking a map, moving a token, setting a scene or reading coordinates. Never give the player a coordinate. The player sees only the scene.
