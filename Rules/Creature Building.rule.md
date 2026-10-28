---
name: Creature Building
$craft:
  referenceId: 019ee704-ef57-79d8-9119-2eeecfe97afe
---

# Creature Mix-and-Match System

A rank-based system for building monsters by rolling on feat tables. Pick a rank, take its base stats, roll for a number of feats, and total up Creature Power for encounter balancing. Every creature is guaranteed at least one Offensive feat.

*The tables below are the standard (biological) tables. For augmented or mechanical creatures, roll on the tables in the **Cybernetic Creature Building** rule; for arcane or supernatural creatures, use the **Arcane Creature Building** rule. Both use the same procedure and the same Base Stat Blocks below.*

## How to Build a Creature

**1. Pick a Rank.** Choose F, D, C, B, A, S, or S+ (low to high). This sets the creature's base **Power** and which feat tables you roll on.

**2. Roll the Number of Feats.** Roll the rank's Feat Count die for the *total* number of feats across all three categories.

**3. Roll the first feat — always Offensive.** Slot 1 is always an Offensive feat. Roll **1d8** on the rank's Offensive table. This satisfies the "at least one Offensive feat" rule.

**4. Roll each remaining feat.** For every remaining slot, first roll the **Category die**, then roll on the table it points to:

| Category die (1d6) | Category | Roll on |
| :--- | :--- | :--- |
| 1–2 | Offensive | 1d8 Offensive table |
| 3–4 | Defensive | 1d6 Defensive table |
| 5–6 | Utility | 1d16 Utility table |

*Dice note:* Utility tables have 16 entries — roll a d16, or 1d20 rerolling 17–20, or 1d8 twice (first d8 1–4 = rows 1–8, 5–8 = rows 9–16; second d8 picks within the block).

**5. Handle duplicates.** If you roll a feat the creature already has, either **reroll** or **take the next tier** (e.g., Bite I → Bite II). Roman numerals show upgrade chains.

**6. Read Creature Power off the sheet.** Creature Power is the **Character Power** number on the creature sheet. It is also the creature's Threat Points in the **Encounter Power & Rank Balancing** rule. The sheet works it out from the totals, so a feat that gives Health or stats raises it through those totals as well as through its Feat Rank.

**Creature Power = Health / 5 + (Might + Finesse + Wit) / 10 + the sum of every feat's Feat Rank + (Actions - 1) squared**

Add up the Creature Power of every creature in an encounter and weigh it against the party. If a new creature lands far above its rank's Typical Power, it is strong for its rank. Keep it as a dangerous variant or trim a feat.

### Optional house rules

* **Themed build:** ignore the Category die and freely assign the remaining slots to fit the creature's concept — the only hard rule is at least one Offensive feat.
* **Power target:** instead of rolling the feat count, keep adding feats until the creature hits a desired Creature Power.
* **Random rank:** roll 1d7 → 1=F, 2=D, 3=C, 4=B, 5=A, 6=S, 7=S+.

## Base Stat Blocks by Rank

| Rank | Base Power | Typical Power | Health | Actions | Might | Finesse | Defense | Wit | Move | Feats (total) | Feat Count die |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **F** | 0.2 | 1 | 1 | 1 | 0 | 0 | 8 | 0 | 30 ft | 4–6 | 1d3+3 |
| **D** | 0.8 | 2 | 4 | 1 | 0 | 0 | 8 | 0 | 30 ft | 4–6 | 1d3+3 |
| **C** | 2.7 | 5 | 8 | 2 | 1 | 0 | 8 | 0 | 30 ft | 5–7 | 1d3+4 |
| **B** | 3.8 | 7 | 13 | 2 | 1 | 1 | 9 | 0 | 30 ft | 5–7 | 1d3+4 |
| **A** | 8.3 | 13 | 20 | 3 | 2 | 1 | 9 | 0 | 30 ft | 6–8 | 1d3+5 |
| **S** | 10.5 | 17 | 30 | 3 | 2 | 2 | 10 | 1 | 30 ft | 6–8 | 1d3+5 |
| **S+** | 18 | 29 | 42 | 4 | 3 | 2 | 10 | 1 | 30 ft | 7–9 | 1d3+6 |

*Base Power is the Creature Power of the bare rank block, with no feats and no raw adjustments. Typical Power is the middle Creature Power of the game's own creatures at that rank. It is the rank's Threat Points in the **Encounter Power & Rank Balancing** rule, and the rank file shows it as Threat Value. Creature Defense is 8 + Finesse, plus any Defense a feat gives. It has no cap.*

