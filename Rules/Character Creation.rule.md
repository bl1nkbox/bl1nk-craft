---
name: Character Creation
$craft:
  referenceId: 019ee34a-b8f3-78a0-8333-e21e471be8bf
---

## Character Creation

The creation flow walks through these steps in this order. A character built by hand follows the same steps.

1. **Concept**. A name and one plain line about who the character is. Any character that fits your campaign works, from an ordinary farmhand or office worker to a veteran hero. Craft Lite has no set genre, so the character can come from a fantasy, modern, cyberpunk or science fiction world.
2. **Choose a Species**. Your species is where your powers come from. Craft Lite ships one species, **Human**. It grants **Species Powers**, the innate powers every Human has. They cost no XP and are not in the feat lists. The sheet shows them under Origin.

   | Species | Bonus | Species Powers |
   |---|---|---|
   | Human | No stat bonus, two Human Feats | **Common Ground**, **Trained, Not Gifted**, **Human Training** |

   A Human is any ordinary person, or anything close enough to use the Human rules, whatever their world or what came later. The species file lists its exact bonus and its powers. Any new species you add is built to one budget. That is **+2 in stats total**, or +1 in a stat and +5 Health, plus two species feats. A Human gives up the stat bonus in exchange for its innate powers.
3. **Choose two Human Feats**. Humans make up for their ordinary start with training. The power **Human Training** lets a Human choose **two different** Human Feats. Link them in `generalFeat`. They are free at creation and do not count toward the creation XP target. You can learn more later for 6 XP each. Only Humans can take them. The files are in `Species/Human Feats/`.

   | Human Feat | Bonus |
   |---|---|
   | Manual Labor | +3 Exertion |
   | Distance Running | +3 Endurance |
   | Door Security | +3 Influence (Intimidate) |
   | Gymnastics | +3 Mobility |
   | Scout Training | +3 Stealth |
   | Trade School | +3 Precision |
   | Sales Work | +3 Influence (Lie) |
   | Guard Duty | +3 Awareness |
   | University Degree | +3 Knowledge |
   | Negotiation Training | +3 Influence (Persuade) |
   | Military Service | +3 Resolve |
   | Contact Sports | +3 Might Save |
   | Emergency Drills | +3 Finesse Save |
   | Meditation Practice | +3 Wit Save |
   | Athletic Conditioning | +5 Stamina |
   | Spiritual Practice | +5 Mana |
   | Tech Certification | +5 Energy |
   | Natural Power | Advantage on Exertion, and you carry up to 600 lbs |
   | Hard to Tire | Advantage on Endurance |
   | Natural Speed | Advantage on Mobility |
   | Fast Hands | Advantage on Precision when speed is the point |
   | Perfect Recall | You remember exactly what you have seen, read or heard |
   | Fast Study | Advantage on Knowledge |

   The last six were once the powers of the gifted Human species. Those species are gone. Their powers are Human Feats now, so any Human can pick them. They are all skill rolls, never anything superhuman.
4. **Choose a Resource Pool**. Pick what fuels your powers, **Stamina, Mana or Energy**. Your rank's pool goes into this one. Any character may still use all three pools. This is your starting specialty.
5. **Choose a Rank**. Rank sets your starting pool and Health, your stat budget and how many feats you pick. Put the pool in the resource you chose. A single pool stops at 40, so an S or S+ character puts the rest in a second pool.

   | Rank | Rank line | Pool | Health | Standard array | Point-buy budget |
   |---|---|---|---|---|---|
   | F | Just starting out | 10 | 10 | +2 / +1 / +0 | 7 |
   | D | Just starting out | 16 | 16 | +3 / +2 / +1 | 16 |
   | C | Experienced | 22 | 22 | +4 / +2 / +2 | 24 |
   | B | Experienced | 30 | 30 | +4 / +3 / +2 | 28 |
   | A | A veteran | 38 | 38 | +5 / +4 / +2 | 40 |
   | S | One of the best | 50 | 50 | +5 / +4 / +3 | 44 |
   | S+ | One of the best | 65 | 60 | +5 / +5 / +4 | 56 |

