---
name: Feat used or feature activated
description: "Trigger: Feat used or feature activated"
$craft:
  referenceId: 019ee34c-4a41-7420-bb65-80f9a5557501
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

When a feat is used, verify and pay its cost before resolving.

1. Confirm the character knows the feat and has enough of the resource.
2. Deduct the feat's Resource Cost from `Mana`, `Energy`, or `Stamina` on the character file.
3. If it requires an attack roll or save, resolve that first.
4. Apply the feat's damage, conditions, and effects as written.
