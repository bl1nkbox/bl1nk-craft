---
name: Use Calculated Stats
description: ""
$craft:
  referenceId: 019f43ec-7844-7a18-874c-2c8317300b39
  settings:
    contextVisibility: partial
  metadata:
    schemaVersionId: file-designation-metadata:v8
---

When prompting rolls for checks, attacks, or initiative, read ONLY the pre-calculated `wit`, `might`, and `finesse` fields from the character sheet.

1. Never use `rawWit`, `rawMight`, or `rawFinesse`.
2. Never recalculate or verify totals by hand — the sheet formulas already fold `species`, `archetype`, feats, and equipped gear into the final numbers.