6. **Assign Stats**. Put your stats on Might, Finesse and Wit (see *The Three Stats*). Take your rank's standard array in any order, or spend its point-buy budget. In point buy every stat starts at +0. A score of +1 costs 2 points, +2 costs 5, +3 costs 9, +4 costs 14 and +5 costs 21. Each budget is exactly what that rank's array costs, so neither method is stronger. Unspent points are lost. Record the result in `rawMight`, `rawFinesse` and `rawWit`.
7. **Choose General Feats**. Pick General Feats up to your rank line's limit (see the table in step 10). They go in `generalFeat`, alongside your Human Feats.
8. **Choose an Archetype**. The flow first asks which genre the archetype comes from. An archetype is what you are good at. Your species is where your powers come from. Every player archetype gives the same size of number bonus, so no archetype is stronger than another. Each archetype also has a **rarity**. Rarity only says how common that kind of person is in the world. It does not change the bonus. Each archetype file lists its number bonuses (stats, Health, pools, Speed, Initiative, Defense, saves and skills), its **Starting Feats**, and a `playsLike` note naming the feat branches it uses.

   | Genre | Common | Uncommon | Rare |
   |---|---|---|---|
   | Universal | Athlete, Biologically Enhanced, Brawler, Bruiser, Dexterous, Intellectual, Jack-of-All, Magically Enhanced, Mechanically Enhanced, Mighty, Scholar, Skilled, Tactician, Tank, Warlord | None | None |
   | Fantasy | Alchemist, Bard, Battle Mage, Cleric, Gladiator, Ranger, Rogue, Sellsword | Clockmaker, Druid, Elementalist, Necromancer, Paladin, Witch | Blademaster, Shapeshifter, Warlock |
   | Modern | Bodyguard, Cat Burglar, Getaway Driver, Hacker, Middleman, Paramedic, Private Eye, Soldier | Faith Healer, Psychic, Pyrokinetic, Shifter, Speedster, Technopath | Phantom, Super Soldier, Telekinetic |
   | Cyberpunk | Artificer, Broker, Corporate Spy, Courier, Data Thief, Drone Rigger, Street Doc, Street Samurai | Agitator, Cage Fighter, Corp Assassin, Full Cyborg, Riot Cop, Stormgunner | Bioweapon, Nanite Host, Street Shaman |
   | Sci-Fi | Alien Hunter, Marine, Medtech, Pilot, Psion, Scout, Ship Tech, Smuggler | Clone Soldier, Drone Master, Envoy, Gravity Adept, Mech Trooper, Plasma Knight | Bounty Hunter, Captain, Psi Commando |

   **Everyday Common archetypes are for NPCs.** Commoner and Peddler (Fantasy), Civilian and Student (Modern), Gang Member and Wage Worker (Cyberpunk), and Colonist and Spacer (Sci-Fi) have smaller bonuses. They are not offered at character creation.

   The 15 Universal archetypes are the original Craft Lite archetypes. They fit any world. Any new player archetype is built to the same budget. Its number bonuses are worth **52 to 64 XP** on this price list. A core stat +1 costs 20. +5 Health or +5 in a pool costs 10. +1 to a skill, a save or Initiative costs 4. +1 to all three Influence skills costs 12. +10 ft Speed costs 5. +1 Defense costs 10. Everyday Common archetypes are worth about 30 to 40 XP.
9. **Pick two Starting Feats**. Each archetype lists its Starting Feats in `starterFeats`. They are General Feat files in `Feats/Archetype Feats/`. Pick **two** of them and link them in `generalFeat`. If the archetype lists only two, you get both. They are free and do not count toward the creation XP target. Archetypes no longer have General Powers. Every old power is now one of these feats. Anyone can learn any archetype feat later with XP, for 6, 10 or 16 XP, the price shown on the feat. The bigger feats of an archetype are not Starting Feats. Its `playsLike` note names them as later feats.
10. **Pick your archetype's feats, then branch out**. First pick feats from your archetype's own branches. Then branch out into one other tree. Branching into Stamina, Mana or Energy feats also adds pool to fuel them. Branching into General Feats adds more General Feats and no pool.

   | Rank line | General Feats | Archetype feats | Branch-out feats | Branch-out pool | Creation XP target |
   |---|---|---|---|---|---|
   | Just starting out (F, D) | up to 3 | up to 2 | up to 1 | +5 | about 40 |
   | Experienced (C, B) | up to 5 | up to 4 | up to 3 | +10 | about 120 |
   | A veteran (A) | up to 7 | up to 6 | up to 4 | +15 | about 220 |
   | One of the best (S, S+) | up to 9 | up to 8 | up to 6 | +20 | about 390 |