---

## Worked Example — B-Rank Creature

**Rank:** B-Rank (Health 13, Actions 2, Might 1, Finesse 1, Wit 0, base Power 3.8). **Feat count:** 1d3+4 rolls 2, so **6 feats**.

| Slot | How rolled | Feat | Feat Rank | Also gives |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Offensive (always, 1d8 rolls 5) | Crush | 0.25 | +2 Might |
| 2 | Defensive (1d6 rolls 2) | Bulk IV | 0.7 | +8 Health |
| 3 | Utility (1d16 rolls 3) | Greater Flight | 0.4 | nothing |
| 4 | Offensive (1d8 rolls 8) | Bite IV | 0.25 | +2 Might |
| 5 | Utility (1d16 rolls 8) | Commander | 0.4 | +1 Defense |
| 6 | Defensive (1d6 rolls 5) | Regeneration I | 2 | nothing |

The sheet reads Health 21 (13 + 8), Might 5 (1 + 2 + 2), Finesse 1, Wit 0, Actions 2 and Defense 10 (8 + 1 + 1). The Feat Ranks add up to 4.0.

**Creature Power = 21 / 5 + (5 + 1 + 0) / 10 + 4.0 + (2 - 1) squared = 4.2 + 0.6 + 4 + 1 = 9.8.**

Two Offensive feats cover the at-least-one rule. Typical B Power is 7, so this build is strong for its rank, and Regeneration I alone is 2 of it. Keep it as a dangerous variant, or drop Regeneration I and it lands at 7.8.

---

## Summons

Some feats call a creature to fight for a character. Every summon follows the same rule.

* It appears where the feat says and lasts 1 minute.
* It acts on its summoner's turn and does what the summoner tells it. The summoner spends no Action on it after the summoning feat.
* A feat that summons more than one says "They act on your turn and do what you tell them."
* At 0 Health it is gone.

**Stat blocks.** Feats that say Summon Rank I, II or III use that rank file as the whole stat block. Other summon feats name their own file in Creatures/Summons, and that file matches the numbers the feat states.

| Summon rank | Health | Defense | Might | Finesse | Wit | Move | Basic attack | Typical Power |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Summon Rank I** | 3 | 9 | +1 | +1 | 0 | 30 ft | 1 Physical damage | 0.8 |
| **Summon Rank II** | 10 | 10 | +2 | +2 | 0 | 30 ft | 2 Physical damage | 2.4 |
| **Summon Rank III** | 15 | 11 | +3 | +3 | 0 | 30 ft | 3 Physical damage | 3.6 |

The basic attack is 1 Action against 1 target within 5 ft, 2d6 + Might to hit. The feat's own words set the look and small extras, such as a hound that scouts or wolves that pass through walls.

**Building a summon file.** Use a Summon Rank as its rank. Give it 1 to 2 feats at Summon Rank I, 2 to 4 at Summon Rank II and 3 to 5 at Summon Rank III, taken from the F, D or C tables. Give it at least one Offensive feat unless the feat says it cannot attack. Adjust the raw values until the sheet matches the numbers the feat states.

**Creatures that summon.** The creature feats Summon Lesser, Summon Greater and Mass Summon call ordinary creatures of the ranks they name, once per encounter. Their Feat Rank is about half the Typical Power they bring.

---

## F-Rank — Feat Tables
*Total feats: **4–6** (1d3+3). Slot 1 = Offensive (1d8). Remaining slots use the Category die. Base Power 0.2. The sheet adds each feat's Feat Rank and any Health or stats it gives.*

**F Offensive — roll 1d8**
| d8  | Feat       | Feat Rank |
| --- | ---------- | --------- |
| 1   | Bite I     | 0.1       |
| 2   | Rend I     | 0.1       |
| 3   | Claw I     | 0.1       |
| 4   | Slam I     | 0.1       |
| 5   | Nip        | 0.1       |
| 6   | Headbutt   | 0.1       |
| 7   | Sting      | 0.1       |
| 8   | Spit I     | 0.1       |

**F Defensive — roll 1d6**
| d6  | Feat          | Feat Rank |
| --- | ------------- | --------- |
| 1   | Thick Fat I   | 0.35      |
| 2   | Stubborn I    | 0.15      |
| 3   | Tough Hide I  | 0.15      |
| 4   | Second Wind I | 0.15      |
| 5   | Hardy I       | 0.15      |
| 6   | Bulk I        | 0.35      |

