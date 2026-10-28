---
name: A character uses a Mana, Energy, or Stamina Feat.
description: ""
$craft:
  referenceId: 019f48ac-8f95-7108-a0d7-059391381738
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

Before resolving the feat:

1. Read the feat's `featRange` and `range`; enforce the listed range.
2. If it deals damage, add the character field for its pool + `featRange` (e.g. `energyFeatDamageIncreaseMelee`); Melee & Ranged = the higher field.
3. Saves: DC = `manaFeatSaveDC`, `staminaFeatSaveDC`, or `energyFeatSaveDC`.

exception: an area feat with no range is Melee — area edge within 5 ft of the caster; the caster's own feat never affects them unless they choose.
