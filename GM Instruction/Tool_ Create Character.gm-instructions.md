---
name: "Tool: Create Character"
description: "Trigger: A Character file is created"
$craft:
  referenceId: 019f6e63-f4c6-773d-b9c0-d58e9c5f5408
  metadata:
    gmInstruction:
      toolEvents:
        - create
      triggerKind: tool
      fileTypeSlugs:
        - character
    schemaVersionId: file-designation-metadata:v8
---

Use a Rank Benchmarks row.
1. `rawMight`/`rawFinesse`/`rawWit` = row stats. Link `species`, `archetype`. Set `rank`.
2. `rawHealthMax` = Health. Pool into `rawManaMax`/`rawEnergyMax`/`rawStaminaMax`.
3. `currentHealth`, `Mana`, `Energy`, `Stamina` = maxes.
4. Feats into `manaFeat`/`energyFeat`/`staminaFeat`/`generalFeat`, plus 2 Human Feats, 2 `starterFeats`.
5. `concept`, text, `currencyType`. Gear in slots, spares in `pack`.
exception: raw fields get no species or archetype bonus.
