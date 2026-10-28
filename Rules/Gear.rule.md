---
name: Gear
$craft:
  referenceId: 019ef148-86c1-7708-b54c-84ebc4104e2b
---

# Gear

Gear is anything a character owns that is worth its own file. Weapons, armor, shields, worn pieces, tools, consumables and things carried all use the one **Gear** file type. Every piece of gear carries real numbers, and worn or held gear adds its bonuses to the character sheet automatically.

The mechanics are fixed and the flavor is yours. The same +1 Defense is a leather jerkin, a kevlar vest or a ship crew's flight suit depending on the world. Build the number first, then name it.

## Slots

Every piece of gear belongs to one slot (`slot`), and that slot decides where it goes on the character sheet. Its `kind` says what sort of thing it is (Weapon, Armor, Shield, Worn, Carried, Tool or Consumable).

| Slot | Holds | Sheet field |
|---|---|---|
| **Head** | Helmets, hoods, hats, headsets | `head` |
| **Face** | Masks, visors, goggles, optics | `face` |
| **Neck** | Amulets, collars, gorgets, scarves | `neck` |
| **Torso** | Body armor and worn upper-body pieces | `torso` |
| **Back** | Cloaks, coats, capes, packs | `back` |
| **Hands** | Gloves, gauntlets, bracers, rings | `hands` |
| **Belt** | Belts, harnesses, holsters | `belt` |
| **Legs** | Trousers, greaves, leggings, knee guards | `legs` |
| **Feet** | Boots and shoes | `feet` |
| **Held** | A weapon in `mainHand`. A second weapon or a shield in `offHand`. Nothing else goes in a hand slot | `mainHand`, `offHand` |
| **Carried** | Tools, kits, consumables and charms | `accessory1`, `accessory2`, `accessory3` |

A character benefits from every slot they fill. That is one item in each body slot, a weapon in the main hand, a weapon or shield in the off hand, and up to **three accessories**. Every filled slot counts. Gear can add at most **+4** to each stat (Might, Finesse and Wit). The sheet adds the gear part of a stat up to +4 and ignores the rest.

An accessory is any Carried item kept ready on the body, such as a lantern, a medkit, a scanner or a lucky charm. Accessories grant their bonuses like worn gear. There are exactly three accessory slots. A new accessory replaces an old one, and the old one goes to the pack.

Everything else the character owns goes in `pack`. Items in the pack grant nothing until they are moved into a slot or an accessory slot.

## What the numbers mean

- **Increase fields** (`mightIncrease`, `finesseIncrease`, `witIncrease`, `healthIncrease`, `manaIncrease`, `energyIncrease`, `staminaIncrease`, every skill and save increase, `defenseIncrease`, `speedIncrease`, `initiativeIncrease` and `actionsIncrease`) apply while the item is in its slot. The character sheet sums them automatically. Stat increases from all gear together stop at +4 per stat.
- **Weapons** list `damage` (1 to 4), `damageType`, the attack `stat` (Might for heavy melee, Finesse for ranged and light melee, Wit for implements that channel feats or run devices), a `weaponType` (Melee, Ranged, or Melee & Ranged) and a `range`. A weapon attack rolls 2d6 + the weapon's stat.
- **Feat damage bonuses** (`manaFeatDamageBonusMelee`, `manaFeatDamageBonusRanged`, `energyFeatDamageBonusMelee`, `energyFeatDamageBonusRanged`, `staminaFeatDamageBonusMelee`, `staminaFeatDamageBonusRanged`) add damage to matching damaging feats. A weapon's bonus is one step behind its own damage. Main hand and off hand do not stack. The sheet takes the higher of the two, then adds any feat damage bonus from an accessory. The result shows in the **Feat Damage Boost** panel.
- **Effect** opens with the bonuses the item grants while equipped, written from the same fields the sheet adds up. For example, "While equipped: +2 Precision, +10 Energy." Any simple active the item has comes after that. Actives are narrow and small, and never a raw stat grant.

## Rarity budgets

**A stat increase is the single most expensive thing a piece of gear can give.** One stat point equals roughly 10 pool or Health points. Effects never grant raw stats.

