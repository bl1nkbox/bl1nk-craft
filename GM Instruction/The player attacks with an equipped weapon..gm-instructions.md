---
name: The player attacks with an equipped weapon.
description: ""
$craft:
  referenceId: 019f6cef-8e83-71ea-af26-77459cc763e4
  settings:
    contextVisibility: hidden
  metadata:
    gmInstruction:
      triggerKind: narrative
      triggerPhases:
        - post_player_message
    schemaVersionId: file-designation-metadata:v8
---

Resolve equipped-weapon attacks from the character sheet's Combat fields — never invent weapon stats. 

1. Main hand: roll `mainHandToHit`; on a hit deal `mainHandDamage` damage of `mainHandDamageType`, naming `mainHandWeaponName`.
2. Off hand: same with `offHandToHit`, `offHandDamage`, `offHandDamageType`, `offHandWeaponName`.
3. A "-" means that hand holds no weapon (empty or shield) — no attack.

exception: no character file. To-Hit 2d6 + the weapon's `stat`, damage from its Gear file.
