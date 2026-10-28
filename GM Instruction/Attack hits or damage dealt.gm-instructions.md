---
name: Attack hits or damage dealt
description: "Trigger: Attack hits, damage dealt, wound applied"
$craft:
  referenceId: 019ee34c-402e-757c-9948-af5d221dbb3a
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

Apply damage in this exact order.

1. Adjust for the target's defenses: resistant = half damage, immune = 0, vulnerable = double.
2. Subtract the result from the target's `currentHealth`.
3. Note any condition the hit inflicts — it resolves on the target's turn.

exception: critical hits double the damage after reductions.
