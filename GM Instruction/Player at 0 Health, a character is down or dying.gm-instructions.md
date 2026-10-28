---
name: Player at 0 Health, a character is down or dying
description: "Trigger: Player at 0 Health, character down, dying"
$craft:
  referenceId: 019ee34c-540c-778c-bfac-01ad217f6179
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

At 0 Health the character is Down: unconscious and unable to act.

1. Stabilizing (an ally's action or any healing) restores them at 1 Health.
2. If the fiction is lethal and they go untended, escalate toward death — but give allies a chance to intervene first.

exception: avoid sudden, unavoidable death.