### Worn and Carried items

| Rarity | Build |
|---|---|
| **Legendary** | +2 Stat and 1 to 2 effects |
| **Very Rare** | +2 Stat, OR +1 Stat and 1 effect, OR 2 effects |
| **Rare** | +1 Stat (or +10 pool or Health, or +2 to one skill) OR 1 effect |
| **Uncommon** | 1 minor effect |
| **Common** | Basic equipment. Flavor only, or a single +1 to one skill, save or Initiative when the item is built for exactly that job |

### Weapons

| Rarity | Build |
|---|---|
| **Legendary** | +4 damage and 1 to 2 effects |
| **Very Rare** | +3 damage, possibly 1 effect |
| **Rare** | +2 damage, or +1 damage and 1 effect |
| **Uncommon** | +1 damage and 1 effect |
| **Common** | +1 damage |

The feat damage bonus is always the weapon's damage minus 1, on the pool and range that match the weapon. A weapon is never as good at boosting feats as it is at striking.

| Damage tier | Basic attack damage | Bonus to damaging feats |
|---|---|---|
| **+4 damage** | 4 | +3 |
| **+3 damage** | 3 | +2 |
| **+2 damage** | 2 | +1 |
| **+1 damage** | 1 | +0 |

Every weapon is marked Melee, Ranged, or Melee & Ranged, and its feat bonus fields carry the same split. By default a weapon boosts feats that match its own type. A blade boosts melee feats and a rifle boosts ranged ones. Shields carry no feat damage bonus. Single-digit damage is correct for this system. Do not push past 4.

### Armor and Shields

| Rarity | Build |
|---|---|
| **Legendary** | +3 Defense, +1 Stat, and 1 effect |
| **Very Rare** | +2 Defense and 1 effect or +1 Stat |
| **Rare** | +2 Defense |
| **Uncommon** | +1 Defense and 1 minor effect |
| **Common** | +1 Defense |

Shield effects lean toward guarding and protecting. Armor effects lean toward the wearer's own toughness. Remember the character Defense cap of 20.

### Which stat your armor uses

Every torso item names the stat it adds to Defense. Set `defenseStat` and exactly one of `armorStatMight`, `armorStatFinesse` or `armorStatWit` together. The sheet reads the true/false flag. Heavy plate and powered armor use Might. Light mail, jackets and clothing use Finesse. Robes, tech suits and reactive armor use Wit.

Defense is 7 + that stat + every `defenseIncrease` from worn gear, the archetype and General Feats, capped at 20. With nothing in the torso slot, Defense uses Finesse. Match the armor to the wearer's best stat.

### The points system underneath

When "1 to 2 effects" or "2 effects" needs to be exact instead of a judgment call, score every effect and cap each rarity. This is what keeps the tables above balanced. Day to day, trust the tables.

- **Minor effect = 1 point**
- **Moderate effect = 2 points**
- **Major effect = 3 points** (Legendary only)

| Rarity | Effect-point budget |
|---|---|
| **Uncommon** | 1 |
| **Rare** | 2 |
| **Very Rare** | 3 |
| **Legendary** | up to 4, of which **at most one Major** |

So "Very Rare, 2 effects" means up to 3 points. That is two Minors, or one Minor and one Moderate, and never two Moderates. This stops a two-effect item from quietly beating a Legendary. Do not write one effect that bundles two benefits to dodge the budget. Split it into two effects and pay for both.

## Writing effects

An effect is any rules text that is not a flat number. Every effect must pass these checks.

1. **Tier it first.** Minor effects are small, narrow, or tied to one task ("+2 to checks made to climb", "Ignore difficult terrain"). Moderate effects change a fight or a whole part of play (resistance to a damage type, immunity to a condition, a reusable combat active). Major effects define a build (an hour of flight, a big area burst). They belong on Legendary gear only, one per item. An extra Action goes in `actionsIncrease` and uses up the item's one Major slot.
2. **Numbers stay small and narrow.** Flat bonuses are +1 or +2, and only to a named narrow category. Never "all rolls", never "all attacks".
3. **No reactions and no situations.** Nothing triggers on someone else's turn. Nothing switches on or off with Health, position or target type. An active effect costs 1 Action and does one plain thing. The one exception is H2 below, a Free Action once per day. Some actives have uses per day, see Uses per day below.
4. **Flat, not conditional.** "+2 on Stealth rolls" is an effect. "While below half Health, +1 damage" is not allowed. If a benefit is always on, it is a number, so put it in the matching increase field.
5. **Use the game's own words.** Use the existing conditions, damage types, saves and pools. An effect that hooks into these needs no new rules.

