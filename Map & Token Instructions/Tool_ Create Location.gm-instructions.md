---
name: "Tool: Create Location"
description: Pin newly visited or generated locations to their parent map before
  narrating arrival.
$craft:
  referenceId: 01a00d69-f709-75e4-8742-54082619cd78
  settings:
    contextVisibility: hidden
  metadata:
    gmInstruction:
      toolEvents:
        - create
      fileTypeIds:
        - 01a00d69-e1fe-79bc-98c8-d69e4ec09bbe
      triggerKind: tool
      fileTypeSlugs:
        - location
    schemaVersionId: file-designation-metadata:v8
---

First make sure this place is not already a location file under another name. If it is, use that file instead, as Location Reuse & Scene Setting says.

Then pin the new location before you narrate the arrival.
1. Open the parent location's map with the `map` tool and add a pin linked to the new file, where the story says it sits.
2. Keep the hierarchy. A district pins to its city map. A building pins to its district or city.

Never leave a visited location unpinned.
