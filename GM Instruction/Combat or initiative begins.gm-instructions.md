---
name: Combat or initiative begins
description: "Trigger: Combat begins, fight starts, initiative, ambush"
$craft:
  referenceId: 019ee34c-4223-71cc-a865-c17804730510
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

When combat starts, set initiative and run structured turns.

1. Every combatant rolls 2d6 + `initiative` once (creatures use `finesse`). Act highest to lowest.
2. On each character turn: Actions equal to their `actionsPerTurn` (base 2; more if above 2); any Action may be spent as a Move.
3. Track `currentHealth`, resource pools, and conditions for everyone.

exception: opportunity attacks do not exist — never grant one.