**F Utility — roll 1d16**
| d16 | Feat                 | Feat Rank |
| --- | -------------------- | --------- |
| 1   | Amphibious           | 0.1       |
| 2   | Keen Senses I        | 0.1       |
| 3   | Frightful Presence I | 0.1       |
| 4   | Ensnare I            | 0.1       |
| 5   | Burrow I             | 0.1       |
| 6   | Pack Tactics I       | 0.1       |
| 7   | Hardened Carapace    | 0.1       |
| 8   | Insulated Hide       | 0.1       |
| 9   | Nimble               | 0.1       |
| 10  | Scent Tracker        | 0.1       |
| 11  | Dash I               | 0.1       |
| 12  | Camouflage I         | 0.1       |
| 13  | Climber I            | 0.1       |
| 14  | Cold-Blooded         | 0.1       |
| 15  | Skittish             | 0.1       |
| 16  | Small Frame          | 0.1       |

---

## D-Rank — Feat Tables
*Total feats: **4–6** (1d3+3). Slot 1 = Offensive (1d8). Remaining slots use the Category die. Base Power 0.8. The sheet adds each feat's Feat Rank and any Health or stats it gives.*

**D Offensive — roll 1d8**
| d8  | Feat      | Feat Rank |
| --- | --------- | --------- |
| 1   | Claw II   | 0.15      |
| 2   | Rend II   | 0.15      |
| 3   | Spit II   | 0.15      |
| 4   | Tail Whip | 0.15      |
| 5   | Gore      | 0.15      |
| 6   | Bite II   | 0.15      |
| 7   | Slam II   | 0.15      |
| 8   | Charge    | 0.15      |

**D Defensive — roll 1d6**
| d6  | Feat           | Feat Rank |
| --- | -------------- | --------- |
| 1   | Thick Fat II   | 0.45      |
| 2   | Bulk II        | 0.45      |
| 3   | Second Wind II | 0.25      |
| 4   | Tough Hide II  | 0.25      |
| 5   | Hardy II       | 0.25      |
| 6   | Stubborn II    | 0.25      |

**D Utility — roll 1d16**
| d16 | Feat                  | Feat Rank |
| --- | --------------------- | --------- |
| 1   | Climber II            | 0.2       |
| 2   | Keen Senses II        | 0.2       |
| 3   | Camouflage II         | 0.2       |
| 4   | Frightful Presence II | 0.2       |
| 5   | Ensnare II            | 0.2       |
| 6   | Pack Tactics II       | 0.2       |
| 7   | Burrow II             | 0.2       |
| 8   | Rally                 | 0.2       |
| 9   | Dash II               | 0.2       |
| 10  | Leaper                | 0.2       |
| 11  | Stone Skin            | 0.2       |
| 12  | Spider Climb          | 0.2       |
| 13  | Static Charge         | 0.2       |
| 14  | Toxic Hide            | 0.2       |
| 15  | Tremorsense           | 0.2       |
| 16  | Venom Cloud           | 0.2       |

---

## C-Rank — Feat Tables
*Total feats: **5–7** (1d3+4). Slot 1 = Offensive (1d8). Remaining slots use the Category die. Base Power 2.7. The sheet adds each feat's Feat Rank and any Health or stats it gives.*

**C Offensive — roll 1d8**
| d8  | Feat       | Feat Rank |
| --- | ---------- | --------- |
| 1   | Rend III   | 0.2       |
| 2   | Claw III   | 0.2       |
| 3   | Slam III   | 0.2       |
| 4   | Cleave     | 0.2       |
| 5   | Pounce     | 0.2       |
| 6   | Venom Fang | 0.2       |
| 7   | Bite III   | 0.2       |
| 8   | Spit III   | 0.2       |

**C Defensive — roll 1d6**
| d6  | Feat                | Feat Rank |
| --- | ------------------- | --------- |
| 1   | Second Wind III     | 0.4       |
| 2   | Natural Armor III   | 0.4       |
| 3   | Thick Fat III       | 0.6       |
| 4   | Hardy III           | 0.4       |
| 5   | Damage Reduction I  | 0.6       |
| 6   | Bulk III            | 0.6       |

