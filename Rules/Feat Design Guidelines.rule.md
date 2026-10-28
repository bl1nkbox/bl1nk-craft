---
name: Feat Design Guidelines
$craft:
  referenceId: 019ee34a-f075-76e0-86dc-771a38a35651
---

## Feat Design Guidelines (Homebrew Pricing)

**This file is a design aid, not a price list.** Use it when the GM or a player wants to build a brand-new Mana, Energy, or Stamina feat that does not already exist in the project. The premade feats follow these tables closely but not exactly, since different chains end in different capstones. Never re-price an existing feat with this file.

### Clear-cut Rules for New Feats

Every new feat must follow the same rules as the premade ones (see *Feats*).

- **Action.** Use exactly one of **1 Action**, **2 Actions**, **Passive**, or **Free Action, Once per turn**. The free action is for movement feats, such as a dash, a leap, a teleport, flight or extra Speed. A character uses one movement feat per turn, and its movement is on top of their normal Move. A feat that only gives a quick defense, like Sidestep Weave, is also a Free Action once per turn, and it still costs its Resource Cost.
- **No reactions.** Nothing triggers on someone else's turn.
- **No per-rest or per-day limits.** Only the Legendary capstones in `Feats/Legendary Feats/` have them. Do not add a limit to a new feat. Three feats that grant extra Actions (Perceived Slowdown, Enhanced Time Dilation and Time Stop) can also be used only once per long rest.
- **Every condition states its length.** The default is until the end of the target's next turn. Longer lasting conditions pay for **+1 Turn Duration**.
- **Clear-cut effects only.** A feat deals damage, applies a condition, moves someone, heals, grants a buff, summons, or gives a passive bonus. It never changes how another feat works.
- **Passives give permanent bonuses in fields.** Write "Passive. Permanent +2 Awareness." and put the number in the matching increase field. Never write a situational "+2 to X rolls when Y". Mana, Energy and Stamina Feats may carry permanent skill, save, Initiative and Speed bonuses. Only General Feats may carry stat, Health or pool bonuses, and those follow the limits in *Feats*.

### Pricing

A new feat is built from components. Its **XP cost is the sum of its parts**, using the table for its resource.

**Base effect.** This is the feat's first point of power.

- **Mana.** 2 XP = 1 damage + 30 ft range, OR 4 XP = 1 condition + 30 ft range.
- **Energy.** 2 XP = 1 damage + 30 ft range, OR 4 XP = 2 damage.
- **Stamina.** 2 XP = 2 physical damage, OR 4 XP = 2 damage (chosen type).

Each upgrade type below may be purchased up to **6 times per feat**, stacking its benefit. The numbers are the cost of the **1st / 2nd / 3rd / 4th / 5th / 6th** purchase of that upgrade.

| Upgrade | Mana | Energy | Stamina |
|---|---|---|---|
| +1 Damage | 3 / 6 / 12 / 24 / 36 / 48 | 3 / 6 / 12 / 24 / 36 / 48 | 2 / 4 / 8 / 12 / 16 / 20 |
| +1 Condition | 2 (each) | 4 (each) | 8 (each) |
| +1 Turn Duration | 2 / 6 / 12 / 24 / 48 / 60 (to 1 hour) | 4 / 8 / 16 / 32 / 48 / 90 (to 1 hour) | 4 / 10 / 25 / 50 / 80 / 120 (to 1 hour) |
| +Range | +30 ft: 2 / 4 / 6 / 8 / 10 / 12 | +30 ft: 2 / 4 / 6 / 8 / 10 / 12 | +15 ft: 2 / 4 / 6 / 8 / 10 / 12 |
| +1 Target | 2 / 4 / 6 / 8 / 10 / 12 | 2 / 4 / 6 / 8 / 10 / 12 | 2 / 4 / 6 / 8 / 10 / 12 |
| AoE Cube (size = cost) | 10ft:5 / 15ft:10 / 20ft:15 / 25ft:20 / 30ft:25 / 40ft:30 | 10ft:10 / 15ft:20 / 20ft:30 / 25ft:40 / 30ft:50 / 40ft:60 | 10ft:10 / 15ft:20 / 20ft:30 / 25ft:40 / 30ft:50 / 40ft:60 |
| AoE Line (size = cost) | 20ft:5 / 30ft:10 / 40ft:15 / 50ft:20 / 60ft:25 / 80ft:30 | 20ft:10 / 30ft:20 / 40ft:30 / 50ft:40 / 60ft:50 / 80ft:60 | 20ft:10 / 30ft:20 / 40ft:30 / 50ft:40 / 60ft:50 / 80ft:60 |
| -3 Resource Cost | 6 / 15 / 30 (max 3, min 0 cost) | 6 / 15 / 30 (max 3, min 0 cost) | 6 / 15 / 30 (max 3, min 0 cost) |

**Utility feats.** Lasting effects last 1 minute.

| Utility | Mana | Energy | Stamina |
|---|---|---|---|
| Invisibility | 10 | 10 | 15 |
| Teleport | 10 (30 ft, +60 ft per 10 XP) | 10 (30 ft, +60 ft per 10 XP) | 15 (30 ft, +60 ft per 15 XP) |
| Flight (Move) | 10 | 10 | 15 |
| Haste (double Speed) | 10 | 10 | 15 |
| Illusion (disguise self / 5 ft cube) | 10 | 10 | 15 |
| Ward (+2 Defense) | 10 | 10 | 15 |
| Utility duration to 1 hour (cannot upgrade past 1) | 30 | 30 | 45 |

Teleport, flight and haste are movement feats, so they use **Free Action, Once per turn**.

### Resource Cost to Use a Feat

Each active feat costs points from its pool when used. **Resource Cost = total damage + 1 per condition applied**, with a minimum of 1 for any active feat. Utility feats use the listed flat cost (default **3**, or 5 for hour-long durations). The **-3 Resource Cost** upgrade lowers this and is the only way below 1 (minimum 0). Passive feats have no Resource Cost.

### Prerequisite Rule

A higher-cost feat should always have a prerequisite, usually the weaker version of the same feat. An example chain runs *Fire Bead (1 dmg)* to *Fire Blast (2 dmg)* to *Fire Burst (2 dmg, 2 targets)* to *Fireball (2 dmg, 15 ft cube)* to *Greater Fireball (3 dmg, 15 ft cube)* to *Grand Fireball (4 dmg, 20 ft cube)*.

**Skipping Prerequisites.** Players may skip prerequisites if they pay an additional **40 XP** on top of the feat's normal cost. This lets a player jump straight to a maximized feat if they do not want to build toward it step by step. It is generally best to pick up all the feats on the way, since they provide utility at lower resource costs. Buying the next feat in a chain **adds** it to your sheet. You keep every earlier feat and may still use them.
