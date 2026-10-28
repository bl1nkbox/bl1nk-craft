---
name: Combat
$craft:
  referenceId: 019ee34a-bedc-7a50-a795-dac70da9c8e5
---

## Combat

### Initiative / Order

At the start of a fight each combatant rolls **2d6 + Initiative** (Finesse plus any Initiative bonuses from gear and feats — see *Saves and Skills*); highest goes first. Roll once per fight.

### Your Turn

On your turn you have a number of Actions equal to the **Actions Per Turn** value on your character sheet (base **2**, raised by `actionsIncrease` on some General Feats and gear). Any Action may be spent as a Move instead. With the base 2 that means **2 Actions**, **1 Move + 1 Action**, or **2 Moves**.

### Actions

- **Attack** — roll 2d6 + stat vs the target's Defense; on a hit deal the weapon's/feat's wounds.
- **Use a Feat** — activate a Mana, Energy, or Stamina feat (pay its Resource Cost).
- **Dodge** — +2 Defense until your next turn.
- **Help**. Give an ally within 5 ft +2 on their next roll. This is helping in combat. Outside combat, each helper gives +1 instead, up to +2.
- **Dash** — take an extra Move.
- **Hide**. Roll Stealth vs the target's Awareness.
- **Use Item / Interact.**

### Movement

Default **30 ft** per Move. Difficult terrain halves it.

You may split a Move around the rest of your turn. Move part of the distance, take an Action, then use the rest. Moving 10 ft, attacking, then moving the remaining 20 ft spends one Move and one Action.

**Standing up from prone** costs half a Move. Spend a Move, rise, and you keep half your Speed to travel with what is left of that Move.

### Defense & Saving Throws

**Defense** (for attacks to hit you) is **7 + the stat your torso armor names + every Defense bonus from worn gear, your archetype and General Feats**. Torso armor names Might, Finesse or Wit. With nothing in the torso slot, Defense uses Finesse. Every piece of gear in a slot adds its `defenseIncrease`, including shields.

**Defense caps at 20.** Add up the base, the stat, and every Defense bonus, then stop at 20. The character sheet applies this cap for you, so a build that would otherwise reach 23 still shows 20. Dodging is the exception. The +2 from Dodge goes on top of the cap for as long as the Dodge lasts, so a capped character Dodges to 22. Creature Defense is not capped.

**Save DC** (for feats that require targets to resist or save):\
When a character forces targets to make a Saving Throw (e.g., a Finesse Save vs Pulse Detonation), the Difficulty Class (DC) to resist is calculated as:\
**Save DC = 6 + \[Caster's Relevant Stat\]**

- **Mana & Energy Feats:** Use **Wit** (DC = 6 + Wit).
- **Stamina Feats:** Use **Might** or **Finesse** (whichever is higher).

### To Hit

Attack roll = **2d6 + stat** vs the target's Defense. On a hit, deal the weapon's or feat's **wounds** (damage). There are **no opportunity attacks** in Craft Lite.

### Weapon Bonuses to Feat Damage

Some weapons and shields add damage to your feats, not just to their own attacks. Each one names the pool it boosts, the range it boosts, and how much it adds. The bonus applies only when a feat matches both the pool and the range.

- A ranged Energy weapon adds its bonus to your ranged Energy feats.
- A melee Stamina weapon adds its bonus to your melee Stamina feats.
- A ranged Mana weapon adds its bonus to your ranged Mana feats.

A weapon can cover two pools or both ranges, and a few cover all of them. A mismatch adds nothing, so a melee Stamina weapon does nothing for a ranged Stamina feat and nothing for a melee Mana feat.

**Main hand and off hand do not stack.** When both hands boost the same pool at the same range you take the higher of the two, not the sum. Two weapons that each add 3 to ranged Energy feats give you 3. A weapon that adds 1 and a weapon that adds 4 give you 4.

Different pools and ranges are counted on their own. A weapon that adds 1 to melee Stamina feats and a weapon that adds 3 to ranged Mana feats give you both, 1 on melee Stamina and 3 on ranged Mana. Melee and ranged inside a single pool work the same way.

An accessory that carries a feat damage bonus adds it on top of the hand total. The character sheet works all of this out in the Feat Damage Boost card, split into Melee and Ranged rows for each pool. Read the number there and add it to the feat's listed damage.

### Special Rules

- **Movement feats are a free action.** A dash, a leap, a teleport, or a feat that only gives you flight or more Speed costs no Action. Its movement is on top of your normal Move. You still pay its Resource Cost.
- You may use only **one movement feat per turn**.
- A feat that only gives a quick defense, like Sidestep Weave, is also a Free Action once per turn, and it still costs its Resource Cost.
- Every other feat costs **1 Action**, or **2 Actions** where it says so. Passive feats are always on.
- There are **no reactions**. No feat or piece of gear triggers on someone else's turn.