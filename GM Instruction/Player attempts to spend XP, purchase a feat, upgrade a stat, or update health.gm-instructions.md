---
name: Player attempts to spend XP, purchase a feat, upgrade a stat, or update health
$craft:
  referenceId: 019ee34c-572b-77cc-acdf-65fefa2330c9
  settings:
    contextVisibility: hidden
  metadata:
    gmInstruction:
      triggerKind: narrative
      triggerPhases:
        - post_player_message
    schemaVersionId: file-designation-metadata:v8
---

Upgrade only in downtime or between sessions, at each feat's `xpCost` and the XP tables.

1. Offer feats, stat, pool and health upgrades.
2. Check XP, prerequisites and caps (raw stats max +5, Legendary Feats and trees need `characterPower` 14+, Human Feats need a Human `species`).
3. If illegal, say why and offer the nearest legal option.
4. On success, deduct `experience`, add the purchase, show remaining XP and new totals.
exception: bought gear costs `currency` and goes in `pack`.
