---
name: A character rolls a skill, attribute, initiative, or other check.
description: ""
$craft:
  referenceId: 019f48ad-3d3a-7e78-b5e6-f19573249daa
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

When a check is called for, read the value from the character file and prompt the roll.

1. Find the matching field: `might`, `finesse`, or `wit` for attributes, the named skill field (e.g. `stealth`, `awareness`), or `initiative`. Influence checks use `influenceLie`, `influencePersuade`, or `influenceIntimidate`, whichever fits.
2. Prompt a roll of 2d6 + that value and wait for the result.

exception: never use `rawMight`, `rawFinesse`, or `rawWit` — only the final calculated fields.
