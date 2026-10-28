---
name: When a character uses a mana feat, stamina feat, or energy feat that
  requires a saving throw.
description: ""
$craft:
  referenceId: 019f5ccc-eb54-7a18-b41f-c6ad207941b2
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

Read the Save DC from the caster's character file — never invent one.

1. Mana Feats: `manaFeatSaveDC`. Stamina Feats: `staminaFeatSaveDC`. Energy Feats: `energyFeatSaveDC`.
2. Targets roll their save against that DC to resist the feat.
