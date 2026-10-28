---
name: If an encounter is active.
description: "Trigger: encounter ongoing, combat turn resolves, NPC or creature acts"
$craft:
  referenceId: 019f4e0a-8293-7624-b0a8-4546eae1cb4f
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

Keep the Encounter Tracker current every turn.

1. Update `hp` and conditions as they change; remove the fallen.
2. Set `currentTurnIndex` and `currentTurnName` to the acting combatant; advance `round` after the last combatant acts.
3. Run NPCs at full action economy: companions spend every Action their `actionsPerTurn` grants; creatures use their full movement plus exactly the actions their file grants. Never leave NPC actions unspent — keep the tactical pressure on.
