---
name: Encounter Power & Rank Balancing
description: A points system for matching monster Ranks to a party.
$craft:
  referenceId: 019ee654-af3f-7e34-a69d-f732b4487acb
---

# Craft Lite — Encounter Power & Rank Balancing

A points system for matching monster Ranks to a party. Each character is scored on their core stats, and on the **Health** and **combined resources** that back those stats up. Each creature is worth its own **Creature Power** in **Threat Points**, the number its sheet computes. Build an encounter by spending Threat Points against the party's total.

The whole loop: **score each character → add them up for Party Power → multiply by difficulty → spend that many Threat Points on monsters.**

## Step 1 — Score each character (Power Points)

A character's score comes from three numbers, all read from the sheet totals after species, archetype and gear bonuses.

- **Stats** = Might + Finesse + Wit.
- **Pools** = Mana + Energy + Stamina added together. A specialist with 30 Mana / 0 / 0 and a generalist with 10 / 10 / 10 both score on their *combined* total.
- **Health** = maximum Health.

**Support = Pools / 20 + Health / 20, to a maximum of 3**

**Power Points (PP) = Stats / (5 - Support) + Pools / 20 + Health / 20**

Support measures whether a character has the Health and pools to back up their stats. With 60 or more Health and pools together, the stats are divided by 2, the best rate. With thin Health and pools, the stats are divided by a bigger number and count for less. A character with 10 Health and 10 Stamina has Support 1, so their stats are divided by 4. Pools and Health also add their own points, 1 PP for every 20 points of each. Pools decide how many feats a character can fire. Health decides how long they stay standing.

| Health + Pools | Support | Stats divided by |
|---|---|---|
| 20 | 1 | 4 |
| 40 | 2 | 3 |
| 60 or more | 3 | 2 |

The character sheet computes this automatically as **Character Power**, rounded to two decimals. The sheet stops the total at **20 PP**.

A starting character (10 Health, 10 combined pools, 3 combined stats) is about **1.75 PP**. An S character (50 Health, 50 combined pools, 12 combined stats) is about **11 PP**. An S+ character (60 Health, 65 combined pools, 15 combined stats) is about **13.75 PP**. Those numbers are for the bare builds. Species, archetype, feat and gear bonuses lift a real sheet a little above them. The cap of 20 is only reached by builds well past the S+ row.

## Step 2 — Party Power

**Party Power = the sum of every member's PP.** Party size is built in automatically. More characters means more points and a bigger Threat budget. Score each member separately and total them. A mixed-level party just adds its different PP values.

| Party | Each PP | Party Power |
|---|---|---|
| 1 starting character | 1.75 | 1.75 |
| 4 starting characters | 1.75 | 7 |
| 4 mid characters (≈20 HP / 20 pools / 7 stats) | 4.3 | 17.3 |
| 5 strong characters (≈35 HP / 30 pools / 10 stats) | 8.25 | 41.25 |
| 4 S+ characters (60 HP / 65 pools / 15 stats) | 13.75 | 55 |

Each PP here is a bare build with no species, archetype, feat or gear bonuses. Real sheets score a little higher, so always read the real number off each sheet.

## Step 3 — Creature Threat Points

Every creature sheet computes its own **Character Power**. The creature rules call it Creature Power. A creature's Threat Points (TP) are its Creature Power, so read it off the sheet. Add up the TP of every creature in a fight to get its total threat. The **Creature Building** rule shows how the sheet works it out.

To plan before the creatures exist, use the Typical TP of each rank below. It is the middle Creature Power of the game's own creatures at that rank, and the rank file shows it as Threat Value.

| Rank | Typical TP | Usual range | Quick role |
|---|---|---|---|
| F | 1 | 1 to 2 | Minion. Two equal one starting character. |
| D | 2 | 2 to 4 | An even solo fight for a starting character. |
| C | 5 | 4 to 8 | A Standard fight for two or three starting characters. |
| B | 7 | 6 to 9 | A Standard fight for four starting characters. |
| A | 13 | 10 to 16 | Mini-boss. A Standard fight for three mid characters. |
| S | 17 | 14 to 24 | Boss. A Standard fight for four mid characters. |
| S+ | 29 | 26 to 36 | Raid boss. A Standard fight for three or four strong characters. |

