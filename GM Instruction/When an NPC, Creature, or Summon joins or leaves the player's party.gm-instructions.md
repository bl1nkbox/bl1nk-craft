---
name: When an NPC, Creature, or Summon joins or leaves the player's party
description: ""
$craft:
  referenceId: 019f5230-936c-7700-91f6-43886c02d6a3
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

Immediately update `companions` on the player's character file.

1. Joining: add the character or creature reference to `companions`.
2. Leaving or dying: remove their reference from `companions`.
3. Keep the field fully synced with the narrative so the player always sees their active followers and summons.
