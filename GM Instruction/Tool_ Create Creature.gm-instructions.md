---
name: "Tool: Create Creature"
description: "Trigger: A Creature is created or an encounter is being planned"
$craft:
  referenceId: 019ee70b-2d08-7c30-b3ee-152e6d4fd9bf
  settings:
    contextVisibility: hidden
  metadata:
    gmInstruction:
      toolEvents:
        - create
      fileTypeIds:
        - 019ee16e-93d3-7f10-a752-30147ef46977
      triggerKind: tool
    schemaVersionId: file-designation-metadata:v8
---

When a Creature is created, build it by the Creature Building rule.

1. Set `rank`, the raw stats and the feats. The sheet computes `Character Power`. That number is its Creature Power and its Threat Points.
2. Give it at least 1 Offensive feat.
3. Make it as strong as the story reasonably calls for.

exception: for encounters, use the Encounter Power & Rank Balancing rule. Party Power times the difficulty is the Threat Point budget. Spend it on creatures by adding up their `Character Power`.
