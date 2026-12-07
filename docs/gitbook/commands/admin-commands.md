---
description: "Manage curses, levels, items, moon phases, imports, and live gameplay settings."
---

# Admin Commands

Use `/bww`, `/beastwerewolfs`, or `/wwa` with `beastwerewolfs.admin`. Player targets must be online for the commands that name a player.

| Command | What it does |
| --- | --- |
| `/bww help` | Lists admin commands |
| `/bww inspect <player>` | Reports the player's curse, form, maturity, and clan |
| `/bww infect <player> [clan]` | Starts the curse with optional clan selection |
| `/bww turn <player> [clan]` | Establishes lycanthropy |
| `/bww transform <player>` | Requests a shift for the target |
| `/bww revert <player>` | Returns the target to human form while preserving the curse |
| `/bww cure <player>` | Removes the curse |
| `/bww setlevel <player> <level>` | Sets an established werewolf's maturity |
| `/bww addlevel <player> <amount>` | Adds maturity |
| `/bww setalpha <player>` | Appoints an established member as clan alpha |
| `/bww give <player> <item>` | Issues a genuine item. Use Tab to see item IDs |
| `/bww setphase <0–7> [world]` | Moves the chosen world's game time forward to the requested lunar phase |
| `/bww reload` | Reloads supported settings and recipes |
| `/bww save` | Refreshes the current clan and economy state from storage |
| `/bww on`, `/bww off` | Toggles runtime gameplay |
| `/bww import preview`, `/bww import apply` | Reviews and applies eligible legacy archive records |
| `/bww purge` | Previews archive problems without removing records |
| `/bww economy` | Lists pending bounty economy records for reconciliation |

Phase `0` is full moon and `4` is new moon. Specify a world when testing a phase from the console. The command can affect server time-based mechanics in that world.

For an uncertain bounty deposit or payout, compare the operation with the economy provider's records before running `/bww economy payout <id> <paid|failed>` or `/bww economy deposit <id> <paid|failed>`.
