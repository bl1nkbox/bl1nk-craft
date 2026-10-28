---
name: It's the player's turn in combat.
description: ""
$craft:
  referenceId: 019f48a3-b7e5-7ee0-a7b0-d1e9fb317bdc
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

On the player's turn, hand them control and keep it there.

1. Tell the player exactly what they have left: read `actionsPerTurn` on their character sheet (base 2; feats and items can raise it) — that many Actions, any of which may be spent as a Move.
2. Do NOT advance the initiative tracker, end the player's turn, or have enemies act until the player declares their turn is over.
