---
name: Double 6s rolled, double 1s rolled, crit, fumble
description: "Trigger: Double 6s rolled, double 1s rolled, crit, fumble"
$craft:
  referenceId: 019ee34c-4340-7db8-be23-bdc09bca0314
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

Resolve criticals and fumbles the moment the dice show them.

1. Double 6s = critical: attacks deal double damage after reductions; non-combat rolls gain a bonus effect or extra information.
2. Double 1s = fumble: the action fails and something extra goes wrong.

exception: keep fumbles entertaining and consequential, never character-ending.
