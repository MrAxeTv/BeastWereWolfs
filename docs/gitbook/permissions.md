---
description: "Give players the right access to wolf abilities, ring slots, hunting, and administration."
---

# Permissions

| Permission | Default | Access |
| --- | --- | --- |
| `beastwerewolfs.use` | Everyone | Player commands and normal gameplay access |
| `beastwerewolfs.admin` | Operators | Admin commands |
| `beastwerewolfs.infect` | Everyone | Allows transformed players to spread the curse through bites |
| `beastwerewolfs.infection.immune` | Off | Blocks bite infection |
| `beastwerewolfs.ring` | Everyone | Allows werewolf ring equip and effects |
| `beastwerewolfs.jewelry` | Everyone | Declared jewelry node for ecosystem compatibility |
| `beastwerewolfs.hunt` | Everyone | Hunting and tracker use as an eligible human |
| `beastwerewolfs.track` | Everyone | Scent tracking for eligible transformed wolves |
| `beastwerewolfs.chat.listen` | Off | Understands routed wolf speech |
| `beastwerewolfs.identity.see` | Operators | Sees the player's identity and speech in routed wolf chat |
| `beastwerewolfs.wolfsbane.immune` | Off | Ignores Wolfsbane effects |
| `beastwerewolfs.shop.create` | Operators | Creates sign shops when shops are enabled |

An individual ring can also specify a `Permission` under its item definition. Armory controls its own access to the equipment interface, while BeastWereWolfs checks eligibility for the werewolf ring.
