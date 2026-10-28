---
name: Hazard, falling, drowning, fire, or environmental damage
description: "Trigger: Hazard, falling, drowning, fire, hunger, environmental damage"
$craft:
  referenceId: 019ee34c-5613-7520-bf86-3408cbba81cb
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

When the environment threatens harm, set fair stakes and wait for rolls.

1. Set a damage amount or call for a save (DC 8 is typical). Falling ≈ 1 damage per 10 ft.
2. Apply conditions where they fit (Burning, Prone).
3. Wait for any required roll before narrating the result.

exception: clever preparation reduces or avoids the harm — reward it.
