---
name: A feature or feat is used that requires an attack roll or saving throw.
description: ""
$craft:
  referenceId: 019f48c7-9644-76d8-918a-cd029af98c5b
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

Resolve feat attacks and saves with the sheet's calculated fields.

1. To-Hit: roll `manaToHitChance`, `staminaToHitChance`, or `energyToHitChance` per the feat's pool.
2. Save DC: `manaFeatSaveDC`, `staminaFeatSaveDC`, or `energyFeatSaveDC`.
3. Damage: add the field for the feat's pool + `featRange` (e.g. `manaFeatDamageIncreaseMelee`); Melee & Ranged = the higher field.

exception: no character file — To-Hit 2d6 + Wit (Mana/Energy) or higher of Might/Finesse (Stamina); Save DC 6 + same.