**C Utility — roll 1d16**
| d16 | Feat                   | Feat Rank |
| --- | ---------------------- | --------- |
| 1   | Flight                 | 0.3       |
| 2   | Camouflage III         | 0.3       |
| 3   | Frightful Presence III | 0.3       |
| 4   | Ensnare III            | 0.3       |
| 5   | Pack Tactics III       | 0.3       |
| 6   | Blindsight             | 0.3       |
| 7   | Pack Leader            | 0.3       |
| 8   | Burrow III             | 0.3       |
| 9   | Camouflage Master      | 0.3       |
| 10  | Climber III            | 0.3       |
| 11  | Dash III               | 0.3       |
| 12  | Magic Resistance       | 0.3       |
| 13  | Keen Senses III        | 0.3       |
| 14  | Large                  | 0.3       |
| 15  | Molten Core            | 0.3       |
| 16  | Web Spinner            | 0.3       |

---

## B-Rank — Feat Tables
*Total feats: **5–7** (1d3+4). Slot 1 = Offensive (1d8). Remaining slots use the Category die. Base Power 3.8. The sheet adds each feat's Feat Rank and any Health or stats it gives.*

**B Offensive — roll 1d8**
| d8  | Feat       | Feat Rank |
| --- | ---------- | --------- |
| 1   | Rend IV    | 0.25      |
| 2   | Claw IV    | 0.25      |
| 3   | Slam IV    | 0.25      |
| 4   | Spit IV    | 0.25      |
| 5   | Crush      | 0.25      |
| 6   | Rampage    | 0.25      |
| 7   | Acid Spray | 0.25      |
| 8   | Bite IV    | 0.25      |

**B Defensive — roll 1d6**
| d6  | Feat                | Feat Rank |
| --- | ------------------- | --------- |
| 1   | Resolute            | 0.5       |
| 2   | Bulk IV             | 0.7       |
| 3   | Hardy IV            | 0.5       |
| 4   | Damage Reduction II | 0.7       |
| 5   | Regeneration I      | 2         |
| 6   | Natural Armor IV    | 0.5       |

**B Utility — roll 1d16**
| d16 | Feat                  | Feat Rank |
| --- | --------------------- | --------- |
| 1   | Burrow IV             | 0.4       |
| 2   | Dash IV               | 0.4       |
| 3   | Greater Flight        | 0.4       |
| 4   | Insulating Aura       | 0.4       |
| 5   | Corrosive Blood       | 0.4       |
| 6   | Adamantine Hide       | 0.4       |
| 7   | Stunning Screech      | 0.4       |
| 8   | Commander             | 0.4       |
| 9   | Keen Senses IV        | 0.4       |
| 10  | Climber IV            | 0.4       |
| 11  | Camouflage IV         | 0.4       |
| 12  | Frightful Presence IV | 0.4       |
| 13  | Ensnare IV            | 0.4       |
| 14  | Pack Tactics IV       | 0.4       |
| 15  | Blink                 | 0.4       |
| 16  | Bounding Leap         | 0.4       |

---

## A-Rank — Feat Tables
*Total feats: **6–8** (1d3+5). Slot 1 = Offensive (1d8). Remaining slots use the Category die. Base Power 8.3. The sheet adds each feat's Feat Rank and any Health or stats it gives.*

**A Offensive — roll 1d8**
| d8  | Feat             | Feat Rank |
| --- | ---------------- | --------- |
| 1   | Slam V           | 0.3       |
| 2   | Rend V           | 0.3       |
| 3   | Claw V           | 0.3       |
| 4   | Spit V           | 0.3       |
| 5   | Elemental Breath | 0.3       |
| 6   | Frenzy           | 0.3       |
| 7   | Impale           | 0.3       |
| 8   | Bite V           | 0.3       |

**A Defensive — roll 1d6**
| d6  | Feat                 | Feat Rank |
| --- | -------------------- | --------- |
| 1   | Natural Armor V      | 0.6       |
| 2   | Hardy V              | 0.6       |
| 3   | Stoneform            | 0.6       |
| 4   | Damage Reduction III | 0.8       |
| 5   | Bulk V               | 0.8       |
| 6   | Regeneration II      | 2.4       |

**A Utility — roll 1d16**
| d16 | Feat                 | Feat Rank |
| --- | -------------------- | --------- |
| 1   | Greater Blink        | 0.5       |
| 2   | Summon Lesser        | 1         |
| 3   | Toxic Immunity       | 0.5       |
| 4   | Elemental Body       | 0.5       |
| 5   | Phasing              | 0.5       |
| 6   | Terrifying Presence  | 0.5       |
| 7   | Warlord's Aura       | 0.5       |
| 8   | Huge                 | 0.5       |
| 9   | Climber V            | 0.5       |
| 10  | Dash V               | 0.5       |
| 11  | Camouflage V         | 0.5       |
| 12  | Keen Senses V        | 0.5       |
| 13  | Ensnare V            | 0.5       |
| 14  | Pack Tactics V       | 0.5       |
| 15  | Burrow V             | 0.5       |
| 16  | Frightful Presence V | 0.5       |