The character counts use the party rows in Step 2. A creature with Summon Lesser, Summon Greater or Mass Summon runs above its range, because those feats count the creatures they call.

## Step 4 — Difficulty

Multiply **Party Power** by the difficulty to get the **Encounter Budget** (in Threat Points), then fill it with monsters.

| Difficulty | Party Power × | What it feels like |
|---|---|---|
| Trivial | 0.5 | Speed bump; drains a little. |
| Easy | 0.75 | Clear win, small risk. |
| Standard | 1.0 | Fair fight; someone may get hurt. |
| Hard | 1.5 | Dangerous; expect to burn resources, maybe drop a character. |
| Deadly | 2.0 | Could end the party without smart play or retreat. |

**Encounter Budget ÷ a rank's Typical TP = about how many of that rank you can field.** Mix ranks freely as long as the creatures' TP adds up to the budget. Use each creature's own sheet number once it exists.

## Step 5 — Spend the budget (and keep it fair)

*   **Default to Standard.** Save Hard/Deadly for set pieces, and warn the table when a fight reads as Deadly.
*   **Party size & action economy.** Party Power already counts heads, but *how* you spend it matters. Against a large party, one giant monster gets focus-fired and dies fast while its many Actions dog-pile one character — prefer several mid-Rank monsters. Against a small party, a single bigger monster plus a couple of minions plays better than a swarm.
*   **Solo play:** a lone character has no one to share damage or revive them, so **drop one difficulty step** (run their Standard as Easy) and avoid a single monster that can drop them in one turn — use a couple of weaker monsters fought in sequence.
*   **Resources are a clock.** If the party has small pools, back-to-back fights without rest hit harder — count a string of encounters with no rest as one step more difficult.
*   **Bosses:** a single creature meant to *be* the encounter should sit at **Party Power × 1.5–2.0** (pick the rank whose Typical TP comes closest, or add feats until the sheet gets there), ideally with a few minions so its extra Actions don't all land on one character.

## Worked Examples

*   **4 starting characters, Party Power 7.** Standard (7) is one C + one D (5 + 2), or one B, or seven F. Hard (10.5) is one B + one D + one F (7 + 2 + 1 = 10), or two C. Deadly (14) is one B + one C + one D (7 + 5 + 2 = 14), or one A.
*   **5 strong characters, Party Power 41.25.** Standard (41) is one S+ + one A (29 + 13 = 42), or two S + one B (17 + 17 + 7 = 41). Deadly (82.5) is two S+ + one S + one B (29 + 29 + 17 + 7 = 82).
*   **1 S+ character, solo, Party Power 13.75.** Apply the solo step-down. Run "Standard" at the Easy budget (about 10), so one B + one D + one F (7 + 2 + 1 = 10). Never open with an S+ that can drop them in one turn.

## Quick Reference — single-Rank Standard encounters

How many of one rank make about a Standard fight (Party Power ÷ Typical TP, rounded). Use Hard ×1.5 or Deadly ×2 for bigger nights, and mix ranks for variety.

| Party Power | F (÷1) | D (÷2) | C (÷5) | B (÷7) | A (÷13) | S (÷17) | S+ (÷29) |
|---|---|---|---|---|---|---|---|
| **7** (4 starting) | 7 | 4 | 1 | 1 | — | — | — |
| **17.3** (4 mid) | 17 | 9 | 3 | 2 | 1 | 1 | — |
| **24** | 24 | 12 | 5 | 3 | 2 | 1 | — |
| **41.25** (5 strong) | 41 | 21 | 8 | 6 | 3 | 2 | 1 |
| **55** (4 S+) | 55 | 28 | 11 | 8 | 4 | 3 | 2 |

The sheet stops a single character at **20 Power Points**. An S+ character on the benchmark row scores about 13.75, so a full party of four S+ characters sits around **55 Party Power**.