If a benefit is a plain number the sheet can add (a stat, a pool, Health, a skill, a save, Defense, Speed, Initiative, Actions Per Turn), it is not an effect. Put it in the matching increase field.

Gear saves use DC 8 + the item's rarity step (Common 0, Uncommon 1, Rare 2, Very Rare 3, Legendary 4).

### Effect menu

These are mechanics-only templates. Each has an ID, a tier and `[bracketed variables]` you fill in per item. Pick the values, then name the result. The flavor changes with the world. The same flight line is winged boots, a jetpack or a flying carpet. Gaps in the ID numbers are old entries that used reactions, per-rest limits or situational switches. They were removed on purpose.

**Passive. Check and save bonuses**

| ID | Tier | Template |
|---|---|---|
| **P1** | Minor | +2 to checks made to [climb / jump / swim / lift], one named athletic category. |
| **P2** | Minor | +2 to [skill] checks made for [a single narrow task, such as pick locks, identify creatures, track, interrogate]. |
| **P3** | Minor | +2 to checks made to resist or end the [chosen condition]. |
| **P7** | Minor | You see and act normally in [darkness / smoke / fog]. |
| **P8** | Minor | +2 to checks made while using [a specific tool or kit]. |

**Passive. Defense and survivability**

| ID | Tier | Template |
|---|---|---|
| **D1** | Moderate | Resistance (take half damage) to [one damage type]. Physical resistance goes on Legendary gear only. |
| **D2** | Minor | Reduce incoming [chosen type] damage by 1. |
| **D4** | Moderate | Immunity to the [chosen condition]. |
| **D5** | Minor | +2 to saves to avoid being [chosen condition]. |
| **D9** | Minor | You take no damage from [a named hazard, such as short falls, extreme heat or cold, thin air]. |

**Passive. Movement and positioning**

| ID | Tier | Template |
|---|---|---|
| **M2** | Minor | Ignore difficult terrain. |
| **M3** | Minor | Move at full speed while [climbing / swimming]. |
| **M4** | Minor | You can move through enemies' spaces (you can't end there). |
| **M5** | Minor | You leave no tracks and can't be tracked by ordinary means. |

**Passive. Offense and resources**

| ID | Tier | Template |
|---|---|---|
| **O3** | Moderate | Your [chosen damage type] attacks ignore resistance to that type. |
| **R1** | Moderate | Reduce the Resource Cost of [one named feat or feat type] by 1 (minimum 1). |
| **R3** | Minor | Your healing effects restore an additional [2]. |

**Active. Always 1 Action, with a set duration. At will unless Uses per day below says otherwise**

| ID | Tier | Template |
|---|---|---|
| **A1** | Major | 1 Action: fly at your Speed for the next hour. |
| **A2** | Moderate | 1 Action: breathe in or be immune to [an environment, such as underwater, vacuum, toxic air] for 1 hour. |
| **A3** | Moderate | 1 Action: teleport up to [15] ft to a space you can see. |
| **A4** | Moderate | 1 Action: see in darkness, see the invisible, or sense [one thing] within [30] ft for 1 hour. |
| **A6** | Minor | 1 Action: produce [light / a simple tool / a flame] for as long as you concentrate. |
| **A8** | Minor | 1 Action: learn the direction of the nearest [enemy / water / exit / hidden door] within [60] ft. |
| **A9** | Minor | 1 Action: store one object up to [size] in a hidden compartment, or retrieve it. |
| **A10** | Minor | You understand and can be understood by [speakers of any language / one creature type], spoken only. |
| **C2** | Moderate | 1 Action: one creature within [30] ft makes a [stat] Save (the gear save DC) or is [chosen condition] until the end of its next turn. |

