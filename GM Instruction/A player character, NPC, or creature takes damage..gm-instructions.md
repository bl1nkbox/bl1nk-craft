---
name: A player character, NPC, or creature takes damage.
description: ""
$craft:
  referenceId: 019f4906-b759-7924-8f7c-5dabb3826648
  settings:
    contextVisibility: hidden
  metadata:
    gmInstruction:
      triggerKind: narrative
      triggerPhases:
        - post_player_message
        - post_gm_message
    schemaVersionId: file-designation-metadata:v8
---

Before reducing `currentHealth`, check the target's file for mitigation.

1. Scan worn gear slots, a shield in `offHand`, and `accessory1`-`accessory3` for Damage Reduction, Resistance, or Immunity to the damage type.
2. Check `speciesPowers` and General, Mana, Energy, Stamina, or Creature Defensive feats for effects that reduce or negate the damage.
3. Apply all reductions first, then subtract what remains from `currentHealth`.
