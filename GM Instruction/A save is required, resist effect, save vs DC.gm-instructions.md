---
name: A save is required, resist effect, save vs DC
description: "Trigger: A save is required, resist effect, save vs DC"
$craft:
  referenceId: 019ee34c-4bb5-7320-850f-64d96b0f8488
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

Call for the save and wait for the roll before narrating.

1. The target rolls 2d6 + its save vs the stated DC. Characters use `mightSave`, `finesseSave` or `witSave`. Creatures use the stat. If no DC is stated, use 6 + the caster's `wit`, `might`, or `finesse`, whichever the feat calls for.
2. Success: the effect is resisted or halved as written. Failure: apply it fully.

exception: if two stats could plausibly apply, let the player choose.
