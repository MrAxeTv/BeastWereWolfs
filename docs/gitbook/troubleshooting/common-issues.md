---
description: "Resolve startup, ring protection, transformation, tracking, and resource-pack problems."
---

# Troubleshooting

| Symptom | Check |
| --- | --- |
| Commands say gameplay is unavailable | Check that BeastLib loaded and the console reports WereWolfs storage ready. Confirm the world is enabled. |
| A ring icon looks like an Iron Nugget | Install the pack for your client version and check the enabled pack order. Issue a genuine plugin ring. |
| An equipped Moon Anchor has no effect | Check that the player is an established werewolf, the transformation is being forced by a full moon, and the ring has remaining charges. Verify the Armory or native slot and ring permissions. |
| The first full moon did not transform me | Check the first-night delay, time, sky exposure, configured world, and room in storage for held and equipped items. |
| An infection or shift request is denied | Check the player's form and permissions, pending profile load, and current BeastVampires status when installed. |
| Hunt says there is no target | Check that the hunter is human and the target meets world, range, PvP, form, and protection requirements. |
| A Salt ward will not place or clear | Check the exact clicked block face, hand, and clear destination. Removal uses an empty main hand while sneaking and requires owner or administrator access. |
| A bounty cannot be paid | Check Vault, economy-provider selection, and pending operations with `/bww economy`. |
| Reload rejected the new files | Review the console and check YAML syntax and valid values. Storage configuration requires a restart. |

When reporting a problem, include the Minecraft server and Java client versions, BeastLib and plugin versions, the active pack filenames, and the relevant console messages. Leave player details and database credentials out of public reports.
