---
description: "Install the required server plugins and verify player commands on a new world."
---

# First Install

## Requirements

- A Minecraft Java server using Paper or Spigot, with the Java version required by that server. The plugin targets the Spigot 1.20 API baseline. The live checks used Paper 1.20 and Paper 26.3.
- BeastLib 1.6.32 or newer. The Paper 1.20 checks used 1.6.32 and the Paper 26.3 checks used 1.7.5. [Download BeastLib](https://modrinth.com/plugin/beastlib)
- The BeastWereWolfs plugin JAR from your distribution channel. The public GitHub releases provide resource-pack ZIPs.

## First start

1. Put both plugin JARs in the server's `plugins/` folder and start the server normally.
2. Wait for the console message that BeastWereWolfs storage is ready.
3. Review `plugins/BeastWereWolfs/config.yml` and `items.yml`.
4. Join and run `/ww` for player status. Check `/bww help` with an operator account.
5. [Install the matching pack](../resource-packs/installation.md) for the item artwork.

## Try a ring

With an operator account, run `/bww give <player> moon_anchor`, substituting the online player's name. Equip it in an Armory ring slot if BeastRPGArmory is installed. On a standalone server, right-click the ring from the hotbar to move it to the first free native ring position. The ring helps an established werewolf resist a forced full-moon transformation. [Ring behavior and fallback slots](../gameplay/rings-and-gear.md)
