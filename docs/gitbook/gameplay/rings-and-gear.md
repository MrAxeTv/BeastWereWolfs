---
description: "Craft and equip Moon Anchor or Moonstride, understand charges, and care for gear during a shift."
---

# Rings and Gear

## Moon-control rings

| Ring | Effect | Default charges | Default shapeless recipe |
| --- | --- | ---: | --- |
| Moon Anchor | Resist a forced full-moon transformation as an established werewolf | 8 | Gold Ingot, two Amethyst Shards, Echo Shard |
| Moonstride Ring | Request a voluntary shift before the normal maturity threshold | 4 | Gold Ingot, Amethyst Shard, Blaze Powder, Phantom Membrane |

An operator can issue `moon_anchor` or `moonstride_ring` with `/bww give <player> <item>`. A ring's charge is tied to the specific item. Removing the ring ends its eligibility for future checks. Valid effect use consumes one finite charge.

## Equip a ring

**With BeastRPGArmory.** Place the ring in one of Armory's two ring slots. BeastWereWolfs reads the Armory equipment slots while that plugin is installed.

**Without BeastRPGArmory.** The default eligible native positions are one-based slots `10` and `14`, followed by the offhand if enabled. Hold the ring and right-click, or shift-left-click it in the personal inventory. The first free eligible slot wins. If every eligible slot is occupied, the first slot's item swaps into the source slot. Normal right-click use on an interactable block takes priority unless sneaking.

```yaml
Rings:
  Enabled: true
  NativeSlots: [10, 14]
  NativeOffHand: true
```

If Armory is installed and unavailable, ring effects wait for its equipment service. Moving a ring into a native fallback slot does not restore its effect during that outage.

## Gear during transformation

By default, the plugin relocates equipped armor and held items to free storage when you shift. Give yourself room beforehand. Server operators can allow gear drops, keep gear above a configured maturity threshold, or change which gear wolf form restricts.

The resource pack supplies appearance. Rings, charges, and protection work on the server. [Install a Pack](../resource-packs/installation.md)
