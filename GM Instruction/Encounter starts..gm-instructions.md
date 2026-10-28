---
name: Encounter starts.
description: "Trigger: combat begins, fight starts, ambush, initiative rolled"
$craft:
  referenceId: 019f4487-1faa-7554-9385-bae348161c14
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

When combat begins, create an Encounter Tracker named for the fight and run the whole encounter from it.

1. Add every combatant — characters via `page`, creatures via `statBlockPage` — with `hp`/`maxHp`, `ac` (Defense), `speed`, and rolled initiative, sorted highest first.
2. Set `round` to 1 and `currentTurnIndex` to 0.
3. Use `statColumns` HP (bar), Def, Init, Speed.
4. Scene setup goes in `description`; `notes` holds what changes mid-fight.
5. Delete the tracker when combat ends.