11. **Gear and starting money**. The flow asks which world your gear comes from (Fantasy, Modern, Cyberpunk or Sci-Fi), then how well equipped you are. You pick gear for your `torso`, `legs`, `feet` and `mainHand`.

   | Wealth | Gear you can pick | Money on hand |
   |---|---|---|
   | Poor | Common only | 200 |
   | Comfortable | Up to Rare | 2,000 |
   | Wealthy | Any rarity | 15,000 |

   Record the money in `currency`. Set `currencyType` to **Gold** for Fantasy gear and to **Credits** for the other three worlds. See the *Gear* rule for slots.
12. **Drive**. What the character is after. Keep it concrete and personal.

**Starting XP.** `experience` starts at 0. Every feat picked during creation is granted by creation and costs no XP. The creation XP target in step 10 is roughly what the General Feats, archetype feats and branch-out feats should add up to, so characters of the same rank start about even. Human Feats and Starting Feats do not count toward it. XP earned in play buys new feats and upgrades.

**Legendary feat trees.** The old Legendary archetypes, Dragonblood, Rogue AI, Starborn and Time Bender, are now feat trees in `Feats/Legendary Feats/`. They are not picked at creation. Each feat costs 30 XP and needs a Character Power of 14.

Every bonus from species, archetype, feats and worn gear is applied automatically by the character sheet, including Speed, Initiative, Defense, save and skill bonuses. Record your raw creation values and the sheet adds the rest.

### Character Rank Benchmarks (F to S+)

Rank is how developed a character is, on the same F to S+ ladder used for creatures. The sheet's `rank` field records it. Set it to the rank chosen at creation, and move it up when the build reaches the next row. Use N/A for a character who is not rated, and Unknown when nobody knows yet. Use these example builds to gauge progression, build NPCs at a target power, or size the party for the *Encounter Power & Rank Balancing* rule. Stats are an example spread across Might / Finesse / Wit (any order). **Pool** is Mana + Energy + Stamina combined. **Character Power** is the score the character sheet computes.

| Rank | Example Stats | Health | Combined Pool | Pool Feats | General Feats | ~Character Power |
|---|---|---|---|---|---|---|
| F | +2 / +1 / +0 | 10 | 10 | 3 | 3 | ~1.75 |
| D | +3 / +2 / +1 | 16 | 16 | 3 | 3 | ~3.25 |
| C | +4 / +2 / +2 | 22 | 22 | 7 | 5 | ~5 |
| B | +4 / +3 / +2 | 30 | 30 | 7 | 5 | ~7.5 |
| A | +5 / +4 / +2 | 38 | 38 | 10 | 7 | ~9.25 |
| S | +5 / +4 / +3 | 50 | 50 | 14 | 9 | ~11 |
| S+ | +6 / +5 / +4 | 60 | 65 | 14 | 9 | ~13.75 |

**Pool Feats** and **General Feats** are the most a character picks at creation, from the table in step 10. Pool Feats counts archetype feats plus branch-out feats. The two Human Feats and the two Starting Feats come on top of the General Feats.

The ~Character Power column is for the bare builds above. Species, archetype, feat and gear bonuses lift a real sheet a little higher.

- A fresh character built with the steps above at the lowest rank is **F Rank**.
- A raw stat caps at **+5**. The S+ spread reaches past that through species, archetype, feat and gear bonuses.
- Health soft-caps at **50** and a single pool at **40**. An S+ character starts past the Health soft cap, at 60. An S+ combined pool is split across pools, for example 40 Mana + 25 Stamina.
- **Defense caps at 20.** Worn gear, the archetype and General Feats all add to Defense, but the character sheet stops the total at 20. Once a character reaches 20 any further Defense bonus does nothing, so put those resources somewhere else. Dodging in combat is the one thing that goes above the cap, and only while it lasts.
- **Character Power caps at 20.** The sheet stops the total there. The bare S+ row scores about 13.75, and a real S+ sheet scores a little more. **Character Power 14**, about where S+ characters land, is the requirement for the Legendary Feats and the Legendary feat trees.