---

## S-Rank — Feat Tables
*Total feats: **6–8** (1d3+5). Slot 1 = Offensive (1d8). Remaining slots use the Category die. Base Power 10.5. The sheet adds each feat's Feat Rank and any Health or stats it gives.*

**S Offensive — roll 1d8**
| d8  | Feat            | Feat Rank |
| --- | --------------- | --------- |
| 1   | Claw VI         | 0.4       |
| 2   | Rend VI         | 0.4       |
| 3   | Slam VI         | 0.4       |
| 4   | Spit VI         | 0.4       |
| 5   | Devastating Slam| 0.4       |
| 6   | Whirlwind       | 0.4       |
| 7   | Bite VI         | 0.4       |
| 8   | Death Beam      | 0.4       |

**S Defensive — roll 1d6**
| d6  | Feat                | Feat Rank |
| --- | ------------------- | --------- |
| 1   | Hardy VI            | 0.7       |
| 2   | Natural Armor VI    | 0.7       |
| 3   | Regeneration III    | 2.8       |
| 4   | Damage Reduction IV | 0.9       |
| 5   | Adamant             | 0.7       |
| 6   | Bulk VI             | 0.9       |

**S Utility — roll 1d16**
| d16 | Feat                  | Feat Rank |
| --- | --------------------- | --------- |
| 1   | Keen Senses VI        | 0.65      |
| 2   | Elemental Immunity    | 0.65      |
| 3   | Magic Immunity        | 0.65      |
| 4   | Regenerative Phasing  | 0.65      |
| 5   | Summon Greater        | 4         |
| 6   | Dread Aura            | 0.65      |
| 7   | Camouflage VI         | 0.65      |
| 8   | Climber VI            | 0.65      |
| 9   | Dash VI               | 0.65      |
| 10  | Ensnare VI            | 0.65      |
| 11  | Pack Tactics VI       | 0.65      |
| 12  | Overwhelming Presence | 0.65      |
| 13  | Apex Senses           | 0.65      |
| 14  | Earthshaker           | 0.65      |
| 15  | Burrow VI             | 0.65      |
| 16  | Frightful Presence VI | 0.65      |

---

## S+-Rank — Feat Tables
*Total feats: **7–9** (1d3+6). Slot 1 = Offensive (1d8). Remaining slots use the Category die. Base Power 18. The sheet adds each feat's Feat Rank and any Health or stats it gives.*

**S+ Offensive — roll 1d8**
| d8  | Feat              | Feat Rank |
| --- | ----------------- | --------- |
| 1   | Claw VII          | 0.5       |
| 2   | Spit VII          | 0.5       |
| 3   | Slam VII          | 0.5       |
| 4   | Cataclysm         | 0.5       |
| 5   | Omni-Strike       | 0.5       |
| 6   | Annihilation Beam | 0.5       |
| 7   | Rend VII          | 0.5       |
| 8   | Bite VII          | 0.5       |

**S+ Defensive — roll 1d6**
| d6  | Feat               | Feat Rank |
| --- | ------------------ | --------- |
| 1   | Titanic Vigor      | 1         |
| 2   | Bulk VII           | 1         |
| 3   | Natural Armor VII  | 0.8       |
| 4   | Regeneration IV    | 3.2       |
| 5   | Hardy VII          | 0.8       |
| 6   | Damage Reduction V | 1         |

**S+ Utility — roll 1d16**
| d16 | Feat                    | Feat Rank |
| --- | ----------------------- | --------- |
| 1   | Physical Immunity       | 0.75      |
| 2   | Aura of Annihilation    | 0.75      |
| 3   | Gargantuan              | 0.75      |
| 4   | Burrow VII              | 0.75      |
| 5   | Camouflage VII          | 0.75      |
| 6   | Cataclysmic Presence    | 0.75      |
| 7   | Frightful Presence VII  | 0.75      |
| 8   | Pack Tactics VII        | 0.75      |
| 9   | Climber VII             | 0.75      |
| 10  | Dash VII                | 0.75      |
| 11  | Elemental Lord          | 0.75      |
| 12  | Energy Immunity         | 0.75      |
| 13  | Ensnare VII             | 0.75      |
| 14  | Keen Senses VII         | 0.75      |
| 15  | Mass Summon             | 8         |
| 16  | Unstoppable             | 0.75      |