**On-hit riders. Weapons only**

| ID | Tier | Template |
|---|---|---|
| **W1** | Minor | On a hit, the target has [-1 Defense / -1 on one named save / -1 on attack rolls / -10 ft Speed] until the end of its next turn. |
| **W2** | Moderate | On a hit, [stat] Save or [Prone / Bleeding / Burning / Poisoned / Shocked / Frightened / Sunder / Restrained] until the end of its next turn. |
| **W3** | Major | On a hit, [stat] Save or Stunned until the end of its next turn. |

A rider needs no Action and no uses per day, because it only works as part of an attack the character already made. A weapon has at most one rider. A rider affects only the creature that was hit. An effect that reaches more creatures is an active with uses per day.

**Restores**

| ID | Tier | Template |
|---|---|---|
| **H1** | Minor | 1 Action, [uses per day]: restore [amount] Health or [one pool] to yourself or one creature you touch. |
| **H2** | Minor | Free Action, once per day: restore [amount] [one pool] to yourself. |

A pool is Mana, Energy or Stamina. H1 takes its uses from Uses per day below. H2 is always once per day. The amount is the most one use restores.

| Rarity | H1 amount | H2 amount |
|---|---|---|
| **Uncommon** | 2 | 3 |
| **Rare** | 3 | 5 |
| **Very Rare** | 4 | 6 |
| **Legendary** | 5 | 8 |

Nothing restores Health or a pool on a hit.

### Uses per day

Gear actives cost no Mana, Energy or Stamina, so some of them need a daily limit. An active gets **uses per day** if it does any of these three things.

- It restores Health or a pool.
- It deals damage or applies a condition to more than one creature.
- Its effect lasts longer than one turn, such as 1 minute or the rest of the fight.

Every other active stays at will. An active that affects one creature for one turn costs the character their Action, which is the same trade as attacking with a weapon.

| Rarity | Restores Health or a pool | Hits more than one creature, or lasts |
|---|---|---|
| **Uncommon** | once per day | once per day |
| **Rare** | twice per day | once per day |
| **Very Rare** | twice per day | once per day |
| **Legendary** | 3 times per day | twice per day |

The limit is written into the active itself. For example, "1 Action, twice per day: restore 3 Health to yourself or one creature you touch." Uses come back after a long rest. The GM counts uses for each character, because two characters with the same item each have their own uses. A consumable, such as a grenade or a potion, is used up when it is used.

### Quick workflow for making one piece of gear

1. Pick the **slot**, **kind** and **rarity**, then read its row above.
2. Spend the **stat, damage, or Defense** budget. Keep stats rare and small.
3. Choose **effects** from the menu within the tier limits. Fill the brackets.
4. Check it against the five rules. No broad bonuses, no raw stats hidden in effects, no reactions, nothing conditional. Give the active uses per day if Uses per day calls for it.
5. Set `setting`, `cost` and `costUnit`, then name the piece for its world.

## Cost

Use the `cost` and `costUnit` fields. `costUnit` points at a Currency file. Craft Lite has two. Fantasy gear is priced in **Gold**. Modern, Cyberpunk and Sci-Fi gear is priced in **Credits**. A character's money uses the same files, through `currency` and `currencyType`. Rename a Currency file, or point your gear at a new one, to change the currency of a whole genre in one step.

The catalog lives in `Equipment/`, split by world (Fantasy, Modern, Cyberpunk, Sci-Fi) and then by slot (Weapons, Shields, Torso, Head and so on). The `setting` field on each piece says which world it belongs to.

| Rarity | Value band |
|---|---|
| **Common** | 10 to 75 |
| **Uncommon** | 100 to 400 |
| **Rare** | 500 to 2,000 |
| **Very Rare** | 2,500 to 10,000 |
| **Legendary** | Priceless or 25,000+ |

Treat these as rough bands, then adjust for usefulness. Each stat point roughly doubles an item's value. Active utility effects such as flight and teleport are worth more money than their tier suggests, because players want them. Common gear should mostly be free of stats and effects. Its value is that it is reliable, holds things or looks right.
