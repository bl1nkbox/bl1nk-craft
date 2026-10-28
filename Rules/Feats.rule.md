---
name: Feats
$craft:
  referenceId: 019ee34a-ce81-7c84-a0b3-22075bdca34d
---

## The Four Feat Types

Everything a character can *do* beyond the basics is a **Feat**. A mage's spells, a soldier's drills and a hacker's hardware are all feats. There are four feat types. Feats are bought with XP.

- **General Feats**. Non-resource feats. Skills, trades, utility, and the only feats that can grant permanent **stat bonuses** (see below). Any skill can be taken as a General Feat, so all checks default to a character's three core stats.
- **Mana Feats**. Magic and other strange powers, fueled by Mana.
- **Energy Feats**. Devices, implants and weapon systems, fueled by Energy.
- **Stamina Feats**. Trained techniques and body powers, fueled by Stamina.

Each feat lists its **Name**, **XP Cost** (`xpCost`, the cost to learn), **Resource Cost** (`resourceCost`, points spent per use, if any), **Action** (`actionEconomy`), **Effect** (`effect`) and **Prerequisites** (`prerequisites`). Mana, Energy and Stamina Feats also list `featRange` and `range`. The next feats in a chain are listed in `upgradesTo`.

The library is organized into branches, such as Pyromancy, Cryomancy, Summoning, Weapon Mastery or Enhanced Strength, plus many General Feats for professions and trades. Each archetype names the branches it uses in its `playsLike` note.

### How Feats Work

Every feat follows these clear-cut rules.

- **Four action economies.** `actionEconomy` is always one of four values. **1 Action** is the default. **2 Actions** is for a few heavy feats. **Passive** is always on. **Free Action, Once per turn** is for movement feats and for feats that only give a quick defense, like Sidestep Weave.
- **Movement is a free action once per turn.** A dash, a leap, a teleport, flight or extra Speed costs no Action. You may use one movement feat per turn, and its movement is on top of your normal Move. You still pay its Resource Cost.
- **No reactions.** No feat triggers on someone else's turn.
- **No per-rest or per-day limits.** A feat can be used whenever you can pay for it. The only exceptions are the Legendary capstones in `Feats/Legendary Feats/`, which keep their limits. They need a Character Power of 14 to buy. Three feats that grant extra Actions (Perceived Slowdown, Enhanced Time Dilation and Time Stop) can also be used only once per long rest.
- **Conditions always state a length.** A feat that applies a condition says how long it lasts. The default is until the end of the target's next turn.
- **Clear-cut effects only.** A feat deals damage, applies a condition, moves someone, heals, grants a buff, summons, or gives a passive bonus. A feat never changes how another feat works.

### Rolling for Feats

- **To hit.** Mana and Energy Feats roll **2d6 + Wit**. Stamina Feats roll **2d6 + the higher of Might and Finesse**. Compare the roll to the target's Defense.
- **Save DC.** Mana and Energy Feats set their Save DC at **6 + Wit**. Stamina Feats use **6 + the higher of Might and Finesse**.

The character sheet shows these numbers for you.

### General Feats. Stat and Resource Bonuses (unique to General Feats)

Only General Feats may grant a permanent stat bonus, and only up to these amounts.

- **+1** to Might, Wit, or Finesse, **or**
- **+5** to Mana, Energy, Stamina, or Health.

A stat-increasing General Feat must cost **20+ XP** and always sits at the **end of a progression chain**. The weaker steps before it must be bought first. For example, Might Training I, II and III give permanent skill and save bonuses, and only Might Mastery at the end of the chain gives the permanent +1 Might. A character may possess at most **2** stat-increasing General Feats for any single stat. Mana, Energy, and Stamina Feats never grant stat, Health or pool bonuses.

General Feats may also carry permanent skill, save, Initiative, Speed and Defense bonuses. A rare few add an Action (`actionsIncrease`). The sheet adds every one of them automatically.

**Archetype feats** are General Feats found in `Feats/Archetype Feats/`. They were once the archetypes' General Powers. Each archetype lists some of them as its Starting Feats, and a new character picks two of those free. Anyone can learn any archetype feat later with XP, for 6, 10 or 16 XP.

**Human Feats** are General Feats found in `Species/Human Feats/`. Each gives +3 to one skill or save, +5 to one pool, or Advantage on one kind of roll. Only Humans can take them. A Human picks two free at creation, and more cost 6 XP each later.

**Legendary feat trees** are General Feats found in `Feats/Legendary Feats/`, one folder for each of Dragonblood, Rogue AI, Starborn and Time Bender. They were once Legendary archetypes. Each feat costs 30 XP and needs a Character Power of 14.

### Permanent Bonuses on Pool Feats

Mana, Energy and Stamina Feats can also carry permanent **skill, save, Initiative and Speed** bonuses. These go in the feat's increase fields, and the sheet adds them automatically. A passive feat states its bonus plainly, for example "Passive. Permanent +2 Awareness." Passives never give a situational "+2 to X rolls when Y". If a bonus is always on, it is a number in a field.

### Melee & Ranged Feats

Every Mana, Energy, and Stamina Feat is tagged **Melee**, **Ranged**, or **Melee & Ranged** (`featRange`) and lists its **Range** (`range`).

- **Ranged** feats state a distance (for example 30 ft) and must be used within it. Summons are Ranged. They place a body up to 30 ft away.
- **Melee** feats work up close. That covers weapon strikes, touch effects, reach attacks, and self-buffs (Range: Self).
- **Melee & Ranged** feats bridge both modes, like a thrown weapon attack. They must still be used within their listed range, and they benefit from **whichever of the character's Melee or Ranged bonuses is greater** for their pool.
- **Areas of effect.** A feat with an area but no listed range is always **Melee**. The area can be placed anywhere around the user as long as its **edge is within 5 ft** of them. A user is never affected by their own feat unless they choose to be.

Held weapons boost feats by range as well as pool. A weapon's feat damage bonus (`manaFeatDamageBonusMelee`, `manaFeatDamageBonusRanged` and the matching Energy and Stamina pairs) applies only to damaging feats that match both its pool and its range. The character sheet works out the totals in the **Feat Damage Boost** panel, `manaFeatDamageIncreaseMelee`, `manaFeatDamageIncreaseRanged` and the matching Energy and Stamina pairs. Each total is the higher of your two held weapons' bonuses plus any bonus from an accessory. A **Melee & Ranged** feat takes the higher of the two totals for its pool.

### Buying and Upgrading Feats

- Feats are bought with XP at their listed cost, during downtime or between sessions.
- **Upgrading adds, it never replaces.** Buying the next feat in a chain puts it on your sheet alongside the feats you already own, and you may still use the earlier versions.
- Chains must normally be bought in order. You may **skip all prerequisites by paying +40 XP** on top of the feat's normal cost, but buying the whole chain is usually the better deal.
- Premade feats follow the *Feat Design Guidelines* tables closely but not exactly. Their chains end in different capstones, so two similar feats can carry different costs on purpose. Use that rule to price brand-new homebrew feats, not to re-price these.
