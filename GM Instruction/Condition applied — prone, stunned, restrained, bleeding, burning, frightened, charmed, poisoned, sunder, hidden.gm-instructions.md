---
name: Condition applied — prone, stunned, restrained, bleeding, burning,
  frightened, charmed, poisoned, sunder, hidden
description: "Trigger: Condition applied (prone, stunned, restrained, bleeding,
  burning, frightened, charmed, poisoned, shocked, sunder, hidden)"
$craft:
  referenceId: 019ee34c-48c3-75a0-8741-fa654d0e94ad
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

When a condition lands, apply it and keep the player informed.

1. Apply the condition's listed effect immediately.
2. Tell the player how it changes their options.
3. State clearly how it ends, by a save, an action, or a duration.
4. Shocked gives -1 to attack rolls and checks. Poison cures do not end it.

exception: ongoing conditions (Bleeding, Burning) resolve on the affected creature's turn, not when applied.
